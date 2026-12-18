---
title: "Concurrency in Go: The Internal Anatomy of the GMP Scheduler"
subtitle: "G, M, P, Work Stealing, Syscalls, Preemption"
date: 2026-09-05
author: "@SilentGopher"
description: "A deep dive into Go's scheduler internals: the G, M, and P structures, work stealing, syscall handoff, netpolling, and the evolution from cooperative to asynchronous preemption."
image: "/images/posts/go-scheduler-gmp/cover.svg"
tags: ["Go", "Go Runtime", "Concurrency", "Scheduler", "Performance", "GMP"]
draft: false
---

> Goroutines are cheap, but they are not magic. They are the product of a scheduler that works very hard to make concurrency look simple.

<!--more-->

When people explain Go concurrency, they often stop at "goroutines are lightweight threads". That phrase is useful for a beginner and dangerously incomplete for everyone else.

Goroutines are not threads. They are scheduled units of work managed by the Go runtime. And the machinery that makes them practical at scale is the **GMP scheduler**.

This article explains that machinery from the inside out:

1. what G, M, and P actually represent,
2. how work moves through local and global run queues,
3. how work stealing preserves throughput,
4. what happens during blocking syscalls,
5. and how preemption changed from cooperative to asynchronous.

We will also run code that produces visible scheduler behavior, because scheduler theory is much easier to trust when you can make it talk.

> **Series note:** this is Part 2 of the Go internals series. Part 1 covered escape analysis and memory placement. Part 3 will cover interface internals and de-virtualization.

---

## The Problem the Scheduler Must Solve

Go wants to let you create huge numbers of concurrent tasks without forcing the operating system to manage one kernel thread per task.

That means the runtime needs its own scheduler.

The scheduler has to answer a hard set of questions efficiently:

- Which goroutine runs next?
- On which OS thread does it run?
- How many logical execution contexts may run Go code at the same time?
- What happens when one running goroutine blocks in a syscall?
- How do idle processors find work without centralizing everything behind a giant lock?

Go answers those questions with three core runtime structures: **G**, **M**, and **P**.

---

## G, M, and P: The Three-Body Model of Go Scheduling

### G: Goroutine

`G` is the runtime's representation of a goroutine.

Conceptually it includes:

- the goroutine stack,
- the instruction pointer and register state needed to resume execution,
- scheduling metadata,
- and bookkeeping such as wait reason or status.

If you think "task" or "continuation", you are in the right mental neighborhood.

### M: Machine

`M` represents an operating system thread managed by the runtime.

An `M` executes Go code, performs syscalls, and can be parked or resumed by the scheduler. But an `M` alone is not enough to run regular Go code.

### P: Processor

`P` is the runtime resource that gives an `M` permission to execute Go code.

This is the piece most explanations skip, and it is the piece that makes the model work.

A `P` owns scheduler-local resources, including the local run queue of runnable goroutines. The number of `P`s is typically the value of `GOMAXPROCS`.

That means:

- many goroutines may exist,
- many threads may exist,
- but only as many goroutines may execute Go code simultaneously as there are `P`s.

You can think of `P` as the token for CPU-bound Go execution.

---

## The Core Scheduling Loop

At a high level, the steady-state loop looks like this:

1. an `M` owns a `P`,
2. that `P` has a local run queue of runnable `G`s,
3. the `M` picks a `G` from that queue and runs it,
4. when the `G` blocks, yields, completes, or is preempted, the scheduler picks the next unit of work.

That loop becomes interesting only when work is unevenly distributed. Some processors go idle while others have deep queues. That is where work stealing enters.

---

## Work Stealing: Throughput Without a Central Bottleneck

If all runnable goroutines lived in one global queue, every scheduling decision would contend on the same shared structure. That would scale badly.

Go avoids that by keeping most runnable work in **per-P local queues**.

When a `P` runs out of local work, it does not immediately go idle. It tries to steal runnable goroutines from another `P`.

This strategy matters because it gives the scheduler two important properties:

1. fast local scheduling in the common case,
2. load balancing without forcing every operation through one global lock.

The global queue still exists, but it is not the default destination for every runnable goroutine.

---

## Make the Scheduler Speak: A Runnable Demo

Here is a small program that creates uneven work and gives you something to observe.

```go
package main

import (
	"fmt"
	"runtime"
	"sync"
	"time"
)

func cpuBound(id int, wg *sync.WaitGroup) {
	defer wg.Done()

	var sum uint64
	for i := 0; i < 80_000_000; i++ {
		sum += uint64(i % (id + 1))
	}

	if sum == 42 {
		fmt.Println("impossible")
	}
}

func main() {
	runtime.GOMAXPROCS(2)

	var wg sync.WaitGroup
	start := time.Now()

	for i := 1; i <= 8; i++ {
		wg.Add(1)
		go cpuBound(i, &wg)
	}

	wg.Wait()
	fmt.Println("done in", time.Since(start))
}
```

Run it normally first:

```bash
go run main.go
```

Then ask the runtime for scheduler traces:

```bash
set GODEBUG=schedtrace=1000,scheddetail=1
go run main.go
```

On PowerShell, you can also do:

```powershell
$env:GODEBUG = "schedtrace=1000,scheddetail=1"
go run main.go
```

What to look for in the trace:

- number of `P`s,
- runnable goroutines,
- idle vs active threads,
- whether the system stabilizes or keeps bouncing between runnable and idle states.

The trace output is noisy, but it trains the right instincts. You stop seeing goroutines as abstract green threads and start seeing a live scheduler managing supply and demand.

---

## What Happens During a Blocking Syscall

A scheduler that only handled pure CPU work would be simple. Real programs call the operating system.

