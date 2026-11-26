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

<!--
⏱️ 0:00–0:45 (45s)

Buenas a todos, gracias por venir. Hoy vamos a hablar de tres cosas que suelen ir juntas pero que rara vez estudiamos con calma: <span style="color:#ef4444">Clean Code</span><span style="color:#16a34a"> (clin coud)</span>, los principios <span style="color:#ef4444">SOLID</span><span style="color:#16a34a"> (sólid)</span> y <span style="color:#ef4444">testing</span><span style="color:#16a34a"> (téstin)</span>, todo aplicado a <span style="color:#ef4444">JavaScript</span><span style="color:#16a34a"> (yávascript)</span>.

Esta charla está basada en el libro de Miguel Ángel Gómez, de <span style="color:#ef4444">Software Crafters</span><span style="color:#16a34a"> (sóftuer créfters)</span>. Es un material muy práctico y la mayoría de los ejemplos que van a ver salen de ahí.

La charla está dividida en ocho bloques.

Una idea para llevarse desde ya: esto no va de escribir código bonito. Va de escribir código que otra persona —o tú mismo dentro de tres semanas— pueda entender y cambiar sin miedo.
-->

---
layout: center
class: text-center
---

# Agenda

<div class="grid grid-cols-2 gap-4 pt-8 text-left text-sm">

<div>

1. Deuda técnica y diseño simple
2. Clean Code
3. De STUPID a SOLID
4. SRP + OCP

</div>

<div>

5. LSP + ISP + DIP
6. Testing fundamentals
7. TDD + kata FizzBuzz
8. Cierre y recursos

</div>

</div>

<!--
⏱️ 0:45–1:15 (30s)

Este es el mapa del recorrido. Arrancamos con deuda técnica y diseño simple, que es el "por qué" de todo lo demás. Luego el bloque grande de <span style="color:#ef4444">Clean Code</span><span style="color:#16a34a"> (clin coud)</span>. Después pasamos de <span style="color:#ef4444">STUPID</span><span style="color:#16a34a"> (stiúpid)</span> a <span style="color:#ef4444">SOLID</span><span style="color:#16a34a"> (sólid)</span>: primero los malos olores del código y luego los cinco principios. Cerramos con <span style="color:#ef4444">testing</span><span style="color:#16a34a"> (téstin)</span> y una <span style="color:#ef4444">kata</span><span style="color:#16a34a"> (káta)</span> de <span style="color:#ef4444">TDD</span><span style="color:#16a34a"> (ti-di-di)</span> en vivo, el <span style="color:#ef4444">FizzBuzz</span><span style="color:#16a34a"> (fis bas)</span>.

Vamos con el primero.
-->

---
layout: section
---

# 1. Deuda técnica
## y las reglas del diseño simple

<!--
⏱️ 1:15–1:30 (15s)

Bloque uno: deuda técnica y las reglas del diseño simple.

Antes de hablar de cómo escribir buen código, tenemos que entender qué pasa cuando no lo hacemos. Y eso tiene nombre: deuda técnica.
-->

---

# ¿Qué es la deuda técnica?

---

# ¿Qué es la deuda técnica?

<v-click>

> "Un Lannister siempre paga sus deudas" — Game of Thrones

</v-click>

<v-click>

La deuda técnica es una **metáfora**: la falta de calidad en el código genera una
deuda que se paga con **sobrecostos futuros**, directamente relacionados con la
tolerancia al cambio del sistema.

</v-click>

<v-click>

Introducida por **Ward Cunningham** en OOPSLA 1992.

</v-click>

<v-click>

El costo total de un producto software = costo de **desarrollo** + costo de
**mantenimiento** (este último, mucho mayor).

Según Kent Beck: mantenimiento = entender + cambiar + testear + desplegar.

</v-click>

<!--
⏱️ 1:30–3:00 (90s) · Esta slide tiene 4 clics

Vamos a definir deuda técnica, que es el concepto que sostiene toda la charla.

[clic] Se empieza con una frase que va a resultar familiar: "Un <span style="color:#ef4444">Lannister</span><span style="color:#16a34a"> (lánister)</span> siempre paga sus deudas". Se trae a propósito, porque con la deuda técnica pasa exactamente eso: siempre se paga. La pregunta no es si la pagas, es cuándo y con cuántos intereses.

[clic] Deuda técnica es una metáfora. La falta de calidad en el código genera una deuda, y esa deuda se paga con sobrecostos en el futuro. Y fíjense en esta parte, que es la clave: esos sobrecostos están directamente relacionados con la tolerancia al cambio del sistema. Cuanto peor es el código, más caro es cambiarlo.

[clic] El término no es nuevo ni es una moda. Lo introdujo <span style="color:#ef4444">Ward Cunningham</span><span style="color:#16a34a"> (uord cáningjam)</span> en el año 1992, en una conferencia que se llama <span style="color:#ef4444">OOPSLA</span><span style="color:#16a34a"> (úpsla)</span>. <span style="color:#ef4444">Cunningham</span><span style="color:#16a34a"> (cáningjam)</span>, por cierto, es uno de los padres del movimiento ágil.

[clic] Y aquí está el dato que convence a cualquiera, incluso a quien solo mira el presupuesto: el costo total de un <span style="color:#ef4444">software</span><span style="color:#16a34a"> (sóftuer)</span> es el costo de desarrollarlo más el costo de mantenerlo. Y el de mantenimiento es muchísimo mayor. <span style="color:#ef4444">Kent Beck</span><span style="color:#16a34a"> (kent bek)</span> lo desglosa muy bien: mantener significa entender el código, cambiarlo, testearlo y desplegarlo. De esas cuatro, la que más tiempo se come es entender. Por eso invertir en código limpio no es un lujo, es ahorro puro.
-->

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

<!--
⏱️ 3:00–4:45 (105s) · 4 clics, uno por cuadrante

<span style="color:#ef4444">Martin Fowler</span><span style="color:#16a34a"> (mártin fáuler)</span> clasifica la deuda técnica en una matriz de cuatro tipos, cruzando dos ejes: si fue prudente o imprudente, y si fue deliberada o inadvertida. Los vemos uno por uno.

[clic] Imprudente y deliberada. El equipo sabe que lo está haciendo mal y aun así tira para adelante. "No hay tiempo para <span style="color:#ef4444">tests</span><span style="color:#16a34a"> (tests)</span>", "ya lo arreglamos luego". Proyecto de mala calidad y, sobre todo, poco tolerante al cambio.

[clic] Imprudente e inadvertida. Se considera la más peligrosa de todas. Es la deuda que genera alguien por desconocimiento, sin darse cuenta. El perfil júnior sin acompañamiento, o lo que es peor, el falso sénior que cree que lo hace bien. Es peligrosa porque nadie la ve venir.

[clic] Prudente y deliberada. Aquí hay una decisión consciente y con criterio. El propio <span style="color:#ef4444">Cunningham</span><span style="color:#16a34a"> (cáningjam)</span> lo decía: un poco de deuda puede acelerar el desarrollo, siempre que la pagues cuanto antes. Es como pedir un préstamo sabiendo que lo vas a devolver.

[clic] Prudente e inadvertida. Es la deuda sana, la del aprendizaje. Terminas algo, aprendes sobre el dominio, y te das cuenta de que había un diseño mejor. No hiciste nada mal; simplemente ahora sabes más. Esta deuda se paga refactorizando.

La idea de fondo: no toda la deuda es mala. Lo que mata proyectos es la de la fila de arriba, la imprudente.
-->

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

<!--
⏱️ 4:45–6:30 (105s) · 5 clics (4 reglas + cierre).

Si prevenir es mejor que curar, ¿cómo prevenimos la deuda? <span style="color:#ef4444">Kent Beck</span><span style="color:#16a34a"> (kent bek)</span> lo resumió en cuatro reglas del diseño simple, y están ordenadas por prioridad. Esto es importante: cuando dos reglas chocan, gana la que está más arriba.

[clic] Primera y más importante: el código pasa correctamente los <span style="color:#ef4444">tests</span><span style="color:#16a34a"> (tests)</span>. Si no funciona, da igual lo elegante que sea. Esto además nos conecta con el bloque de <span style="color:#ef4444">testing</span><span style="color:#16a34a"> (téstin)</span> del final.

[clic] Segunda: revela la intención. Cuando lees el código, entiendes qué quiere hacer y por qué. Nombres y estructura hablan por sí solos.

[clic] Tercera: respeta <span style="color:#ef4444">DRY</span><span style="color:#16a34a"> (drai)</span>, no te repitas. Cada pieza de conocimiento vive en un único lugar.

[clic] Cuarta: el menor número de elementos posible. Nada de clases, métodos o abstracciones que no aporten. Lo que no está, no se puede romper.

[clic] Y el cierre, que es la bisagra de toda la charla: todo lo que viene ahora —<span style="color:#ef4444">Clean Code</span><span style="color:#16a34a"> (clin coud)</span>, <span style="color:#ef4444">SOLID</span><span style="color:#16a34a"> (sólid)</span>, <span style="color:#ef4444">TDD</span><span style="color:#16a34a"> (ti-di-di)</span>— no son temas sueltos. Son la caja de herramientas para cumplir estas cuatro reglas. Ténganlo en mente, porque cada técnica que veamos responde a una de ellas.

Cerramos el primer bloque.
-->

---
layout: section
---

# 2. Clean Code

<!--
⏱️ 6:30–6:45 (15s)

Entramos en el bloque más largo: <span style="color:#ef4444">Clean Code</span><span style="color:#16a34a"> (clin coud)</span>.

Aquí bajamos de la teoría a la práctica: nombres, funciones, comentarios, duplicidad. Las decisiones que tomas cada día, línea a línea.
-->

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
entendible. El costo de entender código ajeno (o propio, de hace 3 semanas)
es real y hay que reducirlo.

</v-click>

<!--
⏱️ 6:45–8:15 (90s) · 3 clics

Antes de dar reglas, pongámonos de acuerdo en qué es código limpio.

[clic] Una definición muy clara es la de Carlos Blé: código limpio es el que se ha escrito con la intención de que otra persona, o tú mismo en el futuro, lo entienda. Fíjense en la palabra "intención". El código limpio no aparece por accidente; se escribe pensando en quien lo va a leer.

[clic] El concepto lo popularizó <span style="color:#ef4444">Robert C. Martin</span><span style="color:#16a34a"> (róbert si mártin)</span>, <span style="color:#ef4444">Uncle Bob</span><span style="color:#16a34a"> (ánkol bob)</span>, en su libro <span style="color:#ef4444">Clean Code</span><span style="color:#16a34a"> (clin coud)</span> de 2008, que ya es una referencia obligada en la industria.

[clic] Y aquí está el cambio de <span style="color:#ef4444">chip</span><span style="color:#16a34a"> (chip)</span> que se recomienda: normalmente escribimos pensando solo en que el código funcione. Compila, pasa, siguiente. Pero el verdadero costo no está en escribirlo, está en entenderlo después. Entender código ajeno, o tuyo de hace tres semanas, cuesta tiempo real y dinero real. <span style="color:#ef4444">Clean Code</span><span style="color:#16a34a"> (clin coud)</span> es, en el fondo, reducir ese costo.
-->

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

<!--
⏱️ 8:15–9:30 (75s) · 1 clic

Primer tema concreto: los nombres. Es lo que más veces tocas en el día y donde más fácil es mejorar.

Las reglas base: nombres en inglés, pronunciables, sin abreviaturas raras ni guiones bajos, en <span style="color:#ef4444">camelCase</span><span style="color:#16a34a"> (kámel keis)</span>. Y sobre todo, no ahorres caracteres. El disco es barato; tu cabeza intentando descifrar un nombre, no.

Miren el ejemplo de arriba: "yyyymmdstr". ¿Qué es eso? Hay que pararse a pensarlo. En cambio "<span style="color:#ef4444">currentDate</span><span style="color:#16a34a"> (cárrent déit)</span>" se entiende de inmediato. El código se lee muchas más veces de las que se escribe, así que optimiza para la lectura.

[clic] Y un detalle que se cuela mucho: nada de meter información técnica en los nombres. No hace falta llamar a una clase "<span style="color:#ef4444">AbstractUser</span><span style="color:#16a34a"> (ábstract iúser)</span>". Que sea abstracta es un detalle de implementación que además puede cambiar. Llámala "<span style="color:#ef4444">User</span><span style="color:#16a34a"> (iúser)</span>" y punto. El nombre describe el concepto del dominio, no cómo está construido por dentro.
-->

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

<!--
⏱️ 9:30–11:00 (90s) · Tres columnas; cada una revela su resultado con un clic, más un clic final

Buenos nombres necesitan buenas declaraciones. Comparemos <span style="color:#ef4444">var</span><span style="color:#16a34a"> (var)</span>, <span style="color:#ef4444">let</span><span style="color:#16a34a"> (let)</span> y <span style="color:#ef4444">const</span><span style="color:#16a34a"> (cónst)</span>, que es una confusión clásica en <span style="color:#ef4444">JavaScript</span><span style="color:#16a34a"> (yávascript)</span>.

