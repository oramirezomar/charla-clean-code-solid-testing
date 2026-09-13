---
theme: seriph
title: Clean Code, SOLID y Testing aplicado a JavaScript
info: |
  ## Clean Code, SOLID y Testing aplicado a JavaScript
  Charla basada en el libro de Miguel A. Gómez (Software Crafters)
class: text-center
highlighter: shiki
lineNumbers: true
drawings:
  persist: false
transition: slide-left
mdc: true
fonts:
  sans: 'Inter'
  mono: 'Fira Code'
---

# Clean Code, SOLID y Testing
## aplicado a JavaScript

<div class="pt-6 opacity-70">
Basado en "Clean Code, SOLID y Testing aplicado a JavaScript"<br/>
Miguel A. Gómez — Software Crafters
</div>

<div class="pt-12 text-sm opacity-50">
80 minutos · Espacio para preguntas al final de cada bloque
</div>

---
layout: center
class: text-center
---

# Agenda

<div class="grid grid-cols-2 gap-4 pt-8 text-left text-sm">

<div>

1. Deuda técnica y diseño simple — <b>8 min</b>
2. Clean Code — <b>15 min</b>
3. De STUPID a SOLID — <b>7 min</b>
4. SRP + OCP — <b>12 min</b>

</div>

<div>

5. LSP + ISP + DIP — <b>15 min</b>
6. Testing fundamentals — <b>10 min</b>
7. TDD + kata FizzBuzz — <b>10 min</b>
8. Cierre y recursos — <b>3 min</b>

</div>

</div>

---
layout: section
---

# 1. Deuda técnica
## y las reglas del diseño simple

---

# ¿Qué es la deuda técnica?

<v-click>

> "Un Lannister siempre paga sus deudas" — Game of Thrones

</v-click>

<v-click>

La deuda técnica es una **metáfora**: la falta de calidad en el código genera una
deuda que se paga con **sobrecostes futuros**, directamente relacionados con la
tolerancia al cambio del sistema.

</v-click>

<v-click>

Introducida por **Ward Cunningham** en OOPSLA 1992.

</v-click>

<v-click>

El coste total de un producto software = coste de **desarrollo** + coste de
**mantenimiento** (este último, mucho mayor).

Según Kent Beck: mantenimiento = entender + cambiar + testear + desplegar.

</v-click>

---

# Los 4 tipos de deuda (Martin Fowler)

<div class="grid grid-cols-2 gap-6 pt-4">

<div v-click class="p-4 border rounded-lg border-red-400">

### Imprudente y deliberada
El equipo actúa a sabiendas de forma descuidada.
Proyecto de mala calidad, poco tolerante al cambio.

</div>

<div v-click class="p-4 border rounded-lg border-orange-400">

### Imprudente e inadvertida
La más peligrosa: generada por desconocimiento
o falta de experiencia (perfil júnior o falso sénior).

</div>

<div v-click class="p-4 border rounded-lg border-yellow-400">

### Prudente y deliberada
"Un poco de deuda puede acelerar el desarrollo,
siempre que se pague lo antes posible" — Cunningham.

</div>

<div v-click class="p-4 border rounded-lg border-green-400">

### Prudente e inadvertida
Aparece cuando el equipo aprende sobre la marcha
y se da cuenta de que había un diseño mejor.

</div>

</div>

---

# Las 4 reglas del diseño simple (Kent Beck)

<v-clicks>

- El código pasa correctamente los tests
- Revela la intención del diseño
- Respeta el principio DRY
- Tiene el menor número posible de elementos

</v-clicks>

<v-click>

<div class="pt-8 text-center opacity-80">
Todo lo que viene ahora — Clean Code, SOLID, TDD — es la caja de herramientas
para cumplir estas 4 reglas.
</div>

</v-click>

---
layout: section
---

# 2. Clean Code

---

# ¿Qué es Clean Code?

<v-click>

> "Código limpio es aquel que se ha escrito con la intención de que otra persona
> (o tú mismo en el futuro) lo entienda." — Carlos Blé

</v-click>

<v-click>

Popularizado por **Robert C. Martin (Uncle Bob)** en *Clean Code: A Handbook
of Agile Software Craftsmanship* (2008).

</v-click>

<v-click>

