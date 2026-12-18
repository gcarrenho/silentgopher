---
title: "Concurrencia en Go: La Anatomía Interna del Scheduler GMP"
subtitle: "G, M, P, Work Stealing, Syscalls, Preemption"
date: 2026-09-05
author: "@SilentGopher"
description: "Un deep dive sobre el scheduler de Go: estructuras G, M y P, work stealing, handoff en syscalls bloqueantes, netpolling y la evolución de preemption cooperativa a asíncrona."
image: "/images/posts/go-scheduler-gmp/cover.svg"
tags: ["Go", "Go Runtime", "Concurrency", "Scheduler", "Performance", "GMP"]
draft: false
---

> Las goroutines son baratas, pero no son magia. Son el resultado de un scheduler que trabaja duro para que la concurrencia se sienta simple.

<!--more-->

Cuando se explica concurrencia en Go, muchas veces todo queda en "las goroutines son lightweight threads". Esa frase ayuda al inicio y se vuelve incompleta muy rápido.

Las goroutines no son threads del sistema operativo. Son unidades de trabajo planificadas por el runtime. Y el mecanismo que hace esto viable a escala es el scheduler **GMP**.

En este artículo vamos a recorrer:

1. qué representan realmente G, M y P,
2. cómo se mueve trabajo entre colas locales y globales,
3. cómo work stealing mantiene throughput,
4. qué pasa durante syscalls bloqueantes,
5. y cómo cambió preemption de un modelo más cooperativo a uno asíncrono.

Además, vamos a ejecutar código que expone comportamiento del scheduler, porque la teoría se vuelve mucho más clara cuando el runtime habla.

> **Nota de serie:** esta es la Parte 2 de la serie de internals de Go. La Parte 1 cubrió memoria y Escape Analysis. La Parte 3 cubre internals de interfaces y de-virtualización.

---

## El problema que el scheduler debe resolver

Go quiere que puedas crear enormes cantidades de tareas concurrentes sin pedirle al SO un kernel thread por tarea.

Eso obliga al runtime a tener su propio scheduler.

El scheduler tiene que responder, de forma eficiente, preguntas difíciles:

- ¿qué goroutine corre ahora?
- ¿en qué thread del SO corre?
- ¿cuántos contextos pueden ejecutar Go code en paralelo?
- ¿qué pasa cuando una goroutine se bloquea en syscall?
- ¿cómo se reparte trabajo sin centralizar todo en un lock gigante?

Go responde con tres estructuras runtime: **G**, **M** y **P**.

---

## G, M y P: el modelo de tres cuerpos del scheduler

### G: Goroutine

`G` es la representación runtime de una goroutine.

Incluye conceptualmente:

- stack de la goroutine,
- instruction pointer y estado necesario para reanudar,
- metadata de scheduling,
- y estado de espera / razón de bloqueo.

Si pensás en "tarea" o "continuación", vas bien.

### M: Machine

`M` representa un thread del sistema operativo gestionado por el runtime.

Un `M` ejecuta código Go, hace syscalls y puede quedar estacionado o reactivado. Pero `M` solo no alcanza para ejecutar Go code regular.

### P: Processor

`P` es el recurso runtime que habilita a un `M` a ejecutar Go code.

Este es el punto más subestimado en muchas explicaciones.

Un `P` mantiene recursos locales del scheduler, incluida la cola local de goroutines runnable. La cantidad de `P` suele estar gobernada por `GOMAXPROCS`.

Eso implica:

- puede haber muchísimas goroutines,
- puede haber múltiples threads,
- pero solo pueden ejecutar Go code simultáneamente tantas goroutines como `P` existan.

Podés pensar `P` como el token de ejecución CPU-bound de Go.

---

## El loop central de planificación

A alto nivel, el ciclo estable es:

1. un `M` posee un `P`,
2. ese `P` tiene una cola local de `G` runnable,
3. el `M` toma una `G` y la ejecuta,
4. cuando esa `G` bloquea, cede, termina o es preempted, el scheduler toma la siguiente.

Esto se complica cuando la carga está desbalanceada: hay `P` sin trabajo y otros con colas profundas. Ahí entra work stealing.

---

## Work Stealing: throughput sin cuello central

Si todas las goroutines runnable fueran a una sola cola global, cada decisión de scheduling competiría por la misma estructura compartida. Escala mal.

Go evita eso usando colas locales por `P` como camino principal.

Cuando un `P` se queda sin trabajo local, en vez de dormir inmediatamente intenta robar trabajo runnable de otro `P`.

Esta estrategia da dos propiedades clave:

1. scheduling local rápido en el caso común,
2. balanceo de carga sin pasar cada operación por un lock global.

La cola global existe, pero no es el camino normal para cada goroutine runnable.

---

## Hacer hablar al scheduler: demo ejecutable

Este programa crea trabajo desparejo y permite observar comportamiento real.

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

Corré primero normal:

```bash
go run main.go
```

Luego con trazas del scheduler:

```bash
set GODEBUG=schedtrace=1000,scheddetail=1
go run main.go
```

En PowerShell también podés usar:

```powershell
$env:GODEBUG = "schedtrace=1000,scheddetail=1"
go run main.go
```

Qué observar:

- cantidad de `P`,
- goroutines runnable,
- threads activos vs idle,
- si el sistema se estabiliza o acumula runnable sin drenar.

El output es ruidoso, pero entrena la intuición correcta: dejás de ver goroutines como green threads abstractos y empezás a ver un scheduler gestionando oferta y demanda.