[clic] Columna uno, <span style="color:#ef4444">var</span><span style="color:#16a34a"> (var)</span>. El problema de <span style="color:#ef4444">var</span><span style="color:#16a34a"> (var)</span> es que su alcance se filtra. Fíjense: se declara la variable dentro de un bloque, pero al salir del bloque sigue valiendo 10. Se escapó. <span style="color:#ef4444">Var</span><span style="color:#16a34a"> (var)</span> no respeta las llaves, y eso genera <span style="color:#ef4444">bugs</span><span style="color:#16a34a"> (bags)</span> sutiles y muy difíciles de rastrear.

[clic] Columna dos, <span style="color:#ef4444">let</span><span style="color:#16a34a"> (let)</span>. Aquí el alcance es de bloque, como esperaríamos. La variable de dentro del bloque vive solo ahí; fuera sigue valiendo 5. Comportamiento predecible, que es justo lo que queremos.

[clic] Columna tres, <span style="color:#ef4444">const</span><span style="color:#16a34a"> (cónst)</span>. Además del alcance de bloque, no permite reasignar. Si intentas cambiarle el valor, salta un <span style="color:#ef4444">TypeError</span><span style="color:#16a34a"> (táip érror)</span>. Esto no hace el objeto inmutable, ojo —si es un objeto puedes mutar sus propiedades—, pero sí te protege de reasignar la referencia por error.

[clic] La regla práctica, y con esto se quedan: olviden <span style="color:#ef4444">var</span><span style="color:#16a34a"> (var)</span>, no hay motivo para usarla hoy. Usen <span style="color:#ef4444">const</span><span style="color:#16a34a"> (cónst)</span> por defecto, para todo. Y solo cambien a <span style="color:#ef4444">let</span><span style="color:#16a34a"> (let)</span> cuando de verdad vayan a reasignar. Esto además comunica intención: quien lee un <span style="color:#ef4444">const</span><span style="color:#16a34a"> (cónst)</span> sabe que ese valor no va a cambiar.
-->

---

# Funciones: tamaño y argumentos

<v-clicks>

- Deben hacer **una sola cosa** y hacerla bien
- Cuantos menos argumentos, mejor (idealmente 0-2)
- Prioriza el estilo **declarativo** sobre el imperativo
- Evita funciones anónimas sin necesidad — dificultan el debugging

</v-clicks>

<!--
⏱️ 11:00–12:15 (75s) · 4 clics, uno por punto

De los nombres pasamos a las funciones. Cuatro ideas, que van apareciendo una a una.

[clic] La primera y la más importante: una función hace una sola cosa, y la hace bien. Si al describir qué hace una función usas la palabra "y", probablemente sean dos funciones. Esto, por cierto, es el <span style="color:#ef4444">SRP</span><span style="color:#16a34a"> (es-ar-pi)</span> aplicado a funciones, y lo vamos a reencontrar en el bloque de <span style="color:#ef4444">SOLID</span><span style="color:#16a34a"> (sólid)</span>.

[clic] Segunda: cuantos menos argumentos, mejor. El ideal es cero, uno o dos. Cuando llegas a tres o cuatro, suele ser señal de que esos parámetros quieren vivir juntos en un objeto, o de que la función hace demasiado.

[clic] Tercera: prioriza el estilo declarativo sobre el imperativo. En vez de un bucle <span style="color:#ef4444">for</span><span style="color:#16a34a"> (for)</span> con un contador y un índice, usa un <span style="color:#ef4444">map</span><span style="color:#16a34a"> (map)</span> o un <span style="color:#ef4444">filter</span><span style="color:#16a34a"> (fílter)</span> que diga qué quieres, no cómo recorrerlo. Se lee mejor y se presta a menos errores.

[clic] Cuarta: evita funciones anónimas cuando no las necesites. Una función con nombre aparece en el <span style="color:#ef4444">stack trace</span><span style="color:#16a34a"> (stac treis)</span> cuando algo falla; una anónima te deja a ciegas. Un pequeño gesto que agradeces mucho el día que depuras.
-->

---

# Transparencia referencial

Una función es referencialmente transparente si, para un valor de entrada,
**siempre** produce el mismo valor de salida (función pura).

```js {all|1-9|11-19}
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

<!--
⏱️ 12:15–13:30 (75s) · 2 clics (versión impura → versión pura)

Un concepto que viene de la programación funcional pero que aplica a todos: la transparencia referencial. El nombre asusta, la idea es simple: una función es referencialmente transparente si, para la misma entrada, siempre devuelve la misma salida. Sin sorpresas. Eso es una función pura.

[clic] Arriba, la versión mala. Esta función modifica la variable "<span style="color:#ef4444">counter</span><span style="color:#16a34a"> (cáunter)</span>" que está fuera de ella. Es un efecto secundario oculto: tú la llamas y, sin avisarte, cambia algo del exterior. Este tipo de código es el que te hace pensar "pero si esto funcionaba ayer". Y además es durísimo de testear, porque el resultado depende de un estado que no controlas.

[clic] Abajo, la versión buena. La función recibe un valor y devuelve uno nuevo. No toca nada de fuera. El "<span style="color:#ef4444">counter</span><span style="color:#16a34a"> (cáunter)</span>" original sigue valiendo 1, intacto. Esto es predecible, se testea sin montar nada alrededor, y puedes razonar sobre ella mirándola sola. Siempre que puedas, prefiere funciones puras; reduce la carga mental enormemente.
-->

---
zoom: 0.9
---

# Principio DRY (Don't Repeat Yourself)

<div class="text-sm">

```js {all|1-10|12-22}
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

<!--
⏱️ 13:30–14:45 (75s) · 3 clics (sin DRY → con DRY → conclusión)

<span style="color:#ef4444">DRY</span><span style="color:#16a34a"> (drai)</span>: <span style="color:#ef4444">Don't Repeat Yourself</span><span style="color:#16a34a"> (dónt ripít yorsélf)</span>. Una de las tres reglas del diseño simple que vimos al principio.

[clic] Arriba el código sin <span style="color:#ef4444">DRY</span><span style="color:#16a34a"> (drai)</span>. Tenemos dos funciones, <span style="color:#ef4444">showReport</span><span style="color:#16a34a"> (shou ripórt)</span> y <span style="color:#ef4444">saveReport</span><span style="color:#16a34a"> (seiv ripórt)</span>, y las dos formatean el reporte con exactamente la misma línea. Ese formato está duplicado. ¿Cuál es el peligro real? Que el día que cambie el formato, tienes que acordarte de cambiarlo en los dos sitios. Y tarde o temprano se te olvida uno. Ahí nace el <span style="color:#ef4444">bug</span><span style="color:#16a34a"> (bag)</span>.

[clic] Abajo, con <span style="color:#ef4444">DRY</span><span style="color:#16a34a"> (drai)</span>. Extraemos el formateo a una función, <span style="color:#ef4444">formatReport</span><span style="color:#16a34a"> (fórmat ripórt)</span>, y las otras dos la llaman. Ahora el conocimiento vive en un único lugar. Cambias el formato una vez y todo lo demás se entera solo.

[clic] La idea de fondo: extraer la duplicación reduce el mantenimiento y reduce los puntos donde puede entrar un <span style="color:#ef4444">bug</span><span style="color:#16a34a"> (bag)</span>. Pero cuidado, y esto lo veremos más adelante: no toda repetición es duplicación. A veces dos trozos se parecen por casualidad. Lo retomamos en el bloque de <span style="color:#ef4444">code smells</span><span style="color:#16a34a"> (coud smels)</span>.
-->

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

<!--
⏱️ 14:45–16:00 (75s) · 3 clics

Tema que suele generar debate: los comentarios. Y aquí se defiende una postura fuerte.

[clic] Se empieza con <span style="color:#ef4444">Kernighan</span><span style="color:#16a34a"> (kérnigan)</span>, uno de los creadores de C: "no comentes el código mal escrito, reescríbelo". Es tajante y tiene razón.

[clic] La idea: si necesitas un comentario para explicar qué hace un trozo de código, el problema de fondo es que no elegiste buenos nombres. El comentario es un parche sobre un nombre malo. En vez de escribir "// calcula el precio con impuestos" arriba de una función, llámala calcularPrecioConImpuestos y borra el comentario. Además, los comentarios mienten: el código cambia, el comentario se queda viejo, y acabas con una explicación que ya no es verdad.

[clic] Ahora, equilibrio, porque no se trata de ser fanático. Sí hay un comentario legítimo: el que explica el POR QUÉ, no el qué ni el cómo. Si hiciste un arreglo improvisado para sortear un <span style="color:#ef4444">bug</span><span style="color:#16a34a"> (bag)</span> de una librería de terceros, o un <span style="color:#ef4444">workaround</span><span style="color:#16a34a"> (uórkaraund)</span> temporal, coméntalo. Ese "por qué" no se deduce leyendo el código, y ahí el comentario salva a quien venga detrás. Regla simple: comenta decisiones, no mecánica.
-->

---
zoom: 0.85
---

# Clases: SRP a nivel básico

```js {all|1-9|11-25}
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

<!--
⏱️ 16:00–17:15 (75s) · 3 clics (clase mezclada → clases separadas → conexión con SOLID)

Subimos un nivel: de funciones a clases. Y aquí aparece por primera vez una idea que va a ser protagonista en <span style="color:#ef4444">SOLID</span><span style="color:#16a34a"> (sólid)</span>.

[clic] Arriba, una clase <span style="color:#ef4444">UserSettings</span><span style="color:#16a34a"> (iúser sétings)</span> que hace dos cosas: gestiona la configuración del usuario Y verifica sus credenciales. Dos responsabilidades metidas en la misma clase. Parece práctico, pero mezcla dos motivos de cambio distintos bajo el mismo techo.

[clic] Abajo, lo separamos. <span style="color:#ef4444">UserAuth</span><span style="color:#16a34a"> (iúser oz)</span> se encarga de las credenciales. <span style="color:#ef4444">UserSettings</span><span style="color:#16a34a"> (iúser sétings)</span> se encarga de la configuración y, cuando necesita autenticar, recibe el <span style="color:#ef4444">UserAuth</span><span style="color:#16a34a"> (iúser oz)</span> inyectado por el constructor. Cada clase tiene ahora un único motivo para cambiar. Si cambia la lógica de autenticación, tocas <span style="color:#ef4444">UserAuth</span><span style="color:#16a34a"> (iúser oz)</span> y nada más.

[clic] Esto que acabamos de hacer tiene nombre y apellido: es el principio de responsabilidad única, la S de <span style="color:#ef4444">SOLID</span><span style="color:#16a34a"> (sólid)</span>. Lo vemos a fondo en un rato, pero conviene verlo primero aquí, en pequeño, para que cuando llegue no suene a teoría abstracta.
-->

---
zoom: 0.9
---

# Composición frente a herencia

```js {all|1-13|15-22}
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

<!--
⏱️ 17:15–18:45 (90s) · 2 clics (herencia forzada → composición). Cierra el bloque Clean Code.

Última idea de <span style="color:#ef4444">Clean Code</span><span style="color:#16a34a"> (clin coud)</span>, y una de las más valiosas: prioriza la composición frente a la herencia.

[clic] Arriba, herencia mal usada. Tenemos <span style="color:#ef4444">Employee</span><span style="color:#16a34a"> (emplóii)</span> y hacemos que <span style="color:#ef4444">EmployeeTaxData</span><span style="color:#16a34a"> (emplóii tax déita)</span> herede de <span style="color:#ef4444">Employee</span><span style="color:#16a34a"> (emplóii)</span>. Pero piénsenlo: ¿los datos fiscales SON un empleado? No. Un empleado TIENE datos fiscales. Estamos forzando una relación de herencia donde no existe, solo para reutilizar código. Y eso acopla las dos clases para siempre.

[clic] Abajo, composición. <span style="color:#ef4444">EmployeeTaxData</span><span style="color:#16a34a"> (emplóii tax déita)</span> es su propia clase, independiente. Y <span style="color:#ef4444">Employee</span><span style="color:#16a34a"> (emplóii)</span> la contiene: tiene un método <span style="color:#ef4444">setTaxData</span><span style="color:#16a34a"> (set tax déita)</span> que le pasa esos datos. Responsabilidades separadas, clases que puedes mover y testear por su cuenta.

[clic] La pregunta clave para decidir en el día a día: ¿la clase hija ES un tipo de la clase padre, o solo TIENE elementos de ella? Si la respuesta es "tiene", usa composición. La herencia solo cuando de verdad hay una relación "es-un". Abusar de la herencia es una de las fuentes de código rígido más comunes.

Con esto cerramos <span style="color:#ef4444">Clean Code</span><span style="color:#16a34a"> (clin coud)</span>.
-->

---
layout: section
---

# 3. De STUPID a SOLID

<!--
⏱️ 18:45–19:00 (15s)

Bloque tres, cortito: de <span style="color:#ef4444">STUPID</span><span style="color:#16a34a"> (stiúpid)</span> a <span style="color:#ef4444">SOLID</span><span style="color:#16a34a"> (sólid)</span>.

Antes de ver cómo hacer las cosas bien con <span style="color:#ef4444">SOLID</span><span style="color:#16a34a"> (sólid)</span>, conviene saber reconocer cuándo están mal. Y para eso hay un acrónimo que agrupa los malos olores más típicos: <span style="color:#ef4444">STUPID</span><span style="color:#16a34a"> (stiúpid)</span>.
-->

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

<!--
⏱️ 19:00–20:30 (90s) · 7 clics (6 letras + origen del término)