Solemos escribir código pensando solo en que **funcione**, no en que sea
entendible. El coste de entender código ajeno (o propio, de hace 3 semanas)
es real y hay que reducirlo.

</v-click>

---

# Nombres pronunciables y expresivos

Deben ser en inglés, pronunciables, sin abreviaturas ni guiones. `camelCase`.
No ahorrar caracteres: prioriza la expresividad.

```js
// bad
const yyyymmdstr = moment().format('YYYY/MM/DD');

// better
const currentDate = moment().format('YYYY/MM/DD');
```

<v-click>

### Sin información técnica en los nombres

```js
// bad
class AbstractUser {}

// better
class User {}
```

</v-click>

---

# var, let y const

<div class="grid grid-cols-3 gap-4 text-sm">

```js {all|1-9}
// var: alcance GLOBAL
var variable = 5;
{
  console.log('inside', variable);
  // 5
  var variable = 10;
}

console.log('outside', variable);
// 10 (se filtró!)
```

```js {all|1-8}
// let: alcance de BLOQUE
let variable = 5;
{
  console.log('inside', variable);
  // ReferenceError
  let variable = 10;
}

console.log('outside', variable);
// 5
```

```js {all|1-3}
// const: no se reasigna
const variable = 5;
variable = variable * 2;
// TypeError: Assignment
// to constant variable
```

</div>

<v-click>

Evita `var` siempre. Usa `const` por defecto, `let` solo si vas a reasignar.

</v-click>

---

# Funciones: tamaño y argumentos

<v-clicks>

- Deben hacer **una sola cosa** y hacerla bien
- Cuantos menos argumentos, mejor (idealmente 0-2)
- Prioriza el estilo **declarativo** sobre el imperativo
- Evita funciones anónimas sin necesidad — dificultan el debugging

</v-clicks>

---

# Transparencia referencial

Una función es referencialmente transparente si, para un valor de entrada,
**siempre** produce el mismo valor de salida (función pura).

```js {all|3-11|14-23}
// bad: efecto secundario oculto
function withoutReferentialTransparency() {
  let counter = 1;
  function increaseCounter(value) {
    counter = value + 1;
  }
  increaseCounter(counter);
  console.log(counter); // 2
}

// better: función pura
function withReferentialTransparency() {
  let counter = 1;
  function increaseCounter(value) {
    return value + 1;
  }
  console.log(increaseCounter(counter)); // 2
  console.log(counter); // 1, no mutó nada
}
```

---

# Principio DRY (Don't Repeat Yourself)

<div class="text-sm">

```js {all|8-17,19-26}
function withOutDRY() {
  function showReport(reportData) {
    const reportFormatted = `Name: ${reportData.name}...`
    console.log("Showing report", reportFormatted)
  }
  function saveReport(reportData) {
    const reportFormatted = `Name: ${reportData.name}...` // duplicado
    console.log("Saving report...", reportFormatted)
  }
}

function withDRY() {
  function formatReport(reportData) {
    return `Name: ${reportData.name}...`
  }
  function showReport(reportData) {
    console.log("Showing report...", formatReport(reportData));
  }
  function saveReport(reportData) {
    console.log("Saving report...", formatReport(reportData));
  }
}
```

</div>

<v-click>

Extraer el código duplicado a una función/clase reduce el mantenimiento y
los puntos donde puede aparecer un bug al cambiar la lógica.

</v-click>

---

# Evita el uso de comentarios

<v-click>

> "No comentes el código mal escrito, reescríbelo" — Brian W. Kernighan

</v-click>

<v-click>

Si necesitas un comentario para explicar **qué** hace el código, el problema
es que no elegiste buenos nombres. Refactoriza en vez de comentar.

</v-click>

<v-click>

Excepción legítima: comentar el **por qué** de una decisión rara (hack de una
librería de terceros, workaround temporal), no el qué ni el cómo.

</v-click>

---

# Clases: SRP a nivel básico

```js {all|1-13|15-30}
// Dos responsabilidades mezcladas
class UserSettings {
  constructor(user) { this.user = user; }

  changeSettings(settings) {
    if (this.verifyCredentials()) { /* ... */ }
  }
  verifyCredentials() { /* ... */ }
}

// Separado: cada clase, un motivo de cambio
class UserAuth {
  constructor(user) { this.user = user; }
  verifyCredentials() { /* ... */ }
}

class UserSettings {
  constructor(user, auth) {
    this.user = user;
    this.auth = auth; // inyectado
  }
  changeSettings(settings) {
    if (this.auth.verifyCredentials()) { /* ... */ }
  }
}
```