Suppose a goroutine performs a blocking syscall on an `M` that currently owns a `P`.

If the runtime did nothing, that `P` would be stranded behind a blocked OS thread. Go avoids that by detaching the `P` so other threads can continue executing Go code.

The rough idea is:

1. goroutine enters blocking syscall,
2. the current `M` may block in the kernel,
3. the runtime releases or hands off the `P`,
4. another `M` can attach to that `P` and keep scheduling Go work.

That handoff is essential for concurrency under mixed CPU and I/O workloads.

This example combines CPU-bound work with a goroutine that sleeps. `time.Sleep` parks the goroutine in the runtime; it is not a blocking syscall and does not demonstrate the `P` handoff described above. It does show that this wait does not prevent another goroutine from executing Go code with `GOMAXPROCS(1)`.

```go
package main

import (
	"fmt"
	"runtime"
	"sync"
	"time"
)

func busy(wg *sync.WaitGroup, started <-chan struct{}) {
	defer wg.Done()
	<-started

	var total uint64
	for i := 0; i < 100_000_000; i++ {
		total += uint64(i)
	}
	if total == 0 {
		fmt.Println("never")
	}
}

func sleepy(wg *sync.WaitGroup, started chan<- struct{}) {
	defer wg.Done()
	close(started)
	time.Sleep(2 * time.Second)
}

func main() {
	runtime.GOMAXPROCS(1)

	var wg sync.WaitGroup
	wg.Add(2)
	started := make(chan struct{})

	go busy(&wg, started)
	go sleepy(&wg, started)

	wg.Wait()
	fmt.Println("finished")
}
```

There is no syscall handoff in this example: when the timer expires, the goroutine becomes runnable again. While it sleeps, the `P` remains available to run `busy`.

---

## Netpolling: Why Network Servers Scale Differently

Not all waiting is handled the same way.

For network I/O, Go integrates a poller so goroutines blocked on sockets do not require one parked OS thread per connection. This is one of the reasons Go can drive large numbers of concurrent network operations efficiently.

You do not need the full runtime source open to keep the correct mental model:

- goroutines waiting on network readiness are not simply burning threads,
- readiness events allow work to become runnable again,
- the scheduler and netpoller cooperate so runnable network work re-enters the scheduling loop.

That cooperation is a major part of why "goroutines are cheap" is true enough in real servers.

---

## Cooperative Preemption: The Old World

Historically, Go relied more heavily on **cooperative preemption**.

That means a running goroutine would typically give up control at safe points such as:

- function calls,
- channel operations,
- blocking operations,
- certain runtime checks.

This worked, but it had an ugly edge case: a long-running CPU-bound loop with no useful safe point could delay scheduler fairness and garbage collection progress.

In practice, one badly behaved loop could act like a bully.

---

## Asynchronous Preemption: The Modern Scheduler

Modern Go introduced **asynchronous preemption** to address those long-running loops.

At a high level, the runtime can now interrupt running goroutines more aggressively, even if they do not voluntarily reach a classic scheduling point quickly enough.

That changed the scheduler's behavior in important ways:

1. long CPU loops are less able to monopolize execution,
2. scheduler fairness improves,
3. stop-the-world pauses and GC coordination become more robust under hostile workloads.

You can demonstrate the intuition with a deliberately tight loop:

```go
package main

import (
	"fmt"
	"runtime"
	"time"
)

func spinner() {
	for {
	}
}

func observer() {
	for i := 0; i < 5; i++ {
		fmt.Println("observer tick", i)
		time.Sleep(200 * time.Millisecond)
	}
}

func main() {
	runtime.GOMAXPROCS(1)
	go spinner()
	observer()
}
```

Run it with a current Go toolchain. The existence of progress in `observer` is exactly the kind of behavior that used to be more fragile under a purely cooperative model.

This is not a perfect proof of implementation details, but it is a good teaching experiment for the scheduler contract exposed to users.

---

## Benchmarking Scheduler Effects Carefully

If you want to compare concurrency strategies, you need measurements that reflect scheduler behavior instead of random benchmark artifacts.

Useful commands include:

```bash
go test -bench=. -benchmem
```

and for CPU profiles:

```bash
go test -bench=. -cpuprofile=cpu.out
go tool pprof cpu.out
```

What you are looking for is not a mythical single scheduler metric. You are looking for evidence of:

- underutilized processors,
- contention,
- goroutine explosion with poor throughput,
- excessive blocking,
- or unfairness between CPU-bound and latency-sensitive work.

Scheduler insight is most useful when tied to a concrete complaint: high latency tails, low throughput, poor CPU saturation, or suspicious runnable goroutine growth.

---

## Practical Rules for Engineering Teams

When a production Go service behaves strangely under concurrency, these questions are usually more useful than vague advice about "using goroutines correctly":

1. Is the workload CPU-bound, I/O-bound, or mixed?
2. Is `GOMAXPROCS` sensible for the environment?
3. Are goroutines frequently blocking in syscalls or external calls?
4. Do traces show runnable work piling up while processors sit idle?
5. Is one hot loop monopolizing execution?

And just as important: do not treat scheduler internals as an excuse to outsmart the runtime blindly. The goal is not to manually simulate scheduling. The goal is to recognize when runtime behavior explains system behavior.

---

## Closing

The GMP scheduler is the reason Go can make concurrency feel simple without making the runtime simplistic.

Once you understand G, M, and P as separate roles, several runtime behaviors stop feeling magical: work stealing, syscall handoff, poller wakeups, and preemption all become coherent pieces of the same system.

In Part 3, we will move from scheduling to dispatch: how Go represents interfaces in memory, how method tables drive dynamic calls, and when the compiler can eliminate the dynamic dispatch entirely.