Primero, qué es un <span style="color:#ef4444">code smell</span><span style="color:#16a34a"> (coud smel)</span>. Un "mal olor" del código no es un <span style="color:#ef4444">bug</span><span style="color:#16a34a"> (bag)</span>; el programa funciona. Es un síntoma de que algo en el diseño está pudriéndose y probablemente te dé problemas más adelante. <span style="color:#ef4444">STUPID</span><span style="color:#16a34a"> (stiúpid)</span> agrupa seis de los más comunes, y da la casualidad de que cada uno se cura con un principio de <span style="color:#ef4444">SOLID</span><span style="color:#16a34a"> (sólid)</span>.

[clic] S, <span style="color:#ef4444">Singleton</span><span style="color:#16a34a"> (síngolton)</span>. El patrón <span style="color:#ef4444">singleton</span><span style="color:#16a34a"> (síngolton)</span>, que vamos a ver abusa del estado global.

[clic] T, <span style="color:#ef4444">Tight Coupling</span><span style="color:#16a34a"> (tait cápling)</span>, alto acoplamiento. Módulos tan pegados entre sí que no puedes tocar uno sin romper el otro.

[clic] U, <span style="color:#ef4444">Untestability</span><span style="color:#16a34a"> (antestabíliti)</span>, código no testeable. Y ojo con esto: casi siempre, si algo es difícil de testear, es porque está mal diseñado. La dificultad del <span style="color:#ef4444">test</span><span style="color:#16a34a"> (test)</span> es el síntoma.

[clic] P, <span style="color:#ef4444">Premature optimization</span><span style="color:#16a34a"> (primatiúr optimaizéishon)</span>, optimización prematura. Complicar el código hoy por un problema que quizá nunca llegue.

[clic] I, <span style="color:#ef4444">Indescriptive naming</span><span style="color:#16a34a"> (indiscríptiv néiming)</span>, nombres poco descriptivos. Ya hablamos de esto en <span style="color:#ef4444">Clean Code</span><span style="color:#16a34a"> (clin coud)</span>: nombres que no dicen nada.

[clic] D, <span style="color:#ef4444">Duplication</span><span style="color:#16a34a"> (diupliquéishon)</span>, duplicidad. También lo tocamos con <span style="color:#ef4444">DRY</span><span style="color:#16a34a"> (drai)</span>.

[clic] Un apunte de origen: el término "<span style="color:#ef4444">code smell</span><span style="color:#16a34a"> (coud smel)</span>" lo acuñó <span style="color:#ef4444">Kent Beck</span><span style="color:#16a34a"> (kent bek)</span> y lo popularizó <span style="color:#ef4444">Martin Fowler</span><span style="color:#16a34a"> (mártin fáuler)</span> en su libro <span style="color:#ef4444">Refactoring</span><span style="color:#16a34a"> (rifáctoring)</span>. Vamos a ver tres de estos olores un poco más de cerca.
-->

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

<!--
⏱️ 20:30–21:45 (75s) · 2 clics (los dos problemas del singleton)

El primero de los olores: el patrón <span style="color:#ef4444">Singleton</span><span style="color:#16a34a"> (síngolton)</span>. Es ese patrón que garantiza que de una clase solo exista una instancia en toda la aplicación. En el código ven la mecánica: si ya hay instancia, la devuelve; si no, la crea y la guarda.

Mucha gente lo usa pensando que es elegante. Se recomienda prudencia, porque arrastra dos problemas serios.

[clic] Primero: expone la instancia al contexto global. Como es accesible desde cualquier parte, cualquiera puede modificarla desde cualquier sitio. Pierdes el control de quién cambia qué y cuándo. Es básicamente una variable global con disfraz de patrón de diseño.

[clic] Y segundo, que es el definitivo: hacer <span style="color:#ef4444">tests</span><span style="color:#16a34a"> (tests)</span> unitarios con estado global compartido es un infierno. La regla de oro del <span style="color:#ef4444">testing</span><span style="color:#16a34a"> (téstin)</span> es que cada <span style="color:#ef4444">test</span><span style="color:#16a34a"> (test)</span> sea independiente del resto. Con un <span style="color:#ef4444">singleton</span><span style="color:#16a34a"> (síngolton)</span>, un <span style="color:#ef4444">test</span><span style="color:#16a34a"> (test)</span> deja la instancia en cierto estado y contamina al siguiente. Empiezas a ver <span style="color:#ef4444">tests</span><span style="color:#16a34a"> (tests)</span> que pasan solos pero fallan juntos. Por eso el <span style="color:#ef4444">singleton</span><span style="color:#16a34a"> (síngolton)</span> es la S de <span style="color:#ef4444">STUPID</span><span style="color:#16a34a"> (stiúpid)</span>.
-->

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

<!--
⏱️ 21:45–23:00 (75s) · 3 clics (cohesión → acoplamiento → objetivo)

Dos conceptos que van siempre juntos y que conviene no confundir: cohesión y acoplamiento.

[clic] Cohesión es la relación entre los métodos DENTRO de un mismo módulo. Alta cohesión significa que todo lo que hay dentro trabaja hacia lo mismo: un módulo autocontenido, fácil de entender. Pero ojo con el extremo, que se marca con el aviso: demasiada cohesión forzada puede llevarte a meter demasiadas cosas juntas y acabar con un módulo que hace de todo.

[clic] Acoplamiento es la dependencia ENTRE módulos distintos. Bajo acoplamiento significa módulos independientes, que puedes cambiar por separado. Eso es lo que buscamos. Pero también tiene su extremo: un acoplamiento tan bajo que todo está disperso y para seguir una funcionalidad tienes que saltar entre quince archivos.

[clic] Y el objetivo, que es el equilibrio: bajo acoplamiento y alta cohesión, a la vez, sin sacrificar uno por el otro. Módulos que por dentro están muy unidos en propósito, y por fuera dependen lo mínimo de los demás.
-->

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

<!--
⏱️ 23:00–24:30 (90s) · 4 clics (Knuth + 3 puntos). Cierra el bloque STUPID.

Cerramos los olores con dos que suelen malinterpretarse.

[clic] Primero, optimización prematura. Donald <span style="color:#ef4444">Knuth</span><span style="color:#16a34a"> (kanúz)</span> lo dijo con una frase ya mítica: "la optimización prematura es la raíz de todos los males".

[clic] Pero cuidado con entenderla mal: no significa escribir <span style="color:#ef4444">software</span><span style="color:#16a34a"> (sóftuer)</span> lento a propósito. Significa no anticiparte a requisitos que todavía no existen. Es la diferencia entre complejidad esencial, la que el problema realmente tiene, y complejidad accidental, la que añadimos nosotros "por si acaso". No construyas para el problema imaginario del futuro; construye para el real de hoy.

[clic] Ahora la duplicidad, y aquí está la trampa fina. Duplicidad real: el mismo código que representa el mismo conocimiento. Eso sí hay que unificarlo, es <span style="color:#ef4444">DRY</span><span style="color:#16a34a"> (drai)</span> puro.

[clic] Pero la duplicidad accidental es distinta: dos trozos de código que hoy se parecen, pero que representan cosas diferentes que podrían evolucionar por separado. Si las unificas, creas un acoplamiento falso, y el día que una tenga que cambiar y la otra no, tendrás que corregir ese error y separarlas de nuevo. Regla: antes de aplicar <span style="color:#ef4444">DRY</span><span style="color:#16a34a"> (drai)</span>, pregúntate si es el mismo conocimiento o solo un parecido casual.

Y con esto cerramos <span style="color:#ef4444">STUPID</span><span style="color:#16a34a"> (stiúpid)</span>.
-->

---
layout: section
---

# 4. SOLID: SRP + OCP

<!--
⏱️ 24:30–24:45 (15s)

Bloque cuatro: entramos en <span style="color:#ef4444">SOLID</span><span style="color:#16a34a"> (sólid)</span> de verdad. Este y el siguiente son los dos bloques centrales de la charla.

En este veremos los dos primeros principios: <span style="color:#ef4444">SRP</span><span style="color:#16a34a"> (es-ar-pi)</span>, responsabilidad única, y <span style="color:#ef4444">OCP</span><span style="color:#16a34a"> (ou-si-pi)</span>, abierto/cerrado.
-->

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

<!--
⏱️ 24:45–26:15 (90s) · 6 clics (5 letras + aclaración)

<span style="color:#ef4444">SOLID</span><span style="color:#16a34a"> (sólid)</span> es un acrónimo de cinco principios de diseño orientado a objetos. Un apunte histórico: las ideas son de <span style="color:#ef4444">Robert C. Martin</span><span style="color:#16a34a"> (róbert si mártin)</span>, pero fue <span style="color:#ef4444">Michael Feathers</span><span style="color:#16a34a"> (máikol fézers)</span> quien ordenó las letras para que formaran la palabra <span style="color:#ef4444">SOLID</span><span style="color:#16a34a"> (sólid)</span>.

[clic] S, <span style="color:#ef4444">Single Responsibility</span><span style="color:#16a34a"> (síngol rispónsibíliti)</span>, responsabilidad única.

[clic] O, <span style="color:#ef4444">Open/Closed</span><span style="color:#16a34a"> (óupen clóusd)</span>, abierto/cerrado.

[clic] L, <span style="color:#ef4444">Liskov Substitution</span><span style="color:#16a34a"> (líscov sabstitiúshon)</span>, sustitución de <span style="color:#ef4444">Liskov</span><span style="color:#16a34a"> (líscov)</span>.

[clic] I, <span style="color:#ef4444">Interface Segregation</span><span style="color:#16a34a"> (ínterfeis segrigueishon)</span>, segregación de interfaces.

[clic] D, <span style="color:#ef4444">Dependency Inversion</span><span style="color:#16a34a"> (dipéndensi invérshon)</span>, inversión de dependencias.

[clic] Y una aclaración que importa mucho antes de seguir: son PRINCIPIOS, no reglas. Son recomendaciones que te guían hacia un buen diseño, no mandamientos que haya que cumplir al pie de la letra siempre. Habrá momentos donde saltarte uno sea la decisión correcta. Lo importante es que lo hagas sabiendo lo que haces, no por ignorarlos. <span style="color:#ef4444">SOLID</span><span style="color:#16a34a"> (sólid)</span> es una brújula, no unas esposas.
-->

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

<!--
⏱️ 26:15–27:45 (90s) · 3 clics (definición → error común → qué es responsabilidad)

El primero: <span style="color:#ef4444">SRP</span><span style="color:#16a34a"> (es-ar-pi)</span>, responsabilidad única. El más famoso y, curiosamente, el más malinterpretado.

[clic] La definición de <span style="color:#ef4444">Uncle Bob</span><span style="color:#16a34a"> (ánkol bob)</span>: nunca debería haber más de un motivo por el cual cambiar una clase. Fíjense en "motivo de cambio", porque ahí está toda la sutileza.

[clic] El error común: confundir "una única responsabilidad" con "hacer una única cosa". No es lo mismo. "Hacer una sola cosa" es para las funciones, lo vimos en <span style="color:#ef4444">Clean Code</span><span style="color:#16a34a"> (clin coud)</span>. Una clase puede tener varios métodos y seguir cumpliendo <span style="color:#ef4444">SRP</span><span style="color:#16a34a"> (es-ar-pi)</span>, siempre que todos respondan al mismo motivo de cambio.

[clic] Entonces, ¿qué es una responsabilidad? La definición que de verdad ayuda: una responsabilidad es un ACTOR, una fuente de cambio. Es alguien —un rol de negocio— que puede venir a pedirte que cambies esa clase. Si tu clase puede recibir peticiones de cambio del departamento de contabilidad Y del de <span style="color:#ef4444">marketing</span><span style="color:#16a34a"> (márketing)</span>, tiene dos actores, dos responsabilidades, y viola <span style="color:#ef4444">SRP</span><span style="color:#16a34a"> (es-ar-pi)</span>. Lo vemos clarísimo en la siguiente <span style="color:#ef4444">slide</span><span style="color:#16a34a"> (eslaid)</span>.
-->

---
zoom: 0.9
---

# SRP en acción