<v-click>

Profundizamos en esto en el bloque de SOLID — es literalmente el **SRP**.

</v-click>

---

# Composición frente a herencia

```js {all|1-11|13-22}
// Herencia forzada: un Employee "tiene"
// EmployeeTaxData, no "es" EmployeeTaxData
class Employee {
  constructor(name, email) {
    this.name = name; this.email = email;
  }
}
class EmployeeTaxData extends Employee {
  constructor(ssn, salary) {
    super();
    this.ssn = ssn; this.salary = salary;
  }
}

// Composición: responsabilidades separadas
class EmployeeTaxData {
  constructor(ssn, salary) { this.ssn = ssn; this.salary = salary; }
}
class Employee {
  constructor(name, email) { this.name = name; this.email = email; }
  setTaxData(taxData) { this.taxData = taxData; }
}
```

<v-click>

Pregúntate: la clase hija **¿es** un tipo de la clase padre, o solo **tiene**
elementos de ella? Si es lo segundo, usa composición.

</v-click>

---
layout: section
---

# 3. De STUPID a SOLID

---

# Code smells: el acrónimo STUPID

<div class="grid grid-cols-2 gap-3 pt-4 text-sm">

<v-clicks>

- **S**ingleton — patrón singleton
- **T**ight Coupling — alto acoplamiento
- **U**ntestability — código no testeable
- **P**remature optimization — optimizaciones prematuras
- **I**ndescriptive naming — nombres poco descriptivos
- **D**uplication — duplicidad de código

</v-clicks>

</div>

<v-click>

<div class="pt-6 opacity-70">
Término "code smell" acuñado por Kent Beck, popularizado en "Refactoring" de
Martin Fowler.
</div>

</v-click>

---

# El patrón Singleton

```js
class Singleton {
  constructor() {
    if (Singleton.instance) {
      return Singleton.instance;
    }
    this.title = "my singleton";
    Singleton.instance = this;
  }
}
```

<v-clicks>

- Expone la instancia al **contexto global** — se puede modificar desde cualquier
  parte y perder el control
- Hacer **unit test** con estado global compartido es un infierno: cada test
  debe ser independiente y con singleton no se cumple

</v-clicks>

---

# Acoplamiento y cohesión

<div class="grid grid-cols-2 gap-6 pt-4">

<div v-click>

### Cohesión
Relación entre los métodos de un módulo.
Alta cohesión = módulo autocontenido,
fácil de entender.

⚠️ Demasiada cohesión → módulos con
múltiples responsabilidades.

</div>

<div v-click>

### Acoplamiento
Dependencia entre módulos.
Bajo acoplamiento = módulos independientes,
más flexibles.

⚠️ Demasiado bajo → módulos dispersos,
difíciles de seguir.

</div>

</div>

<v-click>

<div class="pt-8 text-center font-bold">
El objetivo: bajo acoplamiento + alta cohesión, sin sacrificar una por la otra.
</div>

</v-click>

---

# Optimización prematura y duplicidad

<v-click>

> "La optimización prematura es la raíz de todos los males" — Donald Knuth

</v-click>

<v-clicks>

- No implica escribir software lento, sino **no anticiparse a requisitos** que
  aún no existen (complejidad accidental vs esencial)
- **Duplicidad real**: mismo código, misma función → hay que unificar
- **Duplicidad accidental**: código similar pero funciones distintas → NO
  unificar, es una trampa

</v-clicks>

---
layout: section
---

# 4. SOLID: SRP + OCP

---

# Los 5 principios SOLID

Acuñado por **Michael Feathers**, popularizado por **Robert C. Martin**.

<v-clicks>

- **S**ingle Responsibility — responsabilidad única
- **O**pen/Closed — abierto/cerrado
- **L**iskov Substitution — sustitución de Liskov
- **I**nterface Segregation — segregación de interfaz
- **D**ependency Inversion — inversión de dependencias

</v-clicks>

<v-click>

<div class="pt-6 opacity-70">
Son <b>principios</b>, no reglas. Son recomendaciones, no obligaciones de
cumplimiento absoluto.
</div>

</v-click>

---

