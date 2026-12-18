---
title: "Interfaces en Go: iTable, Layout Interno y De-virtualización"
subtitle: "iface, eface, Dispatch y De-virtualización"
date: 2026-11-22
author: "@SilentGopher"
description: "Un análisis práctico de internals de interfaces en Go: representación iface y eface, resolución de métodos en runtime, costos ocultos y optimizaciones del compilador mediante de-virtualización."
image: "/images/posts/go-interfaces-itables-devirtualization/cover.svg"
tags: ["Go", "Go Runtime", "Interfaces", "Compiler", "Performance", "Assembly"]
draft: false
---

> Las interfaces hacen que el diseño sea flexible. El runtime y el compilador pagan ese costo, salvo cuando pueden demostrar que no hace falta.

<!--more-->

Un valor interfaz en Go no es una idea abstracta fuera del runtime. Tiene una representación concreta en memoria, un mecanismo concreto de dispatch y, en rutas calientes, un costo medible.

Eso importa por dos motivos.

Primero, las interfaces están en todas partes del Go idiomático: límites de paquete, testing, adapters y APIs.

Segundo, las llamadas vía interfaz pueden volverse un impuesto de performance silencioso si no entendés qué están haciendo runtime y compilador.

Este artículo se centra en tres preguntas:

1. ¿cómo se representa internamente un valor interfaz?
2. ¿cómo se resuelven métodos en runtime?
3. ¿cuándo puede el compilador reemplazar dispatch dinámico por llamada directa?

Vamos a usar código, output del compilador, benchmarks y ensamblador para hacerlo visible.

> **Nota de serie:** esta es la Parte 3 de la serie de internals de Go. La Parte 1 cubrió memoria y Escape Analysis. La Parte 2 cubrió scheduler GMP.

---

## Dos formas internas: `eface` e `iface`

A alto nivel, Go distingue dos shapes importantes para valores interfaz.

### Empty interface: `eface`

La interfaz vacía (`any`) conceptualmente contiene:

- puntero a metadata de tipo,
- puntero a datos subyacentes.

Ese segundo campo no implica siempre una asignación: según el tipo, puede contener directamente un valor con representación de puntero o apuntar al almacenamiento del valor.

No necesita tabla de métodos porque no hay métodos que resolver.

### Non-empty interface: `iface`

Una interfaz no vacía conceptualmente contiene:

- puntero a metadata de dispatch,
- puntero a datos subyacentes.

Como en `eface`, el campo de datos no implica necesariamente una caja asignada: su representación depende del tipo concreto.

Esa metadata de dispatch incluye la información necesaria para resolver métodos dinámicamente.

Los detalles exactos de structs internos pueden cambiar entre versiones de Go, pero el modelo mental se mantiene: **una interfaz combina datos con metadata guiada por tipo para dispatch**.

Eso explica por qué convertir un valor concreto a interfaz no es semánticamente gratis.

---

## El dispatch dinámico más simple posible

Ejemplo mínimo:

```go
package main

import "fmt"

type Speaker interface {
	Speak() string
}

type Dog struct{}

func (Dog) Speak() string {
	return "woof"
}

func say(s Speaker) string {
	return s.Speak()
}

func main() {
	var s Speaker = Dog{}
	fmt.Println(say(s))
}
```

A nivel fuente parece trivial.

El valor de interfaz ya contiene la metadata necesaria para el dispatch. En una interfaz no vacía, el `itab` incluye los punteros a sus métodos; la llamada indirecta usa esa tabla para seleccionar el método, sin buscar el `itab` global en cada llamada. Si el compilador puede probar el tipo concreto, también puede de-virtualizar la llamada.

Esa es la esencia del dispatch dinámico en Go.

---

## De dónde sale el costo

El costo de interfaces rara vez es un evento dramático único. Suele venir de la combinación de varios efectos:

1. conversión a interfaz,
2. posible boxing/asignación en ciertos contextos,
3. llamada indirecta en lugar de directa,
4. menor libertad de optimización cuando el compilador no recupera el tipo concreto.

El último punto suele subestimarse.

Los compiladores optimizan mejor con certidumbre. Una llamada directa a método concreto es más fácil de inlinear y simplificar que una llamada que debe pasar por metadata de dispatch.

---

## `iface` vs `eface` en práctica

Programa simple para inspección:

```go
package main

import "fmt"

type Speaker interface {
	Speak() string
}

type Cat struct{}

func (Cat) Speak() string {
	return "meow"
}

func takeAny(v any) {
	fmt.Println(v)
}

func takeSpeaker(s Speaker) {
	fmt.Println(s.Speak())
}

func main() {
	c := Cat{}
	takeAny(c)
	takeSpeaker(c)
}
```

Inspeccioná con:

```bash
go build -gcflags="-m -m" main.go
```

Puede haber diferencias de diagnóstico según versión, pero la distinción conceptual es estable:

- `takeAny` necesita tipo + data,
- `takeSpeaker` necesita metadata apta para dispatch de métodos.

Esa diferencia se vuelve relevante en rutas de alto volumen.

---

## Dispatch dinámico en ensamblador

Comparemos llamada directa vs llamada vía interfaz.

```go
package main

type Adder struct{}

func (Adder) Add(a, b int) int {
	return a + b
}

type AdderAPI interface {
	Add(a, b int) int
}

func direct(a Adder) int {
	return a.Add(10, 20)
}

func viaInterface(a AdderAPI) int {
	return a.Add(10, 20)
}

func main() {
	_ = direct(Adder{})
	_ = viaInterface(Adder{})
}
```