```js {all|1-6|8-25}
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

<!--
⏱️ 27:45–29:15 (90s) · 2 clics (clase con 3 actores → refactor)

Veamos el <span style="color:#ef4444">SRP</span><span style="color:#16a34a"> (es-ar-pi)</span> en acción, con el ejemplo del libro.

[clic] Arriba, una clase <span style="color:#ef4444">UseCase</span><span style="color:#16a34a"> (iús keis)</span> con tres métodos: hacer algo con los impuestos, guardar cambios en la base de datos, y enviar un <span style="color:#ef4444">email</span><span style="color:#16a34a"> (ímeil)</span>. Parece inofensiva, ¿verdad? Pero piensen en quién puede pedir cambios en cada método. El de los impuestos lo cambia contabilidad. El del <span style="color:#ef4444">email</span><span style="color:#16a34a"> (ímeil)</span> lo cambia <span style="color:#ef4444">marketing</span><span style="color:#16a34a"> (márketing)</span>. El de la base de datos lo cambia el <span style="color:#ef4444">DBA</span><span style="color:#16a34a"> (di-bi-éi)</span>. Tres actores distintos, tres motivos de cambio en una sola clase. Es una mezcla riesgosa: un cambio de <span style="color:#ef4444">marketing</span><span style="color:#16a34a"> (márketing)</span> en el <span style="color:#ef4444">email</span><span style="color:#16a34a"> (ímeil)</span> podría, sin querer, romper la lógica fiscal. Están atados sin ninguna razón.

[clic] Abajo, el <span style="color:#ef4444">refactor</span><span style="color:#16a34a"> (rifáctor)</span>. Sacamos cada responsabilidad a su sitio: un <span style="color:#ef4444">Repository</span><span style="color:#16a34a"> (ripósitori)</span> que sabe de persistencia, un <span style="color:#ef4444">NotificationService</span><span style="color:#16a34a"> (notificéishon sérvis)</span> que sabe de notificaciones. Y el <span style="color:#ef4444">UseCase</span><span style="color:#16a34a"> (iús keis)</span> ya no las crea, las recibe inyectadas por el constructor. Ahora cada clase responde a un único actor. Si <span style="color:#ef4444">marketing</span><span style="color:#16a34a"> (márketing)</span> quiere cambiar el <span style="color:#ef4444">email</span><span style="color:#16a34a"> (ímeil)</span>, se toca <span style="color:#ef4444">NotificationService</span><span style="color:#16a34a"> (notificéishon sérvis)</span> y la lógica fiscal ni se entera. Esto, además de cumplir <span style="color:#ef4444">SRP</span><span style="color:#16a34a"> (es-ar-pi)</span>, nos deja el terreno preparado para testear cada pieza por separado.
-->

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

<!--
⏱️ 29:15–30:30 (75s) · 6 clics, uno por señal

Bien, la teoría del <span style="color:#ef4444">SRP</span><span style="color:#16a34a"> (es-ar-pi)</span> está clara. Pero en el día a día, ¿cómo se detecta que una clase lo está violando? Aquí van seis señales de alarma muy prácticas. Las repasamos de una en una.

[clic] Nombre demasiado genérico. Clases que se llaman <span style="color:#ef4444">Manager</span><span style="color:#16a34a"> (ménayer)</span>, <span style="color:#ef4444">Helper</span><span style="color:#16a34a"> (jélper)</span>, <span style="color:#ef4444">Util</span><span style="color:#16a34a"> (iútil)</span>, <span style="color:#ef4444">Processor</span><span style="color:#16a34a"> (prósesor)</span>. Un nombre vago suele esconder un <span style="color:#ef4444">God Object</span><span style="color:#16a34a"> (god óbyect)</span>, una clase que ha ido acumulando de todo.

[clic] Los cambios caen casi siempre en la misma clase. Si cada <span style="color:#ef4444">feature</span><span style="color:#16a34a"> (fícher)</span> del proyecto toca el mismo archivo, ese archivo tiene demasiadas responsabilidades.

[clic] La clase mezcla varias capas de la arquitectura: lógica de dominio, más acceso a base de datos, más cosas de presentación, todo junto. Cada capa es un actor distinto.

[clic] Número alto de <span style="color:#ef4444">imports</span><span style="color:#16a34a"> (ímports)</span>. Si una clase necesita importar media aplicación para funcionar, es que hace demasiado.

[clic] Muchos métodos públicos. Una interfaz pública enorme es señal de que la clase ofrece servicios a demasiada gente.

[clic] Y la más obvia: demasiadas líneas de código. El tamaño por sí solo no es el problema, pero es un buen termómetro. Ninguna de estas señales es una condena por sí sola; pero si tu clase marca varias, enciende las alarmas.
-->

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

<!--
⏱️ 30:30–31:45 (75s) · 2 clics (definición → cómo aplicarlo)

Segundo principio: <span style="color:#ef4444">OCP</span><span style="color:#16a34a"> (ou-si-pi)</span>, el abierto/cerrado. Suena contradictorio al principio, pero cobra sentido cuando se entiende.

[clic] La definición original es de Bertrand <span style="color:#ef4444">Meyer</span><span style="color:#16a34a"> (máier)</span>: toda entidad de <span style="color:#ef4444">software</span><span style="color:#16a34a"> (sóftuer)</span> debería estar abierta a extensión pero cerrada a modificación. ¿Cómo puede algo estar abierto y cerrado a la vez? Pues así: abierto a que le añadas comportamiento nuevo, cerrado a que tengas que tocar el código que ya funciona.

[clic] Llevado a la práctica: cuando llega un requisito nuevo, la meta es CREAR componentes nuevos en vez de MODIFICAR los existentes. ¿Por qué? Porque el código que ya está en producción, que ya usan otros, si lo modificas corres el riesgo de romper a todos los que dependían de él. Cada vez que abres una clase probada y funcionando para "añadirle un <span style="color:#ef4444">if</span><span style="color:#16a34a"> (if)</span> más", estás metiendo riesgo. <span style="color:#ef4444">OCP</span><span style="color:#16a34a"> (ou-si-pi)</span> dice: no la abras, extiéndela desde fuera. Vamos a verlo con un caso muy común: una llamada a una <span style="color:#ef4444">API</span><span style="color:#16a34a"> (éi-pi-ái)</span> externa.
-->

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

<!--
⏱️ 31:45–32:45 (60s) · 1 clic (los dos problemas). El código ya se ve completo al entrar.

Este es el punto de partida, el código problemático. Una clase <span style="color:#ef4444">TodoExternalService</span><span style="color:#16a34a"> (tudú extérnal sérvis)</span> que pide una lista de tareas a una <span style="color:#ef4444">API</span><span style="color:#16a34a"> (éi-pi-ái)</span>, usando la librería <span style="color:#ef4444">axios</span><span style="color:#16a34a"> (áxios)</span> directamente dentro de ella.

Funciona perfectamente. Pero tiene dos problemas de diseño escondidos.

[clic] Primero: acopla la infraestructura con el dominio. La lógica de negocio —pedir tareas— está pegada a un detalle técnico: que usamos <span style="color:#ef4444">axios</span><span style="color:#16a34a"> (áxios)</span>. Dominio e infraestructura deberían poder vivir separados.

Segundo, y es la consecuencia: el día que queramos cambiar <span style="color:#ef4444">axios</span><span style="color:#16a34a"> (áxios)</span> por <span style="color:#ef4444">fetch</span><span style="color:#16a34a"> (fech)</span>, o por cualquier otra librería, tenemos que abrir y MODIFICAR esta clase. Y eso es exactamente lo que <span style="color:#ef4444">OCP</span><span style="color:#16a34a"> (ou-si-pi)</span> nos pide evitar. Cada clase que llame a <span style="color:#ef4444">axios</span><span style="color:#16a34a"> (áxios)</span> directamente tendría que tocarse. En la siguiente <span style="color:#ef4444">slide</span><span style="color:#16a34a"> (eslaid)</span> lo arreglamos con un patrón adaptador.
-->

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

<!--
⏱️ 32:45–34:15 (90s) · 3 clics (wrapper → servicio de dominio → conclusión). Cierra el bloque SRP+OCP.

Aquí está la solución, con el patrón adaptador, que algunos llaman <span style="color:#ef4444">wrapper</span><span style="color:#16a34a"> (ráper)</span>.

[clic] Creamos un <span style="color:#ef4444">ClientWrapper</span><span style="color:#16a34a"> (cláient ráper)</span>, que vive en la capa de infraestructura. Su único trabajo es hablar con <span style="color:#ef4444">axios</span><span style="color:#16a34a"> (áxios)</span>. Es la única clase de todo el sistema que conoce <span style="color:#ef4444">axios</span><span style="color:#16a34a"> (áxios)</span>. Lo aislamos en un solo punto.

[clic] Y el <span style="color:#ef4444">TodoService</span><span style="color:#16a34a"> (tudú sérvis)</span>, que es nuestro dominio, ya no sabe nada de <span style="color:#ef4444">axios</span><span style="color:#16a34a"> (áxios)</span>. Recibe un "<span style="color:#ef4444">client</span><span style="color:#16a34a"> (cláient)</span>" por el constructor y le pide que haga la petición. Le da igual qué hay detrás: <span style="color:#ef4444">axios</span><span style="color:#16a34a"> (áxios)</span>, <span style="color:#ef4444">fetch</span><span style="color:#16a34a"> (fech)</span>, lo que sea. Solo sabe que ese <span style="color:#ef4444">client</span><span style="color:#16a34a"> (cláient)</span> tiene un método para hacer peticiones.

[clic] ¿Y qué ganamos? Que el día que cambiemos <span style="color:#ef4444">axios</span><span style="color:#16a34a"> (áxios)</span> por <span style="color:#ef4444">fetch</span><span style="color:#16a34a"> (fech)</span>, solo tocamos el <span style="color:#ef4444">ClientWrapper</span><span style="color:#16a34a"> (cláient ráper)</span>. Un único archivo. El <span style="color:#ef4444">TodoService</span><span style="color:#16a34a"> (tudú sérvis)</span>, el dominio, queda intacto, sin abrirse, sin riesgo. Eso es respetar <span style="color:#ef4444">OCP</span><span style="color:#16a34a"> (ou-si-pi)</span>: extendimos el comportamiento cambiando una pieza nueva, sin modificar la lógica de negocio que ya funcionaba. Fíjense además que esto nos acerca al <span style="color:#ef4444">DIP</span><span style="color:#16a34a"> (di-ai-pi)</span>, que veremos al final del siguiente bloque.

Cerramos <span style="color:#ef4444">SRP</span><span style="color:#16a34a"> (es-ar-pi)</span> y <span style="color:#ef4444">OCP</span><span style="color:#16a34a"> (ou-si-pi)</span>.
-->

---
layout: section
---

# 5. SOLID: LSP + ISP + DIP

<!--
⏱️ 34:15–34:30 (15s)

Bloque cinco, el más denso: los tres principios que quedan de <span style="color:#ef4444">SOLID</span><span style="color:#16a34a"> (sólid)</span>. <span style="color:#ef4444">Liskov</span><span style="color:#16a34a"> (líscov)</span>, segregación de interfaces e inversión de dependencias.
-->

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

<!--
⏱️ 34:30–36:00 (90s) · 3 clics (definición formal → versión simple → quién fue Liskov)

El tercer principio: <span style="color:#ef4444">LSP</span><span style="color:#16a34a"> (el-es-pi)</span>, sustitución de <span style="color:#ef4444">Liskov</span><span style="color:#16a34a"> (líscov)</span>. El que más intimida por el nombre, pero la idea es muy intuitiva.

[clic] La versión formal de <span style="color:#ef4444">Uncle Bob</span><span style="color:#16a34a"> (ánkol bob)</span>: las funciones que usan referencias a una clase base deben poder usar objetos de sus clases derivadas sin saberlo. Suena denso, así que se traduce.

[clic] En cristiano: si B es un subtipo de A, se debería poder sustituir cualquier A por un B y que el programa siga comportándose correctamente, sin enterarse del cambio. Es decir, una subclase tiene que poder reemplazar a su padre sin romper nada. Si al heredar tienes que ir con cuidado de "con esta subclase no hagas tal cosa", estás violando <span style="color:#ef4444">Liskov</span><span style="color:#16a34a"> (líscov)</span>.

[clic] Y un apunte curioso: <span style="color:#ef4444">Liskov</span><span style="color:#16a34a"> (líscov)</span> es Barbara <span style="color:#ef4444">Liskov</span><span style="color:#16a34a"> (líscov)</span>. Fue la primera mujer en Estados Unidos en doctorarse en Ciencias de la Computación y ganó el premio <span style="color:#ef4444">Turing</span><span style="color:#16a34a"> (tiúring)</span>, que es como el Nobel de nuestra disciplina. El principio lleva su apellido con todo merecimiento. Vamos con el ejemplo canónico, que lo entiende todo el mundo: el rectángulo y el cuadrado.
-->

---

# LSP: el clásico rectángulo/cuadrado

```js {all|8-12}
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

<!--
⏱️ 36:00–37:45 (105s) · 1 clic (resalta la clase Square problemática)

El ejemplo clásico. Tenemos un <span style="color:#ef4444">Rectangle</span><span style="color:#16a34a"> (réctangol)</span>, con ancho, alto, y <span style="color:#ef4444">setters</span><span style="color:#16a34a"> (sétters)</span> para cada uno. Hasta aquí, todo normal. Y matemáticamente, un cuadrado ES un rectángulo con los lados iguales, ¿no? Así que parece lógico que <span style="color:#ef4444">Square</span><span style="color:#16a34a"> (squér)</span> herede de <span style="color:#ef4444">Rectangle</span><span style="color:#16a34a"> (réctangol)</span>.

[clic] Pero miren qué pasa con la clase <span style="color:#ef4444">Square</span><span style="color:#16a34a"> (squér)</span> resaltada. Como un cuadrado tiene que mantener los lados iguales, nos vemos obligados a sobrescribir los <span style="color:#ef4444">setters</span><span style="color:#16a34a"> (sétters)</span>: al poner el ancho, también cambiamos el alto, y viceversa. Y ahí aparece el problema.

¿Por qué? Fíjense en el <span style="color:#ef4444">test</span><span style="color:#16a34a"> (test)</span> de abajo. Se tiene un rectángulo, se le pone alto 5 y ancho 4, y se espera que el área sea 20. Lógico. Pero si ese <span style="color:#ef4444">test</span><span style="color:#16a34a"> (test)</span> lo ejecutara sobre un <span style="color:#ef4444">Square</span><span style="color:#16a34a"> (squér)</span> —que se supone que puede sustituir a un <span style="color:#ef4444">Rectangle</span><span style="color:#16a34a"> (réctangol)</span>—, al poner el ancho a 4 el alto también se volvería 4, y el área daría 16, no 20. El <span style="color:#ef4444">test</span><span style="color:#16a34a"> (test)</span> que valía para el padre se rompe con el hijo.