# SRP — Single Responsibility Principle

<v-click>

> "Nunca debería haber más de un motivo por el cual cambiar una clase o un
> módulo" — Robert C. Martin

</v-click>

<v-click>

**Error común**: confundir "una única responsabilidad" con "hacer una única
cosa" (esto último aplica a funciones, no a clases).

</v-click>

<v-click>

Responsabilidad = **actor** (fuente de cambio) que puede reclamar una
modificación en el módulo, según su rol de negocio.

</v-click>

---

# SRP en acción

```js {all|1-13|16-46}
// 3 actores mezclados: contabilidad, marketing, DBA
class UseCase {
  doSomethingWithTaxes() { /* ... */ }
  saveChangesInDatabase() { /* ... */ }
  sendEmail() { /* ... */ }
}

// Refactorizado: 1 actor por clase, inyectadas por constructor
class UseCase {
  constructor(repo, notifier) {
    this.repo = repo;
    this.notifier = notifier;
  }
  doSomethingWithTaxes() { /* ... */ }
  saveChanges() { this.repo.update(); }
  notify() { this.notifier.notify("Hi!"); }
}

class Repository {
  update() { console.log("Updating in database..."); }
}

class NotificationService {
  notify(message) { console.log(message); }
}
```

---

# Detectar violaciones del SRP

<v-clicks>

- Nombre demasiado genérico → suele derivar en un **God Object**
- Los cambios afectan casi siempre a la misma clase
- La clase mezcla **múltiples capas** de la arquitectura (dominio + persistencia
  + presentación)
- Número alto de imports
- Cantidad elevada de métodos públicos
- Excesivo número de líneas de código

</v-clicks>

---

# OCP — Open/Closed Principle

<v-click>

> "Todas las entidades software deberían estar abiertas a extensión, pero
> cerradas a modificación" — Bertrand Meyer

</v-click>

<v-click>

Ante un nuevo comportamiento, **crea** componentes nuevos en lugar de
**modificar** los existentes — si ya se usan en otro lado, alterarlos rompe
cosas.

</v-click>

---

# OCP: el problema sin adaptador

```js {all}
const axios = require('axios');

class TodoExternalService {
  requestTodoItems(callback) {
    const url = 'https://jsonplaceholder.typicode.com/todos/';
    axios.get(url).then(callback);
  }
}
```

<v-click>

Dos problemas:
1. Acopla infraestructura (`axios`) con el dominio
2. Si cambiamos `axios` por `fetch`, hay que **modificar** esta clase → viola OCP

</v-click>

---

# OCP: solución con patrón adaptador

```js {all|1-6|8-17}
// infrastructure/ClientWrapper
class ClientWrapper {
  makeGetRequest(url, callback) {
    return axios.get(url).then(callback);
  }
}

// domain/TodoService — ya no conoce axios
class TodoService {
  constructor(client) {
    this.client = client;
  }
  requestTodoItems(callback) {
    const url = 'https://jsonplaceholder.typicode.com/todos/';
    this.client.makeGetRequest(url, callback);
  }
}
```

<v-click>

Para cambiar `axios` por `fetch` ahora **solo tocamos `ClientWrapper`**.
`TodoService` (el dominio) queda intacto — eso es respetar OCP.

</v-click>

---
layout: section
---

# 5. SOLID: LSP + ISP + DIP

---

# LSP — Liskov Substitution Principle

<v-click>

> "Las funciones que utilicen referencias a clases base deben ser capaces de
> usar objetos de clases derivadas sin saberlo" — Robert C. Martin

</v-click>

<v-click>

Si `U` es subtipo de `T`, cualquier instancia de `T` debe poder sustituirse por
una instancia de `U` **sin alterar** las propiedades del sistema.

</v-click>

<v-click>

Barbara Liskov: primera mujer en EE.UU. en doctorarse en Ciencias
Computacionales, ganadora del premio Turing.

</v-click>

---

# LSP: el clásico rectángulo/cuadrado

```js {all|21-30}
class Rectangle {
  constructor() { this.width = 0; this.height = 0; }
  setWidth(width) { this.width = width; }
  setHeight(height) { this.height = height; }
  getArea() { return this.width * this.height; }
}

// Square "hereda" de Rectangle... ¿o no debería?
class Square extends Rectangle {
  setWidth(width) { this.width = width; this.height = width; }
  setHeight(height) { this.width = height; this.height = height; }
}
```