Generá ensamblador:

```bash
go build -gcflags="-S" main.go
```

Qué mirar conceptualmente:

- `direct` puede terminar como llamada directa o inlining total,
- `viaInterface` suele requerir carga de target desde metadata de dispatch,
- esa indirección puede limitar optimizaciones posteriores.

No necesitás memorizar instrucciones exactas; necesitás detectar si el target está resuelto estáticamente o no.

---

## De-virtualización: cuando el compilador recupera certidumbre

La optimización más interesante en este tema es la de-virtualización.

Ocurre cuando el compilador puede probar el tipo concreto detrás de una llamada por interfaz. Si la prueba es sólida, reemplaza dispatch indirecto por llamada directa, habilitando optimizaciones adicionales como inlining.

Ejemplo:

```go
package main

type Runner interface {
	Run() int
}

type Job struct{}

func (Job) Run() int {
	return 42
}

func execute(r Runner) int {
	return r.Run()
}

func main() {
	job := Job{}
	_ = execute(job)
}
```

Inspeccioná con:

```bash
go build -gcflags="-m -m" main.go
```

Y después:

```bash
go build -gcflags="-S" main.go
```

En versiones recientes de Go podés ver pistas de optimización en output textual. Pero la evidencia final está en el código generado: si hay target único demostrable, el camino puede volverse más estático.

---

## Benchmark: llamada directa vs llamada por interfaz

Guardá este ejemplo en un archivo `_test.go` de un paquete Go para medir el costo:

```go
package main

import "testing"

type Adder interface {
	Add(int, int) int
}

type calculator struct{}

func (calculator) Add(a, b int) int {
	return a + b
}

var benchmarkAdder Adder = calculator{}
var benchmarkResult int

func addDirect(c calculator, a, b int) int {
	return c.Add(a, b)
}

func addInterface(a Adder, x, y int) int {
	return a.Add(x, y)
}

func BenchmarkDirect(b *testing.B) {
	c := calculator{}
	for i := 0; i < b.N; i++ {
		benchmarkResult = addDirect(c, i, i)
	}
}

func BenchmarkViaInterface(b *testing.B) {
	for i := 0; i < b.N; i++ {
		benchmarkResult = addInterface(benchmarkAdder, i, i)
	}
}
```

Ejecutá:

```bash
go test -bench=. -benchmem
```

No hay un resultado universal: depende de la arquitectura, la versión de Go y las optimizaciones aplicadas. El valor de interfaz global y el resultado observable ayudan a evitar la de-virtualización y eliminación del trabajo en este ejemplo; aun así, inspeccioná el ensamblador del toolchain que estés midiendo antes de atribuir una diferencia al dispatch.

---

## Donde interfaces y Escape Analysis se encuentran

Interfaces no solo afectan dispatch. También pueden influir en comportamiento de asignación.

Ejemplo:

```go
package main

import "fmt"

type payload struct {
	a int
	b int
	c int
}

func logValue(v any) {
	fmt.Println(v)
}

func main() {
	p := payload{a: 1, b: 2, c: 3}
	logValue(p)
}
```

Inspeccioná con:

```bash
go build -gcflags="-m -m" main.go
```

La moraleja no es "interfaces siempre alocan". La moraleja es que convertir a interfaz agrega una capa más de análisis para el compilador, y eso puede volverlo más conservador en ciertos contextos.

Por eso interfaces viven en la frontera entre diseño y performance.

---

## Cuándo te debería importar

En muchas aplicaciones, el overhead de interfaces es irrelevante frente a red, base de datos, serialización o complejidad de negocio.

Pero conviene mirar más de cerca en:

1. loops calientes CPU-bound,
2. métodos diminutos invocados millones de veces,
3. rutas sensibles a asignaciones,
4. librerías base donde el costo se multiplica en toda la aplicación.

Esto no es un argumento contra interfaces. Es un argumento a favor de colocarlas deliberadamente.

Una regla útil: interfaces en boundaries, concretos en el interior caliente cuando la medición lo justifique.

---

## Workflow práctico de inspección

Si sospechás que dispatch por interfaz pesa materialmente:

1. benchmarkeá versión concreta vs interfaz,
2. inspeccioná con `-gcflags="-m -m"` para escape y pistas de optimización,
3. inspeccioná con `-gcflags="-S"` para ver si el dispatch es indirecto,
4. simplificá shape de código para observar si aparece de-virtualización,
5. mantené la abstracción si la diferencia no es significativa.

Errores comunes:

1. asumir que toda interfaz es cara,
2. asumir que el compilador no optimiza llamadas por interfaz,
3. destruir buen diseño sin benchmark que lo justifique.

---

## Cierre

Las interfaces en Go no son lentas por ser "alto nivel". Son costosas solo cuando runtime y compilador deben preservar dinamismo que no puede eliminarse.

Cuando entendés `eface`, `iface`, dispatch y de-virtualización, podés decidir mejor dónde usar interfaces y dónde conviene mantener concrete paths.

Ese es el hilo conductor de toda la serie: Go se siente simple en superficie, pero su performance está determinada por decisiones concretas de compilador y runtime que podés inspeccionar directamente.

---

## Navegacion de la Serie

- [Indice de la Serie](/posts/go-runtime-series-index)
- Anterior: [Parte 2 - Concurrencia en Go: La Anatomia Interna del Scheduler GMP](/posts/go-scheduler-gmp)