Esa es la violación de <span style="color:#ef4444">Liskov</span><span style="color:#16a34a"> (líscov)</span> en estado puro: el <span style="color:#ef4444">Square</span><span style="color:#16a34a"> (squér)</span> NO puede sustituir al <span style="color:#ef4444">Rectangle</span><span style="color:#16a34a"> (réctangol)</span> sin alterar el comportamiento esperado. La herencia que parecía natural resulta ser una trampa. En matemáticas un cuadrado es un rectángulo; en diseño orientado a objetos, con <span style="color:#ef4444">setters</span><span style="color:#16a34a"> (sétters)</span> mutables, no lo es. Vamos a arreglarlo.
-->

---
zoom: 0.9
---

# LSP: la solución correcta

```js {all|1-4|6-11|13-18}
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

<!--
⏱️ 37:45–39:15 (90s) · 4 clics (Figure → Rectangle → Square → conclusión)

La solución pasa por repensar la jerarquía. En vez de que el cuadrado herede del rectángulo, creamos un padre común.

[clic] Primero una clase <span style="color:#ef4444">Figure</span><span style="color:#16a34a"> (fígiur)</span>, la figura genérica. Tiene ancho, alto y sabe calcular su área. Pero fíjense en lo importante: no expone <span style="color:#ef4444">setters</span><span style="color:#16a34a"> (sétters)</span> que rompan nada. Es la base común.

[clic] <span style="color:#ef4444">Rectangle</span><span style="color:#16a34a"> (réctangol)</span> hereda de <span style="color:#ef4444">Figure</span><span style="color:#16a34a"> (fígiur)</span> y recibe su ancho y alto por el constructor, de una sola vez. No hay <span style="color:#ef4444">setters</span><span style="color:#16a34a"> (sétters)</span> sueltos que puedan descuadrar el estado.

[clic] Y <span style="color:#ef4444">Square</span><span style="color:#16a34a"> (squér)</span> también hereda, y recibe un único valor, el lado, que asigna a ancho y alto en el constructor. Cada figura se construye coherente desde el principio y ya no cambia de forma inesperada.

[clic] Resultado: al no exponer <span style="color:#ef4444">setters</span><span style="color:#16a34a"> (sétters)</span> mutables en las hijas, las figuras son perfectamente intercambiables. Ya cumplimos <span style="color:#ef4444">Liskov</span><span style="color:#16a34a"> (líscov)</span>. Y esta es la señal de alarma más práctica para detectar una violación de <span style="color:#ef4444">LSP</span><span style="color:#16a34a"> (el-es-pi)</span> en su código: un método sobrescrito en la hija que lanza una excepción o devuelve <span style="color:#ef4444">null</span><span style="color:#16a34a"> (nal)</span> cuando el padre no lo hacía. Ese "este método aquí no aplica" es el síntoma clásico. Y justamente eso enlaza con el siguiente principio.
-->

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

<!--
⏱️ 39:15–40:45 (90s) · 2 clics (definición → el problema de la interfaz inflada)

Cuarto principio: <span style="color:#ef4444">ISP</span><span style="color:#16a34a"> (ai-es-pi)</span>, segregación de interfaces.

[clic] La definición de <span style="color:#ef4444">Uncle Bob</span><span style="color:#16a34a"> (ánkol bob)</span>: los clientes no deberían estar obligados a depender de interfaces que no usan. Dicho de otro modo: no obligues a una clase a implementar métodos que no le hacen falta.

Veamos el problema en el código. Tenemos una interfaz <span style="color:#ef4444">Car</span><span style="color:#16a34a"> (car)</span> con los métodos normales de un coche: acelerar, frenar, arrancar. Pero alguien tuvo la idea de meter ahí también <span style="color:#ef4444">autoPilot</span><span style="color:#16a34a"> (óto páilot)</span> y <span style="color:#ef4444">ludicrousSpeed</span><span style="color:#16a34a"> (lúdicras spid)</span>, que son cosas que solo tiene un <span style="color:#ef4444">Tesla</span><span style="color:#16a34a"> (tésla)</span>. La interfaz se ha inflado con métodos que no aplican a todos los coches.

¿Y qué pasa cuando un <span style="color:#ef4444">Mustang</span><span style="color:#16a34a"> (mástang)</span>, que es un coche normal, implementa esta interfaz <span style="color:#ef4444">Car</span><span style="color:#16a34a"> (car)</span>? Que está OBLIGADO a implementar <span style="color:#ef4444">autoPilot</span><span style="color:#16a34a"> (óto páilot)</span> y <span style="color:#ef4444">ludicrousSpeed</span><span style="color:#16a34a"> (lúdicras spid)</span>, aunque no tenga ni piloto automático ni modo locura. ¿Y qué hace? Lanzar una excepción de "operación no soportada". Un método que existe solo para decir "yo esto no lo hago".

[clic] Y aquí la conexión elegante: forzar esos métodos viola <span style="color:#ef4444">ISP</span><span style="color:#16a34a"> (ai-es-pi)</span>, porque el <span style="color:#ef4444">Mustang</span><span style="color:#16a34a"> (mástang)</span> depende de una interfaz que no usa entera. Pero además, de rebote, viola <span style="color:#ef4444">Liskov</span><span style="color:#16a34a"> (líscov)</span>: ese método que lanza excepción en lugar de comportarse como se espera es justo la señal de alarma del <span style="color:#ef4444">LSP</span><span style="color:#16a34a"> (el-es-pi)</span> que acabamos de ver. Un mal diseño de interfaces arrastra dos principios de golpe.
-->

---

# ISP: segregar la interfaz

```ts {all|1-10|12-14}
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

<!--
⏱️ 40:45–42:00 (75s) · 2 clics (interfaces segregadas → aclaración)

La solución del <span style="color:#ef4444">ISP</span><span style="color:#16a34a"> (ai-es-pi)</span> es, como su nombre indica, segregar: partir la interfaz gorda en interfaces pequeñas y específicas.

[clic] Separamos. Por un lado la interfaz <span style="color:#ef4444">Car</span><span style="color:#16a34a"> (car)</span>, con lo que tiene cualquier coche: acelerar, frenar, arrancar. Por otro, una interfaz <span style="color:#ef4444">Tesla</span><span style="color:#16a34a"> (tésla)</span>, con lo exclusivo: piloto automático y modo locura. Dos interfaces con propósitos distintos.

[clic] Y ahora cada clase implementa solo lo que le corresponde. El <span style="color:#ef4444">Mustang</span><span style="color:#16a34a"> (mástang)</span> implementa <span style="color:#ef4444">Car</span><span style="color:#16a34a"> (car)</span>, y punto: nada de métodos vacíos ni excepciones de mentira. El <span style="color:#ef4444">Model S</span><span style="color:#16a34a"> (módel es)</span> implementa las dos, <span style="color:#ef4444">Car</span><span style="color:#16a34a"> (car)</span> y <span style="color:#ef4444">Tesla</span><span style="color:#16a34a"> (tésla)</span>, porque de verdad tiene ambas capacidades.

Una aclaración importante para que no se malinterprete: segregar la interfaz NO significa partir la implementación. Una misma clase puede implementar varias interfaces pequeñas a la vez, como el <span style="color:#ef4444">Model S</span><span style="color:#16a34a"> (módel es)</span>. A estas interfaces pequeñas y centradas en un rol se las llama "<span style="color:#ef4444">role interfaces</span><span style="color:#16a34a"> (rol ínterfeisis)</span>". La idea es que cada cliente dependa solo del contrato que realmente necesita, ni un método más.
-->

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

<!--
⏱️ 42:00–43:30 (90s) · 4 clics (definición + 3 puntos)

Y llegamos al quinto y último principio: <span style="color:#ef4444">DIP</span><span style="color:#16a34a"> (di-ai-pi)</span>, inversión de dependencias. Se considera el más potente de los cinco, el que de verdad cambia cómo estructuras una aplicación.

[clic] La definición de <span style="color:#ef4444">Uncle Bob</span><span style="color:#16a34a"> (ánkol bob)</span>: los módulos de alto nivel no deben depender de los de bajo nivel. Ambos deben depender de abstracciones. Vamos a desmenuzar qué es alto y bajo nivel.

[clic] Alto nivel es la capa de dominio: las reglas de negocio, lo que hace valiosa a tu aplicación. El "qué".

[clic] Bajo nivel es la infraestructura: la interfaz de usuario, la base de datos, las <span style="color:#ef4444">APIs</span><span style="color:#16a34a"> (éi-pi-áis)</span> externas. El "cómo" y el "con qué". Son los detalles técnicos.

[clic] Y la idea clave, que cuesta un poco de interiorizar: el dominio no debería saber si por debajo guardamos los datos en <span style="color:#ef4444">Mongo</span><span style="color:#16a34a"> (móngo)</span>, en <span style="color:#ef4444">Postgres</span><span style="color:#16a34a"> (póstgres)</span> o en un archivo de texto. Eso es un detalle de infraestructura. Normalmente las dependencias van de arriba abajo: el negocio llama a la base de datos. <span style="color:#ef4444">DIP</span><span style="color:#16a34a"> (di-ai-pi)</span> las invierte: hacemos que ambos dependan de una abstracción en el medio. Lo vemos en código, que se entiende mejor.
-->

---

# DIP: de dependencia oculta a invertida

```js {all|4}
// 1. Dependencia OCULTA (alto acoplamiento)
class UseCase {
  constructor() {
    this.externalService = new ExternalService(); // new adentro!
  }
  doSomething() { this.externalService.doExternalTask(); }
}
```

```js {all|3-5}
// 2. Dependencia VISIBLE (inyección vía constructor)
class UseCase {
  constructor(externalService) {
    this.externalService = externalService;
  }
  doSomething() { this.externalService.doExternalTask(); }
}
```

<!--
⏱️ 43:30–45:00 (90s) · 2 clics (el new oculto → la inyección visible)

Para llegar al <span style="color:#ef4444">DIP</span><span style="color:#16a34a"> (di-ai-pi)</span>, primero demos un paso intermedio que ya conocen de otra charla: la inyección de dependencias. Vamos de lo malo a lo mejor.

[clic] Arriba, el problema. La clase <span style="color:#ef4444">UseCase</span><span style="color:#16a34a"> (iús keis)</span> crea su dependencia con un "<span style="color:#ef4444">new</span><span style="color:#16a34a"> (niu)</span>" dentro del constructor. Fíjense en esa línea resaltada: "<span style="color:#ef4444">new</span><span style="color:#16a34a"> (niu)</span> <span style="color:#ef4444">ExternalService</span><span style="color:#16a34a"> (extérnal sérvis)</span>" metido adentro. Esto es una dependencia oculta y es alto acoplamiento del malo. ¿Por qué? Porque <span style="color:#ef4444">UseCase</span><span style="color:#16a34a"> (iús keis)</span> está casado con esa clase concreta. No puedes cambiarla, no puedes sustituirla por una falsa para testear. Para probar <span style="color:#ef4444">UseCase</span><span style="color:#16a34a"> (iús keis)</span> te ves obligado a arrastrar el <span style="color:#ef4444">ExternalService</span><span style="color:#16a34a"> (extérnal sérvis)</span> de verdad, con lo que eso implique: red, base de datos, lo que sea.

[clic] Abajo, primer arreglo: inyección por constructor. En lugar de crear la dependencia dentro, la RECIBIMOS de fuera, como parámetro. Miren la diferencia en las líneas resaltadas: ya no hay "<span style="color:#ef4444">new</span><span style="color:#16a34a"> (niu)</span>"; el <span style="color:#ef4444">externalService</span><span style="color:#16a34a"> (extérnal sérvis)</span> entra por el constructor. Ahora la dependencia es visible y, sobre todo, intercambiable. En producción le paso el servicio real; en los <span style="color:#ef4444">tests</span><span style="color:#16a34a"> (tests)</span> le paso uno falso, un <span style="color:#ef4444">mock</span><span style="color:#16a34a"> (mok)</span>. Esto ya mejora muchísimo la testabilidad. Pero todavía nos falta el último paso para invertir de verdad la dependencia.
-->

---

# DIP: dependencia invertida (con abstracción)