```js
test('area del rectángulo', () => {
  let rectangle = new Rectangle();
  rectangle.setHeight(5);
  rectangle.setWidth(4);
  expect(rectangle.getArea()).toBe(20); // ✅ pasa
});
// Si sustituyo Rectangle por Square con los mismos setters...
// el resultado esperado sería 16, no 20. Rompe el contrato. ❌
```

---

# LSP: la solución correcta

```js {all|1-10|12-15|17-20}
class Figure {
  constructor() { this.width = 0; this.height = 0; }
  getArea() { return this.width * this.height; }
}

class Rectangle extends Figure {
  constructor(width, height) {
    super();
    this.width = width; this.height = height;
  }
}

class Square extends Rectangle {
  constructor(length) {
    super();
    this.width = length; this.height = length;
  }
}
```

<v-click>

Ya no se expone `setWidth`/`setHeight` en las hijas → son **perfectamente
intercambiables**. Cumple LSP.

**Señal de violación**: un método sobrescrito que lanza excepción o devuelve
`null` cuando el padre no lo hacía.

</v-click>

---

# ISP — Interface Segregation Principle

<v-click>

> "Los clientes no deberían estar obligados a depender de interfaces que no
> utilicen" — Robert C. Martin

</v-click>

```ts
interface Car {
  accelerate: () => void;
  brake: () => void;
  startEngine: () => void;
  autoPilot: () => void;      // ⚠️ solo aplica a Tesla
  ludicrousSpeed: () => void; // ⚠️ solo aplica a Tesla
}

class Mustang implements Car {
  // ... obligado a implementar autoPilot() y ludicrousSpeed()
  ludicrousSpeed() { throw new Error("UnSupported operation"); }
  autoPilot() { throw new Error("UnSupported operation"); }
}
```

<v-click>

Forzar métodos que no aplican → viola ISP **y** de rebote LSP (lanzar excepción
en lugar del comportamiento esperado).

</v-click>

---

# ISP: segregar la interfaz

```ts {all|1-9|11-14}
interface Car {
  accelerate: () => void;
  brake: () => void;
  startEngine: () => void;
}

interface Tesla {
  autoPilot: () => void;
  ludicrousSpeed: () => void;
}

class Mustang implements Car { /* solo Car */ }

class ModelS implements Car, Tesla { /* ambas */ }
```

<v-click>

Dividir la interfaz **no** significa dividir la implementación. Una clase
puede implementar varias interfaces específicas (*role interfaces*).

</v-click>

---

# DIP — Dependency Inversion Principle

<v-click>

> "Los módulos de alto nivel no deben depender de módulos de bajo nivel. Ambos
> deben depender de abstracciones." — Robert C. Martin

</v-click>

<v-clicks>

- **Alto nivel** = capa de dominio (reglas de negocio)
- **Bajo nivel** = infraestructura (UI, persistencia, APIs externas)
- El dominio no debería saber si persistimos en Mongo, archivos o Postgres

</v-clicks>

---

# DIP: de dependencia oculta a invertida

```js {all|1-9}
// 1. Dependencia OCULTA (alto acoplamiento)
class UseCase {
  constructor() {
    this.externalService = new ExternalService(); // new adentro!
  }
  doSomething() { this.externalService.doExternalTask(); }
}
```

```js {all|1-8}
// 2. Dependencia VISIBLE (inyección vía constructor)
class UseCase {
  constructor(externalService) {
    this.externalService = externalService;
  }
  doSomething() { this.externalService.doExternalTask(); }
}
```

---

# DIP: dependencia invertida (con abstracción)

```ts {all|1-3|5-14}
interface IExternalService {
  doExternalTask: () => void;
}

class UseCase {
  externalService: IExternalService;
  constructor(externalService: IExternalService) {
    this.externalService = externalService;
  }
  doSomething() { this.externalService.doExternalTask(); }
}

class ExternalService implements IExternalService {
  doExternalTask() { console.log("Doing external task..."); }
}
```

<v-click>

`UseCase` (alto nivel) ya no conoce `ExternalService` (bajo nivel) — solo
conoce el **contrato** `IExternalService`. Ambos dependen de la abstracción.

</v-click>

---
layout: section
---

# 6. Testing fundamentals