---

## Qué pasa durante una syscall bloqueante

Un scheduler que solo maneja CPU puro sería simple. Los sistemas reales bloquean.

Supongamos que una goroutine entra en syscall bloqueante sobre un `M` que actualmente posee un `P`.

Si el runtime no hiciera nada, ese `P` quedaría secuestrado detrás de un thread bloqueado. Go evita esto desacoplando el `P` para que otro thread pueda seguir ejecutando Go code.

La idea general:

1. goroutine entra a syscall bloqueante,
2. el `M` actual puede quedar bloqueado en kernel,
3. el runtime libera o handoff del `P`,
4. otro `M` toma ese `P` y continúa scheduling.

Ese handoff es crítico para throughput en cargas mixtas CPU + I/O.

Este ejemplo combina trabajo CPU-bound con una goroutine que duerme. `time.Sleep` estaciona la goroutine en el runtime; no es una syscall bloqueante y no demuestra el handoff de `P` descrito arriba. Sí muestra que esa espera no impide que otra goroutine ejecute Go code con `GOMAXPROCS(1)`.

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

En este caso no hay handoff por syscall: cuando vence el timer, la goroutine vuelve a estar runnable. Mientras duerme, el `P` queda libre para ejecutar `busy`.

---

## Netpolling: por qué servidores de red escalan distinto

No toda espera se maneja igual.

En I/O de red, Go integra un poller para que goroutines esperando sockets no requieran un thread estacionado por conexión. Esa integración explica parte de por qué Go puede manejar alta concurrencia de conexiones eficientemente.

Modelo mental útil:

- goroutines esperando readiness no están quemando threads de forma lineal,
- eventos de readiness las vuelven runnable,
- scheduler y netpoll cooperan para reinsertar trabajo listo en colas de ejecución.

Eso es una pieza central detrás de "goroutines son baratas" en servidores reales.

---

## Preemption cooperativa: el modelo anterior

Históricamente, Go dependía más de safe points cooperativos.

Eso significa que una goroutine cedía control principalmente en puntos como:

- llamadas de función,
- operaciones de canal,
- bloqueos,
- chequeos runtime.

Funcionaba, pero tenía un borde feo: loops CPU-bound largos y sin puntos de cesión útiles podían perjudicar fairness y progreso del GC.

---

## Preemption asíncrona: el scheduler moderno

Go moderno incorporó preemption asíncrona para atacar esos casos.

A nivel conceptual, el runtime puede interrumpir goroutines ejecutando durante loops hostiles aunque no cedan voluntariamente con suficiente frecuencia.

Consecuencias prácticas:

1. loops largos monopolizan menos,
2. mejora fairness,
3. mejora robustez de coordinación con GC bajo carga adversa.

Demo de intuición:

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

En toolchains modernos, `observer` debería seguir avanzando. Esa observación es justamente la intuición de preemption asíncrona.

---

## Cómo medir efectos del scheduler sin autoengañarte

Si querés comparar estrategias de concurrencia, medí con herramientas que reflejen scheduling real y no ruido de benchmark.

Comandos útiles:

```bash
go test -bench=. -benchmem
```

y para perfil CPU:

```bash
go test -bench=. -cpuprofile=cpu.out
go tool pprof cpu.out
```

No hay una "métrica mágica" única del scheduler. Buscá evidencia de:

- `P` subutilizados,
- contención,
- explosión de goroutines con bajo throughput,
- bloqueos excesivos,
- unfairness entre trabajo CPU-bound y sensible a latencia.

Insight de scheduler sirve más cuando está atado a un síntoma concreto: colas runnable crecientes, cola de latencia, bajo uso de CPU o throughput por debajo de lo esperado.

---

## Reglas prácticas para equipos

Cuando un servicio Go en producción se comporta mal bajo concurrencia, estas preguntas suelen ser más útiles que recomendaciones genéricas:

1. ¿la carga es CPU-bound, I/O-bound o mixta?
2. ¿`GOMAXPROCS` es razonable para ese entorno?
3. ¿las goroutines bloquean mucho en syscalls o llamadas externas?
4. ¿las trazas muestran runnable acumulado con processors ociosos?
5. ¿hay un loop caliente monopolizando ejecución?

Y algo igual de importante: entender internals del scheduler no significa intentar reemplazarlo manualmente. El objetivo es reconocer cuándo su comportamiento explica el comportamiento del sistema.

---

## Cierre

El scheduler GMP es la razón por la que Go puede hacer que la concurrencia se sienta simple sin volver simplista al runtime.

Cuando entendés G, M y P como roles distintos, varios comportamientos dejan de parecer mágicos: work stealing, handoff de syscalls, netpoll wakeups y preemption pasan a ser piezas coherentes del mismo sistema.

En la Parte 3 pasamos de scheduling a dispatch: cómo Go representa interfaces en memoria, cómo resuelve métodos en runtime y cuándo el compilador puede eliminar parte de la dinámica vía de-virtualización.

---

## Navegacion de la Serie

- [Indice de la Serie](/posts/go-runtime-series-index)
- Anterior: [Parte 1 - Gestion de Memoria en Go: El Viaje al Ensamblador y el Escape Analysis](/posts/go-memory-escape-analysis)
- Siguiente: [Parte 3 - Interfaces en Go: iTable, Layout Interno y De-virtualizacion](/posts/go-interfaces-itables-devirtualization)