```ts {all|1-3|5-15}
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

<!--
⏱️ 45:00–46:30 (90s) · 3 clics (la interfaz → el uso de la abstracción → conclusión). Cierra el bloque SOLID.

Último paso: la inversión de verdad, con una abstracción en el medio. Aquí se usa <span style="color:#ef4444">TypeScript</span><span style="color:#16a34a"> (táipscript)</span> porque las interfaces se ven explícitas.

[clic] Creamos una interfaz, <span style="color:#ef4444">IExternalService</span><span style="color:#16a34a"> (ai extérnal sérvis)</span>. Es el contrato: define QUÉ se puede hacer —un método <span style="color:#ef4444">doExternalTask</span><span style="color:#16a34a"> (du extérnal task)</span>— pero no CÓMO. Es la abstracción de la que hablaba la definición.

[clic] Y ahora fíjense en el <span style="color:#ef4444">UseCase</span><span style="color:#16a34a"> (iús keis)</span>. Ya no depende de la clase concreta <span style="color:#ef4444">ExternalService</span><span style="color:#16a34a"> (extérnal sérvis)</span>; depende de la interfaz, del contrato. Y abajo, la clase <span style="color:#ef4444">ExternalService</span><span style="color:#16a34a"> (extérnal sérvis)</span> real implementa ese contrato. Las dos, el <span style="color:#ef4444">UseCase</span><span style="color:#16a34a"> (iús keis)</span> de alto nivel y el <span style="color:#ef4444">ExternalService</span><span style="color:#16a34a"> (extérnal sérvis)</span> de bajo nivel, miran hacia la misma abstracción en el medio.

[clic] Y esto es la inversión: el <span style="color:#ef4444">UseCase</span><span style="color:#16a34a"> (iús keis)</span>, que es alto nivel, ya no conoce al <span style="color:#ef4444">ExternalService</span><span style="color:#16a34a"> (extérnal sérvis)</span>, que es bajo nivel. Solo conoce el contrato <span style="color:#ef4444">IExternalService</span><span style="color:#16a34a"> (ai extérnal sérvis)</span>. Hemos invertido la dependencia: antes el negocio apuntaba a la infraestructura; ahora los dos apuntan a una abstracción. Mañana se pueden tener diez implementaciones distintas de ese contrato y el <span style="color:#ef4444">UseCase</span><span style="color:#16a34a"> (iús keis)</span> ni se entera. Esto es lo que hace que arquitecturas como la hexagonal o la limpia funcionen.

Y con esto cerramos los cinco principios <span style="color:#ef4444">SOLID</span><span style="color:#16a34a"> (sólid)</span>.
-->

---
layout: section
---

# 6. Testing fundamentals

<!--
⏱️ 46:30–46:45 (15s)

Bloque seis: fundamentos de <span style="color:#ef4444">testing</span><span style="color:#16a34a"> (téstin)</span>.

Hemos hablado mucho de buen diseño. Pero sin <span style="color:#ef4444">tests</span><span style="color:#16a34a"> (tests)</span>, no hay forma de saber si ese diseño realmente funciona, ni de cambiarlo con tranquilidad. Los <span style="color:#ef4444">tests</span><span style="color:#16a34a"> (tests)</span> son la red que sostiene todo lo demás.
-->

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

<!--
⏱️ 46:45–48:00 (75s) · 2 clics (Dijkstra → la conexión con el diseño)

¿Se acuerdan de la primera regla del diseño simple de <span style="color:#ef4444">Kent Beck</span><span style="color:#16a34a"> (kent bek)</span>, al inicio de la charla? "El código pasa correctamente los <span style="color:#ef4444">tests</span><span style="color:#16a34a"> (tests)</span>." Era la de mayor prioridad. Pues este bloque va de eso.

[clic] Se empieza con una frase de <span style="color:#ef4444">Dijkstra</span><span style="color:#16a34a"> (dáikstra)</span> que conviene tener muy presente: el <span style="color:#ef4444">testing</span><span style="color:#16a34a"> (téstin)</span> puede demostrar la PRESENCIA de errores, pero nunca su AUSENCIA. Es humildad pura. Los <span style="color:#ef4444">tests</span><span style="color:#16a34a"> (tests)</span> no te garantizan que el <span style="color:#ef4444">software</span><span style="color:#16a34a"> (sóftuer)</span> sea perfecto; te avisan cuando algo se rompe. Que no es poco: es justo lo que necesitamos.

[clic] Y la conexión con todo lo anterior: sin poder verificar que el sistema funciona, de nada sirve el mejor diseño del mundo, ni todo el <span style="color:#ef4444">Clean Code</span><span style="color:#16a34a"> (clin coud)</span>, ni todo el <span style="color:#ef4444">SOLID</span><span style="color:#16a34a"> (sólid)</span>. Puedes tener la arquitectura más elegante, pero si no la puedes verificar, estás construyendo sobre arena. El <span style="color:#ef4444">testing</span><span style="color:#16a34a"> (téstin)</span> es lo que convierte "creo que funciona" en "sé que funciona". Y además, fíjense en el círculo que se cierra: el buen diseño que vimos hace el código testeable, y los <span style="color:#ef4444">tests</span><span style="color:#16a34a"> (tests)</span> te dan confianza para mejorar el diseño. Se retroalimentan.
-->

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
poco unitario. El costo de testear se dispara y localizar fallos se vuelve
imposible.

</v-click>

<!--
⏱️ 48:00–49:30 (90s) · 1 clic (el antipatrón)

La pirámide de <span style="color:#ef4444">testing</span><span style="color:#16a34a"> (téstin)</span>, de <span style="color:#ef4444">Mike Cohn</span><span style="color:#16a34a"> (maik cón)</span>, nos dice cómo repartir nuestros <span style="color:#ef4444">tests</span><span style="color:#16a34a"> (tests)</span> según el tipo. Léanla de abajo hacia arriba.

En la base, los <span style="color:#ef4444">tests</span><span style="color:#16a34a"> (tests)</span> unitarios: deben ser muchos. Son rápidos, baratos, y están aislados: prueban una pieza pequeña sin depender de nada más. Son el grueso de tu <span style="color:#ef4444">suite</span><span style="color:#16a34a"> (suit)</span>.

En el medio, los de integración: una cantidad intermedia. Comprueban que varias piezas funcionan bien juntas. Cuestan algo más.

Y arriba del todo, los <span style="color:#ef4444">end-to-end</span><span style="color:#16a34a"> (end tu end)</span>, los <span style="color:#ef4444">E2E</span><span style="color:#16a34a"> (i-tu-í)</span>: unos pocos. Simulan al usuario real atravesando toda la aplicación. Son valiosísimos pero también lentos, caros y frágiles: se rompen por cualquier cambio de la interfaz. Por eso, pocos y bien elegidos.

[clic] Y aquí el antipatrón que hay que evitar como la peste: el cono de helado. Es la pirámide dada la vuelta. Muchísimo <span style="color:#ef4444">test</span><span style="color:#16a34a"> (test)</span> <span style="color:#ef4444">E2E</span><span style="color:#16a34a"> (i-tu-í)</span> y manual, y casi nada de unitario. ¿Por qué pasa? Porque testear por la interfaz parece más "real" y requiere menos pensar el diseño. Pero el costo se dispara: <span style="color:#ef4444">tests</span><span style="color:#16a34a"> (tests)</span> lentísimos, que fallan por todo, y cuando uno rompe no tienes ni idea de dónde está el problema, porque atraviesa media aplicación. Inviertan la pirámide y lo lamentarán. Apuesten por la base.
-->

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

<!--
⏱️ 49:30–51:00 (90s) · 7 clics (6 características + cita de Kent Beck)

Si los unitarios son la base, más vale que estén bien hechos. Seis características de un buen <span style="color:#ef4444">test</span><span style="color:#16a34a"> (test)</span> unitario.

[clic] Rápido. Milisegundos. Si tu <span style="color:#ef4444">suite</span><span style="color:#16a34a"> (suit)</span> tarda diez minutos, dejas de ejecutarla, y un <span style="color:#ef4444">test</span><span style="color:#16a34a"> (test)</span> que no se ejecuta no sirve de nada.

[clic] Aislado. El resultado de un <span style="color:#ef4444">test</span><span style="color:#16a34a"> (test)</span> no depende de otro ni afecta a otro. Aquí está, por cierto, el motivo por el que el <span style="color:#ef4444">singleton</span><span style="color:#16a34a"> (síngolton)</span> y el estado global nos daban tantos problemas.

[clic] Atómico. Prueba una sola cosa. Si falla, sabes exactamente qué se rompió, sin investigar.

[clic] Fácil de mantener. Simple, sin lógica complicada dentro. Un <span style="color:#ef4444">test</span><span style="color:#16a34a"> (test)</span> con <span style="color:#ef4444">ifs</span><span style="color:#16a34a"> (ifs)</span> y bucles es un <span style="color:#ef4444">test</span><span style="color:#16a34a"> (test)</span> en el que no puedes confiar: ¿quién testea al <span style="color:#ef4444">test</span><span style="color:#16a34a"> (test)</span>?

[clic] Determinista. Misma entrada, mismo resultado, siempre. Nada de <span style="color:#ef4444">tests</span><span style="color:#16a34a"> (tests)</span> que pasan unas veces sí y otras no. Esos, los "<span style="color:#ef4444">flaky</span><span style="color:#16a34a"> (fléiki)</span>", son peor que no tener <span style="color:#ef4444">test</span><span style="color:#16a34a"> (test)</span>, porque te enseñan a ignorar los fallos.

[clic] Legible. El nombre del <span style="color:#ef4444">test</span><span style="color:#16a34a"> (test)</span> cuenta qué valida. Debería leerse casi como una frase.

[clic] Y para cerrar, una de <span style="color:#ef4444">Kent Beck</span><span style="color:#16a34a"> (kent bek)</span> que recalibra prioridades: nos pagan por hacer <span style="color:#ef4444">software</span><span style="color:#16a34a"> (sóftuer)</span> que funcione, no por hacer <span style="color:#ef4444">tests</span><span style="color:#16a34a"> (tests)</span>. El 100% de cobertura no es la meta. Es un efecto secundario de testear lo que importa. Perseguir el número por el número te lleva a escribir <span style="color:#ef4444">tests</span><span style="color:#16a34a"> (tests)</span> inútiles solo para pintar la métrica de verde.
-->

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

<!--
⏱️ 51:00–52:15 (75s) · 1 clic (el resumen AAA)

¿Y cómo se estructura por dentro un <span style="color:#ef4444">test</span><span style="color:#16a34a"> (test)</span>? Con un patrón que una vez lo ves, lo ves en todos lados: <span style="color:#ef4444">AAA</span><span style="color:#16a34a"> (tríple éi)</span>, <span style="color:#ef4444">Arrange</span><span style="color:#16a34a"> (aréinch)</span>, <span style="color:#ef4444">Act</span><span style="color:#16a34a"> (act)</span>, <span style="color:#ef4444">Assert</span><span style="color:#16a34a"> (asért)</span>. Tres fases.

Miren el ejemplo en <span style="color:#ef4444">Jest</span><span style="color:#16a34a"> (yest)</span>. <span style="color:#ef4444">Arrange</span><span style="color:#16a34a"> (aréinch)</span>, preparar: montamos el contexto, aquí definimos la entrada, el número 1. <span style="color:#ef4444">Act</span><span style="color:#16a34a"> (act)</span>, actuar: ejecutamos la acción que queremos probar, llamamos a la función fibonacci. Y <span style="color:#ef4444">Assert</span><span style="color:#16a34a"> (asért)</span>, verificar: comprobamos que el resultado es el que esperábamos, con el <span style="color:#ef4444">expect</span><span style="color:#16a34a"> (expéct)</span>.

Preparar, actuar, verificar. Siempre en ese orden.

[clic] Y el consejo práctico: aunque el <span style="color:#ef4444">test</span><span style="color:#16a34a"> (test)</span> sea de una sola línea, mantengan el orden mental de las tres partes. Esa separación visual —primero se prepara, luego se actúa, luego se comprueba— hace que cualquiera entienda el <span style="color:#ef4444">test</span><span style="color:#16a34a"> (test)</span> de un vistazo. Es pequeño, pero marca la diferencia entre una <span style="color:#ef4444">suite</span><span style="color:#16a34a"> (suit)</span> legible y un desorden difícil de entender. <span style="color:#ef4444">Jest</span><span style="color:#16a34a"> (yest)</span>, por cierto, es el <span style="color:#ef4444">framework</span><span style="color:#16a34a"> (fréimuork)</span> de facto para <span style="color:#ef4444">testing</span><span style="color:#16a34a"> (téstin)</span> en <span style="color:#ef4444">JavaScript</span><span style="color:#16a34a"> (yávascript)</span>, y es el que usa el libro.
-->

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

<!--
⏱️ 52:15–53:30 (75s) · Sin clics. Slide de referencia; no hay que leerla entera. Cierra el bloque Testing.

Esta <span style="color:#ef4444">slide</span><span style="color:#16a34a"> (eslaid)</span> es más bien una guía rápida de consulta para que la tengan de referencia, no hace falta leerla entera. Aquí está lo esencial de cada columna.

A la izquierda, las aserciones más habituales de <span style="color:#ef4444">Jest</span><span style="color:#16a34a"> (yest)</span>. La diferencia clave que siempre genera dudas: "<span style="color:#ef4444">toBe</span><span style="color:#16a34a"> (tu bi)</span>" compara igualdad primitiva, por identidad —sirve para números, <span style="color:#ef4444">strings</span><span style="color:#16a34a"> (strings)</span>, booleanos—. Mientras que "<span style="color:#ef4444">toEqual</span><span style="color:#16a34a"> (tu ícual)</span>" compara igualdad profunda, recorre el objeto propiedad por propiedad. Para comparar objetos o <span style="color:#ef4444">arrays</span><span style="color:#16a34a"> (aréis)</span>, siempre <span style="color:#ef4444">toEqual</span><span style="color:#16a34a"> (tu ícual)</span>; si usan <span style="color:#ef4444">toBe</span><span style="color:#16a34a"> (tu bi)</span> con un objeto, les fallará aunque el contenido sea idéntico. Y luego tienen <span style="color:#ef4444">matchers</span><span style="color:#16a34a"> (máchers)</span> muy expresivos: <span style="color:#ef4444">toBeNull</span><span style="color:#16a34a"> (tu bi nal)</span>, <span style="color:#ef4444">toBeGreaterThan</span><span style="color:#16a34a"> (tu bi gréiter dan)</span>, <span style="color:#ef4444">toMatch</span><span style="color:#16a34a"> (tu mach)</span> para expresiones regulares, <span style="color:#ef4444">toContain</span><span style="color:#16a34a"> (tu contéin)</span>, <span style="color:#ef4444">toThrow</span><span style="color:#16a34a"> (tu zrou)</span> para comprobar que algo lanza un error.

A la derecha, cómo organizar los <span style="color:#ef4444">tests</span><span style="color:#16a34a"> (tests)</span>. El "<span style="color:#ef4444">describe</span><span style="color:#16a34a"> (discráib)</span>" agrupa un conjunto de <span style="color:#ef4444">tests</span><span style="color:#16a34a"> (tests)</span> relacionados. Y los <span style="color:#ef4444">hooks</span><span style="color:#16a34a"> (juks)</span> de ciclo de vida: "<span style="color:#ef4444">beforeEach</span><span style="color:#16a34a"> (bifór ích)</span>" se ejecuta antes de cada <span style="color:#ef4444">test</span><span style="color:#16a34a"> (test)</span> —ideal para preparar un contexto limpio y garantizar ese aislamiento del que hablábamos—, y "<span style="color:#ef4444">afterAll</span><span style="color:#16a34a"> (áfter ol)</span>" al terminar toda la <span style="color:#ef4444">suite</span><span style="color:#16a34a"> (suit)</span>, para limpiar recursos.

Con esto se cierran los fundamentos.
-->

---
layout: section
---

# 7. TDD + kata FizzBuzz

<!--
⏱️ 53:30–53:45 (15s)

Bloque siete, el práctico: <span style="color:#ef4444">TDD</span><span style="color:#16a34a"> (ti-di-di)</span> con una <span style="color:#ef4444">kata</span><span style="color:#16a34a"> (káta)</span> en vivo, el <span style="color:#ef4444">FizzBuzz</span><span style="color:#16a34a"> (fis bas)</span>.

Hasta ahora escribíamos el código y luego el <span style="color:#ef4444">test</span><span style="color:#16a34a"> (test)</span>. <span style="color:#ef4444">TDD</span><span style="color:#16a34a"> (ti-di-di)</span> le da la vuelta a todo: primero el <span style="color:#ef4444">test</span><span style="color:#16a34a"> (test)</span>, luego el código. Vamos a verlo y además a hacerlo paso a paso.
-->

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

<!--
⏱️ 53:45–55:15 (90s) · 4 clics (3 leyes + el mantra)

<span style="color:#ef4444">TDD</span><span style="color:#16a34a"> (ti-di-di)</span>, <span style="color:#ef4444">Test-Driven Development</span><span style="color:#16a34a"> (test-dríven divélopment)</span>: desarrollo guiado por <span style="color:#ef4444">tests</span><span style="color:#16a34a"> (tests)</span>. <span style="color:#ef4444">Uncle Bob</span><span style="color:#16a34a"> (ánkol bob)</span> lo resumió en tres leyes que parecen estrictas, pero tienen todo el sentido.

[clic] Primera ley: no escribirás código de producción sin antes tener un <span style="color:#ef4444">test</span><span style="color:#16a34a"> (test)</span> que falle. O sea, nunca escribes lógica "a pelo". Primero el <span style="color:#ef4444">test</span><span style="color:#16a34a"> (test)</span> que pide esa lógica.

[clic] Segunda: no escribirás más <span style="color:#ef4444">test</span><span style="color:#16a34a"> (test)</span> del necesario para fallar. Y ojo al matiz entre paréntesis: que no compile ya cuenta como fallar. En cuanto el <span style="color:#ef4444">test</span><span style="color:#16a34a"> (test)</span> falla —aunque sea porque la función ni existe—, paras de escribir <span style="color:#ef4444">test</span><span style="color:#16a34a"> (test)</span> y te vas a implementar.

[clic] Tercera: no escribirás más código de producción del necesario para que ese <span style="color:#ef4444">test</span><span style="color:#16a34a"> (test)</span> pase. Ni una línea de más. Nada de "ya que estoy, dejo esto preparado para el futuro". Lo mínimo para pasar.

[clic] Estas tres leyes, girando en bucle, generan un ritmo con nombre propio: <span style="color:#ef4444">Red</span><span style="color:#16a34a"> (red)</span>, <span style="color:#ef4444">Green</span><span style="color:#16a34a"> (grin)</span>, <span style="color:#ef4444">Refactor</span><span style="color:#16a34a"> (rifáctor)</span>. Rojo, verde, <span style="color:#ef4444">refactor</span><span style="color:#16a34a"> (rifáctor)</span>. Es el mantra de <span style="color:#ef4444">TDD</span><span style="color:#16a34a"> (ti-di-di)</span> y lo van a oír mil veces. En la siguiente <span style="color:#ef4444">slide</span><span style="color:#16a34a"> (eslaid)</span> lo desglosamos, y luego lo hacemos de verdad con el <span style="color:#ef4444">FizzBuzz</span><span style="color:#16a34a"> (fis bas)</span>.
-->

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

<!--
⏱️ 55:15–56:45 (90s) · 4 clics (Red → Green → Refactor → la reflexión del Design)

Desglosemos el ciclo con calma, porque entenderlo bien es la mitad de <span style="color:#ef4444">TDD</span><span style="color:#16a34a"> (ti-di-di)</span>.

[clic] Rojo. Escribes un <span style="color:#ef4444">test</span><span style="color:#16a34a"> (test)</span> para algo que todavía no existe. Lo ejecutas y falla, lógicamente, porque la implementación no está. Este fallo es bueno, es el que buscamos: confirma que el <span style="color:#ef4444">test</span><span style="color:#16a34a"> (test)</span> de verdad prueba algo. Un <span style="color:#ef4444">test</span><span style="color:#16a34a"> (test)</span> que pasa a la primera, sin código, es un <span style="color:#ef4444">test</span><span style="color:#16a34a"> (test)</span> sospechoso.

[clic] Verde. Ahora sí, implementas. Pero solo lo mínimo, lo más tonto que haga pasar el <span style="color:#ef4444">test</span><span style="color:#16a34a"> (test)</span>. Aunque sea una solución muy básica, aunque sea devolver un valor fijo. El objetivo de esta fase es una sola cosa: volver a verde.

[clic] Azul, <span style="color:#ef4444">refactor</span><span style="color:#16a34a"> (rifáctor)</span>. Y aquí está la magia. Ya tienes el <span style="color:#ef4444">test</span><span style="color:#16a34a"> (test)</span> en verde, que es tu red de seguridad. Ahora puedes mejorar el diseño del código —limpiarlo, quitar duplicación, renombrar— con la tranquilidad de que si rompes algo, el <span style="color:#ef4444">test</span><span style="color:#16a34a"> (test)</span> te avisa al instante. Refactorizas sin miedo.

[clic] Y una reflexión muy valiosa: mucha gente defiende que la última D de <span style="color:#ef4444">TDD</span><span style="color:#16a34a"> (ti-di-di)</span> no debería ser "<span style="color:#ef4444">Development</span><span style="color:#16a34a"> (divélopment)</span>" sino "<span style="color:#ef4444">Design</span><span style="color:#16a34a"> (disáin)</span>", diseño. Porque al obligarte a escribir el <span style="color:#ef4444">test</span><span style="color:#16a34a"> (test)</span> primero, te obligas a pensar cómo se va a USAR tu código antes de escribirlo. Y eso, casi mágicamente, te empuja hacia diseños más limpios y desacoplados. <span style="color:#ef4444">TDD</span><span style="color:#16a34a"> (ti-di-di)</span> no es una técnica de cobertura; es una herramienta de diseño. Vamos a comprobarlo con el <span style="color:#ef4444">FizzBuzz</span><span style="color:#16a34a"> (fis bas)</span>.
-->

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

<!--
⏱️ 56:45–57:45 (60s) · 5 clics (enunciado + 3 reglas + ejemplo)

El <span style="color:#ef4444">FizzBuzz</span><span style="color:#16a34a"> (fis bas)</span> es la <span style="color:#ef4444">kata</span><span style="color:#16a34a"> (káta)</span> de iniciación a <span style="color:#ef4444">TDD</span><span style="color:#16a34a"> (ti-di-di)</span> por excelencia. El problema es simple a propósito, para que el foco esté en el método, no en el algoritmo.

[clic] El enunciado: escribe un programa que muestre los números del 1 al 100. Pero con unas reglas.

[clic] Si el número es múltiplo de 3, en vez del número escribes "<span style="color:#ef4444">Fizz</span><span style="color:#16a34a"> (fis)</span>".

[clic] Si es múltiplo de 5, escribes "<span style="color:#ef4444">Buzz</span><span style="color:#16a34a"> (bas)</span>".

[clic] Y si es múltiplo de 3 y de 5 a la vez, escribes "<span style="color:#ef4444">FizzBuzz</span><span style="color:#16a34a"> (fis bas)</span>".

[clic] Abajo ven el resultado esperado: uno, dos, <span style="color:#ef4444">Fizz</span><span style="color:#16a34a"> (fis)</span> —porque el 3—, cuatro, <span style="color:#ef4444">Buzz</span><span style="color:#16a34a"> (bas)</span> —el 5—, <span style="color:#ef4444">Fizz</span><span style="color:#16a34a"> (fis)</span> —el 6—, y así. El 15, que es múltiplo de ambos, da <span style="color:#ef4444">FizzBuzz</span><span style="color:#16a34a"> (fis bas)</span>. Parece trivial, pero fíjense: tiene varios casos y uno de ellos, el del 15, tiene una trampa de orden que vamos a descubrir aplicando <span style="color:#ef4444">TDD</span><span style="color:#16a34a"> (ti-di-di)</span> al pie de la letra. No vamos a resolverlo de cabeza; vamos a dejar que los <span style="color:#ef4444">tests</span><span style="color:#16a34a"> (tests)</span> nos guíen.
-->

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

<!--
⏱️ 57:45–58:45 (60s) · 1 clic (explicación del fallo). Fase ROJO.

Paso uno: Rojo. Y aquí aplicamos la primera ley al pie de la letra: ni una línea de producción sin un <span style="color:#ef4444">test</span><span style="color:#16a34a"> (test)</span> que falle.

Miren el <span style="color:#ef4444">test</span><span style="color:#16a34a"> (test)</span>. Empezamos por el caso MÁS SIMPLE de todos: un número que no es múltiplo de nada, el 1. Esperamos que <span style="color:#ef4444">fizzBuzz</span><span style="color:#16a34a"> (fis bas)</span> del 1 devuelva el <span style="color:#ef4444">string</span><span style="color:#16a34a"> (strin)</span> "1". Nada de <span style="color:#ef4444">Fizz</span><span style="color:#16a34a"> (fis)</span> ni <span style="color:#ef4444">Buzz</span><span style="color:#16a34a"> (bas)</span> todavía; el caso más tonto posible.

[clic] Y lo importante: la función <span style="color:#ef4444">fizzBuzz</span><span style="color:#16a34a"> (fis bas)</span> ni siquiera existe aún. Así que al ejecutar este <span style="color:#ef4444">test</span><span style="color:#16a34a"> (test)</span>, falla. Y eso es exactamente lo que queremos en la fase Rojo. Puede resultar raro al principio —"estoy escribiendo un <span style="color:#ef4444">test</span><span style="color:#16a34a"> (test)</span> de algo que no he programado"—, pero esa es la esencia de <span style="color:#ef4444">TDD</span><span style="color:#16a34a"> (ti-di-di)</span>. El <span style="color:#ef4444">test</span><span style="color:#16a34a"> (test)</span> define qué se quiere ANTES de pensar en cómo se hace. Ya estamos en rojo; toca pasar a verde.
-->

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

<!--
⏱️ 58:45–59:45 (60s) · 1 clic (explicación de la implementación falsa). Fase VERDE.

Paso dos: Verde. Tenemos que hacer pasar ese <span style="color:#ef4444">test</span><span style="color:#16a34a"> (test)</span> con el mínimo código posible. ¿Y cuál es el mínimo absoluto para que <span style="color:#ef4444">fizzBuzz</span><span style="color:#16a34a"> (fis bas)</span> del 1 devuelva "1"?

Pues esto: devolver el número convertido a <span style="color:#ef4444">string</span><span style="color:#16a34a"> (strin)</span>. Y ya. Nada más.

Seguro surge la duda: "pero eso está mal, no cubre <span style="color:#ef4444">Fizz</span><span style="color:#16a34a"> (fis)</span> ni <span style="color:#ef4444">Buzz</span><span style="color:#16a34a"> (bas)</span>". Correcto. Y es justo lo que <span style="color:#ef4444">TDD</span><span style="color:#16a34a"> (ti-di-di)</span> nos pide en este punto.

[clic] A esto <span style="color:#ef4444">Kent Beck</span><span style="color:#16a34a"> (kent bek)</span> lo llama "implementación falsa". Escribimos a propósito la solución más tonta que pasa el <span style="color:#ef4444">test</span><span style="color:#16a34a"> (test)</span> de hoy, sin adelantarnos a los casos que aún no hemos testeado. ¿Por qué hacer algo tan obviamente incompleto? Por disciplina de pasos pequeños. Cada paso diminuto nos mantiene en verde, en terreno seguro. Nos resistimos a la tentación de escribir todo el algoritmo de golpe, porque ahí es donde entran los <span style="color:#ef4444">bugs</span><span style="color:#16a34a"> (bags)</span>. Un caso, un <span style="color:#ef4444">test</span><span style="color:#16a34a"> (test)</span>, un pasito. Ahora sumamos casos.
-->

---

# Paso 3 — Triangulando con más casos

```js {all|1-4|6-9}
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