---

# La regla #1 del diseño simple

<v-click>

> "El testing de software puede verificar la presencia de errores, pero no la
> ausencia de ellos" — Edsger Dijkstra

</v-click>

<v-click>

Sin poder **verificar** que el sistema funciona, de nada sirve el mejor diseño
o las mejores prácticas de Clean Code y SOLID.

</v-click>

---

# La pirámide de testing (Mike Cohn)

<div class="flex justify-center pt-6">

```
        /\
       /E2E\        ← pocos, lentos, caros, frágiles
      /------\
     /  Integ. \    ← cantidad intermedia
    /------------\
   /  Unitarios    \  ← muchos, rápidos, baratos, aislados
  /------------------\
```

</div>

<v-click>

**Antipatrón del cono de helado**: pirámide invertida — mucho E2E y manual,
poco unitario. El coste de testear se dispara y localizar fallos se vuelve
imposible.

</v-click>

---

# Características de un buen test unitario

<v-clicks>

- **Rápido** — se ejecuta en milisegundos
- **Aislado** — el estado de un test no afecta a otro
- **Atómico** — prueba una sola cosa
- **Fácil de mantener** — simple, sin lógica compleja
- **Determinista** — misma entrada, mismo resultado siempre
- **Legible** — revela su intención con el nombre

</v-clicks>

<v-click>

<div class="pt-6 opacity-70 text-center">
"Nos pagan por hacer software que funcione, no por hacer tests" — Kent Beck.
El 100% de code coverage no es el objetivo, es un efecto secundario.
</div>

</v-click>

---

# Anatomía AAA de un test (Jest)

```js
test('return zero if receive one', () => {
  // Arrange — preparar el contexto
  const n = 1;

  // Act — ejecutar la acción
  const result = fibonacci(n);

  // Assert — verificar el resultado
  expect(result).toBe(0);
});
```

<v-click>

**Arrange, Act, Assert.** Incluso en tests de una línea, mantén el orden
mental de las 3 partes — ayuda a la legibilidad.

</v-click>

---

# Jest: aserciones y organización

<div class="grid grid-cols-2 gap-4 text-sm">

```js
// Igualdad primitiva
expect(1 + 2).toBe(3)
expect(1 + 2).not.toBe(4)

// Igualdad profunda (objetos)
expect(data).toEqual(expected)

// Otros matchers útiles
toBeNull()
toBeGreaterThan(n)
toMatch(/regex/)
toContain(value)
toThrow()
```

```js
describe('UseCase', () => {
  beforeEach(() => {
    // antes de cada test
  });

  afterAll(() => {
    // al final de la suite
  });

  test('should do something', () => {
    // ...
  });
});
```

</div>

---
layout: section
---

# 7. TDD + kata FizzBuzz

---

# Las 3 leyes del TDD (Robert C. Martin)

<v-clicks>

1. No escribirás código de producción sin antes escribir un test que falle
2. No escribirás más de un test unitario suficiente para fallar (no compilar
   también es fallar)
3. No escribirás más código del necesario para hacer pasar el test

</v-clicks>

<v-click>

<div class="pt-8 text-center">

## Red → Green → Refactor

</div>

</v-click>

---

# El ciclo Red-Green-Refactor

<div class="grid grid-cols-3 gap-4 pt-6 text-center">

<div v-click class="p-6 border-2 rounded-lg border-red-500">

### 🔴 Red
Escribe un test que falle.
La implementación **aún no existe**.

</div>

<div v-click class="p-6 border-2 rounded-lg border-green-500">

### 🟢 Green
Implementa lo **mínimo** necesario
para que el test pase.

</div>

<div v-click class="p-6 border-2 rounded-lg border-blue-500">

### 🔵 Refactor
Con la red de seguridad del test,
mejora el diseño sin romper nada.

</div>

</div>

<v-click>

<div class="pt-8 opacity-70 text-center">
Para muchos, la última "D" de TDD debería significar <b>Design</b>, no
Development — es una herramienta de diseño, no solo de cobertura.
</div>

</v-click>

---

# Kata FizzBuzz: el enunciado

<v-click>

Escribe un programa que muestre en pantalla los números del 1 al 100.

</v-click>

<v-clicks>

