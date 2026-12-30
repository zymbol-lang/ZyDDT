# Hallazgos — `zyjs` (motor del navegador)

> Un hallazgo entra aquí cuando el runner nombra a `zyjs` como el motor que
> incumple. La regla y el formato están en [`INDICE.md`](INDICE.md).

| | | |
|---|---|---|
| [`ZYJS-001`](#zyjs-001--el-parser-se-traga-cualquier-token-que-no-reconoce-y-lo-convierte-en-_) | **corregido 2026-08-30** | el parser se tragaba cualquier token que no reconocía |
| [`ZYJS-002`](#zyjs-002--los-diagnósticos-del-lexer-llegan-sin-línea-y-la-guía-va-entre-paréntesis) | **corregido 2026-08-30** | los diagnósticos del lexer llegaban sin línea |
| [`ZYJS-003`](#zyjs-003--un-rangeerror-de-javascript-llega-al-usuario-como-diagnóstico) | **corregido 2026-08-30** | un `RangeError` de JavaScript llegaba como diagnóstico |
| [`ZYJS-004`](#zyjs-004--el-aviso-de-ejecución-sale-por-stdout-mezclado-con-la-salida-del-programa) | **corregido 2026-08-30** | el aviso de ejecución salía por stdout — 70 celdas |
| [`ZYJS-005`](#zyjs-005---y--sobre-no-booleanos-ni-avisan-ni-rechazan) | **corregido 2026-08-30** | `&&`/`\|\|` sobre no booleanos: ni avisaba ni rechazaba — 34 celdas |
| [`ZYJS-006`](#zyjs-006--el-diagnóstico-enseña-el-javascript-de-debajo-object-object-undefined-y-un-diccionario-llamado-tuple) | **corregido 2026-08-30** | `[object Object]` y `undefined` dentro del diagnóstico — 54 celdas |
| [`ZYJS-007`](#zyjs-007--un-identificador-no-continúa-con-un-dígito-que-no-sea-ascii) | **corregido 2026-08-30** | un identificador no continuaba con un dígito no ASCII |
| ~~`ZYJS-008`~~ | **reencaminado 2026-08-30** | no era de `zyjs`: los dos motores Rust eran los ciegos → [`GLB-001`](GLOBAL.md) |
| [`ZYJS-009`](#zyjs-009--una-llamada-cualificada-dentro-de-un-módulo-usaba-los-alias-del-llamante) | **corregido 2026-08-30** | `alias::f()` dentro de un módulo resolvía con la tabla del llamante |
| [`ZYJS-010`](#zyjs-010--una-función-de-módulo-corría-en-el-alcance-del-llamante) | **corregido 2026-08-30** | el estado del módulo se copiaba, y el llamante tapaba a sus funciones |
| [`ZYJS-011`](#zyjs-011--el-acumulador-yuxtapuesto-tiraba-el-resto-de-la-concatenación) | **corregido 2026-08-30** | `s = °s "x"` devolvía sólo `°s` |
| [`ZYJS-012`](#zyjs-012--la-escritura-profunda-se-queda-en-dos-pasos-cij-k~-v-no-parsea) | **corregido 2026-09-07** | `c[i>j>k]$~ v` no parsea; la LECTURA de tres pasos sí |
| [`ZYJS-013`](#zyjs-013--los-pasos-del-navegador-no-cuentan-como-uso-de-una-variable) | **corregido 2026-09-07** | `m[i>j]` avisa `unused variable 'i'` |
| [`ZYJS-014`](#zyjs-014---es-on-en-el-motor-del-navegador) | **corregido 2026-10-10** | `$+` era O(n²) |
| [`ZYJS-015`](#zyjs-015--outer-se-aceptaba-y-se-ejecutaba-como-outer) | **corregido 2026-09-13** | `@!outer` se aceptaba como `@:outer!` |
| [`ZYJS-016`](#zyjs-016--elementos-argumentos-y-llamadas-de--se-evalúan-a-la-vez-y-sus-efectos-se-entrelazan) | **corregido 2026-09-14** | elementos, argumentos y llamadas de `$>` se evalúan a la vez: `12a a 12b b` |
| [`ZYJS-017`](#zyjs-017--un--dentro-de--n--termina-el-programa-en-silencio) | **corregido 2026-09-14** | un `@>` dentro de `@ N` termina el programa, con estado 0 |
| [`ZYJS-018`](#zyjs-018--el-analizador-no-cuenta-como-uso-lo-escrito-en-los-límites-de-un-corte-ni-en-un-) | **corregido 2026-09-14** | `a$[n..2]` y `"" $++ m` avisan `unused variable` |
| [`ZYJS-019`](#zyjs-019--termwidth-rechaza-con-otro-texto) | **corregido 2026-09-15** | `term::width` con un número rechazaba con otro texto |
| [`ZYJS-020`](#zyjs-020--el-lexer-acepta-siete-formas-que-los-dos-rust-rechazan) | **corregido 2026-09-15** | el lexer aceptaba 7 formas que los Rust rechazan, y otras 5 las rechazaba el parser con otro mensaje |
| [`ZYJS-021`](#zyjs-021--los-errores-de-sintaxis-de-los-operadores--nombran-tokens-y-dos-dicen-object-object) | **corregido 2026-09-15** | los errores de sintaxis de `$` nombraban tokens internos, y dos decían `[object Object]` |
| [`ZYJS-022`](#zyjs-022--un-módulo-importado-con-el-bloque-de-exportación-mal-escrito-se-carga-sin-error) | **corregido 2026-09-15** | un módulo importado con el bloque de exportación mal escrito se cargaba sin error |
| ~~`ZYJS-060`~~ | **reencaminado 2026-10-11** | no era sólo de `zyjs`: `\ nombre` sobre el estado de un módulo, tres motores y tres respuestas → [`GLB-120`](GLOBAL.md) |
| [`ZYJS-072`](#zyjs-072--la-cuenta-de-decimales-de-un-operador-de-formato-solo-admite-cifras-ascii) | **corregido 2026-10-29** | `#.२\|x\|`, `#!२\|x\|`, `#,.२\|x\|` y `#^.२\|x\|` se rechazaban; los dos Rust los aceptan |
| [`ZYJS-073`](#zyjs-073--los-textos-se-comparaban-por-unidad-utf-16-y-no-por-punto-de-código) | **corregido 2026-11-22** | `"😀" < "～"` daba `#1`; los otros tres, `#0` |
| [`ZYJS-074`](#zyjs-074--en-el-navegador-tab-retroceso-y-ctrlletra-no-llegaban-como-en-un-terminal-y-un-shift-suelto-era-una-tecla) | **corregido 2026-11-22** | Tab y Retroceso llegaban como `'\0'`, Ctrl+S como `s`; un Shift suelto entraba en la cola |
| [`ZYJS-075`](#zyjs-075--twidth-suma-las-columnas-de-cada-punto-de-código-de-un-clúster) | **corregido** | ~~`t::width` de una familia con ZWJ da 6, de un tono de piel 4, de jamo 4 y de CR LF 0; los motores Rust, 2 2 2 1~~ |
| [`ZYJS-076`](#zyjs-076--escribir-un-byte-en-su-sitio-copia-el-texto-entero) | **corregido 2026-11-25** | ~~`b[i]$~ v` sobre un String copia el texto entero por cada byte~~: 16 000 bytes, de 4,8 s y 5,8 s a lineal; en `zymbol_vm.js`, leer `b[i]` también recorría el texto |
| [`ZYJS-077`](#zyjs-077--concatenar-en-un-bucle-copiaba-el-texto-entero) | **corregido 2026-11-25** | `s = s x` en un bucle copiaba el texto entero en cada vuelta: 200 000 vueltas, 9,3 s |

**Ninguno abierto.** `ZYJS-075` se corrigió el 2026-12-07; se encontró el 2026-11-23. `ZYJS-076` y `ZYJS-077` se abrieron y se corrigieron el 2026-11-25. `ZYJS-074` y `ZYJS-073` se abrieron y se corrigieron el 2026-11-22. `ZYJS-072` se abrió y se corrigió el 2026-10-29. `ZYJS-068` se abrió y se corrigió el 2026-10-19. Esta línea dijo «cinco abiertos» hasta el 2026-10-10, con los cinco corregidos — cuatro desde el 2026-09-15. La tabla no es la lista entera ni el estado vivo: el estado de cada ficha es su línea **Estado**, y `./bin/zyddt findings` lo calcula de ahí — y desde el 2026-10-10 pone en rojo (`STALE SUMMARY`) la fila o la frase de aquí arriba que contradiga a su ficha. `ZYJS-016`, `ZYJS-017` y `ZYJS-018` salieron el 2026-09-14 de ejes declarados para la VM (`error-flow`) y de los que se escribieron para medir lo que esos encontraron, y se corrigieron ese día.

---

## ZYJS-001 — El parser se traga cualquier token que no reconoce y lo convierte en `##_`

**Estado:** **corregido 2026-08-30**
**Encontrado por:** `refusal/assign-no-rhs`, celda del eje `axes/refusal.toml`
**Familia:** `DM-06` (cerrada el 2026-08-18), misma causa de fondo en otro sitio

### Qué se observa

```zymbol
x = =
```

| motor | veredicto | qué dice |
|---|---|---|
| `zytw` | `error/static` | `error: expected expression, found Assign` |
| `zyvm` | `error/static` | `error: expected expression, found Assign` |
| `zyjs` | **`warn`** | `warning: unused variable 'x'` — y el programa corre entero |

El eje exige `expect = "error"`. `zyjs` es el único que no lo alcanza.

### Causa

`web/src/zymbol/zymbol.js:2548`, las dos últimas líneas de `parsePrimary`:

```js
    this.adv();
    return { type: 'Literal', kind: 'unit' };
```

Es un cajón de sastre: **todo token que ninguna de las ramas anteriores reconoce
se consume y se devuelve como literal Unit**. `x = =` no falla porque el `=`
sobrante se convierte en `##_`, la asignación queda bien formada, y lo único que
queda es que `x` no se usa.

No hace falta para el literal `##_`, que tiene su propia rama explícita
**35 líneas más arriba**, en `zymbol.js:2420`:

```js
    if (t.type === 'UNIT')  { this.adv(); return { type: 'Literal', kind: 'unit' }; }
```

Así que el cajón no construye nada: sólo se traga.

### Alcance

No es del lado derecho de una asignación. Es de **cualquier posición de
expresión**. Seis sondas, `zymbol 0.0.9`, todas rechazadas por los dos motores
Rust y todas aceptadas por `zyjs`:

| programa | `zytw` / `zyvm` | `zyjs` |
|---|---|---|
| `x = =` | `expected expression, found Assign` | corre, avisa de `x` |
| `x = ,` | `expected expression, found Comma` | corre, avisa de `x` |
| `x = )` | `expected expression, found RParen` | corre, avisa de `x` |
| `x = ]` | `expected expression, found RBracket` | corre, avisa de `x` |
| `x = }` | `expected expression, found RBrace` | corre, avisa de `x` |
| `x = 1 + =` | `expected expression, found Assign` | corre, avisa de `x` |

Y en posición de salida el programa **imprime y sigue**:

```zymbol
>> (= ) ¶
>> "sigue" ¶
```

`zyjs` escribe una línea en blanco y luego `sigue`, y sale con 0. Los dos motores
Rust lo rechazan.

Esto es, muy probablemente, el mecanismo de fondo de toda la familia
*«el motor del navegador acepta una gramática más amplia que los otros dos»*.
`DM-06` se cerró estrechando `parseOutput` de `parseExpr` a `parseAdditive`, que
era correcto para aquel sitio y **no toca esta causa**: el estrechamiento decide
qué gramática se invoca, y el cajón está por debajo, en el fondo de
`parsePrimary`.

### Arreglo, y el riesgo que se cumplió

Las dos líneas se sustituyeron por el rechazo que el resto del fichero ya lanza,
nombrando el token **como lo nombra el parser de Rust** (`Assign`, `Comma`,
`RParen`), a través de una tabla `Parser.RUST_TOKEN_NAME`. Sin ella el mensaje
habría dicho `ASSIGN` y la celda habría quedado en rojo de redacción.

**Dirección: estrechar `zyjs`**, la misma que `DM-06`: los dos motores Rust
comparten el parser, así que ampliar los otros dos sería cambiar el lenguaje, y
el lenguaje ya decidió que esto es un error.

⚠ El riesgo que la ficha anunciaba **se cumplió**, y merece leerse porque es el
argumento de por qué se anunciaba. Al quitar el cajón, **18 ficheros del corpus**
se pusieron en rojo de golpe. Todos eran lo mismo:

```zymbol
>> "Test 1: 5 |> (x -> x * 2)(_) = " >> result1 ¶
```

`>> a >> b ¶` en una línea son **dos** sentencias de salida, y los dos motores
Rust cortan en el segundo `>>` (`parse_output`, `io.rs`). `zyjs` no tenía esa
regla y acertaba **por accidente**: el segundo `>>` caía en el cajón, volvía
como literal Unit, y Unit se imprime como nada.

Es decir: el cajón no sólo aceptaba programas malos, también *simulaba* una
regla que el motor no tenía. Quitarlo obligó a implementarla —
`Parser.OUTPUT_END`, el mismo conjunto de terminadores que `parse_output` — y
eso es una mejora que nadie habría pedido, porque nada estaba en rojo.

### Qué lo sujeta

`refusal/assign-no-rhs`, más **las otras cinco formas de la tabla de alcance**,
que ahora son celdas del mismo eje (`expression-is-a-comma`,
`-a-close-paren`, `-a-close-bracket`, `-a-close-brace`,
`operand-missing-after-plus`, `output-is-nothing-at-all`): una causa raíz con
seis síntomas y una sola celda es una causa que vuelve por cualquiera de los
otros cinco.

Y la salida encadenada, que nada sujetaba, es la chincheta
[`ZYJS-001_chained_output.zy`](../cases/pin/ZYJS-001_chained_output.zy). No es un
fichero de corpus a propósito: los que la ejercitan van de lambdas y de tuberías
y sólo *imprimen* así, de modo que una regresión aquí se diagnosticaría como un
fallo de lambdas.

---

## ZYJS-002 — Los diagnósticos del lexer llegan sin línea, y la guía va entre paréntesis

**Estado:** **corregido 2026-08-30**
**Encontrado por:** `arithmetic/int-literal-out-of-range`, y sujeto por
`diagnostic/location-on-a-lexer-error` y `diagnostic/guidance-spelling`
**Familia:** ninguna. Salió al corregir un oráculo tramposo, no buscándolo

### Qué se observa

```zymbol
x = 1
y = 9007199254740992
```

| motor | qué escribe |
|---|---|
| `zytw` / `zyvm` | `error: integer literal out of range: '9007199254740992'`<br>` --> fichero:2:5`<br>` = help: integers range from -9007199254740991 to 9007199254740991 (±2⁵³−1)` |
| `zyjs` | `error: integer literal out of range: '9007199254740992' (integers range from -9007199254740991 to 9007199254740991)` |

Son **dos diferencias**, y conviene no mezclarlas:

**a) No dice dónde.** Ni línea ni columna. Comprobado con el literal en la línea
1 y en la línea 2: en los dos casos, nada. Un diagnóstico sin posición es un
diagnóstico que el editor no puede señalar, y el playground lee `d.line` como
campo — así que ahí tampoco hay a dónde saltar.

**b) La guía va dentro del mensaje.** `= help:` es la grafía que acordó toda la
cadena de herramientas, y el `=` no es adorno: es lo que permite separar la guía
del mensaje. Metida entre paréntesis no la separa nada.

### Causa

El diagnóstico no lleva campo `line`, y `web/tests/run_one.mjs` escribe la
posición sólo `if (d.line != null)`. Es decir: **el arnés está bien y el motor no
le da el dato**. Falta localizar el punto exacto de `zymbol.js` donde se
construye el diagnóstico del lexer.

### Alcance

Sin acotar. Se sabe que afecta al menos a `integer literal out of range`, en
cualquier línea. Queda por medir si es de **todos** los diagnósticos del lexer o
sólo de algunos — es la primera medida que hay que hacer si se decide arreglar.

### Arreglo, en el orden que la ficha pedía

Los dos cambios, juntos y en un commit, que es la lección de `DM-07`: hacer (1)
sin (2) deja cada diagnóstico con dos diferencias a la vez.

**1. La posición.** `ZyStaticError` tenía el constructor `constructor(msg)` y
**tres sitios ya le estaban pasando una línea** que se tiraba a la basura. Ahora
la guarda en `zyLine`, que es de donde `checkSource` la lee — igual que hace
`ZyError`. Los dos sitios del lexer que no la pasaban ahora la pasan.

**2. La grafía.** La guía es un **campo**, `help`, nunca texto pegado al
mensaje. No es un detalle: `zyquality/messages/` lee el *código fuente* de los
dos motores y compara la prosa, así que una guía concatenada al mensaje se ve
como una cadena aquí contra un mensaje más un `.with_help(…)` allí — una
diferencia que no lo es. El campo llega hasta `formatDiagnostic`, en el
playground y en `run_one.mjs`, que lo pintan como `  = help: …`.

Se le dio el mismo tratamiento a `undefined variable` (a la que le faltaba la
guía entera: `variables must be defined before use`), a `!=` y al rechazo de la
gramática de `>>`, que llevaban la guía metida en el mensaje.

Y una cosa que sólo se ve leyendo el inventario: `integers range from …` está
escrita **con los dos números literales**, en una constante, porque así la
escribe `zymbol_common::num::ZY_INT_RANGE_HELP`. Construida con `${ZY_INT_MIN}`
normaliza a `from § to §` y el inventario la cuenta como un mensaje distinto.

### Qué lo sujeta

`diagnostic/location-on-a-lexer-error` (el literal en la línea **2** a propósito:
una celda cuyo error está en la línea 1 no distingue «dice la línea» de «dice 1
siempre») y `diagnostic/guidance-spelling`.

---

## ZYJS-003 — Un `RangeError` de JavaScript llega al usuario como diagnóstico

**Estado:** **corregido 2026-08-30**
**Encontrado por:** sondeo alrededor de `ZYJS-002`; sujeto por
`diagnostic/base-prefix-with-no-digits`

### Qué se observa

| programa | `zytw` / `zyvm` | `zyjs` |
|---|---|---|
| `>> 0xZZ ¶` | `error: expected hexadecimal digits after base prefix` | `error: Invalid code point NaN` |
| `>> 0b22 ¶` | `error: expected binary digits after base prefix` | `error: Invalid code point NaN` |
| `>> 0o99 ¶` | `error: expected octal digits after base prefix` | `error: Invalid code point NaN` |
| `>> 0dAA ¶` | `error: expected decimal digits after base prefix` | `error: Invalid code point NaN` |
| `>> 0x ¶` | `error: expected hexadecimal digits after base prefix` | `error: Invalid code point NaN` |

`Invalid code point NaN` no es un mensaje del lenguaje. Es el texto de una
excepción de JavaScript, y no le dice nada a quien escribe Zymbol.

### Causa

`web/src/zymbol/zymbol.js:721-751`, las cuatro ramas de prefijo de base, con el
mismo defecto cada una:

```js
let hex = '';
while (/[0-9a-fA-F]/.test(this.ch())) hex += this.consume();
toks.push({ type: 'CHAR', value: String.fromCodePoint(parseInt(hex, 16)), … });
```

El `while` puede no casar ni una vez. Entonces `hex` es `''`, `parseInt('', 16)`
es `NaN`, y `String.fromCodePoint(NaN)` lanza `RangeError: Invalid code point
NaN`. Las cuatro ramas —`0x`, `0b`, `0o`, `0d`— están escritas igual y fallan
igual.

### Alcance

Las cuatro, confirmadas. También con el prefijo solo (`0x` sin nada detrás), que
es el caso que más fácil se escribe por accidente.

### Arreglo

Una guarda por rama, antes de convertir, con el nombre de la base en el mensaje:

```js
if (!hex) throw new ZyStaticError(`expected ${'hexadecimal'} digits after base prefix`, this.line);
```

La plantilla no es un capricho. `literals.rs` lo construye como
`format!("expected {} digits after base prefix", base_name)` — **un** mensaje con
un hueco — así que cuatro literales sueltos aquí serían cuatro mensajes que el
inventario ve como cuatro diferencias frente a uno. Escrito así, los dos lados
normalizan a la misma línea.

Se hizo **después** de `ZYJS-002`, para que naciera con línea y no hubiera que
tocarlo dos veces.

### Qué lo sujeta

`diagnostic/base-prefix-with-no-digits` para `0x`, y —en el mismo commit, como
la ficha pedía— `binary-prefix-with-no-digits`, `octal-…`, `decimal-…` y
`bare-prefix-with-nothing-after-it`, que es el prefijo solo al final de la
expresión: el más fácil de escribir por accidente y aquel donde el `while` no
tiene ninguna posibilidad de casar.

---

## ZYJS-004 — El aviso de ejecución sale por stdout, mezclado con la salida del programa

**Estado:** **corregido 2026-08-30**
**Encontrado por:** eje `operator`, 70 de 252 celdas
**Familia:** canal, no redacción. El texto del aviso es el correcto; va al sitio
equivocado.

### Qué se observa

```zymbol
>> ("a" - 7) ¶
```

```console
$ node web/tests/run_one.mjs cell.zy 2>/dev/null      # solo stdout
warning: arithmetic operation on non-numeric type: String

$ node web/tests/run_one.mjs cell.zy >/dev/null       # solo stderr
Runtime error: arithmetic requires numeric operands: String("a"), Int(7)
```

En `zytw` y `zyvm` ese aviso va a stderr, junto al error. En `zyjs` va **a la
salida del programa**.

### Por qué no es el harness

`web/tests/run_one.mjs` sí separa los canales, y lo hace a propósito y con el
comentario puesto (líneas 149-151 y 163-166): los diagnósticos **estáticos** se
escriben a `process.stderr`, y el motor recibe un `onError` precisamente para que
los de ejecución no acaben «in the middle of the program's output».

El aviso de ejecución no usa ese `onError`: sale por `onOutput`, que es el canal
de `>>`. El harness lo entrega donde el motor lo puso.

### Por qué importa

Un programa correcto que provoque un aviso **imprime el aviso como si fuera su
salida**. En el playground los dos canales caen en el mismo panel y no se nota;
por tubería, un `zyjs … | wc -l` cuenta una línea de más, y cualquier consumidor
de la salida recibe texto que el programa no escribió.

Es además el motivo por el que el eje `operator` tiene 70 celdas rojas de una
sola causa: la comparación de stdout, que es la que un gate hace primero, ve una
diferencia en todas ellas.

### El reparto de las 70 celdas

Los cinco operadores aritméticos (`-`, `*`, `/`, `%`, `^`) contra todo par que
tenga un operando no numérico. `+` no está: tiene su propio camino, que rechaza
antes de avisar.

### Arreglo — el aviso no cambia de canal, cambia de momento

La tentación era pasarlo de `onOutput` a `onError` y ya. Habría sido un parche:
en los dos motores Rust ese aviso **no es de ejecución**, lo emite el analizador
semántico (`type_check.rs`), antes de correr nada, con su span.

Así que se movió al mismo sitio: `Checker.warnBinaryOperandType`, invocado desde
el caso `BinOp` de `checkExpr`. Eso arregla tres cosas de una vez —el canal, la
posición y la ausencia de la comprobación en `&&` ([`ZYJS-005`](#zyjs-005---y--sobre-no-booleanos-ni-avisan-ni-rechazan))—
porque pasa a ser un diagnóstico estático como cualquier otro.

Sólo el operando **izquierdo**, y sólo para `- * / % ^` y `&& ||`, que es lo que
`type_check.rs` hace: `+` calla y las comparaciones también.

Para que el aviso nombrara el tipo igual que Rust hizo falta
`Checker.operandTypeName`, que deletrea `[Int]`, `(Int, Int)`, `(x: Int)` y
`Unit` como `ZymbolType::name()`. Es una función aparte y no una ampliación de
`staticKind` a propósito: `staticKind` alimenta las comprobaciones de arrays y
de `$+`, y enseñarle qué es una tupla cambiaría lo que aquéllas deciden.

Y el nodo `BinOp` **no tenía campo `line`** — se lo dio `parseBinLeft`, del
primer token del operando izquierdo. Sin eso el aviso salía sin posición y las
68 celdas seguían en rojo por la misma razón que `ZYJS-002`, una capa más arriba.

### Qué lo sujeta

Las 70 celdas del eje. No hace falta chincheta: la pregunta es un punto de una
matriz declarada, no un hallazgo con nombre.

---

## ZYJS-005 — `&&` y `||` sobre no booleanos: ni avisan ni rechazan

**Estado:** **corregido 2026-08-30**
**Encontrado por:** eje `operator`, 34 de 252 celdas
**Relacionado:** [`ZYVM-001`](zyvm.md) — la misma forma, tres respuestas distintas

### Qué se observa

```zymbol
>> (7 && 3) ¶
```

| motor | aviso | resultado |
|---|---|---|
| `zytw` | `logical operation on non-boolean type: Int` | **rechaza**: `logical AND requires boolean operands, got Int(7)` |
| `zyvm` | el mismo aviso | imprime `#1` |
| `zyjs` | **ninguno** | imprime `#1` |

Tres motores, tres comportamientos. `zyjs` es el único que no dice nada: el
analizador estático de los dos motores Rust emite el aviso, y el de `zyjs` no
tiene esa comprobación.

### Por qué se separa de `ZYVM-001`

Porque el arreglo es distinto y el culpable también. Si decides que la respuesta
correcta es *truthiness*, `ZYVM-001` se cierra y **esto sigue abierto**: seguiría
faltando el aviso. Si decides que es un error, hay que añadir las dos cosas.

Los 17 pares son todos los que el eje declara excepto `bool-bool`.

### Veredicto y arreglo

**Error en los tres**, la misma decisión que cerró [`ZYVM-001`](zyvm.md): no hay
truthiness en Zymbol. `zyjs` gana las dos cosas que le faltaban:

- el **aviso**, ahora estático, desde `warnBinaryOperandType` (ver
  [`ZYJS-004`](#zyjs-004--el-aviso-de-ejecución-sale-por-stdout-mezclado-con-la-salida-del-programa));
- el **rechazo**, en el caso `BinOp` de `eval`, con el mensaje del tree-walker.

El cortocircuito se mantiene y se comprueba en el orden correcto: el operando
izquierdo primero, y el derecho ni se evalúa ni se comprueba si no se alcanza —
`#0 && f()` sigue sin llamar a `f()`.

La misma regla se llevó a los unarios, donde nadie había mirado: `-"a"` contestaba
`NaN` y `!7` contestaba `#0`. Eso lo encontró la chincheta de
[`ZYVM-002`](zyvm.md) al ejecutarse contra los tres motores, no una lectura.

### Qué lo sujeta

Las 34 celdas, más las chinchetas
[`ZYVM-001_logical_short_circuit.zy`](../cases/pin/ZYVM-001_logical_short_circuit.zy)
y [`ZYVM-001_logical_falsy_left.zy`](../cases/pin/ZYVM-001_logical_falsy_left.zy).

---

## ZYJS-006 — El diagnóstico enseña el JavaScript de debajo: `[object Object]`, `undefined`, y un diccionario llamado `Tuple`

**Estado:** **corregido 2026-08-30**
**Encontrado por:** eje `operator`, 54 de 252 celdas
**Familia:** `ZYJS-003` — la excepción del anfitrión llegando al usuario. Allí
era un `RangeError`; aquí es la interpolación por defecto de un objeto.

### Qué se observa

Tres síntomas, un origen: el mensaje se compone con el valor JavaScript en bruto
en vez de con la representación del lenguaje.

```zymbol
>> ((1, 2) / (3, 4)) ¶
```
```text
Runtime error: arithmetic requires numeric operands:
  tuple([object Object],[object Object]), tuple([object Object],[object Object])
```

```zymbol
>> (##_ < ##_) ¶
```
```text
Runtime error: cannot compare unit undefined with unit undefined using operator 'Lt'
```

```zymbol
>> (#(x: 1) / #(y: 2)) ¶
```
```text
warning: arithmetic operation on non-numeric type: Tuple
Runtime error: arithmetic requires numeric operands: tuple([object Object]), tuple([object Object])
```

El tercero tiene un segundo defecto encima: **un diccionario descrito como
`Tuple`**. No es un fallo de parseo —`(#(x: 1))#?` contesta `##(` en los tres
motores, y las 48 celdas del eje `type-symbol` concuerdan—, es que la rama del
mensaje trata las dos colecciones como una.

Para comparar, lo que dice `zytw` de esa misma línea:

```text
warning: arithmetic operation on non-numeric type: (x: Int)
Runtime error: / requires numeric operands — use $/ to split strings
```

### Alcance

54 celdas: todo par con una tupla, un diccionario o un `##_` dentro de un
operador que rechaza. Es la cota inferior — el eje sólo cruza un valor por
especie, y el defecto es de la interpolación, no del valor.

### Arreglo — cerrado por construcción, no por reparación

No se arregló la interpolación: **se quitó el valor del mensaje**. Es la decisión
de [`GLOBAL-001`](GLOBAL.md) —*un diagnóstico nombra tipos, no valores*— llevada
a toda la familia aritmética y lógica en los tres motores.

Si el mensaje no interpola un valor, ningún `[object Object]` ni ningún
`undefined` puede aparecer en él. El defecto no queda arreglado en un sitio:
queda sin sitio donde ocurrir.

El segundo defecto —**el diccionario descrito como `Tuple`**— sí se arregló, y en
los tres motores, porque los tres lo tenían: el `type_name` de la VM y el
`value_type` del tree-walker también decían `Tuple` para un `#(x: 1)`. Ahora
dicen `Dict`, que es el vocabulario que el propio código ya usaba
(`RequireDict`, `ModuleConst::Dict`, `GlobalInit::Dict`).

### Qué lo sujeta

Las 54 celdas del eje.


---

## ZYJS-007 — Un identificador no continúa con un dígito que no sea ASCII

**Estado:** **corregido 2026-08-30**
**Encontrado por:** la validación contra las aplicaciones LDV, no por el corpus
**Familia:** [`ZYJS-001`](#zyjs-001--el-parser-se-traga-cualquier-token-que-no-reconoce-y-lo-convierte-en-_) — el cajón lo estaba tapando

### Qué se observa

```zymbol
क२ = 5
>> क२ ¶
```

| motor | qué hace |
|---|---|
| `zytw` / `zyvm` | `5` |
| `zyjs` (antes) | corría con un **parseo equivocado** y avisaba `this statement does nothing: 'क' is read and discarded` |
| `zyjs` (al cerrar `ZYJS-001`) | `error: expected expression, found Assign` |

### Causa

`readIdent` continuaba con la clase `[\p{L}\p{M}\p{So}\p{Co}0-9_]` — dígitos
**ASCII y sólo ASCII**. El lexer de Rust continúa con
`is_ident_continue`, que es `is_alphanumeric() || '_'`, y `२`.is_alphanumeric()
es cierto: `\p{N}` entero, no `0-9`.

Así que `कार्यस्थितिः२ = …` daba tres tokens —IDENT, NUMBER, ASSIGN— donde el
lenguaje tiene un nombre. Cinco sitios del fichero llevaban la misma clase; los
cinco corregidos a `[\p{L}\p{M}\p{N}\p{So}\p{Co}_]`.

El **inicio** no cambia: un dígito de cualquiera de las 69 escrituras empieza un
número, nunca un nombre, que es lo que hace Rust (`is_ident_start` exige
`digit_value(ch).is_none()`).

### Por qué nadie lo había visto

Dos capas de silencio, una encima de la otra:

1. **El cajón de `ZYJS-001`** se tragaba el `=` sobrante, así que el programa no
   fallaba: quedaba una sentencia que no hacía nada y un aviso que decía
   exactamente eso, en un fichero de 400 líneas en sánscrito.
2. **El corpus no nombra variables así.** Ningún fichero de `zyquality/corpus/`
   escribe un identificador acabado en dígito devanagari. Lo hace **Chaturanga**,
   que está escrito en sánscrito, y las aplicaciones LDV son justo lo que el
   corpus no puede ser: programas que alguien escribió para usarlos.

Es el argumento de `LDV.md` § 1 en una línea: el corpus verifica lo que ya
existe; una aplicación completa es lo que encuentra lo que nadie había escrito.

### Qué lo sujeta

[`ZYJS-007_ident_unicode_digit.zy`](../cases/pin/ZYJS-007_ident_unicode_digit.zy),
con una escritura por familia —devanagari, árabe-índico, dígitos anchos, ASCII—
porque la regla es sobre la categoría Unicode y no sobre el devanagari.

---

## ZYJS-008 — **Reencaminado.** No era de `zyjs`

**Estado:** **reencaminado el 2026-08-30 a [`GLB-001`](GLOBAL.md)**

Se archivó aquí el 2026-08-30 leyendo el síntoma —`zyjs` rechaza un fichero que
los dos motores Rust aceptan— y la lectura era la equivocada. Medido, el que
tenía razón era `zyjs`: el error existía de verdad en el programa, y lo que
fallaba era que **el analizador semántico de Rust no descendía al operando de un
operador `$`**, así que no lo veía.

Culpable la pareja Rust, que comparten analizador → `GLOBAL.md` por
[`INDICE.md`](INDICE.md) § 3. La ficha vive allí como
[`GLB-001`](GLOBAL.md#glb-001--el-analizador-no-mira-dentro-del-operando-de-un-operador-).

**La entrada se queda aquí en vez de borrarse**, porque el error de
encaminamiento es la parte que enseña algo: `INDICE.md` § 1 dice que el motor lo
nombra el runner y no una lectura, y aquí no hubo runner —lo produjo mirar una
aplicación— así que lo nombró una lectura, y se equivocó. Cuando el eje no
puede decidir, *«el que se sale» no es lo mismo que «el que está mal»*.


---

## ZYJS-009 — Una llamada cualificada dentro de un módulo usaba los alias del llamante

**Estado:** **corregido 2026-08-30**
**Encontrado por:** la validación contra las aplicaciones LDV — Chaturanga, al
destrabar [`GLB-001`](GLOBAL.md)
**Gravedad:** es **ámbito dinámico**. Lo que un módulo llama depende de cómo lo
llame quien lo importe.

### Qué se observa

Cuatro ficheros. `medio.zy` importa `uno` como `A`; el programa principal importa
un módulo **distinto**, `dos`, con ese mismo nombre:

```zymbol
// medio.zy
# .medio {
    <# ./uno => A
    #> { usa }
    usa() { <~ A::saluda() }
}
```
```zymbol
// main.zy
<# ./medio => M
<# ./dos => A
>> M::usa() ¶
```

| motor | qué hace |
|---|---|
| `zytw` / `zyvm` | `soy uno` |
| `zyjs` | `Runtime error: module 'A' does not export function 'saluda'` |

Dentro de `usa()`, `A` tiene que ser el `A` de `medio.zy`. `zyjs` usaba el del
llamante.

### Causa

`this.moduleAliases` es **un mapa por intérprete**, y las funciones de un módulo
se ejecutan sobre el intérprete que las llama —`callFunc` no cambia nada—, así
que la búsqueda era dinámica.

Los dos motores Rust no tienen ese problema porque la solución está en el valor:
un valor función lleva **los alias visibles donde se escribió** (`ModuleAliases`,
`interpreter/CLAUDE.md` § Crate Responsibilities) y cada marco los intercambia.

### Arreglo

Lo mismo: el valor función guarda `moduleAliases` al crearse —función con nombre
y lambda— y `callFunc` los intercambia mientras dura la llamada, restaurándolos
en un `finally`. El cuerpo se movió a `_callFuncBody` para que el `try/finally`
no se enrede con los cinco caminos de salida que ya tenía.

### Por qué no lo vio nada

Hace falta que **dos módulos distintos compartan un nombre de alias**, y ningún
fichero del corpus lo hace: un corpus se escribe un fichero cada vez, y la
colisión sólo aparece cuando un programa crece hasta tener módulos que no se
conocen entre sí. Chaturanga la tiene por una razón perfectamente normal:
`मूल/मतिः.zy` importa `आकलनम्` como `आ` y su fichero de pruebas importa `आकृतिः`
con esa misma letra. Dos palabras que empiezan igual.

### Lo que destrabó

No era sólo Chaturanga. Con el arreglo, **la suite entera de Chaturanga pasa
también en `zyjs`** —los tres motores, por primera vez— y con ella la de GO y la
de serpiente. Quedan dos fallos en `zyjs`, los dos **anteriores** y medidos
contra su versión previa: `klingon_galaxy/mIw/Hol.zy` (`'' is not a function`) y
`ZyBank/pruebas/verificación_dígitos.zy` (`FALLOS: 4`). Sin ficha todavía: hace
falta aislarlos antes.

### Qué lo sujeta

[`ZYJS-009_alias_del_modulo.zy`](../cases/pin/ZYJS-009_alias_del_modulo.zy) y su
directorio de apoyo `cases/pin/alias_scope/`.


---

## ZYJS-010 — Una función de módulo corría en el alcance del llamante

**Estado:** **corregido 2026-08-30**
**Encontrado por:** la validación LDV — `klingon_galaxy` y `ZyBank`
**Familia:** [`ZYJS-009`](#zyjs-009--una-llamada-cualificada-dentro-de-un-módulo-usaba-los-alias-del-llamante),
que era la tabla de alias. Esto es el alcance.

### Qué se observa

Dos síntomas, un defecto.

**a) El llamante tapaba a las funciones del módulo.** `klingon_galaxy/mIw/Hol.zy`
nombra un array de idiomas exactamente como la función del módulo que lo
produce —lo normal— y la llamada moría con `'…' is not a function`. El marco de
la función copiaba las variables **del llamante**, así que el array tapaba a la
función.

**b) Lo que escribía una hermana era invisible.** El despachador de idiomas de
`ZyBank` tiene `texto()` llamando a `_asegurar()`, que construye el catálogo;
`texto()` leía después el `#0` con el que el módulo arranca. El marco llevaba
una **copia** del estado, no el estado. Cuatro idiomas más abajo:
`$? not supported on bool`.

### Causa

`callFunc` construía el marco sobre `this.globalEnv` —**el del intérprete que
llama**— porque las funciones de un módulo se ejecutan sobre él. Y copiaba en
ese marco los nombres libres, que para una función de módulo es exactamente lo
que no hay que hacer: el estado de un módulo es mutable y compartido.

### Arreglo

El valor función guarda `homeEnv`, los globales del fichero donde se escribió, y
`callFunc` distingue dos casos:

| la función es | marco | frontera | copia |
|---|---|---|---|
| de **otro** fichero (un módulo) | sobre `homeEnv` | no | ninguna — lee y escribe en vivo |
| de **este** fichero | sobre `homeEnv` (= el propio) | sí | sí, como siempre |

La segunda fila es literal: una función escrita aquí conserva lo que tenía, así
que un `x = …` dentro sigue muriendo con la llamada (ERROR-ZYB-002). La primera
es la semántica de módulo de los dos motores Rust.

⚠ El primer intento hizo lo primero y no lo segundo —copiar desde `homeEnv`— y
puso dos ficheros de `ZyBank` en rojo, porque copiar el estado del módulo es
tan malo como copiar el del llamante. La distinción **propio / de otro fichero**
es lo que hace falta; una sola de las dos mitades no vale.

### Qué lo sujeta

[`ZYJS-010_alcance_del_modulo.zy`](../cases/pin/ZYJS-010_alcance_del_modulo.zy),
que hace las dos preguntas a la vez y nombra una variable local igual que la
función del módulo, a propósito.

---

## ZYJS-011 — El acumulador yuxtapuesto tiraba el resto de la concatenación

**Estado:** **corregido 2026-08-30**
**Encontrado por:** la validación LDV — `ZyBank/pruebas/verificación_dígitos.zy`

### Qué se observa

```zymbol
s = ""
@ _i:1..3 { s = °s "x" }
>> "[" s "]" ¶
```

| motor | respuesta |
|---|---|
| `zytw` / `zyvm` | `[xxx]` |
| `zyjs` | `[]` |

### Causa

La rama del centinela caliente en `ImplicitConcat` devolvía **`items[1]`** —el
`°s`— y tiraba todo lo que viniera detrás. Así que la expresión valía `s`, el
acumulador no crecía nunca, y el bucle producía la cadena vacía.

### Por qué no lo vio nada

El corpus escribe este acumulador con el `°` a la **izquierda** (`°s = s ch`),
que es la forma que da el GUIDE en su ejemplo de cadenas y que toma otra rama.
La forma con `°` a la derecha es la que usa `transliterar()` de `ZyBank`, y sus
cuatro casos de escritura volvían vacíos.

### Qué lo sujeta

[`ZYJS-011_acumulador_yuxtapuesto.zy`](../cases/pin/ZYJS-011_acumulador_yuxtapuesto.zy),
que además ejercita las tres formas que ya funcionaban para que el arreglo no se
las lleve por delante.


---

## ZYJS-012 — La escritura profunda se queda en dos pasos: `c[i>j>k]$~ v` no parsea

**Estado:** **corregido 2026-09-07**
**Encontrado por:** `addressing/write-navigator-deep`, celda de `axes/addressing.toml`
**Clase:** un motor implementa menos que los otros dos

### Qué se observa

```zymbol
c = [[[1,2],[3,4]], [[5,6],[7,8]]]
>> c[1>2>1] ¶          // los tres: 3
c[1>2>1] $~ 0          // zytw y zyvm: escriben.  zyjs: error
>> c ¶
```

```
zytw, zyvm   3
             [[[1, 2], [0, 4]], [[5, 6], [7, 8]]]
zyjs         error: Expected RBRACKET, got '>'
               --> line 3
```

La **lectura** de tres pasos funciona en los tres (`addressing/navigator-3` está
en verde). Es la **escritura** la que se queda en dos: `parseNavContent` acepta
la ruta larga cuando lo que sigue al `]` no es `$~`, y no cuando lo es.

### Por qué importa más de lo que su tamaño sugiere

Es la dirección permisiva al revés, que es la peor para quien escribe en el
playground: el programa funciona en el CLI y **no** en el navegador. Y llega
justo cuando el navegador `>` acaba de quedarse como la **única** forma de bajar
niveles — `arr[i][j]` se cerró el 2026-09-06 —, así que un programa de tres
niveles que antes se podía escribir encadenando ya no tiene alternativa en zyjs.

### Cómo se encontró

No lo encontró un programa: lo encontró declarar el eje. Cero ficheros del
corpus, de las aplicaciones y de los ejemplos escriben a tres pasos, medido el
2026-09-07 — que es exactamente por qué llevaba ahí sin que nadie tropezara.

---

## ZYJS-013 — Los pasos del navegador no cuentan como uso de una variable

**Estado:** **corregido 2026-09-07**
**Encontrado por:** `addressing/navigator-var` y `addressing/navigator-expr`
**Clase:** un motor avisa donde los otros dos callan

### Qué se observa

```zymbol
m = [[1,2,3],[4,5,6]]
i = 1
j = 2
>> m[i>j] ¶
```

```
zytw, zyvm   No errors or warnings
zyjs         warning: unused variable 'i'
             warning: unused variable 'j'
```

`i` y `j` se usan: son los pasos de la ruta. El recorrido de variables de zyjs no
desciende a `spec.path`, así que un nombre que sólo aparece ahí queda contado
como no usado.

### Por qué es un aviso y no un error, y aun así cuenta

Un falso aviso cuesta más que su ruido: enseña a no leerlos. Y este cae sobre la
forma que el lenguaje acaba de dejar como **única** para navegar, así que su
frecuencia sólo puede subir. Familia de [`GLB-001`](GLOBAL.md) — un brazo del
analizador que no mira dentro de su operando apaga las comprobaciones de todo lo
que se escriba ahí—, en el otro motor y sobre otro nodo.


### Cómo se corrigieron (2026-09-07)

**ZYJS-012.** No era `flattenGtChain`, que ya era recursiva: era el `parseExpr`
de la posición de sentencia. En `name[…]` el corchete se consume antes de que el
parser de navegación lo vea, así que la ruta llega como una comparación `>` que
las ramas de abajo reconstruyen — pero `parseExpr` lee **una** comparación y en
Zymbol `>` no encadena, así que `m[1>2>1]` dejaba un `>` delante del `]` y moría
en `Expected RBRACKET`. Ahora se siguen plegando pasos a la izquierda mientras
haya `>`, que es la forma que `flattenGtChain` ya aplana; el operando se lee con
`parseAdditive`, por lo mismo que `parseNavAtom`: ahí `>` es separador y no
operador. La LECTURA nunca estuvo rota — va por `parseNavContent`, que hace ese
bucle desde siempre.

**ZYJS-013.** `checkExpr` miraba `spec.index`, `spec.from` y `spec.to`, y
`from`/`to` viven en un ÁTOMO, nunca en el spec: sólo `kind: 'simple'` se
recorría. `checkNavSpec` recorre ahora las cuatro formas — `simple`, `path`,
`flat`, `structured` — y los dos tipos de átomo. Escrito sobre las FORMAS y no
sobre `kind`, para que un spec que gane un campo lo recorra la rama que le toque
en vez de caerse por un `switch`: el defecto que se arregla es exactamente un
paso que nadie miraba.

---

## ZYJS-014 — `$+` es O(n²) en el motor del navegador

**Estado:** **corregido 2026-10-10** — decidido por el autor el 2026-10-10: con el diseño conservador
**Encontrado por:** la medición del auto-free del 2026-09-12, como control
**Familia:** `HLZ-014` — es la nota de `CLAUDE.md` («the browser engine reaches
the same place by sharing the JavaScript array and **rebuilding it on write**»)
con su consecuencia medida

### Qué se observa

```zymbol
a = []
@ i:1..N { a$+ i }
>> a$# ¶
```

| N | `zytw` | `zyvm` | `zyjs` |
|---:|---:|---:|---:|
| 5 000 | 0,011 | 0,006 | 0,148 |
| 20 000 | 0,019 | 0,011 | **2,111** |
| 200 000 | 0,03 | 0,02 | **no termina en 200 s** |

Cuadruplicar el trabajo multiplica por **14** el tiempo de `zyjs`; los dos
motores Rust son planos. No es el factor constante que se le supone a un
intérprete escrito en JavaScript: es otra curva.

### Causa

Probable, sin parche que lo confirme: el modelo de copia al escribir de `zyjs`
reconstruye el array en cada escritura. Eso da la semántica correcta —y por eso
los tres motores coinciden en la salida— pero cada `$+` copia lo acumulado.

### Alcance

Todo programa que construya una colección elemento a elemento, que en el
playground es casi cualquiera. Invisible para el gate por la misma razón que
`ZYVM-003`: la salida es idéntica en los tres motores, y un diferencial compara
salidas.

Un dato que conviene medir antes de decidir nada: el playground corre programas
pequeños, así que puede que esto no le duela a ningún ejemplo real. Lo que no
puede pasar es que nadie lo sepa.

### Arreglo propuesto

Ninguno todavía: primero medir si algún ejemplo o alguna app LDV alcanza la
escala en que se nota.

### Qué lo sujeta

`zyquality/cost/`, caso **`growth/append-local`**, desde el 2026-09-12, con
`n_by_engine = { zyjs = 5000 }` porque a la escala de los motores Rust este
motor necesita minutos. Marcado `open_finding = { zyjs = "ZYJS-014" }`: se
reporta KNOWN con su ratio en cada corrida y no enrojece el gate.

### Medido, 2026-10-10 — lo que la ficha pedía antes de decidir

Una copia del motor con un contador en `$+` y en `$~` (cuántas ediciones, cuántos elementos copiados, el array más
largo), sobre los 382 `.zy` de `web/examples/` y de las suites de las aplicaciones:

- sólo **28** editan algún array;
- el array más largo editado tiene **360** elementos (GO, `性能試験`);
- el que más copia, una partida de GO contra sí mismo, hace 225 268 ediciones y copia 759 318 elementos: 3,4 por
  edición.

A esa escala la copia no se nota. El único programa real donde sí: `ZyBF/pesado2.zy`, que actualiza una cinta de 300
celdas 419 430 veces — **6,35 s en `zyjs`, 0,33 s en la VM** y 0,60 s en el TW.

No es sólo `$+`: `$~`, insertar y quitar copian igual (`[...col.v]` en cada uno).

### Corrección (2026-10-10)

Una edición escribe donde está el array cuando su variable es la única que lo tiene, y eso lo dice una marca en
el propio array (`own`).

La regla es conservadora y va en una sola dirección:

- **sólo una edición de una variable, guardada de vuelta en esa variable, produce un array propio**: `a$+ x`,
  `a[i]$~ v`, `a$-[i]`, `a$++ x y`, como sentencia o escritas enteras (`a = a$+ x`);
- **cualquier lectura que entrega el array a alguien le quita la marca para siempre**: otro nombre, un argumento,
  un elemento de otra colección, una captura, un bucle que lo recorre, una interpolación. Todas pasan por
  `Env.get`, que es donde se quita;
- **leen sin quitarla** (`Env.peek`) los pocos que no se quedan con nada: la propia edición, `$#`, `$?` y la
  lectura de un elemento por un índice;
- un array que nadie marcó es compartido, así que un camino que se le hubiera escapado a esta lista **copia**,
  como antes.

Y una condición más, por [`GLB-115`](GLOBAL.md): se escribe en el sitio, y se lee sin marcar, sólo junto a
operandos que no ejecutan código del programa —un literal, un nombre, aritmética, un índice—. El receptor se lee
antes que sus operandos, y uno que pudiera escribirlo tiene que encontrarlo como estaba: con una llamada en el
operando se copia, igual que antes.

Con [`GLB-117`](GLOBAL.md): un argumento de salida que es una variable de quien llama se pasa sin quitarle la
marca, así que la función escribe en el sitio. El estado de un módulo no (S3), ni una variable dada dos veces
como salida.

| el mismo programa a N y a 4N, segundos | antes | ahora |
|---|---|---|
| `a$+ i`, N veces | 5 000 → 20 000: 0,15 → 2,1 (×14) | 100 000 → 400 000: 0,57 → 1,57 (×2,8) |
| `a$++ i i` | 3 000 → 12 000: ×10,8 | 50 000 → 200 000: ×2,7 |
| `t[i]$~ k`, N veces sobre N | 5 000 → 20 000: ×17 | 100 000 → 400 000: ×3,1 |
| una llamada por casilla a un módulo, que escribe | 5 000 → 20 000: ×13 | 40 000 → 160 000: ×2,9 |
| una llamada por casilla a través de `<~` | 6 000 → 24 000: ×19 | 40 000 → 160 000: ×2,9 |

**Lo que no arregla, y la ficha decía que arreglaría.** `ZyBF/pesado2.zy` tarda lo mismo, 6,5 s. El objetivo
«por debajo de 1 s» estaba mal planteado: su cinta tiene 300 celdas y copiarla nunca fue lo que costaba. El perfil
lo dice — 31 % en `eval`, **13,5 % en `performance.now()`** (lo llama `maybeYield` en cada vuelta de un bucle para
decidir si cede el turno al navegador), 9 % en el recolector. Es el coste de un intérprete `async` de punta a
punta, no una curva. Mirar el reloj una de cada N vueltas quitaría ese 13 %; cambia cada cuánto responde la
página y no se ha tocado.

### Qué lo sujeta

`zyquality/cost`: `growth/append-local`, `append-several-local`, `update-local`,
`module-call-that-writes-one-cell` y `write-through-an-output-parameter`, ya sin deuda para `zyjs` y medidos
donde antes tardaban minutos; `module-call-that-reads-one-cell` lo incluye desde hoy.

Y lo que no puede romper: `runtime-collection-ops/an-array-edited-in-place-does-not-show-through-another-holder`
—diez maneras de tener un segundo dueño, contra un oráculo en Python con las copias escritas— y
`runtime-modules-scripts/module-state-handed-out-is-a-value`. Con la marca desactivada a propósito, las dos dan
rojo.

---

## ZYJS-015 — `@!outer` se aceptaba y se ejecutaba como `@:outer!`

**Estado:** **corregido 2026-09-13**; queda un aviso de más
**Encontrado por:** `refusal/modality-before-its-label`, la primera celda de SYM-8
**Familia:** `ZYJS-001` — el parser aceptando lo que los dos motores Rust rechazan

### Qué se observaba

```zymbol
@:outer _i:1..3 { >> "vuelta" ¶
  @!outer }
>> "fin" ¶
```

| motor | |
|---|---|
| `zytw`, `zyvm` | `error: undefined variable 'outer'` |
| `zyjs` | **imprime `vuelta` y `fin`** — exactamente lo mismo que la forma correcta |

No es que lo tolerase: lo **ejecutaba como si fuera `@:outer!`**, que es la forma
que SYM-8 existe para distinguir.

### Causa

`parseStatement`, en la rama `BREAK`: tras `@!` tomaba un `IDENT` como etiqueta
si lo había. La ruptura etiquetada es `AT_BREAK`, dos líneas más abajo, y se
parsea entera desde el token `@:outer!`.

SYM-8 dice que un `?` o `!` modal es la marca **más a la derecha** del operador y
que nunca le sigue un argumento ni una etiqueta. Aceptar un identificador ahí era
admitir un segundo orden para lo mismo.

### Lo que queda

Ya rechaza, y con el mismo texto: `undefined variable 'outer'`. Antes emite un
aviso que los motores Rust no dan — `this statement does nothing: 'outer' is read
and discarded` — que es cierto y es de la familia de diagnósticos que sobran en
este motor. La celda queda en `DIVERGE` por eso, no por el comportamiento.

---

## ZYJS-016 — Elementos, argumentos y llamadas de `$>` se evalúan a la vez, y sus efectos se entrelazan

**Estado:** **corregido 2026-09-14**
**Encontrado por:** `callable-body/map-lambda-match-str`, 2026-09-14 — imprimía las dos líneas de un `$>` en orden inverso; medido después por `axes/evaluation-order.toml`
**Gravedad:** alta para el playground: la salida de un programa correcto sale revuelta

### Qué se observa

```zymbol
p(x) {
    >> x "a" ¶
    >> x "b" ¶
    <~ x
}
>> [p(1), p(2)] ¶
```

| motor | |
|---|---|
| `zytw`, `zyvm` | `1a` `1b` `2a` `2b` `[1, 2]` |
| `zyjs` | **`12a` `a` `12b` `b`** `[1, 2]` |

El valor es correcto y la salida no. Pasa en seis posiciones: los elementos de
un array, de una tupla y de un diccionario, los argumentos de una llamada, las
partes de un `$++` y las llamadas de `$>`. No pasa en `$|`, `$<`, el comparador
de `$^`, los operandos de `+`, los items de un `>>`, los límites de un corte ni
los pasos de un navegador.

### Causa

`web/src/zymbol/zymbol.js`, siete sitios de la forma

```js
await Promise.all(expr.items.map(i => this.eval(i, env)))
```

`Promise.all` no evalúa en orden: **arranca** todas las evaluaciones, y cada una
corre hasta su primer `await` antes de que empiece la siguiente. Como el motor
es `async` de punta a punta, cualquier llamada con más de un efecto se parte
por la mitad.

Cualquier efecto con orden queda expuesto igual: la salida, la entrada `<<`, y
un parámetro `<~` que un elemento escribe y el siguiente lee.

### Arreglo

Un bucle `for … of` con `await` en cada vuelta, en los siete sitios. No hay
paralelismo real que perder: el motor corre en un solo hilo.

### Qué lo sujeta

`axes/evaluation-order.toml`, 13 posiciones; y
`callable-body/map-lambda-match-str`, `callable-body/map-named-match-str`.

---

## ZYJS-017 — Un `@>` dentro de `@ N` termina el programa en silencio

**Estado:** **corregido 2026-09-14**
**Encontrado por:** `error-flow/continue-disarms-the-catch`, 2026-09-14, por accidente —la celda preguntaba por la VM— y medido después por `axes/loop-jump.toml`
**Gravedad:** **alta**: el resto del programa no se ejecuta, no hay mensaje y el estado de salida es 0

### Qué se observa

```zymbol
@ 2 {
    >> "u" ¶
    @>
}
>> "fin" ¶
```

`zytw` y `zyvm` imprimen `u`, `u`, `fin`. `zyjs` imprime **`u`** y termina, con
estado 0. Dentro de una función, la función devuelve `##_`.

### Causa

`web/src/zymbol/zymbol.js`, `execLoop`, la rama del bucle con cuenta: comprueba
`brk(sig)` y nunca `cnt(sig)`, así que el `@>` cae en

```js
if (sig instanceof ZyBreak || sig instanceof ZyContinue) return sig;
```

y sube hasta que nadie lo toma. Las otras cinco clases de bucle sí lo
comprueban.

### Arreglo

`if (cnt(sig)) continue;` en la rama de la cuenta, como en las otras.

### Qué lo sujeta

`axes/loop-jump.toml`: 6 clases de bucle × `@!`/`@>` × arriba/dentro de una
función = 24 celdas. Rojas exactamente las dos de `@>` en `@ N`.

---

## ZYJS-018 — El analizador no cuenta como uso lo escrito en los límites de un corte ni en un `$++`

**Estado:** **corregido 2026-09-14**
**Encontrado por:** `evaluation-order/slice-bounds` y `evaluation-order/build`, 2026-09-14
**Gravedad:** baja: un aviso falso, en `stderr`. Pero es la misma familia que `ZYJS-013` y que `GLB-001`: un brazo que no desciende apaga todas las comprobaciones de lo que hay debajo

### Qué se observa

```zymbol
n = 1
a = [10, 20, 30]
>> a$[n..2] ¶
m = 2
>> "" $++ m ¶
```

`zyjs` avisa `unused variable 'n'` y `unused variable 'm'`. Los motores Rust no.

### Arreglo

Que el recorrido del analizador de `zyjs` descienda a los límites del corte y a
las partes del `$++`.

### Qué lo sujeta

`evaluation-order/slice-bounds` y `evaluation-order/build`.

---

## ZYJS-019 — `term::width` rechaza con otro texto

**Estado:** **corregido el 2026-09-15** (paso 2.14): el mensaje añade `, got ###`, el símbolo de tipo del argumento, como en Rust. `runtime-std` queda en 42 de 42 en `AGREE`
**Encontrado por:** `runtime-std/term-width-expected-a-string-or-char`, paso C10 del plan de cobertura de diagnósticos, 2026-09-14
**Gravedad:** baja: rechaza lo mismo, con otras palabras

`term::width(5)`: los dos Rust dicen
`term::width: expected a String or Char, got ###`; `zyjs` dice

```
Runtime error: term::width: expected a String or Char
```

Las otras 20 funciones de `std/` del mismo paso coinciden palabra por palabra en
los tres motores, y también en el kind.

---

## ZYJS-020 — El lexer acepta siete formas que los dos Rust rechazan

**Estado:** **corregido el 2026-09-15** (paso 2.1): 11 de 13 en verde. Las dos que quedan no son de `zyjs` (ver «Lo que queda»)
**Encontrado por:** `axes/syntax-lexer.toml`, paso B3 del plan de cobertura de diagnósticos, 2026-09-14
**Gravedad:** **alta** en el playground: un programa mal escrito corre y enseña un resultado

### Qué se observa

Los 13 diagnósticos del lexer que nada provocaba. `zytw` y `zyvm` los dan los
13, con las mismas palabras. `zyjs`:

**A. Acepta 7 y ejecuta:**

| forma | `zyjs` |
|---|---|
| `/* abierto` (comentario sin cerrar) | programa vacío, estado 0 |
| `0xD800` (un sustituto no es un carácter) | imprime `�` |
| `"a{1}"` (una interpolación que no es un nombre) | imprime `a1` |
| `'\q'` (escape desconocido en un carácter) | imprime `q` |
| `1٢` (cifras de dos escrituras) | imprime `12` |
| `1 & 2` (un `&` suelto) | imprime `12` |
| `c = '` al final del fichero | sólo avisa `unused variable 'c'` |

**B. Rechaza 5 con otro diagnóstico**, porque su lexer no tiene la comprobación
y el error sale después, en el parser: `#2` → `expected expression, found
Output`; `1.0e+` → lo mismo; `'ab'` → `undefined variable 'b''`; `</ ./a.zy` →
`expected expression, found Lt`; `"a{b"` → `invalid character in string
interpolation`.

Sólo `"a{}b"` coincide en los tres.

### Qué lo sujeta

`axes/syntax-lexer.toml`: 13 celdas, 1 verde.

### Corregido — 2026-09-15

Cada forma, con el texto y la ayuda de los Rust, en `web/src/zymbol/zymbol.js`:

| forma | qué hacía | qué hace |
|---|---|---|
| `/* abierto` | fin de fichero, estado 0 | `Unterminated multi-line comment`. Los comentarios **anidan**, como en Rust: `/* a /* b */ c */` era un error de parser en `zyjs` y `/* a /* b */` pasaba sin cerrar |
| `0xD800`, `0x110000` | `�` | `invalid Unicode code point: 0xD800 (hexadecimal D800)`, en las cuatro bases (`codePointChar`) |
| `"a{1}"` | `a1` | `invalid character in string interpolation`, con la regla de identificador de `readIdent` y del checker |
| `"a{b"` | «carácter inválido» | `unterminated string interpolation` |
| `'\q'` | `q` | `invalid escape sequence: '\q'`: la tabla de Rust (`n t r ' \ 0`) y nada más |
| `'ab'` | `undefined variable 'b''` | `expected closing ' for char literal` |
| `c = '` al final | sólo un aviso | `unterminated char literal` |
| `1٢` | `12` | `mixed digit scripts in numeric literal`, en la parte entera y en la decimal |
| `1.0e+`, `1e` | el parser tropezaba | `invalid float literal: '1.0e+'` |
| `#2` | se descartaba sin ruido | `invalid boolean literal: digit 2 is not valid after '#'` |
| `1 & 2` | `12` | `unexpected character: '&'` |

**Dos cosas que la medición cambió por el camino.**
- El `consume()` final del lexer descarta todo carácter que no reconoce. Al
  convertirlo en error para todos los caracteres de operador, `corpus/functions/param_marks.zy`
  **divergió**: la marca de parámetro `a~` funciona en `zyjs` *porque* el `~`
  desaparece. Rust sólo da `unexpected character` para `&`, que es el único
  carácter de operador sin token; la comprobación se quedó en `&`.
- La expresión regular vieja de la interpolación tenía comillas dentro, y eso
  desemparejaba el escáner de `zyquality/messages/extract.py`. Al quitarla, el
  inventario vio por primera vez entero `unmatched '}' in string` con la ayuda
  pegada al texto, y falló. Ese throw pasó a `ZyStaticError(mensaje, línea,
  ayuda)`, como los demás, y el inventario cerró además 16 mensajes que ahora
  casan con los de Rust.

### Lo que queda

- `unterminated-execute-expression`: `zyjs` no implementa `</ ruta />`; el
  rechazo es otro y la celda queda en `WORDING`.
- `unterminated-string-interpolation`: en `DIVERGE` **por los Rust**, que dan
  un segundo diagnóstico falso (`unterminated string literal @4:8`): tras parar
  en la comilla, la vuelven a leer como apertura de otra cadena. Los Rust también
  añaden `expected expression, found Error("invalid boolean literal")` detrás de
  varios errores de lexer, un token interno a la vista. Es trabajo de la F3.

### Lo que sigue desapareciendo en silencio (registrado, sin tocar)

- `~` fuera de su sitio (`1 ~ 2` imprime `12`; Rust: `unexpected token:
  Tilde`), del que depende `a~`. Celda `refusal/lone-tilde`.
- `0X41`, el prefijo en mayúscula: `zyjs` lo lee como `A`, y Rust sólo acepta
  minúscula (`undefined variable 'X41'`). Celda `syntax-lexer/uppercase-base-prefix`.
- Los caracteres que Rust lee como identificador y `zyjs` descarta o rechaza:
  `` `x `` y un espacio de ancho cero (Rust: parte del nombre; `zyjs`: no están), o
  `€` (Rust: identificador; `zyjs`: error). Necesita decisión: `GLB-026`.

### El `~` suelto — corregido el 2026-09-25 (paso P4.5)

El lexer emite ahora un token `TILDE`, como `TokenKind::Tilde` en Rust. El parser lo
consume detrás del nombre de un parámetro (`a~`) y, al principio de una sentencia,
lo refusa con el texto de Rust: `unexpected token: '~'`. `1 ~ 2` ya no imprime `12`.
Barrido de parseo: cambia un solo fichero, el de la celda. `refusal/lone-tilde`,
verde.

---

## ZYJS-021 — Los errores de sintaxis de los operadores `$` nombran tokens, y dos dicen `[object Object]`

**Estado:** **corregido el 2026-09-15** (pasos 2.3, 2.4 y 2.5). Quedan cinco celdas en `WORDING` que no son de `zyjs` (ver «Textos»)
**Encontrado por:** `axes/syntax-collection-ops.toml`, paso B4 del plan de cobertura de diagnósticos, 2026-09-14
**Gravedad:** media: rechaza lo que debe, con un texto que no ayuda
**Familia:** `ZYJS-006` (`[object Object]` en el diagnóstico, cerrado el 2026-08-30 en otro sitio)

Las 16 formas rotas de los operadores `$` las rechazan los tres motores; los dos
Rust con el mismo texto y su `help:`. `zyjs` nombra el token que esperaba su
parser y el que encontró:

| forma | Rust | `zyjs` |
|---|---|---|
| `a$-[1:2` | `expected ']' after count` + help | `Expected RBRACKET, got '>>'` |
| `a$< (0 (s, x) -> s + x)` | `expected ',' after initial value` + help | `Expected COMMA, got '('` |
| `s$~~["a" "b"]` | `expected ':' after pattern` + help | **`Expected COLON, got '[object Object]'`** |
| `s$~~ "a"` | `expected '[' after $~~` + help | **`Expected LBRACKET, got '[object Object]'`** |
| `5$~ 9` | `collection update ($~) requires a place to write` | `expected expression, found DUPDATE` |
| `a$^ x` | `expected comparator lambda after '$^'` | `undefined variable 'x'` |

El `[object Object]` aparece cuando el token encontrado es una cadena: el mensaje
interpola el objeto del token en vez de su texto.

### Y en los literales (paso B5)

Las 5 formas rotas de array, tupla y diccionario: los tres rechazan, los Rust con
el mismo texto. `zyjs`: `[1, 2` → `expected expression, found Output`;
`#(a: 2` y `(1, 2` → `Expected RPAREN, got '>>'`; `#(a 2)` → `expected a key in
the dictionary` (el mensaje de otra forma); `#(1: 2)` → el mismo diagnóstico con
la guía dentro del mensaje en vez de en `help:`.

### Y en formato y conversión (paso B6)

9 formas rotas. Seis como las anteriores (`Expected VBAR, got '>>'`). Tres son
peores: `#.2 5` y `#.|5|` se rechazan **una línea más abajo**, en el `>>`
siguiente (`expected expression, found Output`); y **`#!2 5` se lee como un `!`
lógico** aplicado a `2`, que falla en ejecución con `logical NOT requires boolean
operand` en vez de rechazarse al parsear.

### Y en los filtros de `:!` (paso B7)

`:! #Div { }` → `Expected LBRACE, got '#'`. Y **`:! ## { }` se acepta**: el `!?`
corre, el filtro sin nombre no casa y el error sale sin capturar.

### Y en funciones y lambdas (paso B8)

**Acepta** `f(a b) { }` —lo lee como dos parámetros y luego la llamada con uno
falla por aridad— y `a$^ (x y -> #1)`. El comparador sin flecha, `a$^ (v)`, lo
deja pasar al parsear y falla **en ejecución** (`Expected a function for
collection operator`). `f(1) + 2` como sentencia: `expected expression, found
Plus`.

### Y en el núcleo de expresiones (paso B9)

La mayoría como las anteriores (`Expected RPAREN, got '>>'`). Dos más:
**un módulo con una sentencia detrás de su bloque** (`# extra { … }` y luego
`x = 1`) se carga sin error, y lo que falla después es `module 'e' does not
export function 'f'`; y `°x` suelto como sentencia es `undefined variable 'x'`
en vez de `'°name' is only valid as an assignment target`.

### Y en `??` y `_?` (paso B10)

**Acepta** un patrón de rango con los extremos de tipos distintos —`'a'..5` y
`1..'z'`— y cae al comodín (`y`). Un brazo sin `=>` vuelve a decir
`Expected FAT_ARROW, got '[object Object]'`.

### Y en navegación y E/S (pasos B11 y B12)

En navegación, `m[(a 1)>1]` se lee como la yuxtaposición `11` y falla en
ejecución. En E/S **acepta** un `<\ "echo"` sin cerrar (sólo avisa de la variable
sin usar) y un `<< #|n` sin cerrar, que se pone a leer la entrada; y
`<< ###(4 "n: " n` vuelve a decir `[object Object]`.

### Y en variables y desestructuración (paso B14)

**Acepta** `\ 5` (destruir algo que no es un nombre; sólo avisa de `x` sin usar)
y `x°[1] 5` (una forma indexada sin operador después de un nombre caliente). Las
formas de desestructuración rotas las rechaza con `Expected IDENT, got '5'` y
`Expected COLON, got 'y'`.

### Dos más, medidas el 2026-09-15 (paso 1.10)

- **`a$^ f` con `f` una lambda en una variable.** Los Rust exigen el comparador
  escrito en línea (`expected comparator lambda after '$^'`), y `zyjs` ordena con
  él. La celda que había, `sort-expects-comparator-lambda`, usaba una `x` sin
  definir, y `zyjs` la rechazaba por eso (`undefined variable 'x'`) y no por la
  forma. Celda nueva `syntax-collection-ops/sort-comparator-from-a-variable`,
  roja.
- **Parámetros de lambda sin usar.** `(a, b -> 1)` avisa `unused variable 'a'` y
  `'b'` en `zyjs`, y en los Rust no. Nada dice cuál es lo correcto; salió al
  escribir la celda de `GLB-024`, donde ese aviso tapaba la pregunta.
  *Decidido el 2026-09-15:* **no se avisa**, como en los Rust: una lambda recibe
  los parámetros que la operación le da, los use o no. **Corregido el 2026-09-15
  (paso 2.13)**, y lo mismo para un alias de módulo sin usar (`ZYJS-022`).
  Medido en el mismo paso: los Rust **tampoco** avisan de un parámetro sin usar
  de una **función con nombre** (`f(a, b) { <~ a }`), y `zyjs` sí lo hace.
  *Decidido el 2026-09-15:* **tampoco se avisa.** **Corregido el 2026-09-15 (paso
  2.15f):** un parámetro de función con nombre deja de avisarse, y un local de
  verdad sin usar se sigue avisando igual que en Rust.

### Corregido: lo que aceptaba — 2026-09-15 (paso 2.3)

Quince formas que `zyjs` ejecutaba se rechazan ahora al parsear, con el texto de
Rust:

| forma | ahora |
|---|---|
| `a$^ f`, con `f` en una variable | `expected comparator lambda after '$^', e.g. …` |
| `a$^ (v)` | `expected '->' in lambda expression` + ayuda |
| `a$^ (x y -> #1)` | `expected ')' after lambda parameters` + ayuda |
| `f(a b) { }` | `expected ')' after parameters` + ayuda |
| `?? c { 'a'..5 => … }`, `1..'z'` | `expected char / integer after '..' in range pattern` |
| `m::sqrt 4` | `expected '(' for module function call` + ayuda |
| `m[1>-a]` | `expected integer after '-' in nav index` + ayuda |
| `m[1>1.5]` | `expected navigation step: a position …` + ayuda |
| `x = <\ "echo"` sin cerrar | `unterminated bash execute expression` + ayuda |
| `<< #\|n` sin cerrar | `expected '\|' to close #\|variable\|` + ayuda |
| `\ 5` | `expected variable name after \` + ayuda |
| `x°[1] 5`, `x°[1]$~ 5` | `expected '=' after index expression for indexed assignment`, **sin la ayuda de Rust**, que enseña `arr[i] = val` (`GLB-027`) |
| `:! ## { }` | `expected error type name after '##'`, **sin ayuda**: la de Rust lista 7 de los 11 tipos (`GLB-022`) |
| `# m { … }` y una sentencia detrás | `unexpected token after module block` + ayuda, dentro de `failed to parse module` |

Los pasos de una ruta de navegación, después de `>`, `;` o `..`, siguen ahora la
gramática estricta de `parse_nav_atom`: entero, `-`entero, nombre, cadena o
`( expr )`. El primer átomo sigue siendo una expresión, porque el índice simple
la admite. **Barrido de parseo** con el `zyjs` anterior y el nuevo sobre los 1189
`.zy` de los ejemplos, las aplicaciones LDV y el corpus: los mismos 9 errores, y
ningún fichero deja de parsear. Las 10 `WRONG` de los ejes `syntax-*` son 0.

### Corregido: lo que leía como otra cosa — 2026-09-15 (paso 2.4)

- **`#.2 5`, `#.|5|`**: un `#.` incompleto caía a la rama de las cabeceras
  antiguas, que se tragaba el resto de la línea, y el error salía una línea más
  abajo. **`#!2 5`**: el `#` se descartaba y quedaba un NOT lógico, que fallaba
  en ejecución. Ahora `#.` y `#!` son siempre los operadores de redondeo y
  truncado, como en el lexer de Rust: `expected '|' after precision`, con la
  ayuda de cada uno, o `expected a decimal count after '#.'` / `'#!'` **sin
  ayuda**, porque la de Rust enseña `#..2|value|` y `#!.2|value|` (`GLB-021`).
  De paso deja de aceptarse `#.nombre {` sin espacio como módulo, que Rust
  rechaza (el corpus escribe `# .nombre {`).
- **`m[(a 1)>1]`**: el primer paso entre paréntesis se leía como la
  yuxtaposición `11`. Si el `)` que lo cierra va seguido de `>` es un paso
  calculado, como decide `is_nav_index` en Rust, y lleva una expresión y su `)`:
  `expected ')' after computed index`.

El barrido de parseo sobre los 1189 ficheros sigue en los mismos 9 errores.
`syntax-format-convert` pasa de 3 `DIVERGE` a 0 y `syntax-index-nav` de 1 a 0.

### Corregido: los textos — 2026-09-15 (paso 2.5)

De las 64 celdas `WORDING` de los ejes `syntax-*`, **59 dan ya en `zyjs` el
mensaje y la ayuda de Rust, carácter a carácter**. La primera lista sólo tenía 52:
estaba construida con la salida resumida de `zyddt axis`, que no imprime la línea
`WORDING` de las celdas que pasan de su límite de detalle. El barrido completo
enseñó las otras 12, y se sacaron con `--detail 200`. `eat(tipo, mensaje, ayuda)`
lleva el texto de Rust en cada sitio, y la variante de reserva ya no enseña
`[object Object]` cuando el token es una cadena. Donde Rust dice cosas distintas
según el contexto, `zyjs` distingue lo mismo:
- la `)` de una llamada por nombre, de módulo, sobre una expresión, sobre un
  paréntesis o en el destino de `|>`;
- un grupo (`to close grouped expression`) frente a una tupla (`to close tuple`);
- el `]` de un índice, de una extracción plana, de una estructurada o de un grupo
  de extracción.

Además, siguiendo la gramática de Rust: una lista de argumentos o de elementos de
array termina en la primera coma que falta; una sentencia que empieza por una
llamada es sólo la llamada (`f(1) + 2`: `expected function call`); `$--[` es la
forma retirada; y una edición sin destino tiene dos titulares, como en Rust:
`modifying requires a destination with a name` si lo editado es lo que devolvió
una llamada, y `this edit has nothing to write into` si es otra expresión
(`x$+ 1 $+ 2`).

Las cinco que quedan no son de `zyjs`:
- `round-expects-a-decimal-count`, `error-type-with-one-hash` y
  `hot-index-without-operator`: la ayuda de Rust enseña algo que no es
  (`GLB-021`, `GLB-022`, `GLB-027`), y `zyjs` da el mensaje sin ella. Se igualan
  en la F3.
- `execute-without-a-path` y `unterminated-execute-expression`: `zyjs` no
  implementa `</ ruta />`.

Barrido de parseo sobre los 1189 ficheros: los mismos 9 errores, dos con el texto
nuevo. El inventario de mensajes cierra 150. En el barrido completo de ZyDDT los
rojos bajan de 378 a 289, sin ninguna regresión. Sólo tuvo que ajustarse la forma de
tres plantillas, para que coincidiera con la de Rust (`'{}'` con el prefijo, no
`'#,'` escrito).

Registrado por el camino: `x[1] 5` —sin `°`— ejecuta el `5` suelto en `zyjs`
(celda `refusal/stray-literal-statement`), y los Rust añaden errores en cascada
(`GLB-028`).

### Qué lo sujeta

`axes/syntax-collection-ops.toml` (16 celdas), `axes/syntax-literals.toml` (5),
`axes/syntax-format-convert.toml` (9), `axes/syntax-try-catch.toml` (2),
`axes/syntax-functions-lambdas.toml` (6), `axes/syntax-expressions.toml` (15),
`axes/syntax-control-flow.toml` (7), `axes/syntax-index-nav.toml` (8),
`axes/syntax-io.toml` (12) y `axes/syntax-variables.toml` (8).

### El literal suelto — corregido el 2026-09-25 (paso P4.5)

Un literal (número, cadena, carácter o booleano) no empieza una sentencia: `x[1] 5`
es `x[1]` y luego un `5` que no empieza nada. `zyjs` lo refusa como Rust,
`unexpected token: '5'`, con la misma ayuda. El primer intento **rompía
`GoL/εκκίνηση.zy`**, un programa válido. Eso destapó [`ZYJS-037`](zyjs.md), y
este refuso solo entró cuando ZYJS-037 estuvo arreglado. `refusal/stray-literal-statement`,
verde.

---

## ZYJS-022 — Un módulo importado con el bloque de exportación mal escrito se carga sin error

**Estado:** **corregido el 2026-09-15** (paso 2.2): los 12 módulos rotos se rechazan. **Las 12 celdas en verde desde el 2026-09-16** (pasos 2.16 y 2.18; ver «Lo que queda»)
**Encontrado por:** `axes/syntax-modules.toml`, paso B13 del plan de cobertura de diagnósticos, 2026-09-14
**Gravedad:** media-alta: el módulo roto no se nota hasta que alguien use lo que exporta

Doce módulos rotos, cada uno importado por un programa que no llega a usarlo
(`<# ./m/x => md` y `>> "x" ¶`). Los dos Rust fallan en los doce al cargar el
módulo, con el diagnóstico del parser del módulo dentro de `failed to parse
module`. `zyjs`:

- **acepta 6** —dos bloques `#>`, `#> { 5 }`, `#> { mat. }`,
  `#> { mat::sqrt => }`, `#> { f => }` y el separador antiguo `#> { mat::sqrt :
  raiz }`— y sólo avisa `unused variable 'md'`;
- rechaza los otros 6 (inicializador no literal, `<#` sin `=>`, módulo sin `{`,
  bloque de exportación sin cerrar, alias que no es nombre) con otra forma.

Todo lo que acepta está dentro del bloque `#>`: su parser de la lista de
exportación no valida los elementos.

### Qué lo sujeta

`axes/syntax-modules.toml`: 12 celdas, 6 `WRONG` (las aceptadas) y 6 `DIVERGE`.

### Corregido — 2026-09-15

- **El bloque `#>`** se parsea con la gramática y los rechazos de
  `parse_export_block` de `zymbol-parser/src/modules.rs`: identificador o error
  (`expected identifier in export item`, con su ayuda), `::`/`.` seguidos de un
  nombre, `=>` seguido de un nombre (`expected new name after '=>'`, `expected
  public name after '=>'`), el separador antiguo `:` o `<=` (`legacy export rename
  separator`) y `expected '}' to close export block`. El bucle viejo saltaba todo
  token que no esperaba y rellenaba el nombre que faltaba con uno por defecto.
- **Un solo `#>` por módulo**: `duplicate export block in module`, con su ayuda.
- **Un módulo que no se lee** se informa como en Rust:
  `failed to parse module: 1 parse error(s) in '<fichero>'` (o `lexer error(s)`)
  y el error debajo con su línea y su ayuda. Antes salía el error del parser del
  módulo sin cabecera, como si fuera del fichero principal (`GLB-017` D). Se
  construye con las mismas tres piezas que `modules.rs`, y el inventario de
  mensajes pasó de 16 a 28 mensajes cerrados.

Consensus 660/0, las siete aplicaciones (casi todas con módulos), `test_zyp` y
los ejemplos del playground siguen en verde.

### Lo que queda (las 12 celdas en `DIVERGE`)

1. **La columna.** El detalle de Rust es `fichero:3:5:` y el de `zyjs`
   `fichero:3:0:`: los tokens de `zyjs` no llevan columna. ZyDDT compara esas
   líneas al pie de la letra. **Corregido el 2026-09-16 (paso 2.16),
   [[ZYJS-024]].**
2. **Un aviso que sólo da `zyjs`:** `unused variable 'md'` para un alias de
   módulo importado y no usado, también con un módulo correcto. Los Rust no
   avisan, y un alias no es una variable. *Decidido el 2026-09-15: no se avisa.*
   **Corregido el 2026-09-15 (paso 2.13).**
   Y sobre la columna, *decidido el 2026-09-15*: `zyjs` tendrá columnas (paso 2.16).
3. `zyjs` añade `--> main.zy:4` detrás del error de carga; los Rust no.
   **Corregido el 2026-09-16 (paso 2.16).**
4. E013 (inicializador no literal) sale como `1 semantic error(s)` en `zyjs`,
   porque lo detecta su checker, y como `1 parse error(s)` en Rust.
   **Corregido el 2026-09-16 (paso 2.18).**

*Al 2026-09-16, 7 de las 12 celdas están en verde.* Las cinco que quedan no son
columnas: dos son el E013 del punto 4 (`const-not-literal`,
`variable-not-literal`, que además no llevan la ayuda), dos enseñan el nombre
interno del token de `zyjs` (`Expected FAT_ARROW, got 'mat'` y `Expected IDENT,
got '5'`, donde Rust dice `expected '=>' for module alias` y `expected alias name
after '=>'` con sus ayudas) y una da otro error distinto (`module-without-brace`:
Rust refusa `expected '{' after module name` en 1:24 y `zyjs` llega a decir que un
bloque de exportación va dentro de un módulo, en 2:1).

### Corregido el 2026-09-16 (paso 2.18) — las cinco que quedaban

- **El cuerpo de un módulo se lee como lo lee `parse_module_block`**: elemento a
  elemento, y cada uno se juzga al leerlo. Un módulo contiene imports, un solo
  `#>`, constantes, variables y definiciones de función; un enlace se inicializa
  con un literal. Las tres formas del E013 —constante, variable y «executable
  statement»— pasan del checker al parser de `zyjs`, con su ayuda y en la
  posición de Rust (el principio del inicializador, o de la sentencia): salen
  como `1 parse error(s)` en los tres motores. El checker ya no las repite.
- **`<#` sin `=>` y el alias que no es un nombre** dicen las palabras de
  `parse_import_statement` —`expected '=>' for module alias` con su ayuda,
  `expected alias name after '=>'`— en vez de los nombres de token de este motor.
- **`# nombre` sin `{`** se refusa con `expected '{' after module name`. La causa
  de que `zyjs` dijera otra cosa estaba en el lexer y es [[ZYJS-025]]: la línea
  entera desaparecía, y lo que llegaba al parser era el `#>` de la línea
  siguiente.

`syntax-modules` pasa a 12 de 12. Sale también de rojo
`modularity/import-executes-nothing`, la celda que sujeta la premisa **AGT-1**:
estaba en `DIVERGE` por esta misma causa (el E013 de «executable statement» como
error semántico, en la línea 4 y sin ayuda). La matriz baja de 270 rojas a 264.

---

## ZYJS-023 — El panel de problemas del playground enseña la clave en bruto de 19 de los 28 diagnósticos del checker

**Estado:** **corregido el 2026-09-15** (paso 2.15d)
**Encontrado por:** paso 2.6, 2026-09-15, al añadir el aviso `W_UNUSED_MATCH`
**Gravedad:** media en el playground: el lector ve `chk.W_NO_EFFECT` donde debería leer una frase

`src/playground/problems.js` escribe cada diagnóstico con `t(\`chk.${d.code}\`)`, y
`t` devuelve la clave cuando el catálogo no la tiene; no hay reserva al
`d.message` inglés. De los 28 códigos que el `Checker` de `zymbol.js` emite con
`this.warn`/`this.error`, **19 no están** en `data/i18n/playground/english.json`:

`E014`, `E015`, `E016`, `E017`, `E018`, `E019`, `E_ARRAY_MIX`, `E_HOT_AMBIG`,
`E_HOT_OUTPUT`, `E_NAME`, `W_ARITH_TYPE`, `W_COND_TYPE`, `W_DESTRUCT_SHAPE`,
`W_LOGIC_TYPE`, `W_MIX_UNNEEDED`, `W_NO_EFFECT`, `W_RANGE_DIR`, `W_TYPE_CHANGE`,
`W_UNARY_TYPE`.

`tests/test_i18n_playground.mjs` comprueba que los dos catálogos tienen las
mismas claves, pero no que estén las que el motor emite. Sin celda: ZyDDT no ve
el panel. Lo que lo sujetaría es un test en `web/tests/` que cruce los códigos
de `zymbol.js` con el catálogo.

### Corregido — 2026-09-15 (paso 2.15d)

- **Reserva:** `messageOf` muestra el mensaje inglés del motor cuando el catálogo no
  tiene la clave, como ya pasaba con `E_PARSE`, y `hintOf` muestra entonces la ayuda
  del motor.
- **Traducciones:** entradas en inglés y español para los 13 códigos de un solo
  mensaje (`E014`–`E019`, `E_HOT_AMBIG`, `E_HOT_OUTPUT`, `W_ARITH_TYPE`,
  `W_COND_TYPE`, `W_LOGIC_TYPE`, `W_RANGE_DIR`, `W_TYPE_CHANGE`).
- **Test:** `tests/test_i18n_playground.mjs` cruza cada código que emite el checker
  con el catálogo. Los seis que emiten varias frases con un solo código
  (`E_ARRAY_MIX`, `E_NAME`, `W_NO_EFFECT`, `W_UNARY_TYPE`, `W_DESTRUCT_SHAPE`,
  `W_MIX_UNNEEDED`) van en una lista con su razón, y el test falla si uno de ellos
  gana una entrada o deja de emitirse. Comprobado quitando a propósito la clave de
  `E016`. La prueba DOM del playground sigue en 32 de 32.

---

## ZYJS-024 — Los tokens de `zyjs` no llevan columna, y todo diagnóstico dice la columna 0

**Estado:** **corregido el 2026-09-16** (paso 2.16)
**Encontrado por:** `axes/syntax-modules.toml` al cerrar [[ZYJS-022]], 2026-09-15

Un token de `zyjs` era `{ type, value, line }`. Sin columna, el detalle de un
módulo que no se lee salía `fichero.zy:3:0:` donde los dos motores Rust escriben
`fichero.zy:3:10:`, y ningún editor podía saltar al carácter. ZyDDT compara esas
líneas al pie de la letra, y por eso las doce celdas de `syntax-modules` estaban
en `DIVERGE` aunque el texto del error ya coincidiera.

Encima, `zyjs` añadía detrás del error de carga una línea `--> main.zy:4` —la
sentencia que importó el módulo— que los Rust no escriben: el mismo fallo se leía
como dos errores distintos, uno en el módulo y otro en el fichero de entrada.

### Corregido el 2026-09-16 (paso 2.16)

- **El lexer cuenta columnas**, 1-based y en puntos de código, que es lo que
  cuenta el span de Rust: medido con `x = "éé" ]` escrito con acento combinante,
  los dos ponen el `]` en la columna 12, no en el décimo grafema.
- **Una posición es el principio de la cosa que nombra.** El token guarda la
  línea y la columna de su primer carácter, tomadas al principio de la vuelta
  del bucle —lo de antes era la posición de después de leerlo—, y el token de fin
  de fichero está donde el fichero acaba: `#> { f,` sin cerrar se refusa en 3:1
  en los tres motores.
- **`ZyError` y `ZyStaticError` reciben el token**, no un número de línea. Un
  número suelto se sigue aceptando y entonces no hay columna que dar.
- **El detalle de un módulo que no se lee escribe `fichero:línea:columna`**, y el
  error de carga se marca como ya situado, así que nadie le pega detrás la línea
  del `<#`.

Siete de las doce celdas de `syntax-modules` pasan a `AGREE` (la matriz entera
baja de 276 rojas a 270). Consensus 660/0, `reject` 42/42, el inventario de
mensajes sin nada nuevo, las siete aplicaciones, los 216 ejemplos, `test_check`
sin regresiones y el barrido de parseo de los 1189 `.zy` del workspace, idéntico.

### Lo que queda

- Un nodo del AST lleva columna sólo donde se estampa (cada sentencia, y el
  bloque `#>`); un diagnóstico que apunta a un nodo de expresión sigue diciendo
  0. Los tres sitios que quedan así son errores del propio fichero de entrada,
  donde la columna no se imprime todavía.
- `tests/run_one.mjs` sigue escribiendo la posición como `--> line N`, sin
  columna, y ZyDDT la lee con su regla `LOC_LINE`. Escribirla como la escribe
  Rust —`--> fichero:línea:columna`— haría comparable la columna en todas las
  celdas con `--strict-column`; es un cambio del arnés y de cómo se ve todo
  diagnóstico, y se pregunta antes.
  *Decidido el 2026-09-16:* **sí, como Rust**, en un paso propio (2.19).

### El arnés escribe la columna (paso 2.19, 2026-09-16)

`tests/run_one.mjs` escribe `--> fichero:línea:columna`, la grafía de la CLI,
siempre que el motor sepa la columna. Un diagnóstico que sólo tiene línea sigue
saliendo `--> line N`: escribir `fichero:línea:0` afirmaría una columna que nadie
ha medido, y una columna que falta tiene que verse en una celda, no quedar tapada
por un cero.

Para que haya columna que escribir:

- `checkSource` pasa la columna de un error del lexer o del parser.
- El checker (`error`, `warn`, `define`, `defineOrKeep`, `hotDefine`) recibe el
  nodo en vez de su línea. La línea es la misma de antes, la del nodo; la columna
  es la que el parser estampa en cada sentencia, y sólo si es de esa misma línea.

Medido antes y después con `zyddt --strict-column`:

| matriz | antes | después |
|---|---|---|
| normal (no compara columnas) | 264 | 264 — no entra ni sale ninguna: ninguna línea se movió |
| `--strict-column` | 530 | **433** |

Salen 103. Las seis que «entran» en la estricta son celdas que pasan de `DIVERGE`
a `WORDING`: la columna ya coincide y sólo quedan las palabras. Consensus 660/0,
`reject` 42/42, inventario sin nada nuevo, las siete aplicaciones, los 216
ejemplos, `test_check`, `test_agents`, `test_manual` e i18n, en verde.

### Lo que queda tras el 2.19: 172 celdas rojas sólo por la columna

- **165, `zyjs` no da columna**: el diagnóstico apunta a un nodo de *expresión*, y
  esos no llevan columna. Por mensaje: tipo de un operador aritmético o lógico
  (≈ 80, eje `operator`), `chained index does not exist` (34) e `indexed
  assignment does not exist` (6), `undefined variable` (12), el acceso desde
  fuera de una función (4), la interpolación (`undefined variable … in string
  interpolation`, `{}` vacío, carácter inválido: 6), aridad y marcas `<~` en una
  llamada (5), y sueltos.
- **7, la columna es distinta**: `expected '|' after precision` y `expected '|'
  after format operator` (Rust apunta al token de después del prefijo, `zyjs` al
  prefijo), un parámetro repetido o con el nombre de su función (Rust apunta al
  parámetro, `zyjs` a la declaración), `$~` sin sitio donde escribir (4:4 contra
  4:5) y un parámetro de lambda que no es nombre (5:10 contra 5:9).

### Un resto más, cerrado el 2026-09-25 (paso P4.1)

El nodo `Ident` del parser no guardaba la columna, aunque el token la tenía, así
que un diagnóstico sobre un nombre no la llevaba. Donde más se veía era en el
detalle de un módulo que no carga: `mira.zy:3:0` donde Rust dice `mira.zy:3:16`.
Pasaba lo mismo con `unexpected token after module block`, que daba `7:0` en vez
de `7:1`, porque le llegaba la sentencia y no su `zyLine`/`zyCol`.
El `Ident` lleva ahora `col`, y el error del bloque de módulo, la posición de la
sentencia. Barrido de parseo de los 2926 `.zy` quitando `col`: idéntico. Tres
celdas pasan a verde: `modularity/module-does-not-see-its-importer`,
`runtime-modules-scripts/module-with-semantic-errors` y
`syntax-expressions/module-with-a-statement-after-its-block`.

---

## ZYJS-025 — El lexer de `zyjs` se come un `#` que no reconoce, y con él a veces la línea entera

**Estado:** **corregido el 2026-09-16**: A en el paso 2.18, B en el 2.18b
**Encontrado por:** el paso 2.18, 2026-09-16, buscando por qué `syntax-modules/module-without-brace` refusaba otra cosa

### A. Una línea que empieza por `# texto` y no es `# nombre {`

El lexer sólo emitía `#` como token cuando, mirando adelante, encontraba
`# nombre {`. Cualquier otra línea así era una «cabecera antigua» y se saltaba
hasta el fin de línea, sin decir nada:

| programa | `zytw`, `zyvm` | `zyjs` antes |
|---|---|---|
| `# hola` y `>> "x" ¶` | `expected '{' after module name` | `x` |
| `# hola mundo con texto` | `expected '{' after module name` | `x` |
| `# ` (nada detrás) | `expected module name after '#'` | `x` |
| `#_x [` | `expected '{' after module name` | `x` |
| `>> "x" ¶` y luego `# hola` | `unexpected token: Hash` | `x` |

Un programa que corría en el playground y que los dos motores Rust rechazan: la
familia de [[ZYJS-020]].

*Corregido el 2026-09-16 (paso 2.18).* `#` seguido de un espacio, un tabulador,
un punto o el principio de un nombre (la regla de [[GLB-026]], así que `#🔑 {`
declara un módulo como en Rust) es siempre el token `#`, y es el parser quien
refusa lo que no es una declaración de módulo, con las palabras de Rust. Las cinco
formas se refusan. En la última Rust dice `unexpected token: Hash` —el nombre de
un token interno, [[GLB-028]]— y `zyjs` dice `expected '{' after module name`:
los dos refusan, y el texto de Rust es el que está mal.

El barrido de parseo de los 1189 `.zy` del workspace es idéntico: nada dependía
de la cabecera antigua.

### B. Un `#` suelto

La última rama de la lectura de `#` todavía lo consume y sigue (`this.consume();
continue;`), así que un `#` que no empieza nada desaparece:

| programa | `zytw`, `zyvm` | `zyjs` |
|---|---|---|
| `x = 1 #` y `>> x ¶` | `unexpected token: Hash` | `1` |
| `>> x #; ¶` | `expected expression, found Hash` | `1` |

Con `#{`, `#@` y `#"a"` los tres refusan, porque lo que sigue al `#` perdido ya no
parsea (con textos distintos, y los de los dos lados nombran tokens internos).

### Qué hay que decidir

¿La última rama emite el token `#` —y el parser lo refusa como en Rust—, igual
que se hizo en A? Es un cambio de una línea.

*Decidido el 2026-09-16:* **se corrige ya**, antes del paso 2.19.

### Corregido el 2026-09-16 (paso 2.18b)

Emitir el token no bastaba: el parser de `zyjs` leía un `#` como principio de
módulo en **cualquier** posición, y refusaba una línea tarde (`expected module
name after '#'`, en el token de después). La regla de Rust está en la cabecera
de `Parser::parse`: `#` declara un módulo **sólo si es el primer token del
fichero**; en cualquier otro sitio no empieza ninguna sentencia y cae en el brazo
genérico, `unexpected token: Hash` con la ayuda de «expected statement».

- La última rama del lexer emite `#` en vez de tirarlo.
- `_parseStmt` abre un módulo con `#` sólo en la posición 0, y si no lo refusa
  donde está, con las palabras de Rust. El nombre del token sale del mapa
  `RUST_TOKEN_NAME`, el mismo que ya usa `expected expression, found X`; es un
  nombre interno en los dos motores ([[GLB-028]]), y cuando F3 lo cambie en
  Rust se cambia en un sitio.

`x = 1 #`, `x = 1` seguido de `#{ 2 }`, y `>> "x" ¶` seguido de `# hola` se
refusan en el `#`, con el mismo texto y la misma línea en los tres motores. La
celda pasa a `AGREE`; la matriz se queda en 264 rojas sin que entre ninguna.
Consensus 660/0, `reject` 42/42, inventario sin nada nuevo, las siete
aplicaciones, los 216 ejemplos y el barrido de parseo, idéntico.

### Qué lo sujeta

`refusal/lone-hash-at-end-of-line`, verde.

---

## ZYJS-026 — `#,` y `#^` con `.` o `!` y sin cuenta se refusan con otro texto

**Estado:** **corregido el 2026-09-16** (paso 3.1b)
**Encontrado por:** el paso 3.1, 2026-09-16, midiendo `GLB-021` en todas sus formas

| forma | `zytw`, `zyvm` | `zyjs` |
|---|---|---|
| `#,.\|5\|`, `#,!\|5\|`, `#^.\|5\|`, `#^!\|5\|` | `expected a decimal count after '#,'` (o `'#^'`), con la ayuda que enseña `#,.2\|value\|` | `expected expression, found Hash` |

Los tres refusan. `zyjs` lee la cuenta de `#,.N|` dentro del mismo token, y si
no hay cifras ni nombre antes del `|` no forma el operador: el `#` queda solo y
el parser lo refusa como un `#` suelto ([[ZYJS-025]] B). `#.|5|` y `#!|5|` sí
dicen lo mismo que Rust, y desde el paso 3.1 con la misma ayuda.

### Qué hay que decidir

¿Se da a `#,` y `#^` el mismo rechazo que a `#.` y `#!` —`expected a decimal count
after '#,'` con su ayuda— en el lexer de `zyjs`?

*Decidido el 2026-09-16:* **se corrige ya** (paso 3.1b).

### Corregido el 2026-09-16 (paso 3.1b)

Medido antes, el hueco era de cinco formas y no de cuatro: cuando `#,` o `#^` no
forman el operador, `zyjs` dejaba el `#` solo, también con la cuenta escrita y
sin `|` detrás (`#,.2 5`, `#^!n 5`) y con `#^` seguido de otra cosa (`#^5|`).

Tras intentar leer el operador, el lexer refusa ahora como `parse_format_expr`:
un `.` o `!` sin cuenta es `expected a decimal count after '#,'` (o `'#^'`), con
la ayuda del paso 3.1, y una cuenta sin `|` —o `#^` seguido de otra cosa— es
`expected '|' after format operator`, con la ayuda de Rust. Cada rechazo apunta
donde apunta Rust, a lo que ocupa el sitio de la cuenta o del `|` (un
`posAhead` que salta el blanco como lo salta el lexer de Rust): las cinco formas
coinciden en texto, ayuda, línea y columna.

`#,5|` ya decía lo mismo que Rust y sigue apuntando al operador y no al `5`: es
de las columnas registradas en [[ZYJS-024]].

Por el camino, [[GLB-031]]: con espacios dentro del operador (`#. 2|v|`) los dos
Rust ejecutan y `zyjs` refusa.

### Qué lo sujeta

`syntax-format-convert/format-expects-a-decimal-count`, verde.

---

## ZYJS-027 — `$!!` fuera de una función: `zyjs` escribe `Runtime error: [object Object]`

**Estado:** **decidido y corregido el 2026-09-16** (paso 3.2b), en los tres motores
**Encontrado por:** el paso 3.2, 2026-09-16, probando qué tipos de error se capturan

```zymbol
<# std/io => io
v = io::read("/no/existe/zz.txt")
>> "antes" ¶
v$!!
>> "después" ¶
```

| motor | salida | stderr | estado |
|---|---|---|---|
| `zytw`, `zyvm` | `antes` | nada | 1 |
| `zyjs` | `antes` | `Runtime error: [object Object]` | 1 |

Los tres terminan el programa con estado 1 en el `$!!`, que es «propagar al
llamante», y en el nivel superior el llamante es el sistema. Igual dentro de un
`!? { … } :! ##IO { … }`: un error blando no se lanza, así que el `:!` no lo ve y
el programa acaba igual.

`zyjs` escribe el objeto interno de su señal de propagación en vez de un
mensaje. Los dos Rust no escriben nada: un programa termina en fallo sin decir
por qué.

### Qué hay que decidir

¿Un `$!!` en el nivel superior termina el programa **en silencio** (lo que hacen
los Rust; `zyjs` dejaría de escribir) o **diciendo el error**, p. ej.
`Runtime error: ##IO(No such file or directory (os error 2))` (los tres
escribirían eso)?

*Decidido el 2026-09-16:* **diciendo el error.** Un programa que acaba en fallo
dice por qué.

### Corregido el 2026-09-16 (paso 3.2b)

Un `$!!` que saca un error del nivel superior se convierte en un error de
ejecución, por el mismo canal que cualquier otro:

```
Runtime error: ##IO(No such file or directory (os error 2))
  --> main.zy:4
```

y estado 1. El texto es el del valor, el mismo que imprime `>> v`.

- **TW**: el bucle de nivel superior, donde un `<~` que llega arriba fija el
  estado de salida (GAP-ZYB-006), devuelve ahora un `RuntimeError` situado en la
  sentencia del `$!!` cuando lo que llega es un error.
- **VM**: el `Return` sin marco llamante devuelve un `VmError`, y `run` lo sitúa en
  esa instrucción, compilada desde la línea del `$!!`.
- **`zyjs`**: la señal de propagación recuerda la sentencia más interna que dejó, y
  `run` la convierte en `ZyRuntimeError` cuando llega arriba. Dentro de una función
  la llamada devuelve el valor antes, como siempre.

Igual dentro de un `!?` de nivel superior (la línea es la del `$!!`, dentro del
bloque): un error blando no se lanza y ningún `:!` lo ve, que es [[GLB-032]].
Medido: los tres dan el mismo texto, la misma línea y estado 1; un `$!!` dentro de
una función sigue devolviendo el valor al llamante. `GUIDE.md` § `$!!` lo
documenta. `cargo test` 1039/0, consensus 660/0, `reject` 42/42, `expect`, el
inventario de mensajes, las siete aplicaciones y los 216 ejemplos, en verde.

### Qué lo sujeta

`runtime-errors/propagate-at-top-level`, con `expect = "error"` desde la
decisión, verde.

---

## ZYJS-028 — `$*` acepta una cuenta de repetición que los dos Rust rechazan

**Estado:** **decidido y corregido el 2026-09-18** (paso 3.5d-bis)
**Encontrado por:** el paso 3.5d, 2026-09-18, alineando los textos de `$*`

| programa | `zytw`, `zyvm` | `zyjs` |
|---|---|---|
| `"ab"$* 1.5` | `$* repetition count must be an integer, got Float` | `abab` (la trunca) |
| `"ab"$* -1` | `$* repetition count must be non-negative, got -1` | `""` |

No es un texto distinto: `zyjs` **ejecuta** dos programas que los otros dos
refusan, y el gate no lo ve porque comparar una salida con un error no es una
divergencia que `consensus` mida.

### Qué hay que decidir

¿`zyjs` refusa las dos formas, con los textos del TW —que desde el paso 3.5d ya
da para el receptor—, o son formas del lenguaje y son los dos Rust los que
sobran?

*Decidido el 2026-09-18:* **`zyjs` refusa las dos**, con los textos que ya dan
los dos Rust.

### Corregido el 2026-09-18 (paso 3.5d-bis)

`$*` exige una cuenta entera y no negativa: `$* repetition count must be an
integer, got Float` y `$* repetition count must be non-negative, got -1`. Una
cuenta de 0 sigue dando la cadena vacía, y `"ab"$* 3` sigue dando `ababab`.

Al medirlo salió un error del paso 3.5b en la VM: una cuenta negativa recibía el
mensaje de «no es entero» (`got Int`), porque los dos casos compartían rama. Ya
son dos.

Las dos celdas pasan a `AGREE`, y el eje `runtime-collection-ops` sube de 3 a 20
celdas de acuerdo con los textos del paso 3.5c.

### Qué lo sujeta

`runtime-collection-ops/repeat-count-with-decimals` y
`runtime-collection-ops/repeat-count-that-is-negative`, verdes.

---

## ZYJS-029 — `\` desde una función o una lambda acaba con el nombre de fuera

**Estado:** **corregido el 2026-09-25** (paso P1)
**Encontrado por:** midiendo [`GLB-055`](GLOBAL.md), 2026-09-25

```zymbol
x = 1
g = () -> {
    \x
    <~ "hecho"
}
>> g() ¶
>> x ¶
```

| motor | |
|---|---|
| `zytw`, `zyvm` | `hecho`, `1` |
| `zyjs` | `hecho`, y `use after destruction: variable 'x' was destroyed after its last use` |

Con una función con nombre pasaba igual, y con una constante global (`\K` dentro
de `f`). Dos causas. `collectIdentNames` no contaba el nombre de un `\` (es una
cadena, no un nodo `Ident`), así que la lambda no se llevaba copia de `x`. Y
`Env.destroy` subía por la cadena de entornos **sin detenerse en la frontera**,
cuando `Env.set` sí se detiene. MEM-6: una lambda escribe sólo lo que declara.

### Corregido el 2026-09-25

`collectIdentNames` recoge el nombre de `LifetimeEnd`, y `Env.destroy` se detiene
en `funcBoundary`, como `set`. El `\` de la función con nombre y el de la
constante los refusa ahora el `Checker` antes de ejecutar ([`GLB-055`](GLOBAL.md)).

### Qué lo sujeta

`lifetime/a-lambda-destroys-its-own-copy`,
`lifetime/destroy-a-file-variable-from-a-function` y
`lifetime/destroy-a-constant-inside-a-function`, verdes.

---

## ZYJS-030 — Leer un parámetro destruido dice `is undefined — did you mean 'p°'`

**Estado:** **corregido el 2026-09-25** (paso P4.2)
**Encontrado por:** midiendo [`GLB-055`](GLOBAL.md), 2026-09-25

```zymbol
f(p) {
    \p
    <~ p
}
>> f(1) ¶
```

| motor | |
|---|---|
| `zytw`, `zyvm` | `use after destruction: variable 'p' was destroyed after its last use` |
| `zyjs` | `'p' is undefined — did you mean 'p°' (hot definition)?` |

Dentro de una lambda, leer la copia que destruyó da lo mismo. `Env.get` sólo mira
`wasDestroyed` al llegar a la raíz; el marco de una función termina en su
frontera y lanza antes el texto de «indefinido». Es el resto de `GLB-008` que la
nota final de `ZYVM-005` ya anunciaba para los locales de `zyjs`.

### Qué lo sujeta

`lifetime/read-a-destroyed-parameter` y
`lifetime/read-a-lambda-copy-after-destroying-it`, rojas (`WORDING`).


### Corregido el 2026-09-25 (paso P4.2)

La marca de `\` queda en el entorno donde vivía el nombre: la función, una lambda
o un bloque. `Env.get` la busca ahora en **cada** nivel que atraviesa, y no solo
en la raíz. Al medirlo salió una tercera forma, un local destruido dentro de un
`?` de la función, que con arreglar solo la frontera seguía diciendo `undefined`.
Las formas que no deben fallar siguen igual: revivir un nombre, llamar dos veces
o destruir en una rama que no corre.

Las dos celdas pasan a verde, y hay una nueva:
`lifetime/read-a-block-local-destroyed-inside-a-function`.
---

## ZYJS-031 — El playground traduce por código, y dos códigos los comparten textos distintos

**Estado:** **decidido y corregido el 2026-09-25**
**Encontrado por:** [`GLB-055`](GLOBAL.md), 2026-09-25, al elegir el código de los diagnósticos nuevos

`src/playground/problems.js` no enseña el `message` del motor: si el catálogo
(`data/i18n/playground/*.json`) tiene una entrada para el `code`, pinta **esa**
plantilla. Dos códigos los usan diagnósticos de fallos distintos:

| código | lo que dice el motor | lo que enseña el playground |
|---|---|---|
| `E_SCOPE` | `'x' is read from outside this function` | `cannot access underscore variable 'x' from inner scope` |
| `E_CONST` | `constant 'K' already declared` | `cannot reassign constant 'K'` |

El programa de `E_SCOPE`, entero:

```zymbol
x = 1
f() { <~ x }
>> f() ¶
```

La línea de mandatos y `run_one.mjs` imprimen el `message` y están bien: sólo el
panel de problemas del playground dice otra cosa. Ninguna prueba lo ve, porque
`test_check.mjs` compara `message`, no lo que pinta el panel. Los diagnósticos de
`GLB-055` tienen códigos propios (`E_DESTROY_*`) y no entran en esto.

### Qué hay que decidir

¿Un código por fallo (con su entrada en el catálogo inglés y español), o que el
panel use el catálogo sólo cuando la plantilla inglesa coincide con el `message`?

### Decidido y corregido el 2026-09-25

**Un código por fallo, y una prueba que impide volver atrás.** Antes se midió el
motor entero: de los 6 códigos que emiten más de una frase, solo `E_SCOPE` y
`E_CONST` tenían entrada en el catálogo (los otros 4, sin entrada, enseñan el texto
del motor, que es correcto). Y salió un tercero del mismo tipo: `E_HOT_OUTPUT`
tenía en el catálogo `>> x ¶` con una `x` fija, y el motor le pasaba el nombre
vacío. Con `>> °cuenta ¶` el motor decía `>> cuenta ¶` y el panel, `>> x ¶`.

- `'x' is read from outside this function` pasa a `E_SCOPE_FN`, y `constant 'K'
  already declared` a `E_CONST_REDECL`, los dos con su entrada y su ayuda en
  inglés y en español.
- `E_HOT_OUTPUT` pasa el nombre, y el catálogo dice `>> {name} ¶`.
- `problems.js` pasa los parámetros también a la ayuda, que ahora puede nombrar lo
  que nombra el mensaje (`pasa 'x' como parámetro`).
- `test_i18n_playground.mjs`, sección *one code, one sentence*: un código con
  entrada en el catálogo tiene que emitirse con una sola frase, y los tres casos
  se pintan con el catálogo y se comparan con el mensaje del motor. Comprobado
  que falla al deshacer el arreglo.

Los ficheros que lo enseñan están en `scratchpad/decisiones/3_playground/`.

---

## ZYJS-032 — El error de desestructurar en una constante no lleva línea

**Estado:** **corregido el 2026-09-25** (paso P4.3)
**Encontrado por:** paso G5.3 ([`GLB-040`](GLOBAL.md)), 2026-09-25

```zymbol
PI := 3
[PI, b] = [1, 2]
>> b ¶
```

| motor | |
|---|---|
| `zytw`, `zyvm` | `cannot reassign constant 'PI'`, `--> fichero:2:1` |
| `zyjs` | el mismo texto y la misma ayuda, **sin** línea `-->` |

El `Checker` pasa el nodo de la desestructuración como posición, y ese nodo no
lleva `line`: `posOf` devuelve `null`. El playground no puede marcar la línea.

### Qué lo sujeta

`isolation/const-refuses-to-be-destructured-into`, roja (`DIVERGE`).


### Corregido el 2026-09-25 (paso P4.3)

`Checker.posOf` toma `zyLine` cuando el nodo no trae `line`, que es la posición que
`parseStmt` estampa en cada sentencia. El cambio es general y se midió así: sobre
el corpus, `reject/` y `ZyDDT/generated`, los diagnósticos de `zyjs` con el mismo
mensaje y la misma línea que Rust pasan de **230 a 240**, sin ninguna diferencia
nueva. Además de este, lo arregla en los 14 `unused variable` que salían sin línea y en
el `<~` de salida no entera (`E-EXIT-TYPE`).

La celda sigue roja por otra cosa, [`GLB-061`](GLOBAL.md): Rust avisa de la constante
sin usar y `zyjs` no.
---

## ZYJS-033 — Un `*` donde va un patrón: `zyjs` dice `expected expression`

**Estado:** **corregido el 2026-09-25** (paso P4.5)
**Encontrado por:** paso G5.5 ([`GLB-028`](GLOBAL.md)), 2026-09-25

```zymbol
?? 3 { * => 1 }
```

| motor | |
|---|---|
| `zytw`, `zyvm` | `expected pattern, found '*'` |
| `zyjs` | `expected expression, found '*'` |

Anterior a `GLB-028`: antes los dos decían `found Star`, con la misma diferencia
delante. `zyjs` lee el patrón de un brazo con el parser de expresiones y el
refuso sale de allí.

### Qué lo sujeta

`refusal/match-arm-with-a-star`, roja (`WORDING`).


### Corregido el 2026-09-25 (paso P4.5)

Antes de pasarle un brazo al parser de expresiones, `parseMatchPatternPrimary` mira
si el token puede empezar un patrón, con la lista de `parse_pattern_primary`. Si no
puede, refusa con el texto de Rust: `expected pattern, found '*'`. `-` y `(` pasan
como antes, porque los dos Rust los refusan y eso lo decide el autor
([`GLB-062`](GLOBAL.md)). Al medir salió también [`ZYJS-038`](zyjs.md).
---

## ZYJS-034 — `zyjs` no sabe que el iterador de un rango es un Int

**Estado:** **corregido el 2026-09-25** (paso P4.4)
**Encontrado por:** preparando la decisión de GLB-043 (caso Unit), 2026-09-25

```zymbol
x = "a"
@ i:1..2 {
    x = i
}
>> x ¶
```

| motor | |
|---|---|
| `zytw`, `zyvm` | `warning: type mismatch: 'x' was String but assigned Int` |
| `zyjs` | ningún aviso |

En el mismo bucle, `x = 5` y `x = n` (con `n = 3` fuera) sí avisan en `zyjs`: lo que
no infiere es el tipo del iterador. Resto de [`GLB-043`](GLOBAL.md), que alineó
seis formas y no esta.

### Qué lo sujeta

`type-change/loop-iterator`, roja (`WRONG`: `zyjs` no llega a `warn`).


### Corregido el 2026-09-25 (paso P4.4)

El `Checker` declara el iterador de un rango con `infType = 'Int'`. Medido en 511
ficheros del corpus, de `reject/` y de ZyDDT con condiciones, rangos o `##_`: el
número de avisos de cambio de tipo y de condición es igual en `zyjs` y en Rust en
todos. La celda pasa a verde.
---

## ZYJS-035 — `？ x > 1 {` se refusa con otro texto

**Estado:** **corregido el 2026-09-26**: la raíz era la gramática de la sentencia, no el texto
**Encontrado por:** preparando la decisión de los caracteres confundibles, 2026-09-25

```zymbol
x = 5
？ x > 1 {
    >> "mayor" ¶
}
```

| motor | |
|---|---|
| `zytw`, `zyvm` | `unexpected token: '{'` (columna 9) |
| `zyjs` | `expected expression, found '>'` (columna 5) |

`？` (U+FF1F) es un carácter de nombre para los dos lexers, así que el refuso cae
más tarde y en sitios distintos. Ninguno de los dos nombra el carácter; eso le
toca a la regla de confundibles que el autor escribe en `SYMBOLS.md` §2, y
cuando exista esta ficha probablemente se cierre con ella.

### La raíz

No era el texto. `zyjs` no sabía leer `x > 1` como sentencia: tras el nombre
paraba en el postfijo, así que refusaba `x > 1` en el `>` y partía `x + 1` en `x`
y `+1`. Los dos motores de Rust leían la expresión entera y la aceptaban callados.

| sentencia | `zytw`, `zyvm` antes | `zyjs` antes |
|---|---|---|
| `x > 1` | corre, sin aviso | `expected expression, found '>'` |
| `x + 1` | corre, sin aviso | `x` (avisa) y luego `+1` |
| `-x`, `!b`, `+x` | `unexpected token` | corre |
| `{ … }` suelto | `unexpected token: '{'` | `expected expression, found '{'` |

### Decisión del autor (2026-09-26)

Una expresión que empieza por un nombre es **válida y avisa**, igual que ya avisaba
`x` suelto: `this statement does nothing: `>` computes a value and it is discarded`.
El aviso solo salta si la expresión está hecha de nombres, literales y operadores
aritméticos, de comparación o lógicos: una llamada dentro puede estar ahí por su
efecto. En una comparación o una lógica, la ayuda propone `? condition { … }`.

Medido antes de implementarlo: ningún `.zy` del workspace (2926) dispara el aviso,
y el barrido del parser de `zyjs` sin posiciones solo cambia en esta celda.

### Qué se cambió

- `zymbol-semantic`: `pure_statement_op` y el aviso.
- `zyjs`: la sentencia que empieza por un nombre se relee con la gramática completa
  cuando la sigue un operador binario, también en la línea siguiente, como en Rust.
  El Checker da el mismo aviso. `-`, `+`, `!` y `{` no empiezan una sentencia, y
  una llamada seguida de un operador se refusa aunque este esté en otra línea.

### Qué lo sujeta

`refusal/fullwidth-question-mark`, en verde. También cuatro celdas de
`syntax-expressions`: `bare-comparison-is-a-statement-that-does-nothing`,
`bare-arithmetic-continues-across-a-line`, `statement-opening-with-a-sign` y
`statement-opening-with-a-brace`.

---

## ZYJS-036 — `zyjs` no avisa de una condición que vale Unit

**Estado:** **corregido el 2026-09-25** (paso P4.4)
**Encontrado por:** midiendo las formas vecinas del caso Unit de [`GLB-043`](GLOBAL.md), 2026-09-25

```zymbol
x = 1
x = ##_
? x {
    >> "si" ¶
}
```

| motor | |
|---|---|
| `zytw`, `zyvm` | `warning: if condition should be Bool, got Unit` |
| `zyjs` | ningún aviso |

### Qué lo sujeta

`type-change/a-condition-on-an-emptied-variable`, roja.


### Corregido el 2026-09-25 (paso P4.4)

`staticTypeName` lee el tipo de la **última** asignación (`infType`), como el
entorno de tipos de Rust, y no el registro de literales que coinciden
(`litType`). Ese registro se borraba con `x = 1` seguido de `x = ##_`, y la condición
callaba. Misma medida que ZYJS-034: los 511 ficheros cuentan igual. La celda pasa a
verde.
---

## ZYJS-037 — Una salida `>>` en varias líneas perdía el resto en silencio

**Estado:** **decidido y corregido el 2026-09-25** (paso P4.5)
**Encontrado por:** el barrido de parseo del paso P4.5, al romper `GoL/εκκίνηση.zy`

```zymbol
x = 5
>> "valor: " x
   " unidades" ¶
```

| motor | |
|---|---|
| `zytw`, `zyvm` | `valor: 5 unidades` |
| `zyjs` | `valor: 5` |

`zyjs` terminaba la salida al final de la línea, y la continuación quedaba como una
sentencia suelta que no hacía nada. `GoL` la usa en `εκκίνηση.zy` y en
`μέτρηση/όλα.zy`, así que en el playground salía cortado. Ningún diferencial lo veía,
porque el corpus no tenía ninguna salida en varias líneas.

### Decidido por el autor

**La regla de Rust** (`parse_output`): el salto de línea no termina una salida.
Termina en `¶`, `\\`, `}`, `;`, otro `>>`, o ante lo que empieza una sentencia: una
palabra de sentencia o un nombre al que se asigna. El autor aceptó también lo que
esa regla trae consigo: una llamada en la línea siguiente de un `>>` sin `¶` entra en
la salida, y se imprime su valor.

### Corregido

`parseOutput` corta por token y no por línea: `OUTPUT_END` más `Parser.ASSIGNING`.
El refuso de una comparación dentro de la salida vale ahora en cualquier línea,
también como en Rust. Barrido de parseo: cambian los dos ficheros de GoL, y ninguno
más. Tres celdas en `syntax-io`: la continuación, la llamada absorbida y el corte
ante una asignación.

---

## ZYJS-038 — Un brazo con valor y bloque (`patrón => valor { … }`) no se parsea

**Estado:** **decidido y corregido el 2026-09-26** (paso P4.8)
**Encontrado por:** el barrido de parseo del paso P4.5

```zymbol
g = ?? 92 {
    90..100 => 'A' { >> "bien" ¶ }
    _       => '?' { >> "otro" ¶ }
}
>> g ¶
```

| motor | |
|---|---|
| `zytw`, `zyvm` | `bien`, `A` |
| `zyjs` | `expected pattern, found '{'` (antes `expected expression`) |

La usa `interpreter/examples/phase11/05_grade_calculator.zy`. Además, la exclusión de
`corpus/scope04_match_block.zy` para `zyjs` da otra razón (`ANSI_FORMAT`), y detrás
de esa razón está esta divergencia: una exclusión cuya razón ya no es la verdadera.

### Qué lo sujeta

`runtime-match-patterns/match-arm-with-a-value-and-a-block`, roja.

### Decidido y corregido el 2026-09-26 (paso P4.8)

**Medido:** la forma solo funcionaba entera en el TW. La VM se saltaba el bloque en silencio
([`ZYVM-009`](zyvm.md)) y `zyjs` ni la parseaba. `GUIDE.md` no la documenta, y en todo el
workspace la usaban dos ficheros.

**Decidido por el autor:** se mantiene en los tres, porque el AST de Rust la modela a
propósito (`MatchCase` tiene `value` y `block`) y permite algo que no tiene otra forma: dar
un valor **y** hacer un efecto en el mismo brazo. El orden es el del TW: primero el valor,
luego el bloque, y el brazo devuelve el valor. Documentarla en `GUIDE.md` le toca al autor.

**Corregido:** el parser de `zyjs` lee el bloque de efecto después del valor, y el intérprete
lo ejecuta en los dos caminos, como sentencia y como expresión. Al tocar el `Checker` salió
una **zona ciega**: esperaba el cuerpo de un brazo como un array, y el parser lo guarda como
`{type, …}`, así que **un brazo con bloque no se revisaba nunca antes de ejecutar**. Un
`>> nada` en un brazo que no corre pasaba sin error, donde Rust lo refusa. Ahora el `Checker`
revisa el bloque, el valor y el bloque de efecto. Barrido de parseo: cambian exactamente los
dos ficheros que usan la forma, que ahora parsean. Al quitar el refuso de `>>|` sin terminal
(GLB-068) caducó la exclusión de `manual/tui/06_tui_block.zy` para `zyjs`, y se retiró.

---

## ZYJS-039 — `zyjs` no comprueba cuántos parámetros tiene la lambda de `$>` y de `$|`

**Estado:** **corregido el 2026-09-26** (paso P4.8)
**Encontrado por:** paso P4.6, midiendo las llamadas a un valor con otro número de argumentos

```zymbol
f = (a, b) -> a + b
r = [1, 2]$> f
>> r ¶
```

| motor | |
|---|---|
| `zytw`, `zyvm` | antes de ejecutar: `map lambda must have exactly 1 parameter, got 2` |
| `zyjs` | en ejecución, dentro de la lambda: `+ is arithmetic only — …` |

El analizador de Rust lo comprueba para `$>`, `$|` y `$<` (`type_check.rs`), y `zyjs`
solo para `$<`, en ejecución y con otro texto.

### Qué lo sujeta

`runtime-functions-hof/map-with-a-two-parameter-lambda`, roja.

### Corregido el 2026-09-26 (paso P4.8)

`checkHofArity` en el `Checker`, con los tres textos de Rust. Se decide sobre una lambda
escrita en el sitio o sobre una variable que guarda una: una asignación anota ahora
`lambdaArity`. Una función con nombre no se comprueba, igual que en Rust. El código
`E_HOF_ARITY` agrupa tres frases, así que va en la lista `ENGINE_WORDS` de
`test_i18n_playground` (el panel muestra el texto del motor), no en el catálogo.

Al medir salió la forma hermana de [`GLB-063`](GLOBAL.md): una **función con nombre** de dos
parámetros pasada a `$>`. El TW la refusaba (`lambda expects 2 arguments, got 1`). La VM y
`zyjs` la llamaban con un argumento de menos y fallaban después. Ahora cuentan los
argumentos `call_callable` (la VM, en todas las llamadas de `$>`, `$|`, `$<` y `$^`) y
`callFunc` (`zyjs`, en todas las llamadas a una función de usuario, `|>` incluido). Las
siete aplicaciones corridas en el TW y `zyjs`, antes y después: idénticas.

---

## ZYJS-040 — `m.nada()` sobre un módulo: `zyjs` lee el punto como una constante

**Estado:** **corregido el 2026-09-26** (paso P4.8)
**Encontrado por:** midiendo [`GLB-066`](GLOBAL.md)

```zymbol
<# ./m/saludo => m
>> m.nada() ¶
```

| motor | |
|---|---|
| `zytw`, `zyvm` | `module 'm' does not export function 'nada'` |
| `zyjs` | `Module 'm' has no constant 'nada'. Available constants: none` |

### Qué lo sujeta

`runtime-modules-scripts/dot-call-of-a-function-the-module-does-not-export`, roja.

### Corregido el 2026-09-26 (paso P4.8)

En `CallExpr`, un `alias.f` sobre un alias de módulo se evalúa como `alias::f`, porque la
llamada pide una función. Es lo mismo que decide el TW desde GLB-066. La lectura `m.nada`
sigue diciendo `has no constant` en los tres. Al medirla salió que la VM la refusa antes
de ejecutar y los otros dos en ejecución: [`ZYVM-008`](zyvm.md).

---

## ZYJS-041 — `zyjs` no parseaba `</ ruta />`

**Estado:** **corregido el 2026-09-26**
**Encontrado por:** registrado dos veces sin ficha propia: en las notas de la F3
(«`zyjs` no implementa `</ ruta />`») y en GLB-052 («Lo que NO era redacción»)

### Qué se observa

`zyjs` no tenía token para `</`, así que el `<` caía en la expresión y todo acababa
en `expected expression, found '<'`: el programa válido y los dos mal formados.

| programa | `zytw`, `zyvm` | `zyjs` antes |
|---|---|---|
| `x = </ />` | `expected file path after </` | `expected expression, found '<'` |
| `x = </ ./a.zy` | `unterminated execute expression` | lo mismo |
| `x = </ ./a.zy />` | corre el fichero | lo mismo |

El tercero hacía que el panel del playground refusara como error de sintaxis un
programa que el CLI acepta.

### Qué se cambió

El lexer lee la ruta cruda hasta `/>`, como los de Rust, y el parser da los dos
refusos con las mismas palabras y la misma ayuda. Al ejecutarse, un subscript falla:
`cannot run '<ruta>': a subscript runs another file as a process, and the browser has
none`. Es un mensaje que solo tiene `zyjs`, como el de `std/db`, y está en la línea
base del inventario. La exclusión `SUBSCRIPT` sigue en pie, porque lo que excluye es
la ejecución.

Barrido del parser sin posiciones: cambian 14 ficheros. Doce pasan de `ERR` a `OK`,
y todos son programas con un subscript válido (`vscode/syntax_test.zy`,
`corpus/i18n/test_execute.zy`, …). Los otros dos son estas dos celdas, que pasan de
`ERR` a `ERR` con el texto de Rust.

### Qué lo sujeta

`syntax-io/execute-without-a-path` y `syntax-lexer/unterminated-execute-expression`,
en verde.

---

## ZYJS-042 — Una desestructuración en un bloque crea nombres nuevos en vez de escribir los de fuera

**Estado:** **corregido el 2026-09-26**
**Encontrado por:** renombrando la variable de la nave de Klingon Galaxy (GLB-070): `zyjs`
avisaba `unused variable` en `hov_veS.zy:169` y `zymbol check` no

```zymbol
f(a, b) { <~ (a, b) }
x = [1]
n = 0
@ 2 {
    ? #1 {
        (x, n) = f(x, n)
    }
    >> x n ¶
}
```

| motor | |
|---|---|
| `zytw`, `zyvm` | sin avisos |
| `zyjs` | `unused variable 'x'` y `unused variable 'n'` |

La salida es la misma en los tres: solo cambian los avisos. El Checker registra los
nombres de la desestructuración con `define` en el marco del bloque, y así crea una
sombra que muere sin leerse. La asignación simple (`x = …`) tenía el mismo fallo, y lo
corrigió `defineOrKeep`.

### Qué lo sujeta

`syntax-variables/destructure-in-a-block-onto-outer-names-warns-nothing`, en verde.

### Corregido el 2026-09-26

El Checker registraba los nombres de la desestructuración con `define`; ahora usa
`defineOrKeep`, como la asignación simple: un nombre que ya se ve se escribe, no se tapa.
Desaparece también el aviso de Klingon Galaxy (`hov_veS.zy:169`).

---

## ZYJS-043 — Una función que nadie llama: `unused variable`

**Estado:** **corregido el 2026-09-26**
**Encontrado por:** al reducir ZYJS-042

```zymbol
g(a) { <~ a }
>> 1 ¶
```

| motor | |
|---|---|
| `zytw`, `zyvm` | sin avisos |
| `zyjs` | `unused variable 'g'` |

Hay dos diferencias. Rust no avisa de una función sin llamar, y aunque avisara, `g` no
es una variable.

### Qué lo sujeta

`syntax-variables/a-function-never-called-is-not-an-unused-variable`, en verde.

### Corregido el 2026-09-26

`pop()` ya no avisa de un registro de función (`isFn`), como no avisaba de un alias ni
de un parámetro de lambda.

---

## ZYJS-044 — `v = °m` sobre la variable del bucle: `unused variable 'm'`

**Estado:** **corregido el 2026-09-26**
**Encontrado por:** la revisión de las nueve LDV: `ZyBank/pruebas/verificación_almacén.zy:387`

```zymbol
xs = [1, 2]
v = 0
@ m:xs {
    ? m > 1 { v = °m }
}
>> v ¶
```

Rust no avisa de nada; `zyjs` avisaba `unused variable 'm'`. El Checker definía `m` otra
vez en la frontera cada vez que veía el `°` prefijo, aunque `m` ya estuviera a la vista. El
intérprete solo lo define si no existe (`if (!exists)`), y ahora el Checker hace lo mismo.

### Qué lo sujeta

`syntax-variables/prefix-hot-read-of-a-loop-variable-warns-nothing`, en verde.

---

## ZYJS-045 — El aviso de dirección del rango, sin fichero ni columna

**Estado:** **corregido el 2026-09-26**
**Encontrado por:** la revisión de las nueve LDV: los tres ficheros de Zofia que divergían entre
`zytw` y `zyjs` (`matmul.zy`, `perdida_mse.zy`, `tensor_ops.zy`)

`@ i:1..n` con `n` que no se lee en el fuente avisa en los tres motores. Rust dice
`--> matmul.zy:6:9`, y `zyjs` decía `--> line 6`. Un literal no guarda su posición en
`zyjs`, así que el parser anota ahora en el bucle dónde empieza el rango (`rangeAt`), en
la forma con etiqueta y en la forma sin ella.

### Qué lo sujeta

`diagnostic/range-direction-warning-points-at-the-range`, en verde.

---

## ZYJS-046 — Un acumulador `°s` que nadie lee: `zyjs` no avisa

**Estado:** **corregido el 2026-09-27**
**Encontrado por:** el programa de control de ZYJS-044

```zymbol
total = 0
@ i:1..3 {
    s = °s i
    total = total + i
}
>> total ¶
```

| motor | |
|---|---|
| `zytw`, `zyvm` | `unused variable 's'` |
| `zyjs` | nada |

Es el caso contrario de ZYJS-044: aquí el nombre no existía, así que el `°` sí lo define,
pero el Checker cuenta como lectura el `s` del lado derecho.

### Qué lo sujeta

`syntax-variables/prefix-hot-accumulator-nobody-reads-warns`, en verde.

### Corregido el 2026-09-27

Cuando una asignación `s = °s …` da origen al acumulador, el Checker lo define en la propia
sentencia y, al terminarla, deja su marca de «usado» como estaba: ni el `s` del lado derecho
ni la asignación cuentan como lectura, y una lectura posterior sí. El aviso sale donde lo pone
Rust, en la asignación (`3:5`). Programas de control: con `>> total s ¶` después del bucle no
avisa, y la forma `c = °c + 1` avisa igual que en Rust.

---

## ZYJS-047 — Un nombre `_` en la cabecera de un bucle: `cannot access underscore variable`

**Estado:** **corregido el 2026-09-26**
**Encontrado por:** la revisión de las nueve LDV. Los tres ficheros de Zofia que divergían no
lo hacían por la columna del aviso (ZYJS-045), que era lo que se veía primero, sino por esto:
`produc_punto` declara `_n = a$#` y recorre `@ i:1.._n`.

```zymbol
_xs = [1, 2]
@ x:_xs { >> x ¶ }
```

| motor | |
|---|---|
| `zytw`, `zyvm` | `1`, `2` |
| `zyjs` | `cannot access underscore variable '_xs' from inner scope`, antes de ejecutar |

El Checker abría el marco del bucle antes de revisar su cabecera, así que el iterable, los
límites del rango y la condición se leían «desde dentro». Ahora solo el cuerpo está dentro,
como en los dos motores de Rust.

### Qué lo sujeta

`syntax-variables/underscore-name-in-a-loop-header-is-read-where-the-loop-stands`, en verde.

---

## ZYJS-048 — Sin inferencia de tipos de parámetro: `zyjs` ejecuta, con sus efectos, lo que los motores Rust rechazan antes de empezar

**Estado:** **corregido 2026-10-05 (paso P2, ZYJS-048)** — decidido por el autor: el rechazo estático de Rust es la regla
**Encontrado por:** el cruce del 2026-10-01 de las exclusiones `ANSI_FORMAT` de ZyQuality con
`zyddt ask`: `corpus/memory02_function_isolation.zy` divergía (concatenaba cadenas con `+`,
un fósil; se reescribió el 2026-10-02 y con él desapareció lo único que lo preguntaba)

```zymbol
f(v) {
    <~ v + 1
}
>> "antes" ¶
>> f("a") ¶
```

| motor | respuesta |
|---|---|
| `zytw`, `zyvm`, `zymbol check` | estático: `argument 1 has type String, but function 'f' expects Number` — no imprime nada |
| `zyjs` | imprime `antes` y falla **en ejecución**: `+ is arithmetic only — use juxtaposition…` |

### Causa

El analizador de Rust infiere el tipo de un parámetro por su uso en el cuerpo (`v + 1` ⇒
`Number`) y comprueba cada llamada contra él. `checkSource` de `zyjs` no tiene esa
inferencia — es la misma ausencia que ya obliga a la entrada aceptada de la aridad,
`expected signature: g(Number, Number)` ([`GLOBAL.md`](GLOBAL.md)) —, así que la llamada
pasa el análisis y el programa corre hasta el `+`.

Es la dirección permisiva del navegador: lo escrito en el playground **hace cosas** —
imprime, escribe — antes de fallar, y en el CLI no empieza.

### Arreglo propuesto

Portar a `checkSource` la inferencia de parámetros del analizador de Rust, o decidir que el
lenguaje no la exige estáticamente y que el rechazo temprano de Rust es una cortesía. Lo
primero es lo coherente con que `check` sea la frontera. Propuesta, no decisión.

### Qué lo sujeta

`refusal/argument-type-inferred-from-the-body`, que hasta la decisión llevaba
`open_finding = "ZYJS-048"`.

### Decidido el 2026-10-05

Es la segunda pregunta de `C-TYP-2` (`zymbol-design/CANDIDATES.md`): ¿el comportamiento de
Rust es **la regla**, o *rechazado* es la regla y el momento una libertad de implementación?
Opción 1 de tres: **Rust es la regla**, y `zyjs` era un hueco. Las otras eran aceptar *refused*
como regla (y rechazar este hallazgo) y aplazarlo hasta `C-TYP-3`. Alcance medido antes: en las
3126 fuentes del workspace sólo dos programas llegaban al diagnóstico, la celda y la sonda
`C-TYP-2/p1`. La frase de la premisa (`TYP-2`) es del autor y va en su propio commit; esta
corrección no toca `zymbol-design/`.

`checkSource` de `zyjs` (`Checker` en `web/src/zymbol/zymbol.js`) infiere ahora la firma de cada
función de nivel superior, en orden de declaración, con las reglas de `infer_function_signature` y
`collect_constraints_*` de `type_check.rs`, incluido lo que **no** mira: un grupo entre
paréntesis no se recorre, `==` y la yuxtaposición no restringen, una comparación sólo restringe
contra un literal, una función declarada después no aporta nada, `x += v` y `v++` son una
asignación de `v + …`, y un `??` restringe como sentencia y no como valor. Dentro del cuerpo, un
parámetro tiene su tipo inferido, así que pasarlo donde se espera otro también se rechaza. El
tipo del argumento lo da una función aparte (`argType`) para no tocar `inferType`, que lee el
aviso de cambio de tipo. Código nuevo `E_ARG_TYPE`, con su entrada en el catálogo del playground
en inglés y en español.

Medido: 44 sondas con cada clase de restricción, idénticas a `zymbol check` salvo dos programas
que ya son erróneos por otra causa (un elemento sin definir, que Rust nombra `[?]`, y un nombre
que es variable y función a la vez). Barrido de los 3146 `.zy` del workspace, diagnóstico por
diagnóstico: **idéntico** en los dos motores — sale en los mismos tres ficheros (la celda, la
sonda y `zyV.zy` de la raíz) y en ningún otro. Ningún aviso de más.

Lo sujetan, en `refusal`: `argument-type-inferred-from-the-body` y seis más —
`…-bool-from-a-logical-operator`, `…-from-an-ordering-against-a-literal`,
`…-from-a-dictionary-key`, `…-passed-on-to-another-function`,
`…-of-an-inferred-parameter-passed-on`— y el control `argument-type-what-does-not-constrain`,
con las formas donde un port avisaría de más. `expect` sólo afirma la categoría; lo estático lo
sujeta la salida, que se compara: `antes` sólo lo imprime un motor que ejecutó antes de rechazar.

---

## ZYJS-049 — Cuatro operandos que Rust sabe nombrar y `zyjs` no: el literal `[]`, el iterador de un `@` nuevo, un nombre que guarda una lambda y uno leído con `<<`

**Estado:** **corregido 2026-10-06 (paso P3.15)** — decidido por el autor el 2026-10-06: nombrar los cuatro
como Rust
**Encontrado por:** al medir las vecinas de [`GLB-096`](GLOBAL.md) (paso P3.12, 2026-10-06)

```zymbol
!? {
    >> ([] - 1) ¶
} :! {
    >> "refused" ¶
}
```

`zymbol check` avisa `arithmetic operation on non-numeric type: [Any]`; `zyjs`, nada.

Desde `GLB-096`, `zyjs` lee un nombre por el tipo que guarda ahora, y en las sondas de las vecinas coincide
con Rust salvo en cuatro sitios. En los cuatro calla donde Rust avisa, porque no sabe nombrar el tipo del
operando:

| programa | `zymbol check` | `zyjs` | por qué calla |
|---|---|---|---|
| `[] - 1` | `[Any]` | nada | `staticKind` toma el tipo común de los elementos (`arrayElemKind`); sin elementos no hay ninguno. Guardado en un nombre sí lo nombra: `x = []` · `x - 1` avisa `[Any]` desde `GLB-096` |
| `f() { @ c:"ab" { c - 1 } }` | `Char` | nada | un iterador cuyo nombre es nuevo se define sin tipo (`define`); sólo uno que ya existía recibe el del elemento (`assignIterator`), y ese sí avisa `Char` |
| `x = 1` · `x = () -> 1` · `x - 1` | `() -> Int`, y el cambio de tipo | nada | `argType` no nombra el tipo de una lambda, así que tampoco avisa del cambio de tipo |
| `<< f` · `f * 2` | `String` | nada | un nombre leído con `<<` no recibe tipo |

Ninguno avisa de más: es silencio, que siempre está permitido. Lo que tiene que guardar un nombre leído
con `<<` lo decidió [`GLB-098`](GLOBAL.md) el 2026-10-06: el tipo que lee la marca (`<<` y `##"` String,
`###` Int, `##.` Float, `##'` Char) y «no se sabe» para `#|…|`.

### Qué hay que decidir

- que `zyjs` nombre los cuatro como Rust: `[]` como `[Any]`, el iterador nuevo con el tipo de su
  elemento, la lambda por su firma, y la entrada con el tipo que fije `GLB-098` (Recomendado). La lambda
  es la de más trabajo: hay que inferir su retorno, como ya hace `funcReturnType` para las funciones;
- sólo los tres primeros, y la lambda queda como límite de este analizador;
- ninguno: son los límites de lo que `zyjs` sabe nombrar.

### Corrección

En `web/src/zymbol/zymbol.js`:

- **`[]`** escrito como literal es `[Any]` en `operandTypeName`;
- **el iterador de un `@` nuevo** recibe el tipo de su elemento (`iteratorElemType`), como ya hacía el de
  un rango (ZYJS-034);
- **una lambda tiene tipo**, `(Any, …) -> R`, como la nombra `infer_expr`: cada parámetro `Any`, y `R` lo
  que da el cuerpo — una expresión, o los `<~` de un bloque, Unit si no hay ninguno (`lambdaType`, con el
  recorrido de `funcReturnType` sacado a `returnTypeOfBlock`). El cuerpo lee los nombres de fuera
  (MEM-6), y un `+` con un lado `Any` da `Any`, como en Rust. Donde este análisis no sabe qué da el
  cuerpo, calla en vez de nombrarlo distinto;
- **un nombre leído con `<<`** guarda lo que lee su marca, con los tipos de [`GLB-098`](GLOBAL.md);
- `Any` encaja con todo en las dos relaciones, como en Rust.

### Lo que salió al medir

El primer barrido, con sólo lo de arriba, ganó **12 errores que Rust no da**: `E_ARRAY_MIX` sobre arrays
de lambdas, `[(x) -> x + 1, (x) -> x * 2]`, en seis ficheros (el curso, el tour del playground, el
corpus). El chequeo comparaba los nombres de los tipos, y `(Any) -> Any` y `(Any) -> Int` son la misma
función para `types_compatible_static`, que acepta `Any` a cualquier profundidad. Ahora el chequeo de
elementos y el de argumentos usan esa relación (`typesCompatibleStatic`, parte por parte); el cambio de
tipo sigue con la otra, `is_compatible_with`, que compara una función entera.

Eso cerró además una divergencia: `[(a) -> a, () -> 1]` y `[() -> 1, () -> "s"]` los rechazan los motores
Rust, y `zyjs`, que no nombraba ninguna lambda, los ejecutaba.

Barrido de `checkSource` sobre los 3213 `.zy` del workspace, antes y después: gana **cinco**
diagnósticos, los de las celdas de este hallazgo, iguales a los de Rust en línea y texto; no pierde
ninguno. Las 33 sondas de [`GLB-096`](GLOBAL.md) y 17 de lambdas — anidadas, de bloque, con colecciones,
la entrada `##'` — dan lo mismo que Rust, palabra por palabra.

Una de esas 17 coincide en algo dudoso: `f = (a) -> a` · `f = (b) -> b * 2` avisa `type mismatch: 'f'
was (Any) -> Any but assigned (Any) -> Int` en los tres motores: [`GLB-100`](GLOBAL.md).

### Qué lo sujeta

`runtime-operators/arithmetic-on-an-empty-array-literal`, `arithmetic-on-a-new-iterator`,
`arithmetic-on-a-name-holding-a-lambda`, `runtime-io/text-input-in-arithmetic` y
`typed-char-input-in-arithmetic` (`expect = "warn"`), ya sin `open_finding`; y en `collections`, de
COL-3, `lambdas-of-one-shape-are-not-a-mix` (`expect = "ok"`), `lambdas-of-another-arity-are-checked` y
`lambdas-returning-another-type-are-checked` (`expect = "error"`). Con el `zyjs` de antes dan WRONG
siete; con sólo la primera mitad de la corrección, el control.

---

## ZYJS-050 — `zyjs` acepta como sentencia nueve expresiones que los motores Rust rechazan al parsear

**Estado:** **corregido 2026-10-07** — decidido por el autor el 2026-10-07: `zyjs` las rechaza como Rust
**Encontrado por:** al medir las vecinas de [`GLB-097`](GLOBAL.md) (paso P3.13, 2026-10-06), con un
subíndice escrito como sentencia

```zymbol
x = 3
>> x ¶
##_
>> "sigue" ¶
```

`zytw` y `zyvm` lo rechazan antes de ejecutar: `error: unexpected token: '##_'`, con la guía `expected
statement (>>, <<, ?, ??, @, @!, @>, !?, <~, ¶, \, or identifier)`. `zyjs` lo ejecuta, imprime `3` y
`sigue`, y descarta el valor.

Una sentencia empieza por una marca o por un nombre. Estas nueve expresiones no, y sólo `zyjs` las acepta
en ese sitio:

| primera línea de la sentencia | `zytw`, `zyvm` | `zyjs` |
|---|---|---|
| `##_` | `unexpected token: '##_'` | la ejecuta |
| `##Parse("x")` | `unexpected token: '#'` | la ejecuta |
| `#\|"5"\|` | `unexpected token: '#\|'` | la ejecuta |
| `#.2\|5\|`, `#!2\|5\|` | `unexpected token: '#.'`, `'#!'` | las ejecuta |
| `#,\|5\|` | `unexpected token: '#,'` | la ejecuta |
| `0x\|255\|`, `0d\|"65"\|` | `unexpected token: '0x'`, `'0d'` | las ejecuta |
| `</ hola.zy />` | `unexpected token: '</ hola.zy />'` | la ejecuta, y falla porque el navegador no puede correr un subíndice |

Las demás que empiezan por una marca las rechazan los dos (`5`, `"x"`, `(1 + 2)`, `[1, 2]`, `#1`, `'c'`,
`##.\|5\|`, `###\|"5"\|`, `#?`) o las aceptan los dos, porque son sentencias (`<\ "echo hi" \>`,
`>< a`, `°z = 1`).

### Qué hay que decidir

- que `zyjs` las rechace como Rust: el valor de una expresión que nadie usa se pierde, y la regla del
  parser de Rust ya dice qué empieza una sentencia (Recomendado);
- que los motores Rust las acepten, con el aviso `this statement does nothing` que ya dan para un nombre
  suelto.

### Corrección

`Parser.parseStatement` (`web/src/zymbol/zymbol.js`) rechaza al empezar una sentencia los tokens `UNIT`,
`ERRCON`, `DATA_OP` y `EXECUTE`, igual que ya rechazaba un literal, un signo o `{`, con las palabras del
parser de Rust: `unexpected token: …` y la guía `expected statement (…)`. `Parser.tokenSpelling` escribe
cada token como `TokenKind::quoted` en Rust: `'##_'`; `'#'` para un `##Kind(…)`; `'#|'`, `'#.'`, `'#!'`,
`'#,'` y `'#^'` para un operador de valor; `'0x'`, `'0b'`, `'0o'` y `'0d'` para una conversión de base; y el
subíndice entero, `'</ app.zy -L es />'`. Las 19 variantes medidas dan el mismo mensaje en los dos.

Barrido de `checkSource` sobre los 3230 `.zy` del workspace, antes y después: gana **ocho** rechazos, los de
las celdas de este hallazgo, iguales a los de Rust en línea y texto, y no pierde nada. Ningún programa del
workspace escribía una de estas formas como sentencia.

### Qué lo sujeta

Las nueve celdas `refusal/*-as-a-statement`, ya sin `open_finding`: con el `zyjs` de antes, ocho dan WRONG y
la del subíndice DIVERGE. Ésta existe desde la corrección: rechazado antes de ejecutar, ya no necesita el
subíndice que el navegador no puede correr.

---

## ZYJS-051 — Un `??` escrito como sentencia en el que no encaja ningún brazo: `zyjs` sigue, y los motores Rust fallan

**Estado:** **corregido 2026-10-07** — decidido por el autor el 2026-10-07: `zyjs` falla como los motores Rust,
y la GUIDE lo dice
**Encontrado por:** al corregir [`GLB-101`](GLOBAL.md) (paso P3.16, 2026-10-06)

```zymbol
f(v) {
    ?? v {
        1 => {
            >> "uno" ¶
        }
    }
    <~ 99
}
>> f(1) ¶
>> f(2) ¶
```

| motor | respuesta |
|---|---|
| `zytw`, `zyvm` | `uno`, `99` y `Runtime error: no pattern matched in match expression` |
| `zyjs` | `uno`, `99`, `99` |

Como valor, `r = ?? 2 { 1 => "uno" }`, los tres fallan con el mismo error. Sólo la sentencia diverge:
`zyjs` lanza `no pattern matched` al evaluar un `??` como expresión y no cuando lo ejecuta como sentencia.
La GUIDE no dice qué pasa cuando no encaja ningún brazo, y el corpus no lo pregunta.

### Qué hay que decidir

- que `zyjs` falle como los motores Rust, y que la GUIDE lo diga (Recomendado);
- que un `??` de sentencia sin brazo que encaje no haga nada, y cambien los motores Rust.

### Corrección

El `ExprStmt` de un `??` en `execStmt` (`web/src/zymbol/zymbol.js`) lanza `no pattern matched in match
expression` cuando no encaja ningún brazo, igual que el camino del `??` como valor desde GLB-016. Antes
devolvía sin más. Medido en los tres motores: con un brazo de bloque y con brazos de valor fallan los tres;
dentro de `!?` el error llega como `##_`, también en los tres; con `_` no cambia nada.

La GUIDE (§ 7, *When no arm matches*) lo dice: el error vale para un `??` que da un valor y para uno escrito
como sentencia, nunca es un valor vacío, y el programa no sigue a la línea siguiente.

### Qué lo sujeta

`runtime-match-patterns/match-statement-no-arm-matches` (`expect = "error"`): con el `zyjs` de antes da
WRONG. Y `match-statement-no-arm-matches-met` (`expect = "ok"`), que imprime la clase que recibe el `:!`.

Al quitar la deuda de `zyjs`, la celda dejó ver otra divergencia que la tapaba: la VM sitúa el error en otra
línea. La celda llevó esa deuda, [`ZYVM-011`](zyvm.md), hasta que se corrigió el 2026-10-07.

---

## ZYJS-052 — Una variable asignada dos veces y nunca leída: Rust avisa, y `zyjs` calla aunque su comentario diga que avisa

**Estado:** **corregido 2026-10-07** — decidido por el autor el 2026-10-07: `zyjs` avisa como Rust, con sus
palabras
**Encontrado por:** al medir las vecinas de [`GLB-102`](GLOBAL.md) (2026-10-07)

```zymbol
x = 1
x = 2
>> "ok" ¶
```

`zymbol check` avisa `variable 'x' is assigned but never read`; `checkSource` no dice nada. Los tres
motores imprimen `ok`.

| programa | Rust | `zyjs` |
|---|---|---|
| `x = 1` · `x = 2` · `>> "ok" ¶` | `variable 'x' is assigned but never read` | nada |
| `y = 0` · `x = 1` · `x = y` · `>> "ok" ¶` | `variable 'x' is assigned but never read` | nada |
| `x = 1` · `>> "ok" ¶` (control) | `unused variable 'x'` | `unused variable 'x'` |

La causa está en la rama `VarAssign` del `Checker` (`web/src/zymbol/zymbol.js`): toda asignación a un nombre
que ya existe hace `this.lookup(stmt.name, …)` — *«Kept for what it did before: the lookup marks the name,
as it always has for an assignment»* — y `lookup` lo marca como leído. El comentario sobre `defineOrKeep`
dice lo contrario: *«A variable that is assigned and never read still warns, because the record from its
FIRST definition is the one that survives and nothing ever marks it used.»* Medido, algo sí lo marca: la
segunda asignación.

En el workspace, `zymbol check` da este aviso 10 veces en 6 ficheros. En 5 de ellos, 9 avisos, `zyjs` no
dice nada. Uno es `zyquality/corpus/analysis/write_only_variable.zy`, que existe para esta forma
(*«Variable assigned but never read (should warn)»*), y ningún gate lo ve: su golden guarda la salida, no
los avisos. El sexto, `web/examples/tour/errors.zy`, es otra forma — el mismo nombre en dos bloques
hermanos — y tiene su ficha, [`GLB-105`](GLOBAL.md).

### Qué hay que decidir

- que `zyjs` avise como Rust, con sus palabras, y que escribir un nombre deje de contar como leerlo
  (Recomendado): es lo que el comentario ya dice que hace, y Rust es la referencia del analizador;
- que la distancia se quede, y el comentario diga que una segunda asignación cuenta como lectura.

### Corrección

Escribir un nombre deja de contar como leerlo. `lookup(…, true)` —la reasignación, que sigue rechazando un
`_nombre` escrito desde un bloque interior— y `markWritten` —la desestructuración— marcan el registro como
escrito; al cerrar el marco, un registro escrito y nunca leído da `W_WRITE_ONLY`, `variable '…' is assigned
but never read`, con la ayuda de Rust, y uno que no se escribió nunca sigue dando `unused variable`. La
sentencia que crea el registro —una definición caliente, un acumulador `s = °s …`— es su declaración, no
una segunda escritura. `W_WRITE_ONLY` tiene su entrada en los catálogos del playground, inglés y español.

Al medirlo salió [`ZYJS-054`](zyjs.md): cinco nombres de `GO/` que sólo se leen dentro de un texto
interpolado pasado a una llamada. Antes de esta corrección, la segunda escritura los marcaba como leídos y
lo tapaba; se corrigió primero.

| programa | Rust | `zyjs`, antes | `zyjs`, ahora |
|---|---|---|---|
| `x = 1` · `x = 2` | assigned but never read | nada | assigned but never read |
| `c = 0` · `@ 3 { c = 5 }` | assigned but never read | nada | assigned but never read |
| `f() { t = 1  t = 2  <~ 0 }` | assigned but never read | nada | assigned but never read |
| `[a, b] = [1, 2]` · `[a, b] = [3, 4]` | assigned but never read | unused variable | assigned but never read |
| `@ 3 { s = °s "x" }` (control) | unused variable | unused variable | unused variable |
| `x = 0` · `x += 1` (control: `+=` lee) | nada | nada | nada |
| `f(a) { a = 5  <~ 1 }` (control: un parámetro) | nada | nada | nada |

Barrido de `checkSource` sobre los 3261 `.zy` del workspace, antes y después: cinco avisos nuevos, los
cinco dados por Rust (los dos de `write_only_variable.zy` entre ellos), y ninguno de más. Los que Rust da en
`klingon_galaxy/HuD.zy` y `bach.zy` siguen sin salir en `zyjs`: son ficheros de módulo, cuyos avisos `zyjs`
descarta a propósito (DG-06, GLB-093 B).

### Qué lo sujeta

`unused/variable-assigned-twice-and-never-read-warns`, ya sin deuda; `variable-written-in-a-loop-and-never-read-warns`,
`variable-written-twice-in-a-function-warns` y `destructured-twice-and-never-read-warns`, que con el `zyjs`
de antes dan WRONG o WORDING; y el control `accumulator-never-read-is-unused`.

---

## ZYJS-053 — `zyjs` da a un local el tipo de su última asignación al inferir el retorno, y rechaza un programa que los motores Rust ejecutan

**Estado:** **corregido 2026-10-07** — decidido por el autor el 2026-10-07: `zyjs` lee un local como Rust,
sin tipo
**Encontrado por:** al medir las vecinas de [`GLB-102`](GLOBAL.md) (2026-10-07)

```zymbol
f(c) {
    r = 5
    ? c > 0 {
        r = "a"
    }
    <~ r
}
g(n) {
    <~ n + 1
}
>> g(f(0)) ¶
```

Los dos motores Rust imprimen `6`, con el aviso `type mismatch: 'r' was Int but assigned String`. `zyjs`
rechaza el programa antes de ejecutarlo: `argument 1 has type String, but function 'g' expects Number`.

Rust define cada local de la función como `Any` antes de leer sus `<~` (`define_local_vars_from_block`, en
`crates/zymbol-semantic/src/type_check.rs`), así que `<~ r` no le dice nada. `returnTypeOfBlock`, en
`zyjs`, le da a `r` el tipo de la última asignación que recorre (`locals.set(st.name,
this.inferType(st.value, locals))`) sin mirar por qué camino se llega al `<~`: aquí, la de una rama que
`f(0)` no toma. Entró con la inferencia del cambio de tipo (`677d354`, GLB-043), que se decidió *«como
Rust»*.

| programa | al ejecutar | Rust | `zyjs` |
|---|---|---|---|
| el de arriba | `6` | avisa del cambio de `r` | rechaza `g(f(0))` |
| `f(c) { r = "a"  <~ r }` · `>> "antes" ¶` · `>> g(f(1)) ¶` | `antes`, y falla en el `+` | nada | rechaza antes de imprimir `antes` |
| `f(c) { r = 5  <~ r }` · `x = "b"` · `x = f(1)` | `5` | nada | `type mismatch: 'x' was String but assigned Int` |
| `f(c) { <~ 5 }` · `x = "b"` · `x = f(1)` (control) | `5` | el mismo aviso | el mismo aviso |

En el workspace no aparece: de los 1095 diagnósticos que `checkSource` da sobre los 3232 `.zy`, los 69 que
Rust no da no incluyen ningún rechazo de argumento ni ningún cambio de tipo.

### Qué hay que decidir

- que `zyjs` lea un local como Rust, sin tipo (`Any`), y el retorno se infiera como en Rust (Recomendado):
  es lo que decidió `677d354`, y una inferencia que no sigue los caminos sólo puede no rechazar un programa
  correcto si no adivina;
- que los dos analizadores sigan el tipo de los locales por caminos, como la inferencia de parámetros
  (GLB-101), y cambie Rust.

### Corrección

`funcReturnType` pide a `returnTypeOfBlock` que un local de la función no tenga tipo (`localsUnknown`), como
`define_local_vars_from_block` en Rust. Al medirlo salió el límite: en una **lambda** de bloque Rust sí
conoce el tipo de sus locales —comprueba el cuerpo antes de leer sus `<~`—, y `zyjs` ya coincidía
(`g = (c) -> { r = 5  <~ r }` es `(Any) -> Int` en los dos), así que la lambda se queda como estaba.

| programa | antes, `zyjs` | ahora, `zyjs` y Rust |
|---|---|---|
| el de arriba | rechaza `g(f(0))` | imprime `6`, con el aviso del cambio de `r` |
| `f(c) { r = "a"  <~ r }` · `>> "antes" ¶` · `>> g(f(1)) ¶` | rechaza antes de imprimir `antes` | imprime `antes` y falla en el `+` |
| `f(c) { r = 5  <~ r }` · `x = "b"` · `x = f(1)` | avisa String → Int | nada |
| `g = (c) -> { r = 5  <~ r }` · `g = (c) -> "s"` (control) | avisa | avisa |

Barrido de `checkSource` sobre los 3261 `.zy` del workspace, antes y después: cambia sólo la celda de esta
ficha.

### Qué lo sujeta

`refusal/argument-type-not-from-a-local-assigned-in-a-branch` (`expect = "warn"`), ya sin deuda;
`refusal/argument-type-not-from-a-local-literal` (`expect = "error"`, en ejecución: `antes` se imprime) y
`type-change/call-returning-a-local-stays-silent` (`expect = "ok"`). Con el `zyjs` de antes, las tres dan
rojo.

---

## ZYJS-054 — Un nombre leído dentro de un texto interpolado que se pasa a una llamada: `zyjs` no ve la lectura y avisa `unused variable`

**Estado:** **corregido 2026-10-07** — OK del autor el 2026-10-07: no hay decisión de diseño, la lectura ya la
cuenta Rust (GLB-018 A)
**Encontrado por:** al corregir [`ZYJS-052`](zyjs.md) (2026-10-07): el aviso nuevo daba cinco falsos en `GO/`,
todos sobre nombres que sólo se leen así

```zymbol
f(s) {
    >> s ¶
}
t = "a"
f("{t}")
```

Los tres motores imprimen `a`. `zymbol check` no dice nada; `checkSource` decía `unused variable 't'`.

| programa | Rust | `zyjs`, antes |
|---|---|---|
| el de arriba | nada | `unused variable 't'` |
| `>> f("{t}") ¶`, `x = f("{t}")`, `f("x{t}")` | nada | el mismo aviso |
| `<# std/term => t` · `n = "abc"` · `>> t::width("{n}") ¶` | nada | `unused variable 'n'` |
| control: `g = "{t}"` · `f(g)` | nada | nada |

Los casos `Call` y `CallExpr` del `Checker` recorrían cada argumento con `checkExpr(a.value ?? a)`. El
parser da los argumentos como nodos de expresión —la marca `<~` va aparte, en `args.outArgs`—, y un literal
de texto tiene su propio `.value`, la lista de sus partes: `checkExpr` recibía esa lista en lugar del
literal, y la lectura de `{t}` nunca se marcaba.

En el workspace eran 28 avisos falsos, todos en `GO/棋戦.zy` —el GO del playground—, que lee así sus textos
traducidos: `記す("═══ {題} ═══", #1, 報告<~)`.

### Corrección

`checkExpr(a)` en los dos sitios. Barrido de `checkSource` sobre los 3261 `.zy` del workspace, antes y
después: desaparecen esos 28 `unused variable`, ninguno dado por Rust, y no aparece nada.

### Qué lo sujeta

`unused/read-inside-an-interpolated-argument-is-a-read` y
`read-inside-an-interpolated-module-argument-is-a-read` (`expect = "ok"`), una por cada caso. Con el `zyjs`
de antes, las dos dan WRONG.

---

## ZYJS-055 — Un nombre usado como patrón de un `??`: `zyjs` no cuenta la lectura y avisa `unused variable`

**Estado:** **corregido 2026-10-07** — decidido por el autor el 2026-10-07: `zyjs` cuenta la lectura, como Rust
**Encontrado por:** al corregir [`GLB-105`](GLOBAL.md) (2026-10-07): nueve de los doce avisos de variable sin
usar que `zyjs` da en el workspace y Rust no

```zymbol
umbral = 5
v = 5
?? v {
    umbral => { >> "igual" ¶ }
    _ => { >> "otro" ¶ }
}
```

Los tres motores imprimen `igual`: un identificador en un patrón es un valor que se compara —el `??`
compara `v` con lo que tiene `umbral`—, así que el patrón lo lee. `zymbol check` no dice nada; `checkSource`
dice `unused variable 'umbral'`.

| programa | al ejecutar | Rust | `zyjs` |
|---|---|---|---|
| el de arriba | `igual` | nada | `unused variable 'umbral'` |
| `ok = [1, 2]` · `?? 2 { ok => … }` (contención) | `dentro` | nada | `unused variable 'ok'` |
| `r = ?? v { umbral => "igual"  _ => "otro" }` · `>> r ¶` | `igual` | nada | `unused variable 'umbral'` |

En el workspace son nueve avisos: `zyquality/corpus/match/13_ident_scalar.zy` (3),
`match/14_ident_array_containment.zy` (2), `match/17_or_pattern_mixed.zy` (en un patrón `1 || expected || 9`),
`smoke/18_match.zy` (2) y `aprende_zymbol/basico/ejemplos/04_selector_de_casos.zy`.

### Qué hay que decidir

- que `zyjs` cuente como lectura el nombre de un patrón, como Rust (Recomendado): es lo que el patrón hace
  en los tres motores, y Rust es la referencia del analizador;
- que la distancia se quede.

### Corrección

El parser de `zyjs` da el patrón `umbral =>` como un patrón literal cuyo valor es el nombre,
`{ type: 'literal', value: Ident }`, y `checkMatchPattern` sólo leía un `Ident` suelto, los elementos de un
patrón de lista y las alternativas. Ahora lee también ese literal, y con él cada alternativa de un patrón
`||`.

Barrido de `checkSource` sobre los 3261 `.zy` del workspace, antes y después: desaparecen 11 `unused
variable`, ninguno dado por Rust —los nueve de arriba y dos más, de la misma causa, en
`vscode/syntax_test.zy`— y no aparece nada.

### Qué lo sujeta

`unused/name-read-as-a-match-pattern-is-a-read`, ya sin deuda;
`array-read-as-a-match-pattern-is-a-read` (la contención) y `name-read-in-an-or-pattern-is-a-read` (un `||`
en un `??` usado como valor), que con el `zyjs` de antes dan WRONG.

---

## ZYJS-056 — `(-> 1)`: `zyjs` lo lee como una lambda sin parámetros y lo ejecuta

**Estado:** **corregido 2026-10-10**, el día en que se encontró — sin decisión: la gramática no tiene esa forma
**Encontrado por:** una sonda mal escrita, al corregir [`ZYVM-003`](zyvm.md)

```zymbol
f = (-> 1)
>> f() ¶
```

`zytw`, `zyvm` y `zymbol check`: `expected expression, found '->'`. **`zyjs`: `1`.**

La gramática (`interpreter/IMPLEMENTATION.md`, § 8) da dos formas con paréntesis: `(x -> expr)`, con un parámetro
dentro, y `(a, b) -> expr`, con la lista cerrada antes de la flecha; la de ningún parámetro es `() -> expr`.
`(-> 1)` no es ninguna. Un programa escrito en el playground con esa forma fallaba fuera de él.

### Causa

`parseLambda`: el bucle que lee los parámetros dentro del paréntesis termina igual al llegar a `)` que a `->`, y
la forma envuelta —`(params -> cuerpo)`— no comprobaba haber leído alguno.

### Corrección

La forma envuelta con cero parámetros se rechaza con las palabras de Rust, `expected expression, found '->'`.

| forma | antes, `zyjs` | ahora, los tres |
|---|---|---|
| `(-> 1)` | la ejecuta | `expected expression, found '->'` |
| `() -> 1` · `(x -> x + 1)` · `(a, b) -> a + b` · `() -> { <~ 7 }` | las ejecuta | las ejecuta |

Ningún `.zy` del workspace usaba la forma.

### Qué lo sujeta

`zyquality/reject/functions/02_wrapped_lambda_without_a_parameter.zy`: 51 formas rechazadas por los tres.

---

## ZYJS-057 — `m[f()>2]`: `zyjs` lo lee como un camino, y es una comparación

**Estado:** **corregido 2026-10-10**, el día en que se encontró — sin decisión: lo dice la gramática
**Encontrado por:** una sonda de [`GLB-115`](GLOBAL.md), escrita con una llamada como primer paso

```zymbol
f() { <~ 1 }
m = [[1, 2], [3, 4]]
>> m[f()>2] ¶
```

`zytw` y `zyvm`: `index must be an integer, got Bool`. **`zyjs`: `2`.**

El paso de un camino es un átomo (`interpreter/IMPLEMENTATION.md`, § 14): un entero, `-entero`, una cadena, un
nombre o `( expr )`. Un corchete cuyo contenido no **empieza** por un átomo seguido de `>`, `;` o `..` es un
índice corriente, diga lo que diga después: `m[f()>2]` indexa con `f() > 2`. El camino se escribe
`m[(f())>2]`.

| | `zytw`, `zyvm` | `zyjs`, antes |
|---|---|---|
| `m[f()>2]` | `##Type`, el índice es un Bool | `2` — camino |
| `a[i + 1>2]` | `##Type` | camino |
| control: `m[1>2]` · `m[i>2]` · `m[(f())>2]` · `m[-1>1]` · `d["k">"z"]` | camino | camino |

### Causa

`parseNavContent` leía el primer paso con `parseAdditive` —cualquier expresión aditiva— y decidía que era un
camino si después venía `>` o `;`. Los dos parsers de Rust lo deciden mirando los primeros tokens
(`is_nav_index`).

### Corrección

La misma mirada: `navPathAhead`. Si no hay camino, el contenido del corchete es una expresión entera.

### Qué lo sujeta

`runtime-index-nav/a-first-step-that-is-not-an-atom-is-an-index-expression`. Con el `zyjs` de antes da DIVERGE.

---

## ZYJS-058 — `m[1;2]` sobre un array de filas: `zyjs` devuelve las casillas, no las filas

**Estado:** **corregido 2026-10-10**, el día en que se encontró — sin decisión: lo dice `GUIDE.md`
**Encontrado por:** la sonda de [`ZYJS-057`](zyjs.md)

```zymbol
m = [[1, 2], [3, 4]]
>> m[1;2] ¶
```

`zytw` y `zyvm`: `[[1, 2], [3, 4]]`. **`zyjs`: `[1, 2, 3, 4]`.**

`GUIDE.md`: `arr[p ; q ; r]` es `[v, v, v]`, un valor por camino. Un valor que es un array sigue siendo un valor.
Sólo un paso con **rango** hace que un camino dé varios.

| | `zytw`, `zyvm` | `zyjs`, antes |
|---|---|---|
| `m[1;2]` | `[[1, 2], [3, 4]]` | `[1, 2, 3, 4]` |
| `m[[1, 2]]` · `m[[1];[2]]` | filas | casillas |
| `c[1..2>1]`, un rango antes del último paso | `[[1, 2], [5, 6]]` | `[1, 2, 5, 6]` |
| control: `m[1>1;2>2]` · `m[1>1..2;2>1]` | `[1, 4]` · `[1, 2, 3]` | igual |

### Causa

Las extracciones, y el paso con rango que no es el último, desplegaban **cualquier array** que recibían
(`if (val.type === 'arr') results.push(...val.v)`): no distinguían «el camino recorrió varias posiciones» de «el
camino encontró un array». En Rust el recorrido devuelve una lista de valores y la pregunta no existe.

### Corrección

Se despliega sólo si el camino —o el resto del camino— tiene un paso con rango (`navPathFans`).

El eje `addressing` no podía verlo: sus hojas son escalares.

### Qué lo sujeta

`runtime-index-nav/extraction-of-values-that-are-arrays`, dieciséis formas, sin oráculo: lo que se pide es que
los tres coincidan, y el que no coincidía era el port. Con el `zyjs` de antes da DIVERGE.

---

## ZYJS-059 — La orden con que los juegos publicados piden su semilla se rechaza en el navegador

**Estado:** **corregido 2026-10-10**, el día en que se encontró — sin decisión
**Encontrado por:** `web/tests/test_shell.mjs`, que estaba en rojo y **fuera de la puerta**: `zyq suite` no lo
corre

```zymbol
_u = <\ "od -An -N2 -tu2 /dev/urandom | tr -d ' \n'" \>
```

Es, letra por letra, lo que escriben GO, Serpiente y Klingon Galaxy para sembrar su generador. En el navegador:
`cannot run 'od -An -N2 -tu2 /dev/urandom | tr -d ' …'': a shell command runs as a process, and the browser has
none`.

El navegador no tiene shell; tiene una lista corta de sustitutos, y éste es uno de ellos (BUG-GOL-014).

### Causa

El sustituto compara la orden después de aplanarla: las comillas pasan a espacios y los espacios se juntan. Su
patrón pedía algo después de `tr -d`. Cuando se escribió, `\n` dentro de una cadena eran dos caracteres y quedaba
`tr -d \n`; desde que `\n` es un escape, `' \n'` es un espacio y un salto de línea, y aplanado no deja nada.

Estaba roto desde antes del 2026-10-07 (la prueba ya fallaba en los commits de ese día). Nadie lo vio porque la
prueba que lo sujeta no está en `zyquality/suites.toml`, y porque el consenso excusa a `zyjs` de todo fichero con
`<\ … \>`.

### Corrección

Lo que siga a `tr -d` es opcional en el patrón.

De paso, dos cosas que la misma prueba y `test_symbols.mjs` tenían en rojo por la forma vieja del bloque, que hoy
toma una expresión y no palabras sueltas: el caso `whoami` de la prueba, y el ejemplo de la tarjeta de `<\` en la
ayuda de símbolos del playground, que enseñaba `<\ echo hola \>` — una forma que ya no compila.

### Qué lo sujeta

`web/tests/test_shell.mjs` y `web/tests/test_symbols.mjs`, en verde. **Siguen fuera de la puerta**: es la razón
de que esto durara días, y meterlos es decisión del autor.

---

## ZYJS-060 — **Reencaminado.** No era sólo de `zyjs`

**Estado:** **reencaminado 2026-10-11** → [`GLB-120`](GLOBAL.md)

`\ nombre` sobre el estado de un módulo, dentro de una de sus funciones. Se archivó aquí el 2026-10-10 porque
`zyjs` era el motor que se apartaba de los otros dos en el programa que lo destapó; medido con más programas,
los tres contestaban distinto y ninguno hacía lo que MEM-8 pide. La ficha, la decisión y la corrección están en
[`GLB-120`](GLOBAL.md).

---

## ZYJS-061 — `nums$> (double)` corre en zyjs; en Rust el `(` abre una lambda y es un error de sintaxis

**Estado:** **corregido 2026-10-11**, el día en que se encontró
**Encontrado por:** `zyquality/docs/llm_verify.py` en su primera corrida, con la sonda de la regla 11 de
`LLM.md` (*«`$>` with a named function takes NO parentheses»*)
**Familia:** [`ZYJS-021`](zyjs.md), que puso la misma comprobación tras `$^` y no tras sus dos vecinos

```zymbol
double(x) { <~ x * 2 }
nums = [1, 2, 3]
>> (nums$> (double)) ¶
```

| | |
|---|---|
| `zytw`, `zyvm`, `check` | `error: expected '->' in lambda expression`, con su ayuda |
| `zyjs` | `[2, 4, 6]` |

Lo mismo tras `$|`. zyjs leía `(double)` como una expresión agrupada.

### Qué cambió

El bloque que `$^` tenía en línea pasa a `requireLambdaInParens()` y lo llaman también `$>` y `$|` cuando lo que
sigue es un `(`. Mismo texto y misma ayuda que Rust.

### Qué lo sujeta

`syntax-functions-lambdas/map-with-a-parenthesised-name`, `…/filter-with-a-parenthesised-name` y el control
`…/map-and-filter-with-a-bare-name`; la sonda `11b` de `llm_verify`.

### Visto al medirlo, sin corregir

`nums$> (1 -> 2)`: los dos dicen `expected parameter name in lambda`, Rust en la columna 13 y zyjs en la 12.
La matriz no compara columnas salvo con `--strict-column`.

---

## ZYJS-062 — Un nombre caliente como patrón de `??`: zyjs lo acepta e inventa la variable

**Estado:** **corregido 2026-10-11**, el día en que se encontró
**Encontrado por:** las sondas vecinas de [`GLB-124`](GLOBAL.md)

```zymbol
r = ?? 5 {
    acc° => "hot"
    _ => "otro"
}
>> r ¶
```

| | |
|---|---|
| `zytw`, `zyvm`, `check` | `error: expected pattern, found 'acc°'` |
| `zyjs` | `otro`, con el aviso `unused variable 'acc'` |

Un patrón de identificador compara con lo que el nombre guarda; un nombre caliente se crea al usarlo, así que el
patrón crearía aquello con lo que compara. zyjs lo leía como una expresión.

### Qué cambió

`parseMatchPatternPrimary` rechaza un `IDENT` caliente con las palabras de Rust.

### Qué lo sujeta

`refusal/hot-name-as-a-match-pattern`.


---

## ZYJS-063 — `()` es un valor en zyjs: `<~ ()` corría en el navegador y en ningún otro motor

**Estado:** **corregido 2026-10-16** — encontrado por el sondeo de la zona 1 de la etapa 1 de la v0.0.11, al escribir
`<~ ()` en una sonda
**Encontrado por:** la sonda de bucles: los dos parsers de Rust la rechazaron y zyjs siguió
**Familia:** la notación de las colecciones de la v0.0.9 (`zymbol-design/COLLECTIONS.md`): no hay tupla vacía, el
diccionario vacío es `#()` y la ausencia de valor es `##_`

```zymbol
f() { <~ () }
>> "[" f() "]" ¶
```

`zytw` y `zyvm`: `error: expected expression, found ')'`. `zyjs`: `[]`. `REFERENCE.md` y `GUIDE.md` lo dicen
expresamente: `()` no parsea, «there is no empty tuple in Zymbol».

### Causa

`zymbol.js`, el paréntesis en `parsePrimary`: `()` devolvía `{ type: 'Literal', kind: 'unit' }`.

### Corrección (2026-10-16)

Lo rechaza con el texto de los parsers de Rust. Ningún ejemplo del playground lo usaba: las suites de `web` y el
consenso de los ejemplos siguen en verde.

### Qué lo sujeta

`zyquality/reject/collections/19_parentesis_vacios.zy`.

---

## ZYJS-064 — Un `_` dentro de una lista de patrones anidada: zyjs abortaba con «'_' is undefined»

**Estado:** **corregido 2026-10-16** — encontrado por el sondeo de la zona 2 de la etapa 1 de la v0.0.11 (`??`)
**Encontrado por:** `?? #[1, [2, 3]] { [1, [2, _]] => … }`, que los dos de Rust casan
**Familia:** [`ZYJS-065`](zyjs.md), la misma sonda

### Causa

`zymbol.js`, el análisis de una lista de patrones: un elemento que abría `[` se analizaba como una expresión —un
arreglo literal— y su `_` se evaluaba como una variable al casar.

### Corrección (2026-10-16)

`parseListPattern`, que se llama a sí mismo cuando un elemento abre `[`; `matchPattern` casa el elemento anidado como
un patrón, con la misma doble lectura que arriba (estructura sobre un arreglo, pertenencia sobre un escalar).

### Qué lo sujeta

`zyquality/corpus/match/patrones_anidados_y_comparacion.zy`.

---

## ZYJS-065 — El operando de un patrón `==` o `<>` se evaluaba dos veces en zyjs

**Estado:** **corregido 2026-10-16** — encontrado por el sondeo de la zona 2 de la etapa 1 de la v0.0.11
**Encontrado por:** `== eco(1) || == eco(7)`, con `eco` que imprime: `<1><1><7><7>` en zyjs, `<1><7>` en Rust
**Familia:** [`ZYJS-064`](zyjs.md)

### Causa

`matchPattern`, `case 'comparison'`: evaluaba el operando al principio y, para `==` y `<>`, otra vez.

### Corrección (2026-10-16)

Una evaluación, usada por las seis comparaciones.

### Qué lo sujeta

`zyquality/corpus/match/patrones_anidados_y_comparacion.zy`.

---

## ZYJS-066 — Un `:!` dentro de otro `:!`: zyjs creaba un segundo `_err`, y el de fuera volvía a leer su propio error

**Estado:** **corregido 2026-10-16** — encontrado por el sondeo de la zona 3 de la etapa 1 de la v0.0.11 (flujo de
errores)
**Encontrado por:** un `!?` dentro de un `:!`, y `_err` leído después en el `:!` de fuera
**Familia:** MEM-7 (`zymbol-design/PREMISES.md`): dentro de un entorno fuerte un nombre designa una cosa, y un bloque
no puede tener una segunda con el mismo nombre. Es la regla con la que nace el `m` de `##Kind(m) =>`

```zymbol
!? { y = [1][3] } :! {
    !? { z = 1 / 0 } :! { >> "in:" _err " " }
    >> "out:" _err ¶
}
```

`zytw` y `zyvm`: `in:##Div(…) out:##Div(…)` — el `_err` es uno, y el `:!` de dentro lo asignó. `zyjs`:
`out:##Index(…)` — el de dentro era otro.

### Causa

`zymbol.js`, `execTryCatch`: cada `:!` hacía `catchEnv.def('_err', …)`, un `_err` nuevo que tapaba al visible. La
asignación normal no servía para corregirlo: en zyjs un nombre con `_` no se asigna ni se lee a través de un padre.

### Corrección (2026-10-16)

La cláusula define el suyo, para leerlo dentro, y además asigna el `_err` visible del mismo entorno fuerte, buscado
a mano subiendo hasta la frontera de la función.

### Qué lo sujeta

`zyquality/corpus/errors/catchable/err_anidado.zy`.

---

## ZYJS-067 — `$>` sobre un texto: zyjs pegaba los resultados en un texto aunque no fuesen caracteres

**Estado:** **corregido 2026-10-17** — encontrado al escribir la sonda de `$>`, `$|` y `$<` sin reentrada en la VM, en
la etapa 2 de la v0.0.11
**Encontrado por:** `"abc" $> (c -> ##!c)`: `zytw` y `zyvm` dan `[97, 98, 99]`, un array; `zyjs`, `979899`, un texto

### Causa

`zymbol.js`, `evalCollectionOp`, `fromStr`: lo que sale de recorrer un texto se reconstruía siempre como texto,
pegando la representación de cada resultado. Los dos motores de Rust (`hof_rebuild`) reconstruyen un texto sólo si
todos los resultados son caracteres o textos; si no, la lambda ha dejado el texto atrás y la respuesta es un array.
Ningún fichero del corpus pasaba por ahí con resultados que no fuesen caracteres.

### Corrección (2026-10-17)

La regla de Rust: texto si todos son `char` o `str`, array si no.

### Qué lo sujeta

`zyquality/corpus/strings/33_map_over_text_shape.zy`: números, caracteres, textos, una mezcla, `$|` y `$<`.

---

## ZYJS-068 — `m$+ [0, 0, 0]`: con un literal de colección como operando, zyjs copia el receptor en cada añadido

**Estado:** **corregido 2026-10-19** — encontrado ese día al calibrar `growth/update-nested` para
[`GLB-140`](GLOBAL.md) (construir las filas costaba más que editarlas) y corregido el mismo día por decisión del autor
(grupo 2 del plan de cierre, `interpreter/ROADMAP_V0011_ES.md`). Sujeto por `growth/append-rows` de `zyquality/cost`,
que pasa en los tres motores
**Encontrado por:** la calibración de un caso de `cost/`, al separar la construcción de la edición
**Familia:** [`ZYJS-014`](zyjs.md), que dio a zyjs la escritura en el sitio; [`GLB-115`](GLOBAL.md), el orden de
evaluación que decide cuándo puede usarla

```zymbol
m = []
@ i:1..20000 { m$+ [i, 0, 0] }
>> m$# ¶
```

| forma | 10 000 | 20 000 | 40 000 |
|---|---:|---:|---:|
| `m$+ [0, 0, 0]` | 369 ms | 2 123 ms | 9 818 ms |
| `m = m $+ [0, 0, 0]` | 393 ms | — | 9 744 ms |
| `m$+ #[0, 0, 0]` | 366 ms | — | 9 858 ms |
| `m$+ fila`, con `fila = [0, 0, 0]` | — | 211 ms | — |
| `m$+ 0` | 139 ms | 200 ms | — |

`zytw` y `zyvm` son lineales en las cinco formas, y `--count` da `copied = 0`.

### Causa

`zymbol.js`, `plainOperand` (~7537): una edición escribe en el sitio sólo si sus operandos «sólo leen» —porque un
operando que escribiera el receptor tiene que encontrarlo como estaba (GLB-115)—, y la lista acepta `Literal`,
`Ident`, aritmética, un índice y `$#`. Un literal de array o de tupla (`type: 'Array'`) no está en ella, aunque sus
elementos sean de esa lista, así que el añadido toma el camino que copia.

### Corrección (2026-10-19)

`plainOperand` acepta un literal de array o de tupla (también `#(…)`, que es un `Tuple` con claves) cuyos elementos sean
todos `plainOperand`: un literal no ejecuta código del programa, así que no puede escribir el receptor. Uno que lleve una
llamada, `[f()]`, sigue por el camino que copia. `growth/append-rows`, 8 000 → 32 000: 312 → 6 634 ms antes, 171 →
317 ms ahora.

### Qué lo sujeta

`growth/append-rows` en `zyquality/cost/cost.toml`, por reloj en zyjs y por `--count` en los motores de Rust.

## ZYJS-069 — `[1] $+ !#1`: con un unario como operando, zyjs no comprobaba la colección estricta y ejecutaba lo que Rust rechaza

**Estado:** **corregido 2026-10-21** — sin decisión que tomar: la colección `[…]` es homogénea (COL-3) y la edición entera
se comprueba (L46). `staticKind` no conocía `UnaryOp` y devolvía `null`, que en esa comprobación significa «no digo
nada». Ahora un `!` sobre un Bool es Bool, y un `-` o `+` sobre un Int o un Float conserva su tipo; cualquier otro
operando sigue sin decir nada
**Encontrado por:** el barrido de [`GLB-145`](GLOBAL.md), al probar un unario como argumento de `$+`
**Motores:** `zyjs`. Los dos analizadores Rust lo rechazaban ya

```zymbol
a = [1] $+ !#1
>> a ¶
```

| forma | `zytw` = `zyvm` | `zyjs` antes | `zyjs` después |
|---|---|---|---|
| `[1] $+ !#1` | `cannot append Bool to [Int]` | `[1, #0]` | `cannot append Bool to [Int]` |
| `[#1] $+ -3` | `cannot append Int to [Bool]` | `[#1, -3]` | `cannot append Int to [Bool]` |
| `a[1]$~ !#1`, con `a = [1]` | `cannot write Bool to [Int]` | `[#0]` | `cannot write Bool to [Int]` |
| `[1, !#1]` (el literal) | rechazo | rechazo | rechazo |

El comentario de `shapeOf` dice que, donde sólo Rust decide, Rust *avisa* y no rechaza, y que por eso los dos ejecutan
los mismos programas. Aquí Rust rechazaba, así que eso dejaba de ser cierto.

Al darle celda salió el resto, que ya estaba antes sin unario (`[1] $+ #0`): el rechazo de la edición no decía en qué
línea —un `CollectionOp` no la lleva— y plegaba la ayuda en el mensaje con una raya, donde los motores Rust la dan en su
línea `= help:`. Ahora señala el elemento (o, sin él, el receptor) y separa la ayuda, como ya hacía el rechazo del
literal; `zyquality/messages/baseline.txt` cambia esas dos entradas de zyjs a la forma nueva.

### Qué lo sujeta

`collections/a-negated-bool-appended-to-ints-is-checked`, `collections/a-negated-bool-written-into-ints-is-checked` y el
control `collections/a-negated-number-appended-to-numbers-is-not-a-mix`, las tres de COL-3.

## ZYJS-070 — zyjs leía un patrón de `??` como una expresión y ejecutaba formas que Rust rechaza

**Estado:** **corregido 2026-10-24** — sin decisión que tomar: un patrón es lo que lee `parse_pattern_primary` en Rust
**Encontrado por:** las sondas de G5 (`interpreter/AGENTIC.md`), el 2026-10-24
**Motores:** `zyjs`. Los dos Rust rechazan todas estas formas al analizar

| forma | `zytw` = `zyvm` | `zyjs` antes | `zyjs` después |
|---|---|---|---|
| `1 + 2 =>` | `expected '=>' after pattern` | la suma, comparada | el mismo rechazo, en la misma columna |
| `f(3) =>` | `expected '=>' after pattern` | la llamada, comparada | el mismo |
| `a[1] =>` | `expected '=>' after pattern` | el índice, comparado | el mismo |
| `[1 + 2] =>` | `expected ']' to close list pattern` | la suma, comparada | el mismo |
| `1.0..5.0 =>`, `"a".."c" =>` | `expected '=>' after pattern` | `range pattern type mismatch` al ejecutar | el mismo rechazo |
| `a..b =>`, con variables | `expected '=>' after pattern` | ejecutado | el mismo rechazo |
| `_? x > 1 =>` | `expected pattern, found '_?'` | ejecutado como guarda | el mismo rechazo |

### Causa y corrección

`parseMatchPatternPrimary` leía el valor con `parseAdditive`, así que cualquier expresión era un patrón, y un `..` detrás
de cualquiera de ellas formaba un rango; `_?` construía un patrón `guard` que Rust nunca tuvo. Ahora un patrón literal
es un token —dos con signo— y si el parser consumió más, el error es el de Rust en el token siguiente; el `..` sólo
sigue a un Int o a un Char literal; el elemento de un patrón de lista se lee igual; y `_?` es `expected pattern`. El
caso `guard` del intérprete se ha quitado: ya no se puede construir.

### Qué no cubre

El elemento de un patrón de lista que es un rango (`[1..5] =>`) sigue rechazado aquí: qué significa no está decidido
(`GLB-148`).

### Qué lo sujeta

`runtime-match-patterns/pattern-is-not-an-expression`, `pattern-is-not-a-call`,
`list-pattern-element-is-not-an-expression`, `float-range-pattern-is-refused`, `string-range-pattern-is-refused`,
`variable-range-pattern-is-refused` y `guard-pattern-is-refused`.

## ZYJS-071 — zyjs no comprobaba el tipo de un patrón contra el del sujeto

**Estado:** **corregido 2026-10-24** — sin decisión que tomar: es `check_pattern_type` de `type_check.rs`
**Encontrado por:** las sondas de G5 (`interpreter/AGENTIC.md`), el 2026-10-24
**Motores:** `zyjs`. Los dos Rust rechazan estos programas al analizar

| programa | `zytw` = `zyvm` | `zyjs` antes | `zyjs` después |
|---|---|---|---|
| `t = (1, 2)`, `?? t { 1 => "uno"  _ => "otro" }` | `pattern type Int does not match scrutinee type (Int, Int)` | `otro` | el mismo rechazo |
| `u = ##_`, `?? u { 1 => "uno" }` | `pattern type Int does not match scrutinee type Unit` | `no pattern matched` al ejecutar | el mismo rechazo |
| `?? "x" { 1..5 => 1  _ => 2 }` | `range pattern type Int does not match scrutinee type String` | `range pattern type mismatch` al ejecutar | el mismo rechazo |
| `?? 'b' { 1..200 => … }`, `?? 66 { 'a'..'z' => … }` | el rechazo de rango, con sus tipos | al ejecutar | el mismo rechazo |

### Corrección

`Checker.checkPatternType` sigue a `check_pattern_type`, con sus palabras: el tipo de un literal y del principio de un
rango contra el del sujeto, con la misma relación de compatibilidad (`typesCompatibleStatic`); una comparación contra un
sujeto que no es escalar; las alternativas de `||` y los elementos de una lista, contra el elemento cuando el sujeto es
un array. El tipo del sujeto lo nombra `argType`; donde no lo nombra no dice nada, como Rust con `Unknown`. Los patrones
llevan ahora la línea y la columna de su primer token, para que el rechazo diga dónde. `zyquality/messages/baseline.txt`
pierde las tres entradas de Rust que ya no son de un solo lado.

### Qué no cubre

Donde sólo Rust sabe el tipo del sujeto, sólo Rust rechaza: `par() { <~ (1, 2) }` y luego `?? par() { 1 => … }` sigue
corriendo en zyjs (`otro`), porque su comprobador no infiere lo que devuelve una función. Es el límite de ese comprobador,
no de `??`.

### Qué lo sujeta

`runtime-match-patterns/pattern-of-another-type-is-refused` y `range-of-another-type-is-refused`.

---

## ZYJS-072 — La cuenta de decimales de un operador de formato sólo admite cifras ASCII

**Estado:** **corregido 2026-10-29** — abierto y corregido el mismo día, sin decisión que tomar: los dos Rust ya decían lo que
el lenguaje hace, y `zyjs` era el que no lo seguía. Sujeto por tres celdas de `runtime-format-convert`, que pasan en los tres
motores
**Encontrado por:** la revisión de los manuales v0.0.11 (`web/data/manuals/v0011/`), al comparar los 76 bloques `zymbol` de cada manual en los tres motores, el 2026-10-29
**Motores:** `zyjs`. `zytw` y `zyvm` coinciden entre sí

| programa | `zytw` = `zyvm` | `zyjs` |
|---|---|---|
| `>> #.२\|3.14159\| ¶` | `3.14` | `expected a decimal count after '#.'` |
| `>> #!२\|3.14159\| ¶` | `3.14` | `expected a decimal count after '#!'` |
| `>> #,.२\|3.14159\| ¶` | `3.14` | `expected a decimal count after '#,'` |
| `>> #^.२\|3.14159\| ¶` | `3.14e0` | `expected a decimal count after '#^'` |
| `>> #.٢\|…\|`, `#.２\|…\|`, `#.𝟚\|…\|` | `3.14` | el mismo rechazo |
| `n = 2` y `>> #.n\|3.14159\| ¶` | `3.14` | `3.14` |

No depende de `#०९#`: con o sin modo numeral, `zyjs` sólo lee `[0-9]` como cuenta (`readDigits` del lexer de
`web/src/zymbol/zymbol.js`). Los dos Rust aceptan una cifra de cualquiera de los 69 bloques, que es lo que el lenguaje
promete en el resto de sus literales. Una cuenta dada por un nombre (`#.n|x|`) funciona en los tres.

### Qué rompe

Cualquier manual v0.0.11 que escriba sus literales en cifras propias tiene un bloque de redondeo con `#.<cifra>|π|`, y
ese bloque (el 72 de los 76) da distinto en el navegador. Son **20 manuales**: hi, ar, bn, ur, pa, te, ta, mr, fa, th,
gu, kn, my, ps, ml, ne, lo, ku, si y km. Los otros 31 no escriben la cuenta en cifras propias y los tres motores coinciden
en los 76 bloques.

### Qué no se decidió

Si se corregía `readDigits` para que aceptara una cifra de cualquiera de los 69 bloques —que es lo que hace el lexer de
Rust— o si los manuales dejaban la cuenta en ASCII, que es válido en los tres. Se tomó lo primero, que es lo que dice la
premisa del lenguaje; lo segundo sólo escondía la diferencia, y los manuales no se tocan.

### Corrección (2026-10-29)

En Rust la cuenta es un token `Integer` del lexer de números, así que tiene sus reglas; `zymbol.js` la lee dentro del
token del operador y tenía las suyas. Ahora son las mismas:

- `readDigits` lee con `digitValue` —la tabla `DIGIT_BLOCKS`, que ya usaba el lexer de números— y devuelve la cuenta en
  ASCII para `parseInt`. Una cuenta con cifras de dos bloques (`#.२2|x|`) se rechaza con las palabras de Rust,
  `mixed digit scripts in numeric literal`, en la columna en que empieza la cuenta.
- `readName` lee el nombre con `isIdentStart`/`isIdentContinue`, la regla de todo nombre: leía `[\p{L}_0-9]`, así que
  `#.n२|x|` se cortaba en `२`, y `#.1_0|x|` pasaba por un nombre (`undefined variable '1_0'`) donde Rust dice
  `expected '|' after precision`.
- Los dos rechazos de `#.` y `#!` incompletos apuntan donde apunta Rust (`posAhead`), como ya hacían los de `#,` y `#^`:
  señalaban el `#`.
- Los otros dos lexers tenían la misma regla y la misma falta, y la puerta lo vio en cuanto `zyjs` dejó de rechazar la
  línea (`zyddt surfaces` excusa las líneas que un motor rechaza): el resaltador del playground
  (`web/src/playground/highlight.js`, `digitsAt`) y la gramática de VS Code (`vscode/syntaxes/zymbol.tmGrammar.json`, las
  cuatro reglas de `format-expressions`) dejaban `#.२|x|` y `#.n२|x|` sin marcar: 7 y 21 sitios. El resaltador lee ahora
  la cuenta con `digAt` y el nombre con `isIdentStart`/`isIdentContinue`; la gramática, con la clase de cifra de su regla
  `#d0d9#` y `\p{N}` en la continuación del nombre.

| programa | antes en `zyjs` | ahora, en los tres |
|---|---|---|
| `>> #.१२\|π\| ¶` | `expected a decimal count after '#.'` | `3.14159265359` |
| `n२ = 3` y `>> #.n२\|π\| ¶` | `expected '\|' after precision` | `3.142` |
| `>> #.२2\|π\| ¶` | `expected a decimal count after '#.'`, 1:4 | `mixed digit scripts in numeric literal`, 1:6 |
| `>> #.२ \|π\| ¶` | `expected a decimal count after '#.'`, 1:4 | `expected '\|' after precision`, 1:8 |

### Qué no cubre

`#.0x2|x|`: Rust lo rechaza con `expected a decimal count after '#.'` (el lexer de Rust hace de `0x` un prefijo de base),
`zyjs` con `expected '|' after precision`. Los dos lo rechazan en la misma línea; sólo cambian las palabras.

### Qué lo sujeta

Tres celdas de `runtime-format-convert`: `decimal-count-in-native-digits` (sin `open_finding` desde la corrección; dio
`DEBT PAID` al aplicarla), `decimal-count-in-mixed-digit-scripts-is-refused` y `decimal-count-name-with-native-digits`.
Las tres se ponen en rojo con el `zymbol.js` de antes (`WRONG`, `WORDING`, `WRONG`).

---

## ZYJS-073 — Los textos se comparaban por unidad UTF-16 y no por punto de código

**Estado:** **corregido 2026-11-22** (v0.0.12) — sin decisión propia que tomar: la decisión D-05 del autor, ese día, es que
el texto se ordena por punto de código en los cuatro motores. Sujeto por `zyquality/corpus/collections/sort_orden_natural.zy`
**Encontrado por:** la sonda de la decisión D-05 (BUG-TET-001), con un carácter fuera del plano básico, el 2026-11-22
**Motores:** `zyjs`. `zytw`, `zyvm` y `zymbol_vm.js` coinciden entre sí

| programa | `zytw` = `zyvm` = `zymbol_vm.js` | `zyjs` |
|---|---|---|
| `>> ("😀" < "～") ¶` | `#0` | `#1` |
| `>> ["😀", "～"] $^ (x, y -> x < y) ¶` | `[～, 😀]` | `[😀, ～]` |

`orderValues`, que da el orden de `<`, `<=`, `>` y `>=` y por eso el de todo comparador, comparaba dos textos que no son
números —y dos `Char`— con el `<` de JavaScript, que va por unidad UTF-16. Un carácter fuera del plano básico es un par
sustituto cuya primera unidad (U+D800–U+DBFF) queda por debajo de U+E000–U+FFFF: `😀` (U+1F600) iba antes de `～`
(U+FF5E). Rust compara `str` por bytes UTF-8, que es el orden de punto de código, y `zymbol_vm.js` ya lo corregía en su
`cmpStr`.

### Corrección (2026-11-22)

`cmpCodePoint` en `web/src/zymbol/zymbol.js`, con la misma corrección de sustitutos que `cmpStr` de `vm/values.js`, para los
textos y los `Char` de `orderValues` y para el orden natural de `$^+`/`$^-` (GLB-152). Los textos que son números siguen
comparándose como números bajo `<`.

---

## ZYJS-074 — En el navegador, Tab, Retroceso y Ctrl+letra no llegaban como en un terminal, y un Shift suelto era una tecla

**Estado:** **corregido 2026-11-22** (v0.0.12) — sin decisión propia: lo que cada tecla da lo decidieron
BUG-ZYB-006 (v0.0.9) y D-13, D-14 y D-15 (v0.0.12). Sujeto por `web/tests/test_keys.mjs`, dentro de la puerta
**Encontrado por:** la construcción de D-14 en el navegador, al leer `BrowserTUI._mapKey`, el 2026-11-22
**Motores:** los dos del navegador, `zyjs` y `zymbol_vm.js`: comparten el `BrowserTUI` de
`src/playground/playground.js`. Ningún motor Rust

| tecla | `zytw` = `zyvm` (terminal) | navegador, antes |
|---|---|---|
| Tab | `0d9` | `'\0'` |
| Retroceso | `0d127` | `'\0'` |
| Ctrl+S | `0d19` | `'s'` |
| Shift pulsado solo | nada | un `'\0'` en la cola, delante de la tecla siguiente |

BUG-ZYB-006 (v0.0.9) enseñó a `map_key_code` de los motores Rust a dar Tab, Retroceso y Ctrl+letra
como lo que manda el terminal. `_mapKey` del navegador se quedó como estaba: Tab y Retroceso caían en
`'\0'`, el mismo valor de «no hay tecla» de `<<|?`, y Ctrl+S llegaba como la letra `s`. Es el mismo
fallo que BUG-ZYB-006 describió: un atajo Ctrl+X se disparaba al escribir una `x`.

El navegador emite `keydown` también al pulsar Shift, Ctrl o Alt solos. Un terminal no manda nada.
`_mapKey` los convertía en `'\0'` y los metía en la cola, así que con Shift+→ un `<<| k` leía
primero un `'\0'`. Hasta D-14 eso pasaba inadvertido, porque Shift+→ no tenía nada que dar.

El teclado en pantalla sí traducía Tab y Retroceso: tenía su propio mapa, distinto del de `_mapKey`.

**Por qué nada lo veía.** Los dos motores del navegador no pasan por la suite `tui`, que necesita un
pty, y el corpus excluye `pantalla_virtual.zy` en el navegador, porque `--keys` sólo existe en la CLI.
Nada daba a los motores del navegador una tecla real.

### Corrección (2026-11-22)

`web/src/zymbol/keys.js`, gemelo de `zymbol_common::keys`: `keyOf(e)` da `[carácter, m]` para un
`KeyboardEvent`, y `null` para un modificador pulsado solo. `BrowserTUI` lo usa para el teclado
físico y para las teclas con nombre del teclado en pantalla. `test_keys.mjs` hace dos cosas:
- comprueba `keyOf` con la tabla de las pruebas de Rust;
- pasa `zyquality/corpus/output/teclas_modificadores.zy` por los dos motores del navegador, con los
  eventos de navegador de las mismas teclas que nombra su guion `.keys`, y exige el golden que
  grabaron los motores Rust.

## ZYJS-075 — `t::width` suma las columnas de cada punto de código de un clúster

**Estado:** **corregido 2026-12-07** — ~~abierto desde el 2026-11-23 — sin decisión: los motores Rust
dan la respuesta de `unicode-width` 0.2 y zyjs debe darla igual. Declarado como deuda en
`axes/term-width.toml` (`open_finding`), así que es `KNOWN` y no rojo~~. Sujeto por
`web/tests/test_width.mjs` (en la puerta) y por las dos celdas de `axes/term-width.toml`, ya sin
`open_finding`
**Encontrado por:** el programa de corpus de `tx::graphemes` (D-19), `zyquality/corpus/stdlib/stdlib_text_graphemes.zy`,
que medía con `t::width` los mismos clústeres que cortaba, el 2026-11-23
**Motores:** los dos del navegador, `zyjs` y `zymbol_vm.js` (que llama al `std/term` de zyjs). Ningún motor Rust

| texto, por puntos de código | `zytw` = `zyvm` | `zyjs` = `zyjsvm` |
|---|---|---|
| familia 👨 ZWJ 👩 ZWJ 👧 | 2 | 6 |
| 👍 + tono de piel 🏽 | 2 | 4 |
| jamo ᄀ ᅡ ᆨ (una sílaba) | 2 | 4 |
| CR LF | 1 | 0 |

`displayWidth` en `zymbol.js` suma `codePointDisplayWidth` punto a punto, que es lo que hacía
`unicode-width` hasta la 0.1. La 0.2, la que usan los motores Rust, mide la cadena con una máquina de
estados: una secuencia de emoji unida por ZWJ, un emoji con modificador, una sílaba de jamo y otros
casos (selectores de variación, lam-alef, Lisu…) ocupan lo que ocupa el conjunto. Sólo se nota con
clústeres de varios puntos de código, y el corpus no tenía ninguno hasta D-19.

**El arreglo** es portar a JavaScript la regla de cadena de `unicode-width` 0.2 (`tables.rs`,
`width_in_str`) con sus tablas, generadas como `casemap.js` y `graphemes.js`, y comprobarla contra el
binario de Rust. Cuando se haga, la celda pasa a `DEBT PAID` y hay que quitar el `open_finding`.

**CORREGIDO** el 2026-12-07, como decía el arreglo, y el hueco resultó más ancho que los clústeres. La
medida de zyjs no era la de `unicode-width` ni para un solo punto de código: una lista de rangos escrita a
mano, «un subconjunto práctico». Además del enunciado, discrepaba en:

| texto | `zytw` = `zyvm` | `zyjs` antes |
|---|---|---|
| `"a\tb"`, `"a\0b"`, `"x" \|127\| "y"` | 3 | 2 — un control vale 1 dentro de un texto |
| `\|173\|` (guion blando), `\|4448\|` (jamo medial) | 0 | 1 |

- `web/tools/gen_width.mjs` lee las tablas del modo no CJK del `tables.rs` del crate (la 0.2.2 de
  `Cargo.lock`, Unicode 17) y escribe `web/src/zymbol/width_tables.js`; las saca del crate y no del UCD
  porque el crate las genera con un guion propio, y derivarlas otra vez sería una segunda implementación.
- `web/src/zymbol/width.js` porta a mano `lookup_width`, `single_char_width`, `width_in_str` y
  `str_width`: el texto se recorre desde el final con el estado de 16 bits del crate. Un `Char` es
  `UnicodeWidthChar::width` (0 para un control) y un texto `UnicodeWidthStr::width`, como en Rust;
  zyjs medía un `Char` como texto.
- `web/tests/test_width.mjs`, en la puerta, pregunta al binario por los 1 112 064 puntos de código
  (como `Char` y como texto de uno) y por 4 000 textos hechos con lo que lee cada estado de la máquina
  (ZWJ, tonos, banderas, selectores de variación, keycaps, etiquetas, lam-alef, khmer, buginés,
  tifinagh, lisu, túrquico antiguo, kirat rai, CR LF, controles, jamo): todos iguales, 77 de los textos
  no son la suma de sus caracteres. Comprobado que falla al estropear una regla y una entrada de tabla.
- El lienzo del playground mide con la misma función (`codePointDisplayWidth`), así que lo que pinta
  ocupa lo que el programa calculó.

## ZYJS-076 — Escribir un byte en su sitio copia el texto entero

**Estado:** **corregido 2026-11-25** — ~~abierto desde el 2026-11-25 — decidido por el autor (B-2 de
`zymbol-design/BYTES.md`): los motores Rust escriben en su sitio y el navegador queda como deuda declarada~~.
El autor pidió el mismo día depurarlo. Sujeto por `zyquality/cost/cost.toml`, caso
`growth/byte-write-in-place`, ya sin `open_finding` y con `zyjsvm` entre sus motores, y por
`zyquality/corpus/strings/buffer_write_in_place.zy`
**Encontrado por:** la medición de § 7 de `zymbol-design/BYTES.md` (hoy § 6), el 2026-11-24
**Motores:** los dos del navegador, `zyjs` y `zymbol_vm.js`. Ningún motor Rust desde el 2026-11-25

El bucle escribe `n` bytes de `0x80` a `0xFF`, uno por uno, en un buffer de `n`:

```zymbol
b = ""
@ _i:1..n { b = b 0x80 }
@ i:1..n { b[i]$~ 0xFF }
```

| n | `zytw` | `zyvm` | `zyjs` | `zyjsvm` |
|---:|---:|---:|---:|---:|
| 4 000 | 12 ms | 15 ms | 448 ms | 417 ms |
| 16 000 | 25 ms | 46 ms | 4 792 ms | 5 763 ms |

Un string de JavaScript no se puede modificar: `b[i]$~ v` construye uno nuevo con el texto entero, y
un bucle sobre las posiciones de un buffer es cuadrático. Los motores Rust tenían el mismo coste
(59 ms → 600 ms en la VM) hasta el 2026-11-25, cuando `Text` y `ZyStr` aprendieron a cambiar un
carácter por otro del mismo ancho en UTF-8 sin mover ningún byte, si nadie más tiene el texto.

~~**El arreglo** necesita otra forma del String en el navegador mientras se edita — un array de
puntos de código, o bytes en un `Uint8Array` para un texto en que todo carácter es `≤ 0xFF` — que se
vuelve texto cuando se lee como texto. Es la opción que el autor no tomó en B-2 por su tamaño: toca
todas las operaciones de texto de los dos motores.~~

**CORREGIDO** el 2026-11-25, sin tocar las demás operaciones de texto, de un modo distinto en cada
motor:

- **`zyjs`** ya guardaba en cada texto el array de sus caracteres (GLB-139) y ya sabía qué variable
  es la única dueña de un Array (`own`, ZYJS-014). Un texto que su variable posee es ahora un
  `OwnedText`: los caracteres son la verdad, `b[i]$~ v` cambia uno de ellos, y el string se construye
  cuando alguien lee el texto entero. `Env.get` le quita la marca en cuanto el texto pasa a otro
  nombre, a un argumento o a una captura, y desde entonces ese objeto no vuelve a cambiar.
- **`zymbol_vm.js`** guarda el texto en un registro como string de JavaScript, y no tiene dónde
  apuntar nada. Los textos que se indexan dejan en una caché pequeña su cuenta y si algún carácter
  ocupa dos unidades UTF-16; el mismo string, el mismo puntero, la encuentra sin leerse. El primer
  `b[i]$~ v` sobre un texto largo lo parte en un árbol de trozos de 64 puntos de código cuya raíz
  es el propio texto, unido con `+`, que V8 hace sin copiar. Una escritura rehace su trozo y los
  log n nodos de encima; una lectura va a su trozo y no aplana nada. **Leer** `b[i]` también era
  cuadrático en este motor: contaba los puntos de código desde el principio cada vez.

| n | `zyjs` antes | `zyjs` después | `zyjsvm` antes | `zyjsvm` después |
|---:|---:|---:|---:|---:|
| 16 000 escrituras | 4 792 ms | 235 ms (escritas y leídas) | 5 763 ms | 204 ms (escritas y leídas) |
| 256 000 escrituras y lecturas | — | 1 311 ms | — | 363 ms |
| 1 000 000 escrituras y lecturas | — | — | — | 857 ms |

Una escritura que cambia el ancho (un carácter de una unidad por uno de dos, o por un texto de
varios) sigue cortando el texto, como en los motores Rust.

### Por qué no lo vio nadie

`zyquality/cost/` no medía `zymbol_vm.js`, el motor por defecto del playground desde la v0.0.11: su
tabla de motores tenía `zytw`, `zyvm` y `zyjs`. Tiene `zyjsvm` desde este hallazgo.

## ZYJS-077 — Concatenar en un bucle copiaba el texto entero

**Estado:** **corregido 2026-11-25** — sin decisión que tomar: el texto que resulta es el mismo, y
`growth/concat-local` ya declaraba que construir un texto añadiendo es lineal
**Encontrado por:** el caso de coste de ZYJS-076, cuyo buffer se construye byte a byte, el 2026-11-25
**Motores:** `zyjs`. `zymbol_vm.js` ya era lineal

```zymbol
b = ""
@ _i:1..n { b = b 0x80 }
```

| n | `zyjs` antes | `zyjs` después |
|---:|---:|---:|
| 50 000 | 498 ms | 256 ms |
| 200 000 | 9 314 ms | 597 ms |
| 800 000 | — | 1 707 ms |

La yuxtaposición unía sus partes con `join('')`, que escribe un string nuevo con el texto entero:
`b = b x` copiaba `b` en cada vuelta. Ahora las une con `+`, que V8 hace sin copiar (una cadena de
pares que se aplana una sola vez, cuando se lee), y es por lo que `s += x` en un bucle es lineal en
JavaScript. Lo mismo en la forma con `°` y en la unión por comas.

### Por qué no lo vio nadie

`growth/concat-local` mide a `zyjs` con `n = 20 000`, donde la copia todavía no domina. Sube a
200 000 con este hallazgo.

## ZYJS-078 — `#,` cortaba a tres decimales y escribía `-0`

**Estado:** **corregido 2026-12-25** — sin decisión que tomar: los otros tres motores ya coincidían
**Encontrado por:** 1 500 números al azar por los cuatro motores, al construir D-08
**Motores:** sólo `zyjs`

| | los otros tres | `zyjs` antes |
|---|---|---|
| `#,\|1234.56789\|` | `1,234.56789` | `1,234.568` |
| `#,.0\|-0.345\|` | `0` | `-0` |

Usaba `toLocaleString`, cuyo máximo por omisión son tres decimales. Ahora usa `fmtThousands`, la misma función que la VM
del navegador. De paso, `#,|1e21|` daba el tope de i64 en los otros tres (`9,223,372,036,854,775,807`): ahora escribe el
número en los cuatro.

Lo sujeta `zyquality/corpus/casts/round_reads_what_is_written.zy`.

## ZYJS-079 — Un Float pasaba por JSON como un Int

**Estado:** **corregido 2026-12-25** — sin decisión que tomar: los dos motores Rust ya coincidían
**Encontrado por:** la sonda de los enteros de 64 bits (D-03), en los cuatro motores
**Motores:** `zyjs` y `zyjsvm`; estaba en la v0.0.12

| | los dos Rust | el navegador antes |
|---|---|---|
| `j::encode([1.0])` | `[1.0]` | `[1]` |
| `j::encode([1e16, -0.0])` | `[1e+16,-0.0]` | `[10000000000000000,0]` |
| `j::decode("[1.0, 1e2, -0]")` | tres Float | tres Int |

`JSON.stringify` y `JSON.parse` no conocen más que `Number`, así que el tipo se perdía en las dos direcciones, y al volver
era un Int. Ahora se escribe con `jsonFloat` (`vm/format.js`) y se lee el número tal como está escrito (`parseJson`, en
`int64.js`), que es también lo que deja exacto un entero mayor que 2⁵³.

Lo sujeta `zyquality/corpus/stdlib/json_float_stays_float.zy`.

## ZYJS-080 — `#,` aceptaba un texto que sólo empieza por un número, y `###` redondeaba el siguiente

**Estado:** **corregido 2026-12-25** — sin decisión que tomar: los otros tres motores ya coincidían
**Encontrado por:** la misma sonda que ZYJS-079
**Motores:** sólo `zyjs`; estaba en la v0.0.12

| | los otros tres | `zyjs` antes |
|---|---|---|
| `#,\|"12abc"\|` | `##Type` | `12` |
| `###0.49999999999999994` | `0` | `1` |

Usaba `parseFloat`, que se para en la primera letra sin decirlo, y `Math.floor(x + 0.5)`, cuya suma ya redondea. Ahora usa
`parseF64` y `roundHalfAway`, las funciones de la VM del navegador.

Lo sujeta `zyquality/corpus/casts/number_text_with_a_tail.zy`.

## ZYJS-081 — Dentro de una función, un iterador con el nombre de una variable del archivo se rechazaba

**Estado:** **corregido 2026-12-26** — sin decisión que tomar: dentro de la función es otra variable (MEM-2)
**Encontrado por:** las variantes probadas para GLB-168
**Motores:** `zyjs` y `zyjsvm`, que comparten el verificador; estaba en la v0.0.12

```zymbol
x = 5
f(a) { @ x:1..a { >> x ¶ } }
f(2)
>> x ¶
```

Los motores Rust imprimen `1`, `2` y `5`. El navegador no lo ejecutaba: `'x' is read from outside this function`.

El verificador preguntaba si el nombre ya existía sin mirar si está al otro lado de una función, así que tomaba el
iterador por la `x` del archivo. `x = …` sí lo miraba (`onlyVisibleAcrossStrong`), y ahora el iterador también. Por lo mismo
callaba si nadie leía ese iterador.

Lo sujetan dos celdas `…-iterator-named-like-a-file-variable` de `isolation`, una de `unused` y
`zyquality/corpus/loops/iterator_with_a_file_name.zy`.

## ZYJS-082 — Una lambda llamada donde se escribe sólo se llamaba dentro de `>>`

**Estado:** **corregido 2026-12-26** — sin decisión que tomar: los dos motores Rust ya coincidían
**Encontrado por:** las variantes probadas para GLB-169
**Motores:** `zyjs` y `zyjsvm`, que comparten el parser; estaba en la v0.0.12

| | los dos Rust | el navegador antes |
|---|---|---|
| `r = (b -> b + 1)(5)` | `6` | el texto `<lambd/1>5`, sin ningún aviso |
| `<~ (b -> b + 1)(a) * 2`, con 5 | `12` | `<lambd/1>10` |
| `[(b -> b + 1)(5), 2]` | `[6, 2]` | error de sintaxis |

`parseExpr` devolvía la lambda en cuanto la leía, también cuando el paréntesis era un grupo a su alrededor. Lo que seguía
quedaba fuera, y dos valores juntos se unen en un texto. `>>` iba por otro camino y acertaba.

Lo sujeta `zyquality/corpus/lambdas/called_where_written.zy`.

## ZYJS-083 — Un elemento de una colección no se podía editar donde está

**Estado:** **corregido 2026-12-29** — sin decisión que tomar
**Encontrado por:** `zyquality/cost/sweep.py`, la revisión de costes cuadráticos que pidió el autor
**Motores:** `zyjs`

Desde GLB-140 una variable es dueña de su colección (`own`) y la edita en su sitio, pero de lo que hay dentro no se
sabía nada, así que `d.a$+ v`, `m[1]$+ v`, `m[1>i]$~ v` y quitar claves de un diccionario copiaban. Ahora un elemento
lleva el nombre de la única colección que lo tiene (`by`); vale sólo mientras todos los niveles de arriba son también
de un dueño, y se pierde en cuanto alguien recibe el elemento.

También se perdía al dueño con sólo dar la colección a una función, compararla o cortarla: `y = f(x)` y después `x$+ v`
la copiaba en cada vuelta. Ahora la colección se **presta** mientras dura la llamada, y vuelve a ser de su variable si
la función ni la guardó ni la devolvió.

El riesgo es escribir en una colección que otro nombre todavía ve. Se buscó con programas aleatorios que comparten,
leen y editan: 1 900 en los cuatro motores, y 4 000 en los dos Rust contra la v0.0.12 publicada. Ninguna diferencia.
Quitando a propósito cada una de las tres protecciones, la misma prueba encuentra el fallo.

## ZYJS-084 — Quitar del final de un texto, buscar una clave, sustituir y leer un fichero por partes recorrían todo

**Estado:** **corregido 2026-12-29** — sin decisión que tomar
**Encontrado por:** el mismo barrido
**Motores:** `zyjs`; leer un fichero por partes, también `zyjsvm`

`s$-[-1]`, `s$#` después de añadir, `d$? k`, `s$~~["a":"b"]` e `io::read_lines` o `io::read_bytes_at` en un bucle. El
texto guarda ahora cuántos caracteres tiene y lo pasa a su sucesor; `$?` usa el índice de claves que ya usaba la
lectura; `$~~` hace una sola pasada; y el fichero se convierte a bytes una vez y no en cada llamada.

## ZYJS-085 — `#|t|` leía como Float infinito un texto de más de 308 cifras

**Estado:** **corregido 2026-12-29** — sin decisión que tomar: los dos motores Rust y `zyjsvm` ya coincidían
**Encontrado por:** `zyquality/cost/sweep.py`, que además del coste compara las respuestas (`op/number`)
**Motores:** `zyjs`

Un texto que escribe un entero fuera de rango se queda en texto (BUG-TET-009). `zyjs` preguntaba si era entero después
de convertirlo, y con 400 cifras la conversión da infinito. Ahora mira las cifras.

Lo sujeta `corpus/casts/number_text_of_many_digits.zy`.

## ZYJS-086 — Recorrer una colección hacía que la edición siguiente la copiase

**Estado:** **corregido 2026-12-29** — sin decisión que tomar
**Encontrado por:** el repaso de `zymbol.js` para GLB-186
**Motores:** `zyjs`

`@ v:x { … }` leía `x` como quien se la queda, y perdía la marca de dueño único. Ahora el bucle la toma prestada, como
una llamada (GLB-117), y la devuelve al terminar.

## ZYJS-087 — Quitar claves de un diccionario cerraba el hueco moviendo las demás

**Estado:** **corregido 2026-12-29** — sin decisión que tomar
**Encontrado por:** `zyquality/cost/sweep.py`; es la parte de GLB-183 que quedaba
**Motores:** `zyjs`, el segundo motor de la web

Las claves y los valores son dos listas, y quitar una movía el lado más corto: 64 000 claves tardaban 4,6 s. La clave
quitada deja ahora un hueco, como en GLB-183, y las listas se cierran cuando los huecos son la mitad. Lo sujetan
`growth/forget-the-oldest-key`, `sweep.py` y `mix.py`, ya sin declararlo.

## ZYJS-088 — `m[1>i]$~ c` hacía una lista con todos los caracteres del texto para escribir uno

**Estado:** **corregido 2026-12-29** — sin decisión que tomar
**Encontrado por:** el mensaje de `m[1>0]$~ 'z'`, que en este motor era otro: `string index out of bounds: index 0`
**Motores:** `zyjs`

40 000 escrituras tardan 0,35 s. Lo sujeta `corpus/collections/text_inside_is_characters.zy`, también para el mensaje.

## ZYJS-089 — En `zyjsvm`, pedir la clave más vieja pasaba por encima de todas las borradas

**Estado:** **corregido 2026-12-29** — sin decisión que tomar
**Encontrado por:** la medida de GLB-183 en los cuatro motores
**Motores:** `zyjsvm`

Un `Map` de V8 guarda el sitio de las claves quitadas, y quien empieza a recorrerlo pasa por ellos. El diccionario
recuerda ahora cuál es la más vieja. 128 000 claves: de 4,3 s a 0,6 s.

## ZYJS-090 — Editar un elemento a dos niveles, leyéndolo, lo copiaba en cada vuelta

**Estado:** **corregido 2026-12-29** — sin decisión que tomar
**Encontrado por:** `zyquality/cost/mix.py --clock`, en su primera ejecución: doce celdas de 196
**Motores:** `zyjs`

`x[1]$+ v` se hacía donde está desde ZYJS-083, y `x[1>2]$+ v`, `x["b">2>i]$~ (x["b">2>i] + 1)` y `d.a$-["k"]`, no: una
ruta de varios pasos no contaba como un operando que sólo lee, y quitar una clave no contaba como edición de un elemento.
8 000 vueltas pasan de 1,1 s a 0,3 s, casi todo arranque.

## ZYJS-091 — Una `}` de más terminaba el programa en silencio

**Estado:** **corregido 2026-12-29** — sin decisión que tomar
**Encontrado por:** `zyquality/grammar/mutate.py`
**Motores:** `zyjs` y `zyjsvm`

Lo de antes se ejecutaba como si fuera todo y lo de después no se leía. Ahora es el error de los motores Rust.

## ZYJS-092 — `[10, 20 30]` y `["a" 1, 2]` pasaban la comprobación de tipos

**Estado:** **corregido 2026-12-29** — sin decisión que tomar
**Encontrado por:** `zyquality/grammar/answers.py`
**Motores:** `zyjs` y `zyjsvm`, por su analizador

El navegador tenía seis funciones que deducían el tipo de una expresión, y cada una se paraba en una distinta. Es una
sola, `typeOf`, y con ella el analizador dice lo que el de Rust. Lo sujeta `probes/types.txt`.

## ZYJS-093 — `@n { }` era un bucle con etiqueta y sin final

**Estado:** **corregido 2026-12-29** — sin decisión que tomar
**Encontrado por:** `zyquality/grammar/mutate.py`
**Motores:** `zyjs` y `zyjsvm`

La etiqueta pegada, `@outer`, salió del lenguaje en la v0.0.4 y este lexer la conservaba: `@n { … }`, que son `n` vueltas,
no terminaba. Lo sujeta `reject/loops/05_label_without_the_colon.zy`.

## ZYJS-094 — `5 |> mk(_)` llamaba también a la función que `mk` devuelve

**Estado:** **corregido 2026-12-29** — sin decisión que tomar
**Encontrado por:** `zyquality/grammar/answers.py`
**Motores:** `zyjs` y `zyjsvm`

Daba `6` donde los motores Rust dan la función. Lo sujeta `probes/pipes.txt`.

## ZYJS-095 — Un `>>` seguía en la línea siguiente si empezaba por `$` o `#`

**Estado:** **corregido 2026-12-29** — sin decisión que tomar
**Encontrado por:** `zyquality/grammar/mutate.py`
**Motores:** `zyjs` y `zyjsvm`

Un elemento de `>>` acaba con su línea. Lo sujeta `reject/output/05_operation_on_the_next_line.zy`.

## ZYJS-096 — Un patrón `> 9` contra un texto caía en `_`

**Estado:** **corregido 2026-12-29** — sin decisión que tomar
**Encontrado por:** `zyquality/grammar/operands.py`
**Motores:** `zyjs`

Es la comparación de siempre, con su rechazo. Lo sujeta `operands.py`.

## ZYJS-097 — `..` fuera de sitio se rechazaba de cinco maneras

**Estado:** **corregido 2026-12-29** — sin decisión que tomar
**Encontrado por:** `zyquality/grammar/mutate.py` `--words`
**Motores:** `zyjs` y `zyjsvm`

Ahora, como en Rust: `ranges can only be used in for-each loops`, donde empieza el rango. Lo sujeta
`probes/patterns_and_loops.txt`.

## ZYJS-098 — El lexer tiraba los caracteres que no conocía

**Estado:** **corregido 2026-12-29** — sin decisión que tomar
**Encontrado por:** `zyquality/grammar/mutate.py` `--marks`
**Motores:** `zyjs` y `zyjsvm`

`>> 3 $ 4` escribía `34`. Un carácter sin significado es un error, como en Rust. Lo sujetan
`reject/output/06_character_with_no_meaning.zy` y las 7 254 combinaciones de `--marks`.

## ZYJS-099 — Los límites de `$[…]` y `$-[…]` admitían cualquier expresión

**Estado:** **corregido 2026-12-29** — sin decisión que tomar
**Encontrado por:** `zyquality/grammar/mutate.py`
**Motores:** `zyjs` y `zyjsvm`

`a$-[5 > 1]` pasaba el analizador y fallaba al ejecutarse. Son una suma, como dice ahora también la gramática; lo demás va entre paréntesis. Lo sujeta
`probes/collections.txt`.

## ZYJS-100 — `base += 1` dentro de una función leía el `base` del archivo sin que el analizador lo dijera

**Estado:** **corregido 2026-12-29** — sin decisión que tomar
**Encontrado por:** `zyquality/grammar/mutate.py`
**Motores:** `zyjs` y `zyjsvm`, por su analizador

Es una lectura, y MEM-2 la prohíbe, como en `base = base + 1`. Lo sujeta `probes/functions.txt`.

## ZYJS-101 — Asignar una vez el nombre de una función apagaba la cuenta de argumentos de todas sus llamadas

**Estado:** **corregido 2026-12-29** — sin decisión que tomar
**Encontrado por:** `zyquality/grammar/mutate.py`
**Motores:** `zyjs` y `zyjsvm`, por su analizador

Y un parámetro con ese nombre no la apagaba para él: `g(r) { <~ r() }` se rechazaba, también en Rust (GLB-192). Ahora manda lo que el nombre es donde
se llama. Lo sujeta `probes/functions.txt`.

## ZYJS-102 — Una lambda no capturaba un nombre que sólo aparece en `b += x`

**Estado:** **corregido 2026-12-29** — sin decisión que tomar
**Encontrado por:** las sondas de ZYJS-100
**Motores:** `zyjs`

Fallaba con `'b' is undefined`. Lo sujeta `probes/functions.txt`.

## ZYJS-103 — En la página, `>>~` sin columna o sin fila no escribía nada

**Estado:** **corregido 2026-12-29** — sin decisión que tomar
**Encontrado por:** la lectura del código, al corregir su sitio
**Motores:** la página del playground

Un texto sin sitio se pintaba en ninguna parte. Ahora sigue donde estaba, como en una terminal. Y `>>~` admite el sitio
leído de una tupla o un campo (`d.at`, `ps[1]`), como en Rust.

## ZYJS-104 — La `_x` de un módulo se leía desde sus funciones, y lo que escribían se perdía

**Estado:** **corregido 2026-12-29** — según GUIDE § 4
**Encontrado por:** los programas de GLB-208
**Motores:** `zyjs` y `zyjsvm`

`bump() { _x = _x + 1 }` no hacía nada, sin aviso. Los motores Rust rechazan las dos cosas, y ahora el navegador también.
Lo sujeta `corpus/modules_scope/underscore_state.zy`.

## ZYJS-105 — Las llamadas entre funciones de un módulo no se comprobaban

**Estado:** **corregido 2026-12-29** — sin decisión que tomar
**Encontrado por:** el corpus, al corregir ZYJS-104
**Motores:** `zyjs` y `zyjsvm`

El analizador anotaba las funciones de un módulo como variables. Una llamada con argumentos de menos, o `\ f`, fallaba al
ejecutarse la línea y no al empezar. Lo sujeta `corpus/modules_scope/module_calls_checked.zy`.