<!--
⏱️ 59:45–61:15 (90s) · 3 clics (test Fizz → test Buzz → el refactor que pasa a verde)

Paso tres: triangulación. Ya tenemos el caso base; ahora vamos sumando casos uno a uno, cada uno forzando un poco más la implementación.

[clic] Añadimos el <span style="color:#ef4444">test</span><span style="color:#16a34a"> (test)</span> de <span style="color:#ef4444">Fizz</span><span style="color:#16a34a"> (fis)</span>: <span style="color:#ef4444">fizzBuzz</span><span style="color:#16a34a"> (fis bas)</span> del 3 debe devolver "<span style="color:#ef4444">Fizz</span><span style="color:#16a34a"> (fis)</span>". Con nuestra implementación falsa de antes, que solo devolvía el número, este <span style="color:#ef4444">test</span><span style="color:#16a34a"> (test)</span> FALLA. Volvemos a rojo. Perfecto, es lo esperado.

[clic] Añadimos también el de <span style="color:#ef4444">Buzz</span><span style="color:#16a34a"> (bas)</span>: <span style="color:#ef4444">fizzBuzz</span><span style="color:#16a34a"> (fis bas)</span> del 5 debe devolver "<span style="color:#ef4444">Buzz</span><span style="color:#16a34a"> (bas)</span>". Sigue fallando, claro.