- Si el número es múltiplo de 3 → escribe `Fizz`
- Si el número es múltiplo de 5 → escribe `Buzz`
- Si el número es múltiplo de 3 y 5 → escribe `FizzBuzz`

</v-clicks>

<v-click>

```
1, 2, Fizz, 4, Buzz, Fizz, 7, 8, Fizz, Buzz, 11, Fizz, 13, 14, FizzBuzz, 16...
```

</v-click>

---

# Paso 1 — Rojo: primer test

```js
describe('FizzBuzz should', () => {
  it('return the number as string if not multiple of 3 or 5', () => {
    expect(fizzBuzz(1)).toBe('1');
  });
});
```

<v-click>

`fizzBuzz` ni siquiera existe todavía. El test **falla** — eso es exactamente
lo que buscamos en la fase Red.

</v-click>

---

# Paso 2 — Verde: implementación falsa

```js
function fizzBuzz(n) {
  return String(n);
}
```

<v-click>

La implementación más simple posible que hace pasar el test. No nos
adelantamos a los casos de Fizz o Buzz — **implementación falsa**, técnica de
Kent Beck para avanzar en pasos pequeños.

</v-click>

---

# Paso 3 — Triangulando con más casos

```js {all|1-5|7-11}
it('return Fizz if multiple of 3', () => {
  expect(fizzBuzz(3)).toBe('Fizz');
});
// 🔴 falla con la implementación actual

it('return Buzz if multiple of 5', () => {
  expect(fizzBuzz(5)).toBe('Buzz');
});
// 🔴 sigue fallando
```

```js
function fizzBuzz(n) {
  if (n % 3 === 0) return 'Fizz';
  if (n % 5 === 0) return 'Buzz';
  return String(n);
}
```

<v-click>

🟢 Verde de nuevo. La técnica de **triangulación**: escoger el caso más
simple sin cubrir, hacerlo fallar, implementar lo mínimo, repetir.

</v-click>

---

# Paso 4 — El caso FizzBuzz (múltiplo de ambos)

```js
it('return FizzBuzz if multiple of 3 and 5', () => {
  expect(fizzBuzz(15)).toBe('FizzBuzz');
});
// 🔴 devuelve 'Fizz' porque el if de 3 se evalúa primero
```

```js {all|2}
function fizzBuzz(n) {
  if (n % 3 === 0 && n % 5 === 0) return 'FizzBuzz'; // ¡orden importa!
  if (n % 3 === 0) return 'Fizz';
  if (n % 5 === 0) return 'Buzz';
  return String(n);
}
```

<v-click>

🟢 Todos los tests pasan. Momento de entrar en fase **Refactor**.

</v-click>

---

# Refactor final: pattern matching

```js
const fizzBuzz = (n) => {
  switch (true) {
    case n % 15 === 0: return 'FizzBuzz';
    case n % 3 === 0: return 'Fizz';
    case n % 5 === 0: return 'Buzz';
    default: return String(n);
  }
};
```

<v-click>

Los tests que ya escribimos son la **red de seguridad**: si este refactor
rompe algo, lo sabremos al instante. Eso es exactamente lo que hace posible
refactorizar con confianza.

</v-click>

<v-click>

<div class="pt-6 opacity-70">
Para seguir practicando: <a href="https://kata-log.rocks/">kata-log.rocks</a>
</div>

</v-click>

---
layout: section
---

# 8. Cierre

---

# Lo que nos llevamos hoy

<v-clicks>

- **Deuda técnica**: se paga con refactoring, mejor prevenir con diseño simple
- **Clean Code**: nombres expresivos, funciones pequeñas, DRY, sin comentarios
  innecesarios
- **SOLID**: 5 principios para tolerancia al cambio — no son reglas, son
  herramientas de diseño
- **Testing + TDD**: los tests no son el objetivo, son la red de seguridad
  para refactorizar con confianza

</v-clicks>

---
layout: center
class: text-center
---

# Recursos

<div class="text-left inline-block pt-6">

- Libro completo: *Clean Code, SOLID y Testing aplicado a JavaScript* — Miguel
  A. Gómez (Software Crafters)
- *Clean Code* — Robert C. Martin
- *Refactoring* — Martin Fowler
- *Test Driven Development: By Example* — Kent Beck
- Katas: [kata-log.rocks](https://kata-log.rocks/)

</div>

<div class="pt-12">

## ¿Preguntas?

</div>