[clic] Y ahora, volvemos a verde con el mínimo necesario. Añadimos dos condiciones: si es múltiplo de 3, "<span style="color:#ef4444">Fizz</span><span style="color:#16a34a"> (fis)</span>"; si es múltiplo de 5, "<span style="color:#ef4444">Buzz</span><span style="color:#16a34a"> (bas)</span>"; si no, el número. Ejecutamos y todo en verde otra vez.

Esta forma de trabajar tiene nombre: triangulación. Eliges el caso más simple que todavía no cubres, escribes su <span style="color:#ef4444">test</span><span style="color:#16a34a"> (test)</span>, lo ves fallar, implementas lo mínimo para pasarlo, y repites. Cada caso nuevo te empuja a generalizar la solución un poquito más, pero sin pasarte. La solución emerge de los <span style="color:#ef4444">tests</span><span style="color:#16a34a"> (tests)</span>, no la diseñas de golpe en tu cabeza. Y nos queda el caso con trampa.
-->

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

<!--
⏱️ 61:15–62:45 (90s) · 2 clics (el test que falla → la corrección del orden). La trampa del ejercicio.

Paso cuatro, el caso con trampa: el múltiplo de 3 y 5 a la vez.

Añadimos el <span style="color:#ef4444">test</span><span style="color:#16a34a"> (test)</span>: <span style="color:#ef4444">fizzBuzz</span><span style="color:#16a34a"> (fis bas)</span> del 15 debe devolver "<span style="color:#ef4444">FizzBuzz</span><span style="color:#16a34a"> (fis bas)</span>". Y aquí viene lo interesante.

[clic] El <span style="color:#ef4444">test</span><span style="color:#16a34a"> (test)</span> falla, pero fíjense POR QUÉ falla, que es lo valioso. Nuestra función devuelve "<span style="color:#ef4444">Fizz</span><span style="color:#16a34a"> (fis)</span>", no "<span style="color:#ef4444">FizzBuzz</span><span style="color:#16a34a"> (fis bas)</span>". ¿Motivo? El 15 es múltiplo de 3, así que entra en el primer <span style="color:#ef4444">if</span><span style="color:#16a34a"> (if)</span>, devuelve "<span style="color:#ef4444">Fizz</span><span style="color:#16a34a"> (fis)</span>" y se va, sin llegar nunca a comprobar el caso combinado. El orden de las comprobaciones nos ha traicionado. Y esto —y aquí está la lección— no lo habíamos previsto; lo ha SACADO el <span style="color:#ef4444">test</span><span style="color:#16a34a"> (test)</span>. Si hubiéramos programado de cabeza, probablemente este <span style="color:#ef4444">bug</span><span style="color:#16a34a"> (bag)</span> se nos cuela hasta producción.

[clic] La corrección: poner la condición más específica PRIMERO. Comprobamos múltiplo de 3 Y 5 al principio; si se cumple, "<span style="color:#ef4444">FizzBuzz</span><span style="color:#16a34a"> (fis bas)</span>" y listo. Solo si no, pasamos a los casos sueltos. Miren la línea resaltada: ese orden es el que lo arregla. Ejecutamos y todo verde.

Y esta es la gran enseñanza del <span style="color:#ef4444">FizzBuzz</span><span style="color:#16a34a"> (fis bas)</span>: <span style="color:#ef4444">TDD</span><span style="color:#16a34a"> (ti-di-di)</span> no solo nos dio una solución correcta, nos OBLIGÓ a descubrir un caso límite que a ojo se escapa facilísimo. Los <span style="color:#ef4444">tests</span><span style="color:#16a34a"> (tests)</span> piensan por ti en los bordes. Ya con todo en verde, toca la última fase: <span style="color:#ef4444">refactor</span><span style="color:#16a34a"> (rifáctor)</span>.
-->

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

<!--
⏱️ 62:45–64:30 (105s) · 2 clics (la red de seguridad → recurso para practicar). Fase REFACTOR; cierra el bloque TDD.

Paso cinco y último: <span style="color:#ef4444">Refactor</span><span style="color:#16a34a"> (rifáctor)</span>. Nuestra función funciona, pasa todos los <span style="color:#ef4444">tests</span><span style="color:#16a34a"> (tests)</span>, pero es una escalera de <span style="color:#ef4444">ifs</span><span style="color:#16a34a"> (ifs)</span>. Vamos a mejorar cómo se lee, sin cambiar lo que hace.

La reescribimos con un <span style="color:#ef4444">switch true</span><span style="color:#16a34a"> (suich tru)</span>, que actúa como un <span style="color:#ef4444">pattern matching</span><span style="color:#16a34a"> (pátern mátching)</span>. Fíjense que además aprovechamos para simplificar: en vez de "múltiplo de 3 y de 5", comprobamos múltiplo de 15, que es lo mismo pero más limpio. Queda una función declarativa, que se lee casi como el enunciado: si es 15, <span style="color:#ef4444">FizzBuzz</span><span style="color:#16a34a"> (fis bas)</span>; si es 3, <span style="color:#ef4444">Fizz</span><span style="color:#16a34a"> (fis)</span>; si es 5, <span style="color:#ef4444">Buzz</span><span style="color:#16a34a"> (bas)</span>; si no, el número.

[clic] Y aquí está el PORQUÉ <span style="color:#ef4444">TDD</span><span style="color:#16a34a"> (ti-di-di)</span> lo vale todo. ¿Por qué se puede reescribir la función entera sin sudar? Porque los <span style="color:#ef4444">tests</span><span style="color:#16a34a"> (tests)</span> que fuimos acumulando son la red de seguridad. Si este <span style="color:#ef4444">refactor</span><span style="color:#16a34a"> (rifáctor)</span> rompe cualquier caso, un <span style="color:#ef4444">test</span><span style="color:#16a34a"> (test)</span> se pone rojo al instante y se sabe. Se puede experimentar, limpiar, cambiar el enfoque, con total confianza. Esa libertad para mejorar el código sin miedo es el mayor regalo de <span style="color:#ef4444">TDD</span><span style="color:#16a34a"> (ti-di-di)</span>. No es la cobertura; es la valentía que te da.

[clic] Y si quieren practicar —que es la única forma de interiorizar esto—, una buena opción es <span style="color:#ef4444">kata-log punto rocks</span><span style="color:#16a34a"> (kátalog punto roks)</span>, un catálogo de <span style="color:#ef4444">katas</span><span style="color:#16a34a"> (kátas)</span> para entrenar <span style="color:#ef4444">TDD</span><span style="color:#16a34a"> (ti-di-di)</span>. El <span style="color:#ef4444">FizzBuzz</span><span style="color:#16a34a"> (fis bas)</span> es la primera; hay muchas más.

Con esto cerramos <span style="color:#ef4444">TDD</span><span style="color:#16a34a"> (ti-di-di)</span>.
-->

---
layout: section
---

# 8. Cierre

<!--
⏱️ 64:30–64:40 (10s)

Y llegamos al cierre. Vamos a recoger en una <span style="color:#ef4444">slide</span><span style="color:#16a34a"> (eslaid)</span> todo lo que hemos recorrido.
-->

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

<!--
⏱️ 64:40–66:30 (110s) · 4 clics, uno por idea

Resumen de lo que nos llevamos. Cuatro ideas, una por cada bloque grande.

[clic] Deuda técnica: todo código la genera, y se paga con <span style="color:#ef4444">refactoring</span><span style="color:#16a34a"> (rifáctoring)</span>. Mejor prevenirla con las reglas del diseño simple que pagar intereses después. No toda la deuda es mala; la peligrosa es la imprudente.

[clic] <span style="color:#ef4444">Clean Code</span><span style="color:#16a34a"> (clin coud)</span>: nombres expresivos, funciones pequeñas que hacen una sola cosa, <span style="color:#ef4444">DRY</span><span style="color:#16a34a"> (drai)</span>, y comentarios solo para el "por qué", no para el "qué". Código que se escribe pensando en quien lo va a leer.

[clic] <span style="color:#ef4444">SOLID</span><span style="color:#16a34a"> (sólid)</span>: cinco principios para que el sistema tolere el cambio. Y recuerden: no son reglas sagradas, son herramientas de diseño. Una brújula, no unas esposas.

[clic] <span style="color:#ef4444">Testing</span><span style="color:#16a34a"> (téstin)</span> y <span style="color:#ef4444">TDD</span><span style="color:#16a34a"> (ti-di-di)</span>: los <span style="color:#ef4444">tests</span><span style="color:#16a34a"> (tests)</span> no son el objetivo en sí mismos. Son la red de seguridad que te permite refactorizar y evolucionar el código con confianza en vez de con miedo.

Y si tuviera que destilar las ochenta mil palabras en una sola frase, sería esta: todo esto existe para una cosa, que tu código tolere el cambio. Porque el cambio es la única certeza que tenemos en el <span style="color:#ef4444">software</span><span style="color:#16a34a"> (sóftuer)</span>.
-->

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

<!--
⏱️ 66:30–80:00 (recursos ~1 min)

Y para terminar, si algo de hoy les ha picado la curiosidad, aquí tienen por dónde seguir.

La fuente principal de esta charla: el libro "<span style="color:#ef4444">Clean Code</span><span style="color:#16a34a"> (clin coud)</span>, <span style="color:#ef4444">SOLID</span><span style="color:#16a34a"> (sólid)</span> y <span style="color:#ef4444">Testing</span><span style="color:#16a34a"> (téstin)</span> aplicado a <span style="color:#ef4444">JavaScript</span><span style="color:#16a34a"> (yávascript)</span>" de Miguel Ángel Gómez, de <span style="color:#ef4444">Software Crafters</span><span style="color:#16a34a"> (sóftuer créfters)</span>. Muy práctico y con todos los ejemplos en <span style="color:#ef4444">JavaScript</span><span style="color:#16a34a"> (yávascript)</span> y <span style="color:#ef4444">TypeScript</span><span style="color:#16a34a"> (táipscript)</span>.

De ahí, a los clásicos: "<span style="color:#ef4444">Clean Code</span><span style="color:#16a34a"> (clin coud)</span>" de <span style="color:#ef4444">Robert C. Martin</span><span style="color:#16a34a"> (róbert si mártin)</span>, "<span style="color:#ef4444">Refactoring</span><span style="color:#16a34a"> (rifáctoring)</span>" de <span style="color:#ef4444">Martin Fowler</span><span style="color:#16a34a"> (mártin fáuler)</span> —imprescindible para aprender a pagar deuda con seguridad— y "<span style="color:#ef4444">Test Driven Development: By Example</span><span style="color:#16a34a"> (test dríven divélopment bái egsámpol)</span>" de <span style="color:#ef4444">Kent Beck</span><span style="color:#16a34a"> (kent bek)</span>, donde el propio <span style="color:#ef4444">Beck</span><span style="color:#16a34a"> (bek)</span> te lleva de la mano por el ciclo que acabamos de practicar. Y <span style="color:#ef4444">kata-log.rocks</span><span style="color:#16a34a"> (kátalog roks)</span> para no parar de entrenar.

Una última idea para el camino: nada de esto se aprende leyendo, se aprende practicando. Elijan una sola cosa de hoy —la que quieran— y aplíquenla en su próximo <span style="color:#ef4444">pull request</span><span style="color:#16a34a"> (pul riquést)</span>. Con una basta para empezar.

Muchas gracias por el tiempo y la atención.
-->


