# Hallazgos — sin culpable único

> La regla y el formato están en [`INDICE.md`](INDICE.md). Aquí van tres clases,
> y la primera es la razón de que este fichero exista.

---

## Las tres clases

**1. Los tres coinciden, y los tres están mal.**
Ningún diferencial puede verla: tres motores equivocados coinciden perfectamente.
Sólo la encuentra un **oráculo** —una implementación en otro lenguaje— o un
**`expect`**, la categoría que la forma tiene que alcanzar.

No es una posibilidad remota, es lo esperable: `zytw` y `zyvm` comparten lexer,
parser y analizador semántico, y `zyjs` se portó a mano de ellos. Un error
heredado por los tres es el caso normal, no el raro. `DM-17` ya lo era — *«cada
motor inventa una respuesta distinta, y las tres mal»*.

**2. Los tres difieren entre sí.** No hay un motor que se salga: se salen todos.
En el sondeo: `DM-05`, `DM-09`, `DM-13`, `DM-17`.

**3. El culpable es una pareja.** `DM-23` — los dos motores Rust no ven una
función declarada dentro de un bloque, y el del navegador sí.

---

## Estado

No se lleva a mano. La tabla que había aquí se paró en `GLB-007` con 77 fichas
archivadas, y seis fichas siguieron diciendo «abierto» semanas después de
corregida su última parte. El estado de cada una es su propia línea
**Estado**, y el índice se calcula de ella:

```bash
./bin/zyddt findings      # abiertas, qué las sujeta, cerradas; también dentro de `suite`
```

Dice qué celda — o qué caso de `zyquality/cost/` — sujeta cada abierta, nombra las
que no vigila nada, y pone en rojo la contradicción de una ficha cerrada que
todavía se declara como deuda (`VERDICTS.md` § 12).

---

## GLOBAL-001 — Los tres motores redactan el mismo rechazo de tres maneras (28 celdas)

**Estado:** **corregido 2026-08-30**
**Veredicto:** la forma es **el tipo solo** — la de la VM.
**Encontrado por:** eje `operator` (`axes/operator.toml`), 28 de 252 celdas
**Clase:** la **2** de las tres de arriba — los tres difieren entre sí, no hay
uno que se salga.

### Qué se observa

`<`, `<=`, `>`, `>=` entre dos especies que no se pueden ordenar. Los tres
motores rechazan —el veredicto es el mismo, `error/runtime`— y los tres escriben
un mensaje distinto:

```zymbol
>> ("ab" < 'c') ¶
```

| motor | mensaje |
|---|---|
| `zytw` | `cannot compare values with operator 'Lt': String("ab") and Char('c')` |
| `zyvm` | `cannot compare values with operator 'Lt': String and Char` |
| `zyjs` | `cannot compare string 'ab' with char c using operator 'Lt'` |

Tres decisiones distintas, y cada una es defendible por separado:

- **el tipo con el valor dentro** (`String("ab")`) — el tree-walker;
- **el tipo solo** (`String`) — la VM, que en ese punto no tiene el valor a mano;
- **el valor en prosa, el tipo en minúsculas** (`string 'ab'`) — el navegador.

Ninguna es un error. Lo que es un error es que sean tres, porque el mensaje es
parte de la respuesta: un programa que se porta igual en los tres motores no se
*explica* igual en los tres, y la documentación sólo puede citar uno.

### Por qué aquí y no en un fichero de motor

Porque no hay un motor que corregir. Elegir a `zytw` como referencia porque es
«el banco de diagnósticos» sería una decisión de diseño disfrazada de arreglo:
la forma de la VM existe porque en ese punto **no tiene el valor**, y unificar
hacia el tree-walker le exige cargarlo hasta el sitio del error. Eso es una
decisión sobre la VM, no sobre un mensaje.

### El reparto de las 28 celdas

Los cuatro operadores de orden contra los siete pares que no se pueden ordenar
(`string-char`, `char-char`, `char-int`, `int-bool`, `bool-bool`, `array-array`,
`array-int`). Las 4 de `tuple-tuple` no están aquí: ahí la VM **no rechaza**, y
eso es [`ZYVM-001`](zyvm.md). Las 4 de `unit-unit` tampoco: ahí los dos motores
Rust coinciden y sólo `zyjs` difiere ([`ZYJS-006`](zyjs.md)).

### Qué se decidió

**El tipo solo**: `cannot compare values with operator 'Lt': String and Char`.

El argumento no es que sea la más bonita, es que es la única que los tres
motores pueden emitir **siempre**. La VM no tiene el valor a mano en ese punto;
unificar hacia el tree-walker la obligaría a arrastrarlo hasta el sitio del
error, y eso es una decisión sobre la VM disfrazada de arreglo de un mensaje.

### Qué se cambió

| motor | cambio |
|---|---|
| `zyvm` | ninguno — ya decía la forma elegida |
| `zytw` | `arithmetic_ops.rs` interpolaba `{:?}` sobre el `Value`, que da `String("ab")`. Pasa a `type_ident()`, un método nuevo junto a `type_word()`, que es el `type_name` de la VM |
| `zyjs` | reescrito a la forma canónica, con `typeIdent()` junto a `typeSymbolBase` |

**Las cuatro parejas cadena↔número se quedan como estaban** —
`cannot compare string 'a' with integer 7 using operator 'Lt'`— y en los tres
motores. Esa comparación **está definida** cuando la cadena es un número en
cualquier escritura, así que el rechazo va de ese texto concreto, no de los
tipos. Los tres ya coincidían en ella.

### La regla se llevó a toda la familia

No sólo a la comparación. El mismo criterio —*un diagnóstico nombra tipos, no
valores*— se aplicó a `arithmetic requires numeric operands`, a
`power operator requires numeric operands`, a
`logical AND/OR requires boolean operands` y a
`negation requires numeric operand`, en los tres motores.

Eso cierra [`ZYJS-006`](zyjs.md) por construcción: si el mensaje no interpola un
valor, ningún `[object Object]` puede aparecer en él. Y el diccionario se llama
`Dict` en los tres, no `Tuple` — que es el vocabulario que el propio código ya
usaba (`RequireDict`, `ModuleConst::Dict`, `GlobalInit::Dict`).

El radio en goldens fue **cero**: `zyquality/messages/baseline.txt` normaliza las
interpolaciones a `§`, así que `String("ab")` y `String` son la misma línea allí.

---

## GLB-001 — El analizador no mira dentro del operando de un operador `$`

**Estado:** **corregido 2026-08-30**
**Clase:** la **3** de las tres de arriba — el culpable es una **pareja**:
`zytw` y `zyvm` comparten el analizador semántico, así que el hueco es el mismo
en los dos y ninguna vista por motor lo enseñaría.
**Encontrado por:** la validación contra las aplicaciones LDV — Chaturanga.
**Archivado primero como `ZYJS-008`**, mal, y eso es parte de la ficha.

### Qué se observa

```zymbol
s = noexiste$#
```

| motor | qué dice |
|---|---|
| `zytw` / `zyvm` | **nada**. `No errors or warnings` |
| `zyjs` | `error: undefined variable 'noexiste'` |

Lo mismo con la aridad de una llamada y con la marca `<~` de un parámetro de
salida. Y la misma línea **un carácter a la izquierda** —`s = noexiste`— se
rechaza desde siempre. No es una comprobación que falte: es una **posición** que
nadie miraba.

### Causa

`crates/zymbol-semantic/src/type_check.rs`, tres brazos de `infer_expr`:

```rust
Expr::CollectionLength(_) => ZymbolType::Int,
Expr::CollectionContains(_) => ZymbolType::Bool,
Expr::CollectionFindAll(_) => ZymbolType::Array(Box::new(ZymbolType::Int)),
```

El `(_)` descarta el operando. Y `infer_expr` **no sólo infiere**: es donde se
emiten las comprobaciones —«¿existe este nombre?», «¿tiene la llamada los
argumentos que toca?», «¿lleva su `<~`?»—. Un brazo que devuelve un tipo sin
descender deja sin mirar todo lo que hay dentro.

Los demás operadores de colección sí infieren sus operandos, porque necesitaban
el tipo para otra cosa. Estos tres no lo necesitaban, y por eso son los tres que
se quedaron ciegos: **el efecto útil viajaba de gorra en el valor de retorno.**

### Arreglo

Descender siempre, aunque el tipo del operando no haga falta:

```rust
Expr::CollectionLength(op) => { self.infer_expr(&op.collection); ZymbolType::Int }
```

y los dos operandos en `$?` y `$??`.

### Cómo se encontró, que es la parte que importa

No lo vio nada de esto: ni las 397 celdas de ZyDDT, ni los 661 ficheros del
corpus, ni los 222 ejemplos, ni los 1026 tests de Rust. Lo vio **Chaturanga**.

Y la prueba de que el hueco era real está en dónde estaban los errores. Al
arreglar el analizador aparecieron **cuatro** llamadas de la suite de Chaturanga
a las que les faltaba la marca `<~`, y las cuatro estaban dentro de un `$#`:

```zymbol
निवेदनम्("black has exactly one move", (नि::वैधचालाः(मातस्थितिः, 2))$#, 1, दोषाः<~)
```

Las líneas vecinas —231 y 233— sí la llevan. El autor escribió la marca en todos
los sitios donde el analizador miraba y se le olvidó exactamente donde no
miraba, que es lo que hace una herramienta cuando calla: no deja un hueco al
azar, deja el hueco con su forma.

### Qué lo sujeta

Tres celdas de `axes/refusal.toml` —`undefined-inside-a-collection-operand`,
`undefined-inside-a-contains-operand`, `arity-inside-a-collection-operand`— más
las cuatro llamadas corregidas en `Chaturanga/परीक्षा/`, que su propio gate
vuelve a ejecutar.

Una de las tres deja una división de redacción anotada en
[`wording.baseline`](../wording.baseline): los dos motores Rust añaden
`= help: expected signature: g(Number, Number)`, con los tipos **inferidos** de
los parámetros, y `zyjs` no tiene inferencia de parámetros con que construirla.
Se anota con su razón en vez de arreglarse a medias.

---

## GLB-002 — El acumulador yuxtapuesto sin declarar: tres motores, tres respuestas

**Estado:** **corregido 2026-08-30**
**Clase:** la **2** — los tres difieren entre sí, no hay uno que se salga.
**Encontrado por:** estrechar [`ZYJS-011`](zyjs.md), no buscarlo.

### Qué se observaba

```zymbol
@ _i:1..3 { s = °s "x" }
>> "[" s "]" ¶
```

| motor | respuesta |
|---|---|
| `zytw` | `Runtime error: 's' is undefined — did you mean 's°' (hot definition)?` |
| `zyvm` | `[0xxx]` |
| `zyjs` | `[0]` |

Con `s = ""` delante los tres contestaban `[xxx]` (una vez corregido
`ZYJS-011`). Sin declarar, cada uno inventaba una cosa.

### Causa — la misma en los tres, por sitios distintos

`GUIDE.md` § *Hot Definition Operator* dice que la variable se inicializa al
**valor neutro**, y el neutro es una propiedad **del operador**: `+` → `0`,
`$+` → `[]`, yuxtaposición → `""`. Los tres motores lo sabían en el camino de
la asignación y ninguno en el de la expresión:

| motor | dónde |
|---|---|
| `zytw` | `expressions.rs`, el bloque de inicialización caliente en RHS sólo miraba `BinaryOp::Add`; con `Concat` el `°s` se evaluaba como una variable inexistente |
| `zyvm` | `compile_expr` emite `HotInit(dst, HotNeutral::Int)` desde la rama genérica de identificador, que **no sabe bajo qué operador está**; `hot_neutral_instr`, en el camino de la asignación, sí lo sabía |
| `zyjs` | `_hotNeutralForExpr` devolvía `mkInt(0)` para un identificador pelado |

### Arreglo

Darle a cada uno el operador donde se decide el neutro: el `Concat` en el
bloque del tree-walker, un pre-paso en `compile_binary` para la VM, y el número
de elementos tras el centinela en `zyjs`. Ninguno es una decisión de diseño —
la respuesta ya estaba escrita en el GUIDE, y las tres implementaciones la
tenían a medias.

### Qué lo sujeta

[`ZYJS-011_acumulador_yuxtapuesto.zy`](../cases/pin/ZYJS-011_acumulador_yuxtapuesto.zy),
que hace las dos formas —declarada y sin declarar— y las tres que ya
funcionaban.

---

## GLB-003 — Dos bucles que reutilizan el nombre del iterador: ¿un aviso o dos?

**Estado:** **corregido 2026-08-30**
**Veredicto:** **dos avisos, uno por sitio.** Cambian los dos motores Rust.
**Clase:** la **3** — el culpable era una pareja.
**Encontrado por:** limpiar la chincheta de [`ZYJS-011`](zyjs.md)

### Qué se observa

```zymbol
@ i:1..3 { s = °s "x" }
@ i:1..3 { t = °t "y" }
>> s t ¶
```

| motor | avisos `unused variable 'i'` |
|---|---|
| `zytw` / `zyvm` | **1** |
| `zyjs` | **2** |

Son dos bucles, dos iteradores y ninguno se usa. Que salgan dos avisos es
defendible; que los motores Rust deduplican por nombre también lo es —el
consejo es el mismo y repetirlo no añade nada—. Lo que no puede quedarse es que
dependa del motor.

### Causa

`variable_analysis.rs` guardaba las declaraciones en un `HashMap` indexado
**por nombre**, así que la segunda `i` desplazaba a la primera. No salía un
aviso más corto: salía un aviso **sobre uno de los dos sitios**, y el otro se
perdía en silencio. Un aviso lleva posición; uno para dos sitios no es un
resumen, es un informe incompleto.

### Arreglo

Un campo `retired`: lo que una declaración desplaza se guarda y se avisa al
final. El uso sigue marcando la declaración **actual**, que es lo correcto —
una lectura tras una redeclaración lee la nueva variable. Los prefijados con
`_` siguen sin avisar, las veces que hagan falta.

Ningún golden del corpus cambió: no había ningún fichero con dos declaraciones
sin usar del mismo nombre, que es exactamente por qué nadie lo había visto.

### Qué lo sujeta

[`GLB-003_aviso_por_sitio.zy`](../cases/pin/GLB-003_aviso_por_sitio.zy), que
afirma las dos mitades: los dos avisos, y que `_k` sigue callando.

---

## GLB-004 — Seis ficheros del corpus escritos en una forma que el lenguaje no tiene

**Estado:** **corregido 2026-08-30**
**Veredicto:** **reescribirlos** a la forma con comillas.
**Clase:** ninguna de las tres. No era que los motores discreparan: es que
**nadie los ejecutaba**, y la exclusión que lo tapaba daba una razón falsa.
**Encontrado por:** revisar las exclusiones de `corpus.toml` que no eran
ambientales.

### Qué se observa

`corpus/i18n/matematicas/{archivos,db,http,sistema}.zy` y sus dos importadores
`i18n/test_archivos.zy`, `i18n/test_database.zy` escriben así:

```zymbol
resultado = <\ find . "-maxdepth" 1 "-name" "*.zy" \>
resultado = <\ sqlite3 {nombre_db} "SELECT 1;" \>
```

Ninguno de los seis parsea en el CLI. Medido:

```text
<\ "echo hola" \>        → hola
<\ echo "hola" \>        → Runtime error: 'echo' is undefined
<\ "find" "." "-maxdepth" "1" \>  → funciona
```

**Cada argumento de `<\ … \>` es una EXPRESIÓN**, no una palabra de shell. Un
`echo` desnudo es la búsqueda de una variable llamada `echo`. `GUIDE.md` § BashExec
documenta la forma con la orden entre comillas —`<\ "date +%Y-%m-%d" \>`, con la
interpolación DENTRO de la cadena— y sólo esa.

### Por qué llevaban ahí

Porque `zyjs` los «acepta»: su shell es un stub que devuelve una marca de tiempo
y **nunca evalúa sus argumentos**, así que el `echo` desnudo no se busca nunca.
Y la exclusión decía *«el parser del CLI rechaza estas formas como tokens
inválidos»*, que suena a defecto del CLI y no lo es.

Una exclusión con una razón falsa es peor que una sin razón: la segunda invita a
mirar y la primera cierra la pregunta.

### Arreglo

**59 líneas reescritas en siete ficheros**, cada `<\ … \>` con la orden en una
sola cadena. El entrecomillado del shell se conserva donde hace falta: un
argumento que ya venía entre comillas y contiene un metacarácter sigue
entrecomillado, así que `-name "*.zy"` es `-name '*.zy'` y **no** un glob que
el shell expande. El primer intento no lo hizo y lo habría cambiado en silencio.

### Y lo que se descubrió al hacerlos correr

Los cuatro `matematicas/*.zy` son **ficheros de módulo**, así que ejecutados
directamente se rechazan como tales — que es lo que `zyjs` decía desde siempre y
lo que hacen sus vecinos del mismo directorio. Los tres motores coinciden ahora,
así que sus **cuatro exclusiones se retiraron**: el corpus pasa de 627 a **631
acuerdos** para el navegador.

Los cuatro `test_*.zy` que los importan son otra historia. Ahora corren de
verdad, y correr es justo lo que los descalifica:

- imprimen **el reloj, la máquina y el directorio** — `date`, `uname`,
  `whoami`, un recuento de ficheros, otro de procesos;
- y **escriben dentro del corpus**: una ejecución dejó `corpus/25`,
  `corpus/test_archivo.txt` y `corpus/test_zymbol.db`.

Un test que muta el árbol desde el que se le juzga no puede estar en un gate.
Se quedan con una exclusión para **todos** los motores y la razón verdadera,
bajo la etiqueta nueva `ENVIRONMENT`. Siguen barridos por `zymbol check`, así
que una regresión de parseo se caza — que es más de lo que hacían antes.

Si algún día se quieren graduar, el mecanismo existe: `corpus.toml` § wildcard
permite `****` en un golden, y la **estructura** de su salida sí es fija. No lo
hice porque grabar el golden en esta máquina mete esta máquina en el corpus.

### Lo que además destapa

`zyjs` acepta `{var}` fuera de una cadena dentro de `<\ … \>` y el CLI lo
rechaza. Ahí el CLI tiene razón —la guía documenta la interpolación **dentro**
de la cadena— así que es sobre-aceptación del navegador, de la familia de
`ZYJS-001`. Sin chincheta todavía: mientras los seis ficheros sigan muertos, la
forma no tiene dónde asentarse.

---

## GLB-005 — `check` rechaza un programa que los tres motores ejecutan

**Estado:** **corregido 2026-08-30**
**Veredicto:** **que los motores la exijan.** Medido antes de decidir: de 84
módulos con forma de punto en todo el repositorio, **uno** incumplía.
**Clase:** ninguna de las tres, y por eso importa: no discrepaban los motores,
discrepaba **una herramienta con los motores**. `zyq consensus` no puede verlo —
compara motores— y `zyq expect` tampoco, porque el programa se ejecuta bien.
**Encontrado por:** el único desacuerdo de `zyq suite --only lsp` que no estaba
en la línea base.

### Qué se observa

Dos ficheros, `sub/m.zy` declarando `# .m`:

| herramienta | respuesta |
|---|---|
| `zymbol run` | `hola` |
| `zymbol run --vm` | `hola` |
| `zyjs` | `hola` |
| **`zymbol check`** | **`error: E001: module '.m' should be named 'sub_m' for its path`** |

`REFERENCE.md` presenta `check` como *«syntax/semantic check only»* del mismo
programa. Aquí rechaza uno que los tres motores corren.

### Y debajo, un defecto que no depende de la decisión

El nombre que E001 exige **depende del directorio desde el que se invoca**:

```text
$ cd corpus        && zymbol check modules_scope/funcion_de_modulo_valor.zy
error: … should be named 'modules_scope_funcion_de_modulo_valor_m'
$ cd corpus/modules_scope && zymbol check funcion_de_modulo_valor.zy
error: … should be named '_funcion_de_modulo_valor_m'
```

`validate_module_name` (`crates/zymbol-semantic/src/modules.rs`) toma
`file_path.parent().file_name()` sobre la ruta **tal como se escribió**, no sobre
la ruta real. El mismo fichero pide dos nombres distintos, y ninguno puede
satisfacer a los dos. Eso está mal se decida lo que se decida sobre lo de arriba.

### Arreglo, en tres piezas

**1. La ruta se canonicaliza** (`modules.rs`). Eso solo elimina el falso
positivo entero: `Chaturanga/परीक्षा/आकृतिः.zy` cumplía la convención y sólo
fallaba al analizarse desde su propio directorio.

**2. Los motores la exigen.** Hecho **una vez en el CLI** y no en cada cargador:
el tree-walker tiene uno, la VM otro y el navegador un tercero, y una regla
escrita tres veces es como pasó `GLOBAL-001`. `run_file_inner` recorre los
imports transitivamente y pregunta **sólo** por el nombre del módulo — no la
comprobación entera, que emitiría los avisos de estilo de un módulo cada vez que
se ejecute un programa que lo importa.

**3. `zyjs` la exige en su fase estática**, no en su cargador. Levantarla al
cargar da `error/runtime` donde los dos motores Rust dan `error/static`, y un
rechazo que cae en otra categoría es una divergencia aunque las palabras
coincidan. Deriva el directorio del **fichero que importa** más la ruta del
import, que es la única forma que ese motor tiene de saber dónde está el fichero
de verdad — usar el nombre que el resolvedor le da es el mismo defecto de la
pieza 1, una capa más arriba.

Y el fichero que incumplía —`corpus/modules_scope/funcion_de_modulo_valor_m.zy`—
pasa a la forma **desnuda**, que es la que usan sus siete vecinos del mismo
directorio.

### El LSP, de paso

Callaba porque informa por documento y el error estaba en el módulo importado.
Con la convención aplicada en los cuatro sitios, `zyq suite --only lsp` va a
**18 desacuerdos, 0 fuera de la línea base**.

### Qué lo sujeta

[`GLB-005_convencion_de_nombre.zy`](../cases/pin/GLB-005_convencion_de_nombre.zy).

---

## GLB-006 — Hay un tercer resaltador, y nadie lo mira

**Estado:** **corregido 2026-10-05 (paso P2, GLB-006)** — decidido por el autor: el curso carga el resaltador del playground
**Clase:** ninguna de las tres. No discrepan los motores: hay una **superficie
que el CHARTER no declara** y que por tanto ningún gate recorre.
**Encontrado por:** buscar los ficheros de la superficie 4 para construirle una
suite, y encontrar tres en vez de uno.

### Qué se observa

`aprende_zymbol/zymbol-highlight.js`, cuya primera línea dice:

```js
/* Zymbol syntax highlighter — ported directly from web/playground.html */
```

Portado, y desde entonces a la deriva: **223 líneas frente a las 430** del
original. Barrido contra el corpus con el mismo método de CHARTER § 4:

| | `web/src/playground/highlight.js` | `aprende_zymbol/zymbol-highlight.js` |
|---|---:|---:|
| líneas con algo sin marcar | **0** | **1798** |

Lo que deja desnudo son exactamente los defectos que la auditoría del playground
corrigió, más uno propio:

- **773 `#`** — la familia entera del `#`, que es el caso que el CHARTER cita
  como «328 `#` sin marcar en el corpus» para la versión de entonces;
- **653 `.`**;
- y **pares suplentes partidos** (`\ud805`, `\ud835`, …): parte los dígitos
  fuera del BMP por la mitad, así que ninguna de las 31 escrituras astrales que
  el lenguaje soporta se colorea entera.

### Por qué importa más de lo que parece

`aprende_zymbol` es **el curso**: es donde alguien ve Zymbol por primera vez. El
código que peor se colorea de todo el proyecto es el que se enseña primero.

Y el repositorio no tiene gate ninguno, así que esto no se degradó — nunca se
midió.

### Qué habría que decidir

1. **Que el curso cargue el resaltador del playground** en vez de una copia.
   Es un fichero ES-module y el curso usa un script de globales de navegador,
   así que hace falta un envoltorio pequeño; a cambio la copia desaparece y con
   ella la deriva.
2. **Declararlo superficie 6** en `CHARTER.md` § 4 y graduarlo aquí, con su
   propio driver. Sigue habiendo dos implementaciones que mantener, pero al
   menos la divergencia se ve.
3. **Reescribir la copia** al nivel del original. Es lo que ya se hizo una vez,
   y esta ficha existe porque volvió a pasar.

La 1 es la única que quita el problema en lugar de vigilarlo.

### Qué lo sujetaba

**Nada.** El repositorio del curso no estaba en el gate.

### Medido antes de decidir (2026-10-05)

La deriva había crecido: sobre los 675 ficheros del corpus, **2555** líneas con texto sin
marcar (eran 1798) frente a **0** del playground; sobre los 57 ejemplos del propio curso, 450
de 4161 frente a 0. El curso es un repositorio aparte (`zymbol-lang/aprende-zymbol`), un sitio
Docsify que ya carga cuatro scripts de jsdelivr; el resaltador del playground es un módulo ES
que importa del motor las funciones de dígitos, y el sitio publicado sirve los dos con
`access-control-allow-origin: *`. El README del curso prometía *«Resaltado de sintaxis idéntico
al del playground»*.

### Decidido: el curso carga el del playground (opción 1 de tres)

`aprende_zymbol/index.html` importa `highlightCode` de
`https://zymbol-lang.org/src/playground/highlight.js` en un `<script type="module">`, lo deja en
`window.zyHighlightCode` y vuelve a pintar la página al llegar (el módulo puede llegar después
del primer render de Docsify). `zymbol-highlight.js` se borró. `style.css` añade `.t-br` y
`.t-hot` con los colores del playground, claro y oscuro. Las otras opciones eran una copia
generada y vigilada, y declarar una superficie 6 y reescribir la copia.

Medido en Chrome headless sobre el curso servido en local: dos lecciones con código, 35 bloques y
143 líneas, **0** líneas con texto sin marcar; con `zymbol-lang.org` bloqueado, los 22 bloques de
una lección se muestran con su texto y sin color, y no se rompe nada.

### Qué lo sujeta

La suite `course` de ZyQuality (`zyquality/docs/course_highlighter.py`, gate, con
`needs = ["aprende_zymbol"]`, *skipped* si el curso no está clonado): que `index.html` importe
`highlightCode` de la ruta publicada y que esa ruta sea un fichero del repositorio web que lo
exporta; que ningún script del curso defina un resaltador propio; y que el CSS del curso dé estilo
a cada clase `t-*` que el resaltador emite. Probada en rojo: con la copia restaurada y con
`.t-hot` sin estilo.

---

## Sobre la clase 1, que sigue sin aparecer

Ninguna entrada de la clase **1** —los tres coinciden y los tres están mal— se
ha encontrado todavía, y eso no es tranquilizador: sólo la ve un oráculo o un
`expect`. Hoy los ejes con oráculo son `arithmetic` (4 celdas) y `numerals`
(69). La columna `oracled` de `zyddt axis` es el recuento honesto de dónde el
acuerdo **no** es la única prueba, y vale 73 sobre 394.

Dicho de otra forma: de las 394 celdas, 321 están verdes por acuerdo y nada más.
Si alguna esconde un error de los tres, ZyDDT no puede verlo hoy, y ésa es la
lectura correcta de la ausencia en este fichero.


---

## GLB-007 — Un rechazo dentro de un bloque de una línea se lleva por delante la llave que lo cierra

**Estado:** **corregido 2026-09-07**
**Encontrado por:** `chained-index/array-in-loop` y `chained-index/deep-in-loop`
**Motores:** `zytw` y `zyvm` (comparten parser). `zyjs` da un solo error.
**Clase:** la **1** — dos motores contra uno, y el que se sale son los dos.

### Qué se observa

Cualquier rechazo del parser dentro de un bloque escrito en una línea sale
**dos** veces: el rechazo real, y detrás un `expected '}' to close block` que
habla de una llave que sí estaba.

```zymbol
m = [[1,2],[3,4]]
@ i:1..2 { >> m[i][1] ¶ }
```

```
error: chained index does not exist: 'm[…][…]' is not a form of Zymbol
  --> 2:15
error: expected '}' to close block          ← no falta ninguna llave
  --> 3:1
```

### No es del rechazo nuevo — es de `skip_statement`

Se vio con `chained index` porque ese eje es el que lo cruzó con un bucle, pero
el rechazo **preexistente** hace lo mismo, medido el mismo día:

```zymbol
@ i:1..2 { m[i][1] = 7 }     // `indexed assignment` + `expected '}'`
```

La causa está en `zymbol-parser/src/lib.rs`. Un rechazo que ya ha decidido que
la sentencia entera está mal llama a `skip_statement()`, que para **en** el `}`
sin consumirlo — correcto. Después `parse_block` recibe el `Err` y llama a
`skip_statement()` **otra vez** como recuperación, y esa segunda llamada avanza
un token incondicionalmente («a skip that can consume nothing turns recovery
into a loop»). Ese token es la llave.

### La ironía, que es lo que la hace digna de un número

`skip_statement` existe **exactamente** para esto. Su propio comentario lo dice:

> so `a[2] = 99` reported the real refusal … and then `unexpected token:
> Integer(99)`, a second error about the leftovers of the first … A reader
> cannot act on that, and it buries the message that matters.

Arregló la cascada de los restos de la sentencia y abrió otra, un token más
allá, con la llave del bloque. El aviso es la forma del defecto, no su tamaño:
**una recuperación tiene que saber si alguien ya recuperó.**

### Cómo se corrigió, y el intento que hubo que descartar

**Lo primero que probé no valía, y el modo de fallar es la parte útil.** Guardé
en el parser dónde había terminado el último `skip_statement` y no avanzaba si
se le llamaba otra vez en la misma posición sobre un `}`. Cerró la cascada y
abrió un **bucle infinito**: un fichero de `}` sueltos colgaba `zymbol check`
para siempre, porque la posición no distingue «alguien ya saltó» de «el salto
anterior me dejó aquí». Medido contra la línea base — que no cuelga — antes de
descartarlo.

La corrección es más simple y va a la causa: **un rechazo no salta la
sentencia**. Los dos bucles de recuperación —el de `parse_block` y el de nivel
de fichero— ya llaman a `skip_statement` en su rama `Err`, así que hacerlo
también en el rechazo lo ejecutaba dos veces, y el `advance()` incondicional de
la segunda vez se comía la llave. Se retiraron las tres llamadas: las dos de
`variables.rs` y la de `reject_chained_index`.

**Y faltaba una segunda mitad**, que el eje siguió señalando: cuando el rechazo
cae en la CONDICIÓN de un `?`, no hay ningún `parse_block` corriendo que sea
dueño del `{ … }`, así que el salto se paraba en la llave de cierre y la vuelta
siguiente leía una llave suelta como sentencia. Ahora `skip_statement` cuenta
llaves: salta el cuerpo entero, y al cerrarlo consume esa llave y sigue la regla
de línea desde ella —lo que mantiene dentro del salto lo que continúe la
sentencia, como un `?? { … }`—. Un `}` con `depth == 0` es de un bloque que nos
envuelve y se deja intacto, que es lo que evita el bucle del primer intento.

Verificado en las dos formas y en las dos posiciones: `?` y `@`, de una línea y
de varias, con `??` y sin él, más un fichero de llaves sueltas, que sigue
terminando.

---

## GLB-008 — Usar un nombre tras `\` se rechaza en los tres, en momentos distintos y diciendo cosas distintas

**Estado:** **corregido el 2026-09-13.** Los tres rechazan, en ejecución y con la
misma frase. Y el arreglo acabó siendo **el contrario del que esta ficha
proponía** — ver «Lo que la medición cambió»
**Encontrado por:** `lifetime/use-after-destruction`, la primera vez que se preguntó
**Familia:** `AGENTIC.md` G4, que lo tenía anotado como «solo en ejecución» sin saber que zyjs ya lo hacía antes

### Qué se observa

```zymbol
x = "dato"
>> x ¶
\ x
>> x ¶
```

| motor | cuándo | qué dice |
|---|---|---|
| `zytw`, `zyvm` | **en ejecución**, con «dato» ya impreso | `use after destruction: variable 'x' was destroyed after its last use` |
| `zyjs` | **antes de ejecutar** | `undefined variable 'x'` — y su ayuda dice «variables must be defined before use» |

`zymbol check` no dice nada por el lado de Rust.

**Cada motor tiene una mitad distinta bien.** El del navegador rechaza en el
momento correcto —antes de escribir media salida— y el mensaje no menciona que
hubo una destrucción, así que manda al lector a buscar una definición que existe.
Los de Rust nombran exactamente lo que pasó y llegan cuando el programa ya
imprimió.

### Por qué no lo había visto nadie

El corpus tiene dos ficheros que usan `\` —`bug_mm3_destroy_frame_local.zy` y
`gap01_lifetime_end_noop.zy`— y **los dos destruyen un nombre y no vuelven a
tocarlo**. El caso del que trata la regla no lo escribía ninguno, así que
`zyq consensus` nunca lo comparó. Apareció al declarar MEM-8 y escribir su
primera celda.

Es el argumento de la capa de celdas en una línea: la pregunta no estaba
esperando a que alguien tropezara con ella, estaba esperando a que alguien la
hiciera.

### Lo que la medición cambió

La propuesta era llevar la comprobación a `zymbol-semantic`, porque «un motor ya
lo hace antes». Al escribir la celda que faltaba apareció por qué ningún motor
Rust lo hacía:

```zymbol
x = 1
? #0 { \ x }      // la rama NO se ejecuta
>> x ¶            // zytw: 1   ·   zyjs: error
```

**zyjs rechazaba un programa correcto.** Una comprobación estática sin análisis
de flujo no puede distinguir una destrucción que **ocurrió** de una que sólo está
**escrita**, así que la respuesta en ejecución no es la tardía: es la única
correcta. La propuesta iba al revés y habría convertido el falso positivo de un
motor en el comportamiento de los tres.

Es `lifetime/destroy-in-a-branch-not-taken`, y se escribió después de que el
arreglo propuesto empezara a parecer obvio.

### Qué se arregló, y dónde

**El navegador** — el `Checker` borraba el nombre del marco al ver `\`, así que
cualquier uso posterior era `undefined variable`, mirara o no el flujo. Ya no lo
borra. La comprobación vive donde los motores Rust la tienen: en ejecución, en
`Env`, que sabe lo que de verdad pasó. Y `Env` recuerda ahora **qué** nombre se
destruyó, para poder decirlo — antes contestaba `'x' is undefined — did you mean
'x°'`, que manda a buscar una definición que estaba ahí y sugiere un mecanismo de
ámbito de bucle que no tiene nada que ver.

**La VM** — y aquí había un tercer defecto que esta ficha no vio, porque la
primera medición miró sólo la primera línea de la salida: **`\` no hacía nada**
sobre una variable de archivo. El compilador quitaba la ligadura del registro,
pero una variable de archivo vive también en `global_vars`, así que la siguiente
lectura la encontraba allí y `>> x` volvía a imprimir el valor. Instrucción nueva
`DestroyGlobal(gvar, nombre)`: termina la ranura y guarda el nombre para el
mensaje; `StoreGlobal` la revive, porque `\` acaba una vida y no quema el nombre.

### Lo que queda

En la VM, destruir un **local de función** da todavía `'y' is undefined — did you
mean 'y°'` en vez de la frase de destrucción. El mecanismo de arriba no llega
ahí: un registro no lleva nombre en ejecución. Es el mismo defecto de redacción
que se acaba de cerrar para el archivo, en el otro sitio.

### Qué lo sujeta

El eje `lifetime` entero, **5 de 5 en verde**: el uso tras destruir, la rama que
no se ejecuta, que reasignar revive el nombre, que destruir lo terminado sea lo
corriente y que una función pueda destruir su propio local.

---

## GLB-009 — El estado de un módulo sale al exterior en la VM y en el navegador

**Estado:** **cerrado en lo que importa el 2026-09-13** — el estado ya no sale en
ningún motor. Queda abierta la mitad de menor peso: **cuándo** se detecta
**Encontrado por:** `modularity/module-state-is-not-exportable`, la primera celda que preguntó por MEM-4
**Gravedad:** **alta.** Es el cerrojo que impide que el estado de módulo sea una variable global, y **la VM es el futuro motor por defecto**

### Qué se observa

```zymbol
// m/exporta_var.zy
# exporta_var {
    #> { n, sube }      // `n` es una VARIABLE, no una constante
    n = 0
    sube() { n = n + 1 }
}
```

```zymbol
<# ./m/exporta_var => E
>> E.n ¶
```

| | |
|---|---|
| `zymbol check` | `error: E005: Item 'n' not found in module` ✔ |
| `zytw` | `Runtime error: Module 'E' has no constant 'n'` ✔ |
| `zyvm` | **imprime `0`** ✘ |
| `zyjs` | **imprime `0`** ✘ |

### Por qué importa

`MEM-4` dice que las variables de un módulo las escriben y leen **sus propias
funciones, y sólo ellas**. Lo que hace que eso sea un entorno cerrado en vez de
una variable global es precisamente que una variable no se pueda exportar. En dos
de los tres motores ese cerrojo no existe en ejecución: basta declararla en el
`#>` y el estado queda legible desde fuera.

### Cómo se coló

Está anotado porque es el método lo que falló, no la atención. El 2026-09-12
verifiqué MEM-4 y escribí *«holds, and the fence is enforced: `#> { n }` where
`n` is a variable is E005»*. Lo comprobé **con `zymbol check`** y no ejecutando.
Es literalmente el error que `DM-05` cometió —comprobar el diagnóstico en vez de
la consecuencia— y que está escrito en
`zymbol-design/HOW_TO_CHANGE_ZYMBOL.md` § 2 como la salida número 3.

Un aviso estático que dos motores no respetan en ejecución no es un cerrojo: es
un aviso.

### Arreglo propuesto

Que la construcción de la tabla de exportación rechace una ligadura mutable en
el mismo sitio donde ya lo hace el análisis estático, en la VM y en `zyjs`. La
pregunta previa —¿debe `E.n` ser error, o debe `#>` rechazar la declaración?— la
responde el análisis de Rust: rechaza la **declaración**, en el módulo, que es
donde está el defecto.

**Es propuesta, no decisión.**

### Qué se arregló, y dónde

**La VM** — `crates/zymbol-compiler/src/lib.rs`. Al construir la tabla de
exportación aceptaba `Statement::Assignment` además de `ConstDecl` como origen
de una constante exportada, así que `#> { n }` con `n = 0` exportaba el valor
inicial de la variable como si fuera constante. Quitado el brazo. Y un segundo
arreglo de camino: un alias conocido con un campo desconocido caía a compilar
`E` como expresión y contestaba `undefined variable 'E'`, que manda al lector a
buscar una definición que está delante. Ahora dice lo que dice el tree-walker,
con la lista de lo que el módulo sí tiene.

**El navegador** — `web/src/zymbol/zymbol.js`. La tabla de exportación entregaba
lo que el nombre tuviera, fuera lo que fuera. Ahora sale una constante o una
función, y nada más. Su mensaje para `E.n` decía «does not export **function**»,
que nombraba lo que no era: `.` lee una constante, y ahí es donde acaba quien
intenta alcanzar el estado de un módulo desde fuera.

### Lo que queda

Los tres motores rechazan y **dicen exactamente la misma frase**. Lo que aún
diverge es el momento: `zyvm` lo detecta al **compilar**, `zytw` y `zyjs` al
**ejecutar**. Es la misma familia que `GLB-008` — un motor llega antes que los
otros a la misma conclusión — y cerrarla es mover la comprobación al análisis
previo, que es donde `zymbol check` ya la tiene (`E005`).

### Qué lo sujeta

`modularity/module-state-is-not-exportable`: pasó de **WRONG** —un motor aceptaba
el programa— a **DIVERGE** por el momento. La diferencia entre esos dos
veredictos es exactamente lo que se arregló. A su lado
`modularity/module-functions-own-the-state`, verde, sujeta la mitad legítima: el
estado persiste entre llamadas y lo llevan las funciones del módulo.

---

## GLB-010 — En la VM, un `:!` tipado que no coincide hace desaparecer el error

**Estado:** **corregido 2026-09-14** — pila de manejadores, errores pendientes y salidas por salto en la VM; el clasificador de kind compartido por los tres motores
**Encontrado por:** `runtime-errors/type-is-catchable`, la primera celda que preguntó por `##Type`
**Gravedad:** **alta.** Es la forma más cara que puede tomar un fallo: sin salida, sin código de salida, sin rastro — y **`zyvm` es el futuro motor por defecto**

### Qué se observa

```zymbol
!? {
    >> (1 / 0) ¶
} :! ##Index {          // no coincide: esto es un ##Div
    >> "index" ¶
}
>> "sigue" ¶
```

| motor | |
|---|---|
| `zytw` | `Runtime error: division by zero` — el error no fue atendido y sale |
| `zyvm` | **imprime `sigue`** |

Un `:!` tipado **filtra**; un error que no pasa el filtro no ha sido atendido y
tiene que salir del `!?` exactamente como si no se hubiera escrito ningún catch.
En la VM desaparece, y el programa continúa con el estado que dejó el fallo.

Se comprobó en las dos direcciones —un `##Div` contra `:! ##Index` y un
`##Index` contra `:! ##Div`— porque una sola dirección la cumpliría un motor que
sencillamente no case nunca.

### Y una segunda mitad, que es la que lo destapó

```zymbol
<# std/math => m
!? { >> m::sqrt("a") ¶ } :! { >> (_err#?)[1] ¶ }
```

| motor | kind |
|---|---|
| `zytw` | `##Type` |
| `zyvm` | **`##_`** |

La VM no lleva el tipo de un error nativo, así que `:! ##Type` no podía casar
nunca — y al no casar, por el defecto de arriba, el error se perdía. Los dos
juntos convierten un `!? … :! ##Type` en un tragaerrores silencioso.

`zyjs` tiene el tercer comportamiento: no captura por tipo y deja salir el error,
que es incorrecto de otra manera pero al menos es ruidoso.

### No era un caso: era el mecanismo

Siguiendo el defecto aparecieron **veintitrés** programas más en los que la VM
no hace lo que hacen los otros dos motores, y todos tienen la misma forma: un
error que viaja por un `!?` y llega a un sitio que no es el suyo. Están
declarados en `axes/error-flow.toml` (25 celdas) y las agrupo por lo que falla:

| la VM… | ejemplo |
|---|---|
| **no anida**: un `!?` interior que ya terminó sigue armado | `!? { !? {…} :! {…}  >> 10/0 } :! ##Div {…}` entra en el catch **interior** |
| **no relanza**: un filtro que no coincide, un `:>` sin catch | `!? { >> 10/0 } :> { >> "f" }` imprime `f` y **sigue** |
| **no respeta al de fuera**: un error dentro de `:!` o `:>` no llega al `!?` exterior | aborta el programa aunque haya un `:! ##Index` esperándolo |
| **no desarma al salir por un salto** | `@ { !? { @! } :! {…} }` y después del bucle cualquier error entra en ese catch — con `@ {}` es un **bucle infinito** |
| **no ejecuta `:>` al salir por `@!`/`@>`** | `@ { !? { @! } :> { >> "f" } }` no imprime `f` |
| **confunde el `<~` de una lambda con el de su `!?`** | una lambda escrita dentro de un `!?` con `:>` ejecuta ese `:>` al retornar; una escrita dentro de `:>` no retorna |
| **mete el `:>` alcanzado por `<~` dentro de su propio `:!`** | `!? { <~ 1 } :! {…} :> { >> 10/0 }` lo captura su propio catch |
| **no ve un `!?` dentro de una función de `$>`** | ni el de dentro de la lambda ni el de fuera del `$>` — ver `ZYVM-004` |

El tree-walker y `zyjs` coinciden en 23 de las 25. Las otras dos no son de la
VM y tienen ficha propia: en una se equivoca `zyjs` —un `@>` dentro de `@ N`
termina el programa, `ZYJS-017`— y en la otra el tree-walker, que se salta el
`:>` cuando el `:!` falla, contra Python y contra `REFERENCE.md` («`:>` always
executes»): `ZYTW-002`.

### Causa

Tres, y la tercera es la que las junta:

1. **Un solo manejador por marco.** `FrameInfo` tiene un `catch_ip` y un
   `try_depth`. `TryBegin` sobrescribe el `catch_ip` sin guardar el de fuera, y
   `TryEnd` sólo lo borra cuando la profundidad llega a cero. Al entrar en el
   catch, `raise!` pone la profundidad a **cero** —la de todos los `!?` del
   marco, no la de uno—.
2. **Ninguna noción de «error pendiente».** El compilador
   (`compile_try`, `zymbol-compiler/src/lib.rs`) cae al final del despacho tipado
   cuando no coincide nada, y un `:>` sin catch usa la etiqueta del `:>` como
   destino del error: se ejecuta la limpieza y **no queda nada que relanzar**.
3. **Los saltos no saben que cruzan un `!?`.** `@!`, `@>` y `<~` emiten un
   `Jump` o un `Return` sin desarmar el manejador ni ejecutar el `:>`. El único
   rastro de esto era `pending_finally`, que vive en el `Compiler` y no en el
   contexto de la función, así que **se hereda dentro de una lambda**.

La mitad del kind es independiente: la VM clasifica por variante de `VmError`,
y un error nativo llega como `Generic` con un mensaje; el tree-walker lo
clasifica por el texto. Mismo mensaje, dos clasificaciones.

### Arreglo

1. **Pila de manejadores**, sin asignaciones en el camino sin error: `TryBegin`
   guarda el manejador de fuera en un registro que el compilador reserva, y lo
   restauran `TryEnd` y la entrada al catch.
2. **Errores pendientes por marco**, etiquetados por el `!?` que los recibió:
   la entrada al catch guarda el error; una cláusula que coincide lo **consume**;
   al final de `:>` —o de la cadena de cláusulas si no hay `:>`— una instrucción
   lo **relanza** si sigue ahí, restaurando la posición donde nació.
3. **El compilador lleva la pila de `!?` en el contexto de la función**, y cada
   `@!`, `@>` y `<~` que la cruza desarma, ejecuta el `:>` que le toca o relanza
   el error que ese `:>` llevaba.
4. **Un solo clasificador de kind por texto**, usado por los dos motores Rust
   para los errores que no traen variante propia, y portado a `zyjs`.

### Verificación

`error-flow` 28/28 (21 contra Python), `runtime-errors` 8/8, `callable-body`
84/84; `zyq consensus` 660 de acuerdo y 0 divergiendo; `cargo test` 1038 sin
fallos. Los benchmarks de la VM, medidos antes y después en la misma máquina,
entre −9 % y +3 %.

Tres cosas salieron al arreglarlo y tienen celda: `$!!` también se saltaba el
`:>` (`propagate-runs-finally`); un fin de entrada dentro de `!?` no se capturaba,
porque `raise!` estaba dentro del bucle de lectura y su `continue` continuaba
ESE bucle (`input-eof-is-catchable`); y la llamada de cola dentro de `!?` se
suprime ahora siempre (`tail-call-inside-try-is-caught`).

### Qué lo sujeta

`axes/error-flow.toml` (28 celdas; las 23 con oráculo en Python salvo las que
dicen por qué no lo llevan) y las cuatro de `runtime-errors`:
`unmatched-catch-propagates-div`, `unmatched-catch-propagates-index`,
`a-native-type-error-knows-its-kind` y `type-is-catchable`.

---

## GLB-011 — Los operadores `$` con un operando del tipo equivocado: el TW rechaza, la VM y `zyjs` a veces contestan, y los tres dan kinds distintos

**Estado:** **corregido 2026-09-22 (paso G1).** La parte «colecciones tolerantes» quedó **derogada** el 2026-09-20: son ESTRICTAS ([[GLB-046]]), y el paso 4.3 lo implementó en la VM y en `zyjs`. Lo que faltaba —las celdas `-met` cuyo TW contestaba `##_`— se cerró anotando los 22 sitios que quedaban en el tree-walker
**Encontrado por:** `axes/runtime-collection-ops.toml`, paso C3 del plan de cobertura de diagnósticos, 2026-09-14
**Gravedad:** media-alta: el mismo programa falla en un motor y contesta un valor en otro

### Qué se observa

50 diagnósticos de ejecución de los operadores `$`, provocados cada uno con el
operando equivocado entrando por un parámetro (así no los para el analizador).
El tree-walker da error en los 50. Los otros dos no siempre:

**A. La VM contesta en 11**, donde el TW da error. Ejemplos: `"ab"$+ 5` → `ab5`;
`5 $++ "a"` → `5a`; `[1, 2, 3]$-[3..1]` → `[1, 2, 3]`; `[1, 2]$[1..9]` → `[1, 2]`;
`"aa"$~~["a":"b":-1]` → `bb`; `"ab"$? 5` → `#0`.

**B. `zyjs` contesta en 30.** Además de los de la VM: índices fuera de rango de
`$+[i]` que insertan igualmente, `$*` con cuenta no entera o negativa,
`$~~`/`$/`/`$??` con patrón o delimitador que no es cadena, `$-[..]` con
límites que no son enteros.

**C. El kind con que se captura no coincide.** De los 50 `-met`, sólo 2 dan el
mismo kind en los tres. El reparto más común: TW `##_`, VM `##Type` (27 casos).
El TW clasifica por palabras del mensaje (`zymbol_common::errkind`) y estos
mensajes no dicen «type»; la VM los lanza como `VmError::TypeError`.

**D. Texto distinto entre TW y VM en 37** de los que fallan en los dos.

### Qué hay que decidir

1. ¿Estas operaciones con un tipo equivocado **son error** (lo que hace el TW)
   o tienen significado (`"ab"$+ 5` → `ab5`, lo que hacen VM y `zyjs`)?
2. ¿De qué **familia** es un operando de tipo equivocado en una operación `$`:
   `##Type` (VM) o `##_` (TW)?

Sin esas dos respuestas, arreglar sería elegir por el autor.

### Decidido — 2026-09-15

1. **Familia (D1):** un operando del **tipo** equivocado es `##Type`, en los
   tres motores. El TW deja de clasificar estos casos por las palabras del
   mensaje.
2. **¿Error o significado? (D2):** las colecciones son **tolerantes**. En
   palabras del autor:

   > «Creo que las colecciones deben de ser mas flexibles, si a cada borde nos da
   > un error seran inutilizables en el tiempo ya que son sistemas dinamicos, que
   > creceran y seatortaran con el paso de las repeticiones y si son tan
   > extrictos no tendran sentido para muchas casuisticas. Asi que me parece
   > correcto que se deban controlar por validas estos retornos realizando los
   > cambios de tipos y permitiendo las tolerancias del espacio acotado a los
   > valores que tengamos. asi como permitir busquedas de valores en texto.»

   Es un **principio, no todavía una tabla.** Antes de tocar un motor se
   escribe, forma por forma, qué devuelve cada una de las 50 (conversión de
   tipo, recorte al espacio acotado, búsqueda en texto, o error donde ninguna
   tolerancia tiene sentido, por ejemplo donde chocaría con `COL-3`), y el autor
   la valida. Las celdas `expect = "error"` de este eje cambian su verde con esa
   tabla, no antes. Y `LLM.md` § 9 («type/arity mistakes raise») deja de ser
   cierto para estas formas: se corrige cuando la tabla esté validada.

### Corregido — 2026-09-22 (paso G1)

El paso 4.3 hizo estrictos a la VM y a `zyjs`, y al hacerlo **convirtió celdas
de comportamiento en celdas de familia**: 22 de este eje y 1 de `runtime-index-nav`
pasaron a diferir sólo en el kind, porque su sitio en el tree-walker seguía
construyendo `RuntimeError::Generic` y el clasificador por palabras
(`zymbol_common::errkind`) no encontraba «type» en el mensaje, así que contestaba
`##_`.

**Qué se midió antes de tocar.** Las 23 celdas `-met`, corriendo el programa
generado en los tres motores: el TW contestaba `##_` en las 23, y la VM y `zyjs`
coincidían entre sí en las 23 — `##Type` en 17, `##Index` en 6. Los 6 `##Index`
son todos «el tipo es Int y el valor no vale» (`-1`, `0`, `start > end`), que es
lo que D1 manda. Después, cada texto se buscó en el crate del tree-walker: **23
textos, 23 sitios, ninguno duplicado** — 17 en `collection_ops.rs`, 6 en
`string_ops.rs`, todos de la forma `RuntimeError::Generic { message, span: op.span }`,
ninguno con la forma abreviada de campo.

**Qué se cambió.** Esos 23 sitios pasan a `RuntimeError::kinded(kind, message, span)`,
que **envuelve** el error en vez de añadirle un campo: el texto impreso no cambia,
y por eso `zyq consensus`, `zyq expect` y el inventario de mensajes no ven nada.

**Resultado.** 23 celdas en verde, ninguna roja nueva; la matriz completa pasó de
**76 a 53 ids rojos**. `runtime-collection-ops` de 75 a 97 de acuerdo,
`runtime-index-nav` de 38 a 39.

### Qué lo sujeta

`axes/runtime-collection-ops.toml`: 50 celdas `expect = "error"` y 50 `-met`.
97 de 103 verdes; las 6 rojas que quedan son de texto o de comportamiento
(`cannot-index-into-during-deep-update` y su `-met`,
`named-tuple-update-index-must-be-an`, `tuple-update-index-must-be-an-integer`,
y dos `WORDING`), y son del grupo D del plan.

---

## GLB-012 — Índices y navegación con un valor inválido: `zyjs` contesta donde los Rust fallan, y el kind se reparte entre `##_`, `##Index` y `##Type`

**Estado:** **cerrado el 2026-09-22 (pasos G1 y G2).** Decidido el 2026-09-15 (tipo `##Type`, valor `##Index`; el rango invertido selecciona en orden descendente, D3). La familia se cerró en G1 anotando el sitio del tree-walker; D3 se completó en G2, llevando a la navegación la inversión que el paso 4.4 sólo había construido para el corte
**Encontrado por:** `axes/runtime-index-nav.toml`, paso C4 del plan de cobertura de diagnósticos, 2026-09-14
**Familia:** `GLB-011` (la misma pregunta de kind, en otra familia de operaciones)

### Qué se observa

22 diagnósticos de indexación, navegación y direccionamiento de diccionario,
provocados con el valor inválido entrando por un parámetro.

**A. `zyjs` no da error en 8** donde los dos Rust fallan: `$-[9]` sobre array,
cadena y tupla devuelve el valor intacto; `v[1>"a"]` sobre un array devuelve
vacío; `[1, 2][1.5]` devuelve vacío; `#(a: 1)$? 5` responde `#0`; un rango de
navegación invertido `v[1>3..1]` y uno con límite decimal devuelven `[]`.

**B. La VM no da error en 1**: `v[1>3..1]` → `[]`, donde el TW rechaza el
rango invertido.

**C. El kind no coincide en 11.** El TW dice `##Index` para «cannot index» e
«index must be an integer», y la VM `##Type` para los mismos; «a navigation step
is a position (Int) or a key» es `##_` en el TW y `##Type` en la VM; «range
indices in nav path must be positive» es `##_` en el TW y `##Index` en los otros
dos.

### Qué hay que decidir

Lo mismo que en `GLB-011`: la familia de un valor del **tipo** equivocado
usado como índice o paso — `##Type` o `##Index`. Y si un rango de navegación
invertido es error (TW) o vacío (VM, `zyjs`).

### Decidido — 2026-09-15

1. **Familia (D1):** la da **qué** está mal, no **dónde** aparece. Un índice o
   paso del tipo equivocado (`[1, 2][1.5]`, `v[1>"a"]`, indexar un Int, «a
   navigation step is a position (Int) or a key») es `##Type`. Un valor
   inválido del tipo correcto (una posición 0, negativa o fuera de límites,
   «range indices in nav path must be positive») es `##Index`.
2. **Rango invertido (D3): ni error ni vacío, sino selección descendente.** Es
   una forma **nueva**, que hoy no implementa ningún motor:
   - `[10, 20, 30, 40]$[3..1]` → `[30, 20, 10]`, y `v[1>3..1]` invierte igual,
     dando un array. El ejemplo del autor: `"hola mundo"$[-1..1]` →
     `odnum aloh`.
   - **Construye**: el slice sigue en la mitad «Consulta» de `COLLECTIONS.md`
     § 1, y `COL-1` no cambia. Guardar el resultado es `valor = valor$[-1..1]`.
   - **Borde:** sólo invierte un inicio que está **dentro** de los límites. Un
     inicio más allá del final da vacío, así que el modismo «el resto»
     `s$[p+1..-1]` sigue dando `""` cuando `p` es la última posición
     (`corpus/gaps/gap001_slice_arith_bounds.zy`).

Medido al preguntar: `$[3..1]` tiene el mismo reparto que `v[1>3..1]`. El TW
dice `slice start (2) cannot be greater than end (1)`, un texto que filtra el
índice interno que empieza en 0, y la VM y `zyjs` dan `[]`. `valor[-1..1]` falla
hoy de tres maneras: el TW dice `range indices in nav path must be positive
integers`, la VM `index 0 is invalid` y `zyjs` `Expected RBRACKET, got '..'`.
`$-[9]` y `#(a: 1)$? 5` de la parte A son operaciones `$`, así que entran en la
tabla de tolerancias de `GLB-011`.

### Corregido la familia — 2026-09-22 (paso G1)

De este eje quedaba **una** celda `-met` contestando `##_` en el tree-walker:
`a-dictionary-is-asked-about-a-key-met` (`#(a: 1)$? 5`). Su sitio,
`collection_ops.rs:284`, pasó a `RuntimeError::kinded("Type", …)` — el tipo es el
que está mal, D1 punto 1 — y la celda cerró. El método y la medida completa están
en [[GLB-011]], que es donde se anotaron los 23 sitios de una vez.

### Corregido el punto 2 (D3) — 2026-09-22 (paso G2)

El paso 4.4 construyó D3 para el **corte** y dejó fuera la **navegación**. Medido
al empezar G2: ningún motor hacía lo que D3 dice — el TW refusaba `v[1>3..1]` y
la VM y `zyjs` contestaban `[]`. El autor confirmó D3 tal como está escrita, así
que la inversión se llevó a los tres:

| | `zytw` | `zyvm` | `zyjs` |
|---|---|---|---|
| **antes** | error `invalid nav range 3..1 …` | `[]` | `[]` |
| **ahora** | `[30, 20, 10]` | `[30, 20, 10]` | `[30, 20, 10]` |

Cada motor por su camino: el tree-walker construye la lista de posiciones y la
recorre; el compilador de la VM cambió el incremento fijo del bucle por un
**paso** de +1 o −1 decidido en ejecución, y sale cuando `(i − fin) × paso > 0`,
una sola prueba que lee las dos direcciones porque el paso lleva el signo;
`zyjs` hace lo mismo en `evalNavPath`. Ninguno necesitó una instrucción nueva,
que era lo que [[GLB-048]] temía.

Comprobado además que coinciden en lo anidado y en las demás colecciones:
`m[3..1>3..1]`, `m[3..1>1..3]`, la tupla y la cadena dan lo mismo en los tres.

**Los bordes se leen como en el corte, no aparte.** Una posición fuera de la
colección se sigue refusando (`v[1>9..1]` da fuera de límites en los tres, igual
que `a$[9..1]`), y un límite 0 sigue siendo error. Lo que cambió del mensaje es
que perdió su segunda mitad: era `invalid nav range {}..{} — indices are 1-based
and start must be ≤ end`, y «start must be ≤ end» dejó de ser verdad. Ahora dice
`invalid nav range {}..{} — indices are 1-based`. La línea base de mensajes se
editó a mano, cerrando el viejo y abriendo el nuevo en su sitio.

### Corregido en `zyjs` lo que no es `$` — 2026-09-15 (paso 2.9)

`navGetAt` recibía el valor JavaScript ya sin tipo, y `v[0.5]` o `v["a" - 1]` eran
`undefined`, que se imprimía como una línea vacía. Ahora el tipo se mira donde aún
se tiene, con los textos del TW:
- índice simple: `index must be an integer, got Float`;
- paso de ruta: `a navigation step is a position (Int) or a dictionary key
  (String), got Float`;
- clave sobre algo que no es diccionario: `a String navigation step addresses a
  dictionary key, and this is ##[]`, con el nombre de tipo antiguo del TW
  (`twTypeName`), que el paso 3.5 unificará;
- límite de rango: `navigation index must be an integer, got Float`.

`runtime-index-nav` pasa de 8 `WRONG` a 5. Las que quedan son `$-[9]` sobre array,
cadena y tupla, y `$?` con una clave Int (tabla de `GLB-011`), y el rango invertido
(D3, paso 4.4).

### Qué lo sujeta

`axes/runtime-index-nav.toml`: 22 celdas `expect = "error"` y 22 `-met`. 18
verdes, 26 rojas.

---

## GLB-013 — Conversiones y formatos con un valor inválido: `zyjs` inventa un número, y el kind vuelve a ser `##_` contra `##Type`

**Estado:** **cerrado** — A corregido en `zyjs` el 2026-09-15 (paso 2.8); el kind de B, `##Type`, con el paso 4.1. Verificado el 2026-10-02: `###` sobre una cadena y `#.2||` sobre un Bool se capturan con `:! ##Type` en los tres motores. Hasta esa fecha esta línea seguía diciendo «abierto»
**Encontrado por:** `axes/runtime-format-convert.toml`, paso C5 del plan de cobertura de diagnósticos, 2026-09-14

### Qué se observa

13 programas (14 diagnósticos: `0x|"zz"|` da uno por motor Rust).

**A. `zyjs` no da error en 6** y contesta un valor que nadie calculó:
`0x|1.5|` → `0x0001`; `0x|"zz"|` → `0x0000`; `0x|"D800"|` (un sustituto, no un
carácter) → `0x0000`; `#,|"x"|` → `0`; `#.2|#1|` → `0`; `#!2|#1|` → `0`.

**B. El kind no coincide en 8:** `###`, `##!`, `0x||` con un Float, `#.n||` con
una cuenta decimal inválida, `#,||`, `#.2||` y `#!2||` con un Bool — el TW dice
`##_`, la VM `##Type`.

Donde los tres coinciden: `### 1.0e300` es `##Range` y `0x|"zz"|` es `##Parse`.

### Qué hay que decidir

La familia de un valor del tipo equivocado — la pregunta de `GLB-011`. Lo de
`zyjs` no tiene decisión pendiente: los dos Rust fallan, y un `0` inventado es la
respuesta que ningún motor debería dar.

### Decidido — 2026-09-15

**Familia (D1):** los 8 de la parte B son `##Type` en los tres motores.

### Corregido A en `zyjs` — 2026-09-15 (paso 2.8)

La medición destapó más de lo que decía la ficha: **`0x|"41"|` significaba otra
cosa en `zyjs`**. Los dos Rust leen la cadena como un código escrito en la base del
operador y devuelven el carácter (`A`); `zyjs` la leía como un número decimal e
imprimía su hexadecimal (`0x0029`), y convertía en 0 lo que no podía leer. Ahora
sigue `data_ops.rs`: quita los prefijos, lee los dígitos en su base
(`failed to parse 'zz' as hexadecimal number`, que es `##Parse`), rechaza un valor
fuera de rango (`character code must be in range 0..0x10FFFF, got 1114112`, el
caso F de `GLB-014`) y un sustituto (`invalid Unicode character code: 55296`), y
rechaza un Float o un Bool con el texto del TW. En los formatos, una cadena que no
es un número o un Bool son error con las palabras de cada operador del TW (`format
expressions only work with numbers`, `cannot convert string 'x' to number for
rounding`, `round/truncate expressions only work with numbers or numeric
strings`). La cadena numérica queda como está, porque el TW y la VM no coinciden
(`GLB-029`). `runtime-format-convert` pasa de 6 `WRONG` a 0. Ningún documento ni
ejemplo usaba `0x|"…"|`.

### Qué lo sujeta

`axes/runtime-format-convert.toml`: 13 pares. 7 verdes, 19 rojas.

---

## GLB-014 — Rangos, pasos y `@~` con valores inválidos: la VM entra en bucle infinito con paso 0, y el bucle que desestructura un rango sólo existe en el TW

**Estado:** **cerrado** — A, B, E, F y H corregidos el 2026-09-15 (pasos 1.3, 1.4, 2.7 y 2.8); C y D (D4) y G (D1) implementados con F4/F5. Verificado el 2026-10-02: `@ (a, b):1..v` y `x = v..3` son error estático en los tres motores con el mismo texto, y `@~ "x"` se captura con `:! ##Type` en los tres. Hasta esa fecha esta línea seguía diciendo «abierto»
**Encontrado por:** `axes/runtime-loops-ranges.toml`, paso C6 del plan de cobertura de diagnósticos, 2026-09-14
**Gravedad:** alta por la parte A: un bucle infinito donde los otros dos motores fallan

### Qué se observa

**A. La VM entra en bucle infinito con paso 0.** `@ i:1..9:v` con `v = 0`
imprime `1` sin fin; el TW y `zyjs` dan error. En ZyDDT la celda
`step-must-be-positive-got-met` queda sin veredicto por timeout (30 s por
corrida, dos veces).

**B. La VM acepta límites y pasos decimales:** `@ i:1.5..3` imprime `1.5 2.5`;
`@ i:1..9:1.5` imprime `1 2.5`. `zyjs` los trunca: `1 2`. El TW da error. Medido el 2026-09-15: con un paso
decimal `0.0` o negativo (`-2.5`) la VM **tampoco termina**; eso se cierra con B,
porque depende de qué se haga con un paso decimal.

**C. El bucle que desestructura un rango sólo existe en el tree-walker.**
`@ (a, b):1..v { }`: la VM responde `unsupported construct: range outside loop`
al compilar y `zyjs` `Expected LBRACE, got '..'` al parsear.

**D. Un rango suelto (`v..3` fuera de un bucle)** falla en tres momentos: en
ejecución en el TW, al compilar en la VM, al parsear en `zyjs`. Misma familia
que `GLB-008`: un rechazo que debería ser uno solo y estático.

**E. `zyjs` no valida `@~`:** `@~ "x"` y `@~ -1` no dan error, y además avisa
`unused variable 'v'` porque el analizador no cuenta el operando de `@~` como
uso (familia `ZYJS-018`).

**F. `zyjs` no valida los códigos de carácter:** `0x|"110000"|` → `0x1ADB0`
donde los dos Rust fallan. **Y un patrón de rango de `??` sobre una cadena** da
`b` en `zyjs` (cae al comodín) donde los Rust fallan.

**G. Kinds y textos:** TW `##_` contra VM `##Type` en `@~`, iteración y patrón de
rango; textos distintos en `@~ -1` (`duration` / `ms`) y en paso 0.

**H. `zyjs` acepta un paso negativo** (medido el 2026-09-15, paso 1.3). `@ i:1..3:v`
con `v = -1` imprime `1 2 3`, y con `-2.5` imprime `1`; los dos Rust rechazan
(`step must be positive, got -1`) y `LLM.md` dice *«a negative step is a runtime
error»*. Con 0 rechaza, pero con otra frase: `Loop step cannot be zero`. Celda
nueva `runtime-loops-ranges/step-must-be-positive-got-negative`, roja por `zyjs`.

### Qué hay que decidir

C y D sí: si `@ (a, b):rango` es forma del lenguaje (sólo la ejecuta el TW) y
dónde se rechaza un rango suelto. A, B, E y F no necesitan decisión: los dos Rust
—o el TW— rechazan.

### Decidido — 2026-09-15

1. **C y D (D4): error estático, los dos**, en el analizador, en los tres
   motores y con el mismo texto, de modo que `zymbol check` lo ve. Un patrón en
   un bucle sobre un rango y un rango fuera de un bucle, slice, navegación o
   patrón son sintácticos, así que el rechazo no depende del flujo y no tiene el
   falso positivo de `GLB-008`.

   La medición del 2026-09-15 corrige la parte C: el TW **tampoco** ejecuta
   `@ (a, b):1..v`. Lo parsea y falla en el primer elemento con
   `tuple pattern '( … )' requires a tuple, got ###`. Ningún patrón desestructura
   un Int, así que esa forma nunca puede salir bien en ningún motor.
2. **G (D1):** los kinds de `@~`, de la iteración y del patrón de rango con un
   valor del tipo equivocado son `##Type`.

### Corregido A en la VM — 2026-09-15

`compile_range_loop` copiaba el paso a su registro y sumaba su magnitud en la
dirección del rango sin mirarlo. Con 0 no avanzaba nunca, y con un paso
**negativo** —también escrito como literal, `@ i:1..3:-1`, algo que la ficha no
había medido— se alejaba del final para siempre. Instrucción nueva
`LoopStepCheck(reg)`: si el paso es un Int menor o igual que 0, lanza
`step must be positive, got {n}`, el texto y el kind (`##_`) del TW. No se emite
cuando el paso es un literal entero positivo. La celda base pasa de «sin
veredicto» a `WORDING` (sólo difiere la frase de `zyjs`) y la `-met` a `AGREE`.
`zyq consensus` sigue en 660 de acuerdo y 0 divergiendo.

### Corregido en `zyjs` — 2026-09-15 (paso 2.7)

- **Bucle de rango:** `zyjs` tomaba `.v` de cualquier valor y daba la vuelta en
  silencio a un paso negativo. Ahora sigue las comprobaciones y el orden del TW:
  `step must be an integer, got Float`, `step must be positive, got -1` (también
  con 0, que antes decía `Loop step cannot be zero`) y `range bounds must be
  integers, got Float and Int`. La magnitud del paso va en la dirección del rango.
- **`@~`:** `@~ requires integer milliseconds, got ##"` y `@~ requires non-negative
  duration, got -1`, como el TW; el checker cuenta el operando como uso y deja de
  avisar `unused variable 'v'`.
- **Patrón de rango:** Ints contra Int y Chars contra Char, o `range pattern type
  mismatch`; una cadena caía al comodín.
- **Iteración:** el texto del TW, `can only iterate over ranges, arrays, strings,
  tuples and dictionaries, got Bool`.

Los textos siguen la plantilla del TW con el nombre del tipo, que es lo que dejará
el paso 3.5 y lo que casa con el inventario. `runtime-loops-ranges` pasa de 11
`WRONG` a 4: la del código de carácter (paso 2.8) y las tres de desestructurar un
rango (D4, F5). Las `WORDING` y las `-met` que quedan son la diferencia de texto y
de kind entre el TW y la VM (pasos 3.5 y 4.1). Ningún programa del workspace usa
pasos negativos ni decimales.

### Decidido B y corregido en la VM — 2026-09-15

**Decisión del autor:** un límite o un paso decimal es **error `##Type`**. Un
bucle no es una colección, así que la tolerancia de `GLB-011` no lo alcanza, y
`zyjs` deja de truncar.

`LoopStepCheck` rechaza también un paso que no es Int, y la instrucción nueva
`LoopBoundsCheck(inicio, fin)` rechaza unos límites que no son los dos Int. Se
comprueba en el orden del TW, primero el paso y luego los límites, y la
comprobación de límites no se emite cuando los dos se saben Int al compilar.
Barrido de tipos, los tres motores dentro de `!?`:

| caso | `zytw` | `zyvm` | `zyjs` |
|---|---|---|---|
| inicio `1.5` | error `##_` | error `##Type` | `1 2` |
| fin `3.5` | error `##_` | error `##Type` | `1 2 3` |
| paso `1.5` | error `##_` | error `##Type` | `1 2 4 5 7 8` |
| paso `0.0` | error `##_` | error `##Type` (antes, sin fin) | `Loop step cannot be zero` |
| inicio `1.5`, paso `-2.5` | error `##_` | error `##Type` (antes, sin fin) | `1 4 6 9` |
| inicio `"a"` | error `##_` | error `##Type` | ninguna vuelta, sin error |

La VM toma ya la rama del TW en los seis. Quedan el kind del TW (paso 4.1), los
textos (el TW enseña `Float(1.5)`, familia de `ZYTW-004`) y `zyjs` (F2). Las
siete aplicaciones LDV mantienen sus goldens.

### Qué lo sujeta

`axes/runtime-loops-ranges.toml`: 11 pares (12 diagnósticos: `@~ -1` da uno por
motor Rust). Tres `-met` esperan `warn`: el aviso de dirección de rango con un
límite variable es cierto y no es lo que preguntan.

---

## GLB-015 — Llamadas y funciones de orden superior con algo que no es lo que necesitan: kinds `##_` contra `##Type`, y un `$<` con lambda de un parámetro que la VM y `zyjs` aceptan

**Estado:** **cerrado** — A y B corregidos el 2026-09-15 (pasos 1.10 y 2.10); el kind (C) y los textos (D) con el paso 4.1. Verificado el 2026-10-02: `$>` con algo que no es una función se captura con `:! ##Type` en los tres motores, y `runtime-functions-hof` no tiene ninguna división de redacción. Hasta esa fecha esta línea seguía diciendo «abierto»
**Encontrado por:** `axes/runtime-functions-hof.toml`, paso C7 del plan de cobertura de diagnósticos, 2026-09-14

### Qué se observa

12 diagnósticos provocados.

**A. `$<` con una lambda de un solo parámetro:** `[1, 2]$< (0, x -> x)` — el TW
da error («reduce lambda requires 2 parameters»), la VM y `zyjs` responden `0`.

**B. `zyjs` acepta un pipe hacia un número:** `5 |> v` con `v = 5` responde `5`.

**C. El kind:** en 9 de los 12 el TW dice `##_` y la VM `##Type` (`map`/`filter`/
`reduce`/`sort` sobre algo que no es array ni lambda, llamar a algo que no es
función). En «lambda expects N arguments» y «member function calls» los tres
dicen `##_`.

**D. Textos distintos entre TW y VM en 8** (la VM dice `this needs Function and
got Int` donde el TW nombra la operación).

### Decidido — 2026-09-15

**A:** un `$<` con una lambda de un solo parámetro es un **error de aridad**, no
un borde de la colección, así que no entra en la tabla de tolerancias de
`GLB-011`. Se corrige en la VM en el paso 1.10 y en `zyjs` en la F2.

### Corregido A en la VM — 2026-09-15

`ArrayReduce` llamaba al callable con `(acumulador, elemento)` sin mirar su
aridad, y una lambda de un parámetro devolvía el valor inicial. Ahora, antes de
mirar el array y como hace el TW, una `Function` o una `Closure` cuya aridad no
es 2 lanzan `reduce lambda requires 2 parameters (accumulator, element), got {n}`.
La aridad de una `Closure` no cuenta sus capturas. Barrido TW contra VM,
idéntico: lambda y función con nombre de 1, 2, 3 y 0 parámetros, array vacío y
una lambda con captura (`R 23`). `zyjs` devuelve todavía `0` o `1`.

### Corregido A y B en `zyjs` — 2026-09-15 (paso 2.10)

- **A:** `$<` evalúa el valor inicial y después la lambda, en el orden del TW, y
  una lambda escrita en Zymbol cuya aridad no es 2 lanza `reduce lambda requires 2
  parameters (accumulator, element), got 1`. Las nativas no declaran parámetros y
  no se comprueban. `evaluation-order` sigue en 13 de 13.
- **B:** un pipe cuyo destino no es una llamada escrita en su sitio (`f(_, 1)`)
  tiene que dar una función; si no, `pipe operator requires a callable function or
  lambda`. `5 |> v` con `v = 5` respondía `5`.

`runtime-functions-hof` pasa de 3 `WRONG` a 1, la del comparador (`GLB-024`, paso 2.13).

**C (D1):** los 9 son `##Type` en los tres motores: algo que no es array ni
lambda, o llamar a algo que no es función.

### Qué lo sujeta

`axes/runtime-functions-hof.toml`: 12 pares. 2 verdes, 22 rojas.

---

## GLB-016 — Un `??` sin brazo que case: el TW aborta, la VM y `zyjs` devuelven `##_` en silencio

**Estado:** **cerrado** — corregido el 2026-09-15 en los tres motores (pasos 1.1, 1.2 y 2.6); `LLM.md` ya decía *«an unmatched `??` aborts»*, así que no hubo decisión. Hasta el 2026-10-02 esta línea seguía diciendo «abierto»
**Encontrado por:** `axes/runtime-match-patterns.toml`, paso C8 del plan de cobertura de diagnósticos, 2026-09-14
**Gravedad:** **alta**: un valor que nadie calculó sigue su camino por el programa, sin error ni aviso

### Qué se observa

```zymbol
t(v) {
    <~ ?? v { 1 => "uno" }
}
>> t(2) ¶
```

| motor | |
|---|---|
| `zytw` | `Runtime error: no pattern matched in match expression` |
| `zyvm` | una línea vacía — el `??` vale `##_` |
| `zyjs` | una línea vacía |

Y la segunda mitad, en el mismo paso: un `??` cuyos brazos dan valores, usado
como sentencia, lo avisa el tree-walker **en ejecución**
(`warning: match expression returns values but result is unused`) y los otros
dos no dicen nada. Un aviso de ese tipo es del analizador, no de un motor.

### Qué lo sujeta

`runtime-match-patterns/no-pattern-matched-in-match-expression` (+ `-met`) y
`runtime-match-patterns/match-with-values-used-as-a-statement`.

### Corregido en la VM — 2026-09-15

`compile_match_expr` (`zymbol-compiler`) cargaba `##_` en el destino y, si
ningún brazo casaba, caía al final. Ahora, cuando el `??` no tiene comodín,
emite `RaiseError("no pattern matched in match expression")` detrás del último
brazo: el mismo texto que el TW, y el mismo kind (`##_`) en la celda `-met`. La
forma de sentencia pasa por el mismo camino, igual que en el TW, donde también
aborta. `zyq consensus` sigue en 660 de acuerdo y 0 divergiendo.

### Corregido en `zyjs` — 2026-09-15 (paso 2.6)

El `Match` sin brazo que case devolvía `mkUnit()`; ahora lanza `no pattern matched
in match expression`, y el nodo lleva su línea. El `Checker` da el aviso de un
`??` usado como sentencia con algún brazo `=> valor`, con el texto y la ayuda del
analizador Rust, bajo el código `W_UNUSED_MATCH`, traducido en los catálogos
inglés y español. `runtime-match-patterns`: 7 de 7 en `AGREE`.

### Corregido el aviso en los dos Rust — 2026-09-15

El aviso lo imprimía el TW con `eprintln!` al **ejecutar** la sentencia, y sólo
si esa línea llegaba a correr. Ahora lo da el analizador
(`zymbol-semantic`, `Statement::Match`) para cualquier `??` sentencia con algún
brazo `=> valor`: el TW, la VM, `zymbol check` y el LSP lo ven antes de
ejecutar, con `help:` y posición. Se comprobó dentro de una función, de una
lambda de bloque y de un bucle, y que un `??` con brazos de bloque no lo dispara.
Ningún fichero de las aplicaciones LDV ni de `web/examples` lo dispara. El
inventario de mensajes cambia una línea por otra: el mismo texto, ya sin el
prefijo `warning:` dentro de la plantilla. Los dos patrones
de desestructuración del mismo paso coinciden en los tres motores.

---

## GLB-017 — Módulos, subscripts y shell: la VM pasa una función al shell, el TW enseña un `Located { … }` de Rust, y cada motor cuenta distinto un módulo que no compila

**Estado:** **cerrado** — A y G corregidos el 2026-09-15 (pasos 1.5 y 1.5b); B el 2026-09-16 (paso 3.3); C e I decididos y corregidos el 2026-09-26. D, E y F, que esta línea daba por abiertos, verificados el 2026-10-02: D coincide en su celda (`module-with-lexer-errors`); E dejó de existir con ZYVM-008 (2026-09-26), porque la llamada a una función no exportada se rechaza antes de ejecutar y ya no hay `_err` que comparar; F responde lo mismo en los tres — `the dot reaches a dictionary key, and this is Int` — y gana una celda, `runtime-modules-scripts/dot-call-on-a-number`, porque no la sujetaba ninguna
**Encontrado por:** `axes/runtime-modules-scripts.toml`, paso C9 del plan de cobertura de diagnósticos, 2026-09-14

### Qué se observa

**A. La VM manda una función al shell.** `<\ "echo " g \>` con `g` una lambda:
el TW rechaza (`cannot use function in bash command interpolation`); la VM
convierte la función en texto y ejecuta el comando, que falla en `sh` —
`sh: 1: Syntax error` por stderr— con **estado 0**.

**B. El TW enseña la estructura de Rust** cuando falla un subscript:
`error executing falla.zy: Located { message: "division by zero", file:
"falla.zy", line: 1, column: 0 }`. La VM dice `Runtime error: division by zero`.

**C. Un subscript que no compila:** el TW resume (`1 lexer errors in lexico.zy`,
`1 parser errors in sintaxis.zy`) y la VM reenvía el diagnóstico completo del
subscript.

**D. Un módulo que no compila** se cuenta distinto: con una cadena sin cerrar,
el TW informa `1 lexer error(s)`, la VM `2 parse error(s)` y `zyjs` sólo el
primer error, sin la cabecera.

**E. Texto de «función no exportada» como valor de `_err`:** TW
`function 'priv' not exported from module 'o'`, VM y `zyjs`
`module 'o' does not export function 'priv'`.

**F. `v.f(1)` sobre un número:** TW `undefined module alias: 'v'`; VM y `zyjs`
`the dot reaches a dictionary key, and this is ###`.

**G. Una colección dentro de `<\ \>`** (medido el 2026-09-15, paso 1.5). El TW
une los elementos con espacios; la VM escribía su representación:

| valor | `zytw` | `zyvm` |
|---|---|---|
| `[1, 2]` | `1 2` | `[1, 2]` |
| `(3, "x")` | `3 x` | `(3, x)`, y `sh` falla: `Syntax error: "(" unexpected` |
| `#(k: 1, j: "z")` | `1 z` | nada: `sh` lee `#(…` como comentario |

**Ningún documento dice cuál es la forma correcta**, así que no se toca sin
decisión. La celda `runtime-modules-scripts/bash-collection-interpolation`
pregunta sólo que coincidan (`expect = "ok"`), y su verde no elige entre las dos.

*Decidido el 2026-09-15:* **se une con espacios**, lo del TW. Un argumento de
shell son palabras, y la representación de Zymbol rompe `sh`.

### Corregido A en la VM — 2026-09-15

`BashExec` convertía cada valor con `to_string_repr()` y mandaba `<lambd/1>` al
shell. Ahora, antes de construir el comando, rechaza con
`cannot use function in bash command interpolation`, el texto y el kind (`##_`)
del TW, un valor que sea o contenga una función o una lambda a cualquier
profundidad (`[g]`, `(1, k)`, `#(f: g)`), igual que el `value_to_bash_str`
recursivo del TW. Las dos celdas pasan a `AGREE [2/3]` (`zyjs` excluido por
`BASH_EXEC`).

### Corregido G en la VM — 2026-09-15

`BashExec` usa ahora `shell_text`, el `value_to_bash_str` del TW portado: un
array, una tupla o un diccionario son sus elementos unidos con espacios a
cualquier profundidad, y el resto conserva su texto de siempre. Barrido TW contra
VM, idéntico en todo: Bool `#1`, Float `3.0` → `3`, `1.0e20`, Char, Unit vacío,
`[[1, 2], [3]]` → `1 2 3`, `(1, (2.0, "a b"))` → `1 2 a b`, un diccionario con
colecciones dentro, un error como valor (`##Div(division by zero)`) y el modo de
cifras `#०९#`, que en el shell sigue en ASCII. `GUIDE.md` § BashExec lo documenta.
La celda pasa a `AGREE [2/3]`.

### Corregido B — 2026-09-16 (paso 3.3)

Medido antes, B no era sólo del TW: los dos imprimían mal.

| motor | antes |
|---|---|
| `zytw` | `Runtime error: error executing ./sub/falla.zy: Located { message: "division by zero", file: "./sub/falla.zy", line: 1, column: 0 }` y `--> main.zy:4` |
| `zyvm` | `Runtime error: Runtime error: division by zero`, `--> ./sub/falla.zy:1` y `--> main.zy:4` |

Las dos arquitecturas explican la diferencia: el TW ejecuta el subscript dentro
del mismo proceso, con un intérprete que captura la salida, y la VM lo lanza como
un proceso aparte y toma como mensaje lo que ese proceso escribió en stderr —el
informe de la CLI hija, con su `Runtime error:` y su `-->`—.

La corrección no elige entre las dos: el TW formatea el error del subscript **como
lo escribe la CLI**, el mensaje y su línea, que es exactamente el texto que la VM
reenvía. Los dos dicen ahora, byte a byte:

```
Runtime error: Runtime error: division by zero
  --> ./sub/falla.zy:1
  --> main.zy:4
```

y el `_err` de la celda `-met` es el mismo en los dos. El `Runtime error:` repetido
es el informe de la hija anidado en el de la madre; si debe decirse de otra forma
es cosa de C–F, que no se tocan.

`runtime-modules-scripts/subscript-runtime-error` pasa a `AGREE [2/3]`.

**I. Un subscript con avisos que falla** (medido en el paso 3.3). Como la VM
reenvía todo el stderr de la hija, los avisos del subscript entran en el error y
en `_err`: `##Div(warning: unused variable 'aviso' … Runtime error: division by
zero …)`. El TW, que no analiza el subscript, informa sólo del fallo. Misma raíz
que C. Celda `subscript-with-warnings-that-fails`, que sólo pide que coincidan,
roja.

### Decidido C e I, y corregido — 2026-09-26

Al medirlo para decidir salió más de lo que las celdas veían. La VM lanzaba
`zymbol run "<ruta>"` **a través de `sh`**:

- el `zymbol` que corría era **el del `PATH`**, no el binario que ejecutaba el programa;
- el subscript corría **siempre en el tree-walker**, aunque el programa se lanzara con `--vm`;
- una comilla en la ruta salía de las comillas: con `</ ./a";echo INYECTADO;"b.zy />` el
  `echo` se ejecutaba.

Y ninguno de los dos motores resolvía la ruta desde el fichero que contiene el `</` cuando
ese fichero es un módulo de otra carpeta.

*Decidido por el autor:* **dentro del proceso en los dos motores**, con el mismo camino que
`zymbol run` en ese motor:

1. el subscript pasa por el analizador, y en `--vm` lo corre la VM;
2. la ruta se resuelve desde el fichero que contiene el `</`;
3. no hay shell ni `PATH`;
4. si falla, el error lleva **solo el fallo**, escrito como lo escribe el CLI y sin
   colores. Los avisos no viajan dentro de `_err`, igual que no aparecen cuando el
   subscript sale bien.

Qué se cambió:

- `zymbol-cli`: `run_file_inner` pasa a ser `run_program`, genérica sobre la salida, con un
  `Report` que o escribe en stderr o guarda los errores y suelta los avisos.
  `subscript_runner` la usa para cada `</`, y los dos motores reciben ese gancho.
- `zymbol-error`: `Diagnostic::render` da el bloque que imprime `emit` como texto, con color
  o sin él.
- VM: el compilador emite la ruta resuelta, ya no un comando. Sin gancho (un ejecutable de
  `zymbol build`) el subscript se refusa: `cannot run '…': a subscript needs the zymbol
  command, and this program runs without it`.
- TW: con gancho, el mismo camino. Sin él, que es el caso del REPL, sigue el camino de antes
  dentro del proceso.
- Los dos resuelven la ruta desde el módulo cuando el `</` está en una función de un módulo.

### Qué lo sujeta

`axes/runtime-modules-scripts.toml`: 14 celdas, 4 verdes, 10 rojas, más
`bash-collection-interpolation` (G), añadida el 2026-09-15, y
`subscript-with-warnings-that-fails` (I), añadida el 2026-09-16. Los errores
de carga de módulo no tienen `-met`: una importación va antes de cualquier
sentencia y no hay `!?` que la rodee.

---

## GLB-018 — Entrada y salida: la VM y `zyjs` no interpolan el prompt de `<<`, ignoran un hueco inválido de `>>~`, y `zyjs` abre `>>|` sin terminal

**Estado:** **cerrado** — A decidido y corregido en los tres motores (paso 1.6), B y C (pasos 1.7 y 2.11) y H (paso 1.11), todo el 2026-09-15; `runtime-io` en verde. Hasta el 2026-10-02 esta línea seguía diciendo «abierto»
**Encontrado por:** `axes/runtime-io.toml`, paso C12 del plan de cobertura de diagnósticos, 2026-09-14

### Qué se observa

**A. El prompt de `<<` no se interpola en la VM ni en `zyjs`.**
`<< "Nombre {nadie}: " n` — el TW interpola el prompt y falla porque `nadie` no
existe; la VM y `zyjs` imprimen **`Nombre {nadie}: `** literal. Con una variable
que sí existe, esos dos motores tampoco la sustituirían.

> **Medición del 2026-09-15 (paso 1.6), que corrige lo de arriba.** Con una
> variable que existe, global o local de función, la VM y `zyjs` **sí**
> interpolan el prompt (`Hola Ana: `, `Local 7: `). Sólo divergen con un nombre
> que **no existe**. Y en una cadena normal los tres motores hacen lo que hacen
> la VM y `zyjs` en el prompt: `>> "x {nadie}" ¶`, `s = "y {nadie}"` y
> `<~ "z {nadie} {v}"` imprimen `{nadie}` literal, sin error y sin aviso, y
> `zymbol check` no dice nada. **Ningún documento dice qué pasa con un nombre
> que no existe dentro de `{…}`** (`GUIDE.md` § String interpolation). El error
> del TW en el prompt no es «lo documentado», sino la única excepción, así que
> A **necesita decisión**: ¿error estático, error en ejecución o texto literal,
> en toda cadena y en todo prompt?

**H. Una función con nombre dentro de `{…}`** (medido el 2026-09-15, paso 1.6).
`f(p) { <~ p }` y `>> "f={f}" ¶`: los dos Rust imprimen **`f={f}`** tal como está
escrito, y `zyjs` `f=<funct/1>`. Una lambda (`"{g}"`) y la yuxtaposición
(`>> f`) dan `<…/1>` en los tres. El nombre existe, así que la regla de A no lo
alcanza. Celda `runtime-io/named-function-in-interpolation`, que pregunta sólo
que coincidan.

*Decidido el 2026-09-15:* **se interpola** (`f=<funct/1>`), como la lambda, la
yuxtaposición y `zyjs`: `{f}` se lee como `f`. Cambian los dos Rust (paso 1.11).

*Corregido el 2026-09-15 (paso 1.11).* El TW busca, tras las variables, la
función con nombre, igual que `eval_identifier`. La VM compila el nombre por el
camino del identificador (`compile_expr`), el que ya resuelve capturas y
funciones hermanas de un módulo (BUG-ZYB-005), en vez de caer a la rama del texto
literal. Los tres motores coinciden en `{f}` a nivel de archivo, dentro de una
función, dentro de una lambda y con una función privada hermana dentro de un
módulo. La celda pasa a `AGREE`.

**B. `>>~` con un hueco que no es entero:** `>>~ ("a", 1) > "x"` — el TW rechaza;
la VM imprime `x1` como salida normal; `zyjs` no da error y además avisa
`unused variable 'v'` (su analizador no cuenta los huecos de `>>~` como uso,
familia `ZYJS-018`).

**C. `>>|` sin terminal:** el TW y la VM fallan (`failed to enable raw mode`),
como dice `LLM.md` (*«errors without a tty»*); `zyjs` entra y sale del bloque.

### Corregido B y C en `zyjs` — 2026-09-15 (paso 2.11)

- **B:** un hueco escrito de `>>~` tiene que ser Int, comprobado al evaluarlo, con
  el texto del TW (`>>~ slot expects Int, got a`); un hueco solitario que no es una
  tupla se trata como hueco escrito. El checker cuenta los huecos como uso y deja
  de avisar `unused variable 'v'`.
- **C:** sin pantalla no hay `>>|`. El motor lanza `failed to enable raw mode: …`
  cuando no tiene contexto de terminal, o cuando el contexto no puede tomar la
  pantalla. El adaptador de pruebas `web/tests/run_one.mjs` le daba a `zyjs` una
  TUI de imitación (secuencias ANSI, como la CLI) cuyo `enter()` no hacía nada;
  ahora falla cuando stdin o stdout no son una terminal, que es lo que le pasa a la
  CLI por una tubería. El playground tiene su TUI real y no cambia. La celda queda
  en `WORDING` sólo por el detalle del sistema operativo (`No such device or
  address (os error 6)` frente a `not a terminal`), y su `-met` en `AGREE`.

### Corregido B en la VM — 2026-09-15

La VM metía los huecos en una tupla y los leía con `vm_extract_pos`, que
convierte en «sin tocar» todo lo que no es Int, así que `>>~ ("a", 1) > "x"`
imprimía `x1`. Instrucción nueva `OutputSlotCheck(reg, admite_tupla)`, emitida
detrás de cada hueco escrito en cuanto se evalúa, en el orden del TW. Rechaza con
`>>~ slot expects Int, got …`, el texto y el kind (`##_`) del TW, y sólo un hueco
solitario puede llevar la tupla densa (`>>~ p > …`), que sigue ignorando lo que no
es Int, igual que el TW. Barrido TW contra VM, idéntico byte a byte con las
secuencias ANSI: String, Float, Bool, array y `##_` rechazados en el primer y en
el cuarto hueco, la tupla densa con un String dentro y la forma dispersa
`(,,,196)`. Pasan `tui` (3 de 3 por pty) y las siete aplicaciones. Las dos celdas
quedan rojas sólo por `zyjs`.

### Decidido A y corregido — 2026-09-15

**Decisión del autor:** `{nombre}` de un nombre que no es nada (ni variable, ni
función, ni alias de módulo) es **error estático**, en toda cadena y en todo
prompt, en los tres motores.

- **Rust** (`zymbol-semantic`): `check_interpolated_name` en `type_check.rs`, para
  `Literal::InterpolatedString` y para `InputPrompt::Interpolated`. Un nombre que
  sí existe se lee como un identificador, también para MEM-2: `"{k}"` con `k` de
  archivo dentro de una función es `'k' is read from outside this function`,
  igual que `k` suelto. Antes seguía imprimiendo `{k}`. El escáner de nombres es
  uno solo (`interpolation.rs`), compartido con `variable_analysis`, con la regla
  de identificador del lexer.
- **`zyjs`** (hecho en el mismo paso, no en la F2): el `Checker` da
  `E_VAR_INTERP` con el mismo texto y la misma ayuda, y los catálogos inglés y
  español del playground lo traducen. Los nodos `Literal` de cadena llevan ya su
  línea, que antes no tenían. Si se hubiera dejado para la F2, el inventario de
  mensajes habría fallado con dos textos nuevos de un solo lado, y la forma de
  `reject/` no se habría podido añadir.

**Impacto medido antes de dar el paso por hecho.** `zymbol check` sobre 1380
`.zy` del workspace dio **un** fichero: `corpus/modules_scope/interp_global_const.zy`,
cuyas dos últimas líneas afirmaban a propósito la forma literal. Salen del
corpus, con la razón escrita, y la forma pasa a `reject/variables/02_interpolate_undefined.zy`
y a `refusal/undefined-name-in-string-interpolation`. El barrido no veía los
ejemplos de los documentos. El verificador de `GUIDE.md` encontró dos cadenas
ODBC, `"Driver={SQLite3};…"`, que funcionaban gracias al silencio; el
proyecto ya tenía escrito que eso era suerte (`corpus/stdlib/README-odbc.md`,
`WINDOWS_V009.md`), y ZyBank, SPRE y `DESIGN_STD_DB.md` usan `\{…\}`. Se
migraron esas dos y el snippet `dbconnect` de `vscode/`, que además cortaba su
placeholder en la primera `}`. Los manuales (66), el skill publicado y los
ejemplos del playground siguen en verde.

El mensaje de ejecución `undefined variable in input prompt` del TW queda como
red de seguridad inalcanzable (`messages/queue/runtime.tsv`). Las celdas
`runtime-io/undefined-variable-in-input-prompt` y su `-met` —que ahora afirma el
rechazo, porque un error estático no lo atrapa ningún `!?`— pasan a `AGREE`.
`GUIDE.md` § String interpolation documenta la regla.

Dos más se reprodujeron a mano, sin celda posible (ZyDDT no da stdin ni cierra
stdout): un stdin con UTF-8 inválido es `input read error` en el TW y **fin de
entrada** en la VM; un stdout cerrado es `io error: Broken pipe` en el TW.

### Qué lo sujeta

`axes/runtime-io.toml`: 7 celdas, 1 verde (fin de entrada, igual en los tres), 6
rojas.

---

## GLB-019 — Operadores con un operando inválido: la VM responde `!5` → `#0` y `+"a"` → `a`, y dos motores redeclaran una constante

**Estado:** **cerrado el 2026-09-21** — A y B el 2026-09-15 (pasos 1.8, 1.9 y 2.12); **C con D5 (F5)**: `C := 1` seguido de `C := 2` es error estático en los tres analizadores, y `check` lo ve
**Encontrado por:** `axes/runtime-operators.toml`, paso C13 del plan de cobertura de diagnósticos, 2026-09-14

### Qué se observa

El valor inválido sale de `json::decode`, porque por parámetro el analizador lo
rechaza antes (infiere el tipo del parámetro por su uso).

**A. `!v` con `v = 5`:** TW y `zyjs` rechazan (`logical NOT requires boolean
operand`); la VM responde **`#0`**.

**B. `(+v)` con `v = "a"`:** el TW rechaza (`unary plus requires numeric
operand`); la VM responde **`a`**; `zyjs` no parsea el `+` unario
(`expected expression, found Plus`).

*Decidido el 2026-09-15:* el `+` unario **es forma del lenguaje**. `zyjs` lo
implementa (`+5` → `5`, `+"a"` → error) y se documenta en `GUIDE.md` junto a
`-x`.

**C. `C := 1` y luego `C := 2`:** el TW rechaza (`constant 'C' already
declared`); la VM y `zyjs` imprimen **`2`**. Dentro de un `!?`, la VM vuelve a
declararla y `zyjs` la trata como un nombre nuevo del bloque.

Lo que coincide en los tres: comparar un Float con una String, negar una String y
`5 % 0`.

### Corregido A en la VM — 2026-09-15

`Instruction::Not` calculaba `!is_truthy()`: truthiness, que la v0.0.9 retiró
(`GUIDE.md`: *«`!7` and `-"a"` are refused, not coerced»*). Ahora sólo acepta un
Bool y, con cualquier otra cosa, lanza `logical NOT requires boolean operand, got
{tipo}`, con el mismo texto y el mismo nombre de tipo que el TW (`Int`, `String`…).
El compilador sólo emite `Not` para el `!` unario. Barrido con `5`, `0`, `""`,
`[]`, `null` y `1.5` sacados de `json::decode`, más `#1`, `#0` y `!(1 == 2)`, en
expresión y como condición de `?`: los tres motores dan exactamente la misma
salida. Las dos celdas pasan a `AGREE`.

### Corregido B en la VM — 2026-09-15

`compile_unary` compilaba `+x` como una copia del registro. Ahora sólo copia
cuando el tipo estático del operando es Int o Float; si no, emite la instrucción
nueva `Pos(dst, src)`, que deja pasar un Int o un Float y rechaza lo demás con
`unary plus requires numeric operand, got {tipo}`. En el mismo paso, el texto del
TW para **este** diagnóstico dejó de volcar el `Debug` de Rust (`got String("a")`)
y usa `type_ident()`, como su hermano `negation requires numeric operand`. Barrido
TW contra VM, idéntico: String, Bool, array y `null` rechazados; `5`, `1.5`,
`+x` con `x = 3` y `+x + 1` pasan. La celda base queda en `DIVERGE` y la `-met` en
`WRONG`, las dos sólo por `zyjs`, que no parsea `+`.

### Corregido B en `zyjs` — 2026-09-15 (paso 2.12)

`parseUnary` lee `+` como lee `-`, y la evaluación deja pasar un Int o un Float y
rechaza lo demás con `unary plus requires numeric operand, got String`. El checker
ya contemplaba el `+` en su aviso de tipo. `GUIDE.md` lo documenta junto a `-a`.
Barrido idéntico en los tres motores. `runtime-operators`: 12 de 14 en `AGREE`;
las dos que quedan son la constante redeclarada (C, F5).

### Qué lo sujeta

`axes/runtime-operators.toml`: 7 pares. 8 verdes, 6 rojas.

---

## GLB-020 — Una constante varía: `<< C` y `@ C:1..2` la sobrescriben en el TW y en la VM

**Estado:** **cerrado el 2026-09-21 (F5)** — decidido el 2026-09-15 (error estático), implementado en los tres analizadores
**Encontrado por:** buscando cómo alcanzar `cannot reassign constant '{}' (declared with :=)` en tiempo de ejecución, paso C13, 2026-09-14
**Gravedad:** **alta**: incumple `MEM-1`, *las constantes son globales pero nunca varían*

### Qué se observa

La reasignación directa está bien cerrada: `C = 2` y `(C, d) = (5, 6)` los
rechaza el analizador en los tres motores. Pero hay otras dos formas de
escribir un nombre, y ninguna mira si es una constante:

```zymbol
C := 1
<< C              // con 7 en la entrada
>> C ¶            // zytw 7 · zyvm 7 · zyjs: Runtime error: Cannot reassign constant 'C'
```

```zymbol
C := 1
@ C:1..2 {
    >> C ¶
}
>> C ¶            // zytw 2 · zyvm 2 · zyjs 1
```

En los dos, el TW y la VM dejan la constante con otro valor **después**.

### Qué hay que decidir

Si `<< C` y `@ C:…` sobre una constante son un error estático (como `C = 2`) o
si el iterador puede sombrear la constante dentro del bucle sin cambiarla fuera.
Una celda ahora tendría que elegir por el autor cuál es su verde, y un rojo sin
verde posible es un defecto del arnés.

### Decidido — 2026-09-15

**D5: error estático, los dos.** `<< C` y `@ C:…` sobre una constante se
rechazan en el analizador de los tres motores, igual que `C = 2`. Es lo que
exigen `MEM-1` («reassignment is a static error») y `MEM-7` (un entorno ligero
no puede tener otra cosa bajo un nombre que su entorno fuerte ya usa), así que
no cambia ninguna premisa. La celda ya tiene un verde posible y se puede
escribir.

### Implementado — 2026-09-21 (F5)

Las tres formas de la constante y las dos del rango viven en el analizador
compartido, así que `zymbol check` las ve y los tres motores las heredan. Los
seis textos coinciden palabra por palabra.

| forma | antes | ahora |
|---|---|---|
| `C := 1` / `C := 2` | TW error en ejecución, VM y `zyjs` imprimen `2` | `constant 'C' already declared`, estático |
| `<< C` | TW y VM **sobrescriben** la constante en silencio | `cannot reassign constant 'C'`, estático |
| `@ C:1..2` | TW y VM dejan el último valor; `zyjs` itera una copia | igual, estático |
| `@ (a, b):1..3` | TW falla en el primer elemento, VM dice `range outside loop`, `zyjs` no parsea | `tuple pattern '( … )' requires a tuple, got Int`, estático |
| `v..3` suelto | tres textos distintos | `ranges can only be used in for-each loops`, estático |

En `zyjs` hizo falta el parser: no tiene VALOR de rango, así que las dos formas
de D4 eran errores de parseo —refusadas por no parsear, no por lo que son—. La
cabecera del bucle lee ahora el rango tras un patrón para poder refusarlo con la
frase compartida, y el parser de expresiones dice lo mismo ante un `..` suelto
en vez de nombrar el token. Sin producción nueva y sin gramática más ancha: el
barrido de parseo sobre los 2810 `.zy` sale idéntico.

**Un falso positivo que destapó la primera forma:** `C := 1  C := 2  >> C ¶`
avisaba de que `C` no se usaba mientras la imprimía dos líneas más abajo. El
paso de variables no usadas registraba la segunda declaración, que jubilaba a la
primera, y una jubilada que nadie usó se informa como no usada. Ahora la
declaración se refusa y no desplaza nada.

Matriz: **5 celdas en verde, ninguna nueva roja**, 81 → **76** ids rojos.
`runtime-operators` queda en 14 de 14.

---

## GLB-021 — La ayuda de `#.|x|` enseña `#..2|value|`, con dos puntos

**Estado:** **corregido el 2026-09-16** (paso 3.1)
**Encontrado por:** `syntax-format-convert/round-expects-a-decimal-count`, paso B6, 2026-09-14
**Gravedad:** baja, pero es una ayuda que enseña una forma que no existe

`x = #.|5|` en los dos motores Rust:

```
error: expected a decimal count after '#.'
  = help: write the count or the name of a variable holding it: #..2|value| or #..n|value|
```

`parse_format_precision(prefix_str)` (`zymbol-parser/src/data_ops.rs`) compone
`{prefix}.2|value|`, y para el redondeo el prefijo que recibe es `"#."`, que ya
termina en punto. Para `#,` sale bien (`#,.2|value|`). `zyjs` no llega a este
mensaje (`ZYJS-021`).

### Corregido el 2026-09-16 (paso 3.1)

Medido en las seis formas, el defecto era de tres ayudas y no de una:

| forma | ayuda de Rust antes | después |
|---|---|---|
| `#.\|5\|` | `#..2\|value\|` | `#.2\|value\|` |
| `#!\|5\|` | `#!.2\|value\|` | `#!2\|value\|` |
| `#,!\|5\|`, `#^!\|5\|` | `#,.2\|value\|` — enseñaba `.` a quien escribió `!` | `#,!2\|value\|`, `#^!2\|value\|` |

`parse_format_precision` recibe ahora dos textos: el operador que nombra el
mensaje, que no cambia, y lo escrito antes de la cuenta, que es lo que la ayuda
repite. La ayuda de `precision must be a non-negative integer` tenía la misma
composición y se corrige igual (hoy no se alcanza: `-1` no llega como un solo
token).

Cada forma que enseñan las ayudas —`#.2`, `#.n`, `#!2`, `#!n`, `#,.2`, `#,.n`,
`#,!2`, `#,!n`, `#^.2`, `#^.n`, `#^!2`, `#^!n`— corre, y da lo mismo en los tres
motores. `zyjs` da ya la ayuda en `#.` y `#!`, donde antes la omitía para no
copiar la mala. `syntax-format-convert/round-expects-a-decimal-count` pasa a
`AGREE`, y el eje queda en 9 de 9.

Por el camino: `#,.|5|` y sus hermanos se refusan en `zyjs` con otro texto,
[[ZYJS-026]].

---

## GLB-022 — La ayuda de los tipos de error lista siete de once

**Estado:** **corregido el 2026-09-16** (paso 3.2)
**Encontrado por:** `syntax-try-catch/error-type-without-a-name`, paso B7, 2026-09-14
**Gravedad:** baja en efecto; alta como documento: es lo que lee quien no sabe qué tipos hay

`:! ## { }` en los dos motores Rust:

```
error: expected error type name after '##'
  = help: valid error types: ##IO, ##Network, ##Parse, ##Index, ##Type, ##Div, ##_
```

Faltan `##Range`, `##Key`, `##DB` y `##Time`, que existen y se capturan
(`runtime-errors`, `LLM.md` § 9). La ayuda de `expected '##' for error type
(missing second #)` enumera todavía menos: `##IO, ##Network, ##Parse`.

Y `zyjs` acepta `:! ## { }` sin nombre y ejecuta el `!?` (añadido a `ZYJS-021`).

### Corregido el 2026-09-16 (paso 3.2)

Medido antes cuál es la lista: once tipos que produce algún motor —`##Div`,
`##Index`, `##Key`, `##Range`, `##Type`, `##Parse`, `##IO`, `##Network`, `##DB`,
`##Time`, `##_`—. Los cinco primeros se lanzan y se capturan con `:! ##Tipo`
igual en los tres motores; `##Parse`, `##IO` y `##Time` llegan como valor blando
de su módulo, también igual en los tres. Un `catch` con cada uno de los once
nombres se parsea y corre en los tres. (`zyjs` tiene además un `##Scope` que no
se alcanza: el analizador refusa antes.)

- Las **tres** ayudas de `parse_error_type` —no dos: también la de
  `expected '##' for error type`— listan los once, en el orden de la tabla del
  manual v009: los que lanza la operación, los de los módulos y `##_`.
- `zyjs` da las mismas dos ayudas donde llega (`:! #Div`, `:! ## { }`); antes no
  daba ninguna para no copiar la lista corta.
- `GUIDE.md` § Error Types completa su tabla (faltaban `##Key`, `##Range` y
  `##Time`) y dice cuáles vienen de dónde, y que el parser acepta cualquier nombre
  tras `##`. `LLM.md` § 9 añade `##Key` y `##Time`.

`syntax-try-catch/error-type-with-one-hash` pasa a `AGREE`.
`error-type-without-a-name` ya coincide en texto y ayuda, y sigue en `DIVERGE`
sólo por la línea en cascada de Rust ([[GLB-028]], paso 3.7).

### Lo que no se toca aquí

- `zymbol-design/SYMBOLS.md` y `SIMBOLOS_ES.md` (§ «Error kinds») listan los
  siete de antes, «six English words plus `##_`». Son documentos de diseño, de
  rango fuente: se pregunta al autor. *Decidido el 2026-09-16: a los once;*
  **actualizados el 2026-09-16 (paso 3.2d)**, en un commit que sólo cambia esa
  fila en los dos idiomas.
- El comentario de la regla `error-types` de `vscode/syntaxes/zymbol.tmGrammar.json`
  lista siete; la regla en sí acepta cualquier nombre y resalta los once.
- Los manuales traducidos (`web/data/manuals/`) se quedan como están: la tabla de
  `v009/manual_en.md` ya tenía los once.
- Por el camino, [[ZYJS-027]] (un `$!!` fuera de una función) y [[GLB-032]] (la
  documentación promete capturar un error blando con `:!`).
- Y un tipo distinto entre motores: `##.("abc")` es `##_` en el TW y en `zyjs` y
  `##Type` en la VM. Es de F4 (4.1, tipos según la decisión D1).

---

## GLB-023 — Una variable leída sólo en el prompt de `<<` se avisa como no usada en los dos motores Rust

**Estado:** **corregido el 2026-09-15** (paso 1.6b)
**Encontrado por:** medición del paso 1.6 (`GLB-018` A), 2026-09-15
**Gravedad:** media: un aviso falso invita a borrar una variable que el programa usa
**Familia:** zonas ciegas del analizador (`ZYJS-013`, `ZYJS-018`), aquí en el analizador compartido de Rust

```zymbol
x = "Ana"
<< "Hola {x}: " n
>> n ¶
```

| motor | |
|---|---|
| `zytw`, `zyvm` | `warning: unused variable 'x'`, y luego imprimen `Hola Ana: ` |
| `zyjs` | sin aviso |

El analizador de `zymbol-semantic` no visita las partes de `InputPrompt::Interpolated`,
así que ni cuenta sus nombres como uso ni puede ver uno que no existe. `zymbol
check` y el LSP heredan los dos defectos.

### Qué lo sujeta

`runtime-io/input-prompt-interpolation-is-a-use`, roja por `zytw` y `zyvm`.

### Corregido — 2026-09-15

`variable_analysis.rs` se saltaba el prompt con el comentario *«InputPrompt is not
an Expr, so we skip analyzing it»*. Ahora cuenta como uso cada
`StringPart::Variable` de `InputPrompt::Interpolated`, antes de declarar la
variable que se lee, porque el prompt se imprime antes de leer. Control negativo
en el mismo fichero: una variable de verdad sin usar sigue avisándose. La celda
pasa a `AGREE`.

---

## GLB-024 — Un comparador de `$^` que no devuelve un Bool: nadie da error y cada motor ordena distinto

**Estado:** **corregido 2026-10-03 (paso P1.3)** — era sólo el kind. Decidido el 2026-09-15: un comparador que no responde un Bool es `##Type`. El rechazo se corrigió ese día en los tres motores (pasos 1.12 y 2.13), pero el kind no: medido el 2026-10-02, los tres lanzan `##_(sort comparator must return a Bool, got Int)`, que `:! ##Type` no captura. La celda que sujetaba esta ficha comprobaba la categoría del rechazo y no su kind, así que estaba en verde sobre la parte que falta
**Encontrado por:** leyendo `ArraySort` de la VM en el paso 1.10, 2026-09-15
**Gravedad:** media-alta: un programa mal escrito ordena, sin aviso, de una forma que depende del motor
**Familia:** las reglas de la v0.0.9 sin truthiness (`GUIDE.md`: *«There is no truthiness in Zymbol»*)

```zymbol
v = [3, 1, 2]
>> (v$^ (a, b -> a - b)) ¶
>> (v$^ (a, b -> a * 0 + b * 0)) ¶
>> (v$^ (a, b -> "{a}{b}")) ¶
```

| comparador | `zytw` | `zyvm` | `zyjs` |
|---|---|---|---|
| `a < b` (Bool) | `[1, 2, 3]` | `[1, 2, 3]` | `[1, 2, 3]` |
| `a - b` (Int) | `[2, 1, 3]` | `[3, 1, 2]` | `[3, 1, 2]` |
| `a * 0 + b * 0` (siempre 0) | `[2, 1, 3]` | `[2, 1, 3]` | `[2, 1, 3]` |
| `"{a}{b}"` (String) | `[2, 1, 3]` | `[3, 1, 2]` | `[3, 1, 2]` |

Los comparadores usan sus parámetros a propósito: con `(a, b -> 1)`, `zyjs` avisa
`unused variable 'a'` y `'b'` —los Rust no avisan de parámetros de lambda sin
usar— y ese aviso tapaba la pregunta.

El TW trata como falso todo lo que no es `#1`; la VM (`keep.is_truthy()`) y `zyjs`
aplican truthiness. **Nadie da error.** Sin truthiness en el lenguaje, lo
coherente parece que un comparador que no contesta un Bool sea un error, pero
ningún documento lo dice para `$^`. Por eso la celda
`runtime-functions-hof/sort-comparator-that-is-not-a-bool` pregunta sólo que los
motores coincidan (`expect = "ok"`), y su verde no elige.

### Qué hay que decidir

¿Un comparador que no devuelve un Bool es error, y de qué familia (`##Type`, por
D1)? ¿O tiene un significado, y cuál?

*Decidido el 2026-09-15:* **error `##Type`**, coherente con «sin truthiness» y
con D1. Los Rust en el paso 1.12 y `zyjs` en la F2. La celda pasa a
`expect = "error"`.

### Corregido en los dos Rust — 2026-09-15

El TW leía como falso todo lo que no era `#1`, y la VM llamaba a
`keep.is_truthy()`. Los dos lanzan ahora `sort comparator must return a Bool, got
{tipo}` con el mismo texto; en la VM sale del doble bucle con `break 'calls`, no
con `raise!`. Barrido TW contra VM, idéntico: `a < b` y `a > b` ordenan, `a - b`
(Int) y `"{a}{b}"` (String) se rechazan, y `[7]$^ …` no llama al comparador y no
tiene nada que rechazar. El kind sale `##_` en los dos, porque el TW clasifica por
palabras. Llegar a `##Type` es el paso 4.1. `GUIDE.md` lo documenta junto al
comparador. Las siete aplicaciones mantienen sus goldens.

### Corregido en `zyjs` — 2026-09-15 (paso 2.13)

La ordenación por inserción de `zyjs` aplicaba `truthy()` al resultado. Ahora lanza
`sort comparator must return a Bool, got Int`, con el mismo texto que los Rust. El
mismo barrido de cinco casos da la misma salida en los tres motores.

### Qué lo sujeta

`runtime-functions-hof/sort-comparator-that-is-not-a-bool`, en verde desde el 2026-09-15:
sujeta el rechazo, no su kind. Vecina, por el mismo camino:
`syntax-collection-ops/sort-comparator-from-a-variable`. Los Rust rechazan `a$^ f` con `f`
una lambda en una variable (el comparador tiene que ir escrito en línea), y `zyjs` ordenaba
con ella (`ZYJS-021`).

**El kind, desde el 2026-10-02:** `runtime-functions-hof/sort-comparator-not-a-bool-is-a-type-error`,
un `!?` con un único `:! ##Type` y `expect = "ok"` — termina bien sólo si el rechazo es del
kind decidido, y escapa del `!?` si no. Pasó el 2026-10-03: `RuntimeError::kinded("Type", …)`
en el TW (`collection_ops.rs`), `VmError::TypeMsg` en la VM y `ZyRuntimeError(…, '##Type', line)`
en `zyjs`; el texto no cambia. Medido con Int y con String en los tres. Se quitó el
`open_finding`.

Lo vecino, medido el mismo día: un predicado de `$|` que no devuelve un Bool es `##Type` en
el TW (`filter lambda must return boolean, got Int`) y **truthiness silenciosa** en la VM y
`zyjs`. Es otro hallazgo: [`GLB-080`](GLOBAL.md).

---

## GLB-025 — Una variable destruida con `\` se lee en `{…}` sin error: los tres imprimen `{x}`

**Estado:** **corregido el 2026-09-15** en los tres motores (paso 2.15)
**Encontrado por:** leyendo `interpolate_string` del TW en el paso 1.11, 2026-09-15
**Gravedad:** media: el silencio que cerró `GLB-018` A, entrando por la destrucción
**Familia:** `GLB-008` (uso tras destruir), `GLB-018` A

```zymbol
x = "dato"
>> x ¶
\ x
>> "leo {x}" ¶
```

| forma | `zytw` | `zyvm` | `zyjs` |
|---|---|---|---|
| `>> x ¶` tras `\ x` | `use after destruction` | `use after destruction` | `use after destruction` |
| `>> "leo {x}" ¶` tras `\ x` | `leo {x}` | `leo {x}` | `leo {x}` |

`eval_identifier` llama a `check_variable_alive` antes de leer; `interpolate_string`
no, y un nombre destruido cae a la rama del texto literal. El analizador no puede
rechazarlo (lo que enseñó `GLB-008`: una destrucción escrita en una rama que no se
ejecuta no ha ocurrido), así que el rechazo tiene que ser en ejecución, como el del
identificador.

### Por qué se pregunta aunque parece no necesitar decisión

`GUIDE.md` dice desde el paso 1.6 que `{name}` se lee como `name`, y `GLB-008`
decidió que leer un nombre destruido es error en ejecución. Juntas dan la
respuesta, pero ninguna de las dos lo dice de la interpolación.

### Qué lo sujeta

`runtime-io/destroyed-name-in-interpolation`, `expect = "error"`, roja en los
tres.

### Corregido — 2026-09-15 (paso 2.15)

Cada motor hace ahora con `{x}` lo mismo que con `x`:
- **TW:** `interpolate_string` consulta `dead_variables` y lanza `use after
  destruction`.
- **VM:** la interpolación tenía la cadena de resolución del identificador sin la
  rama de las variables de archivo (`file_var_map` → `LoadGlobal`, que es lo que
  rechaza una destruida), y en un cuerpo de función terminaba en texto literal
  donde el identificador lanza `'y' is undefined`.
- **`zyjs`:** `evalStr` atrapaba cualquier error de una parte `{…}` y escribía el
  nombre, así que también se tragaba la destrucción. Ahora deja pasar ese error y
  el de «indefinido».

La celda pasa a `AGREE`. Por el camino salieron tres defectos que el `catch` y el
literal escondían: las capturas de lambda de `zyjs` no veían los nombres de una
interpolación (arreglado aquí, porque sin eso divergía un fichero del corpus); el
TW tiene el mismo defecto (`ZYTW-005`); y la VM rechaza leer un local destruido en
una rama que no se ejecuta (`ZYVM-005`). Dentro de una función, la VM y `zyjs`
dicen `'y' is undefined` donde el TW dice `use after destruction`, igual que con el
identificador: es el resto de `GLB-008`.

---

## GLB-026 — Un fichero con BOM no corre en Rust, y los caracteres raros son identificador en Rust y ruido en `zyjs`

**Estado:** **corregido el 2026-09-15** (paso 2.17), A y B
**Encontrado por:** midiendo el paso 2.1 (`ZYJS-020`), 2026-09-15

### A. La marca de orden de bytes (BOM)

Un `.zy` guardado con BOM, como hacen algunos editores de Windows:

| motor | |
|---|---|
| `zytw`, `zyvm` | `warning: unused variable '\ufeffx'` y `error: undefined variable 'x'`: el lexer pega la marca al primer identificador |
| `zyjs` | `1` |

`is_whitespace('\u{FEFF}')` es falso en Rust, y `is_ident_start` acepta todo lo
que no es espacio, cifra ni operador. Celda `syntax-lexer/byte-order-mark`,
`expect = "ok"`, roja por los dos Rust.

### B. Caracteres que ningún documento clasifica

| carácter | Rust | `zyjs` |
|---|---|---|
| `` ` `` (`` >> `x ``) | parte del identificador: `` undefined variable '`x' `` | lo descarta: imprime `1` |
| U+200B, espacio de ancho cero (`x = 1\u200b`) | identificador: `undefined variable '\u200b'` | lo descarta |
| `€` (`€ = 5`) | identificador: imprime `5` | `expected expression, found Assign` |

Rust sigue su regla (`is_ident_start`: todo lo que no es espacio, cifra ni
carácter de operador) y `zyjs` la suya (`\p{L}\p{M}\p{So}\p{Co}` para empezar,
y lo demás cae al `consume()` final). `GUIDE.md` § String interpolation dice que
un identificador es «any Unicode letter, `_`, and any non-operator symbol», que
es la regla de Rust para `€`, pero no dice nada de la comilla invertida ni de
un carácter de formato invisible.

### Qué hay que decidir

¿Un carácter de formato invisible (U+200B) o la comilla invertida pueden formar
parte de un nombre, o son un error? Hasta decidirlo no hay celda: cualquier verde
elegiría por el autor.

*Decidido el 2026-09-15:* **los símbolos visibles sí** pueden ir en un nombre
(`€`, como dice `GUIDE.md`), y **un carácter invisible o la comilla invertida
son error** en los tres motores. Queda una pregunta antes de implementarlo:
U+200C y U+200D (ZWNJ/ZWJ) son invisibles, pero hacen falta para escribir bien
palabras en devanagari y otras escrituras índicas, y `zyjs` los admite a
propósito dentro de un nombre. Se medirá su uso en las aplicaciones LDV y se
preguntará antes de tocarlos.

*Medido y decidido el 2026-09-15.* ZWNJ aparece 44 veces en nombres de la capa
persa de Chaturanga y de ejemplos en kannada, telugu y persa, y ZWJ 12 veces en el
ejemplo en cingalés. U+200B y el BOM no aparecen en ningún fichero, y las 2567
comillas invertidas del workspace están en comentarios. **ZWJ y ZWNJ se permiten
dentro de un nombre, nunca al principio**; los demás invisibles y la comilla
invertida son error en los tres motores (paso 2.17).

**Un ejemplo del playground que no carga** (medido el 2026-09-15, paso 2.5):
`web/examples/graphics/mandelbrot/emoji.zy` escribe `<<| _🔑`. Tras un `_`, el
lexer de `zyjs` sólo sigue leyendo el nombre si viene letra, uso privado, cifra o
`_` (`[\p{L}\p{Co}0-9_]`), y un emoji es `\p{So}`; el `_` se queda solo y el
parser falla. Rust lo lee como un nombre. El ejemplo lleva `@skip-parity`, y por
eso nada lo ejecutaba en `zyjs`. Entra en el paso 2.17.

### Corregido el 2026-09-15 (paso 2.17)

Los dos lexers dicen ahora lo mismo, y lo dicen en una sola regla escrita dos
veces:

- **A.** Una marca de orden de bytes al principio del fichero se salta, en Rust
  y en `zyjs`. En cualquier otra posición es un carácter invisible, y por tanto
  un error.
- **B.** Un símbolo visible que no es operador es una letra del nombre (`€`,
  `±`, `§`, `©`, un emoji, `_🔑`); un carácter invisible o la comilla invertida
  no lo son y se rechazan con `unexpected character`. Un invisible se nombra por
  su punto de código (`U+00AD`) en vez de entrecomillarse, porque entrecomillarlo
  no enseñaría nada. ZWJ y ZWNJ se permiten **dentro** del nombre, nunca al
  principio.

`zymbol-lexer` gana `is_invisible_char` (los `Cf` de formato más los controles) y
`zyjs` exporta `isInvisibleChar`, `isIdentStart`, `isIdentContinue` e
`isIdentName` con la misma tabla. Las veinte formas de la matriz —`€`, `±`, `¿`,
`§`, `¨`, `©`, emoji, combinante, uso privado, `_🔑`, BOM al principio, BOM en
medio, `` ` ``, U+00AD, U+200B, U+2060, U+200F, ZWNJ al principio, ZWNJ y ZWJ en
medio— dan hoy la misma respuesta en los tres motores.

### Qué lo sujeta

`syntax-lexer/byte-order-mark` (verde), y tres celdas nuevas:
`syntax-lexer/visible-symbol-in-a-name`,
`syntax-lexer/invisible-character-in-a-name`,
`syntax-lexer/backtick-is-not-a-name` y
`syntax-lexer/zero-width-joiner-inside-a-name`.

El arnés tenía un defecto que salió aquí: `zyddt gen` antepone un banner de tres
líneas a la fuente de cada celda, así que una marca de orden de bytes declarada
al principio nunca lo estaba, y la celda no podía llegar a verde. El generador
escribe ahora la marca delante del banner.

---

## GLB-027 — La ayuda de Rust para `x°[1] 5` enseña `arr[i] = val`, una forma que no existe

**Estado:** **corregido 2026-09-19 (paso 3.6)** — la ayuda era el síntoma
**Encontrado por:** paso 2.3, 2026-09-15, al portar el rechazo a `zyjs`
**Familia:** `GLB-021`, `GLB-022` (ayudas que enseñan lo que no es)
**Decisión del autor (2026-09-19):** implementar — un nombre caliente es un ancla
de edición como cualquier otro.

`x = [1, 2]` y luego `x°[1] 5`, o `x°[1]$~ 5`, en los dos motores Rust:

```
error: expected '=' after index expression for indexed assignment
  = help: syntax: arr[i] = val  or  arr[i] += val
```

`COL-2` dice que `arr[i] = v` no existe, y el propio parser rechaza `arr[i] = v`
dos líneas antes con `indexed assignment does not exist`. La ayuda enseña
justo la forma retirada. `zyjs` rechaza igual desde el paso 2.3, **sin** esa
ayuda.

### Lo que se midió antes de tocar nada

A ese mensaje se llegaba por **una sola puerta**, y no era la redacción. El
despachador de sentencias trataba los dos nombres de forma distinta: `x[` sólo
entraba en `parse_assignment` si `is_indexed_assignment` veía un operador de
asignación tras el grupo de corchetes, mientras que `x°[` entraba **siempre**.
Y dentro de esa rama todo era ya un rechazo: el `matches!` que refusa la
asignación indexada cubría exactamente el mismo conjunto de tokens que el
`match` de debajo, así que el único brazo alcanzable del segundo era el `_`, y
las cuarenta líneas que le seguían — el desazucarado `arr[i] = val` →
`CollectionUpdate` — eran código muerto desde la decisión 6.

Lo que la asimetría le costaba al nombre caliente, medido en los tres motores:

| forma | antes | ahora |
|---|---|---|
| `x°[1]$~ 5` | **rechazada en los tres** | `[5, 2]` en los tres |
| `x°[1]` como sentencia | **rechazada en los tres**, señalando la línea siguiente | `[1, 2]`, como `x[1]` |
| `acc°[1]$~ 99` dentro de `@` | rechazada | `[99, 20]`, escribiendo en el `acc` del bucle |
| `>> x°[1] ¶`, `y = x°[1]` | ya funcionaban | sin cambio |
| `x°[1] = 5`, `x°[1] += 5` | «indexed assignment does not exist» | igual |

O sea: `x°[1]$~ 5` es la forma que declara `COLLECTIONS.md` y estaba rechazada
para nombres calientes en los tres motores, mientras la misma lectura funcionaba
en cualquier posición de expresión. `zymbol check` daba el mismo mensaje, así que
el LSP también. Uso real de `°[` en todo el workspace: **cero**.

### Lo que se hizo

Rust — `zymbol-parser`:
1. La rama `HotIdent` pide el mismo `is_indexed_assignment` que la rama `Ident`.
2. La rama de expresión de las dos comparte un método, `parse_expr_or_edit_statement`:
   la caliente devolvía un `Statement::Expr` pelado, así que darle la puerta sin
   esto le habría comprado a `x°[1]$~ 5` un parseo y **DI-01** otra vez — correr y
   no hacer nada en silencio.
3. El desazucarado lleva el anclaje: `flatten_receiver` devuelve un `EditRoot`
   (nombre + `hot` + `pre_hot`) en vez de un nombre pelado, y tanto el
   `Assignment` como el identificador raíz de `rewrite_edit_at_path` se
   construyen con él. `°` no es adorno sobre el receptor: dice en qué ámbito
   vive el nombre, y el desazucarado asigna a ese nombre.
4. El mensaje y su ayuda se borraron con el código muerto que los sostenía.

`zyjs` — la misma forma: fuera el rechazo que sólo miraba `hot`, y el receptor
lleva `hot` hasta `InPlaceEdit`, que define con `hotDef` cuando no hay nada que
actualizar, igual que `VarAssign`.

### Un texto por fallo, de propina

Al quitar la puerta, `x°[1 = 2` dejó de ir a `parse_assignment` y pasó a fallar
donde falla su gemelo frío — y ahí se vio que el corchete de índice sin cerrar
tenía **tres** redacciones repartidas entre los dos motores: la de
`expressions.rs`/`closeNav` con su ayuda, y sendos textos privados en la rama de
sentencia de cada motor, sin ayuda. El privado de Rust seguía vivo para
`x[1 2] = 5`. Los dos se retiraron: ahora las siete formas —`x[1 = 2`,
`x°[1 = 2`, `x°[1`, `x[1 2] = 5`, `x[1 2] $~ 5`, `x°[1 2] = 5`, `x[1>2 3] = 5`—
dan el mismo texto y la misma ayuda en los tres motores, y la ayuda del
navegador aparece cuando el índice trae un `>`, que es lo que decide
`is_nav_index` en Rust.

### Lo que queda rojo, y por qué no es esto

`syntax-variables/hot-index-without-operator` (`x°[1] 5`) pasa de `WORDING` a
`WRONG`, y el rojo **es ahora el mismo** que el de
`refusal/stray-literal-statement` (`x[1] 5`): los dos motores Rust refusan el
`5` suelto y `zyjs` lo ejecuta sin decir nada (ZYJS-021, registrado en el paso
2.3). La celda dejó de medir GLB-027 y mide un hallazgo que ya tiene el suyo.

**Puertas:** `cargo test` 1040/0; consensus 660/0; reject 42/42; expect 634+26,
0 stale; messages verde (línea base 618→616 de 934: dos textos retirados);
project, fmt y guide en línea base; barrido de parseo de `zyjs` idéntico sobre
2810 `.zy`. Matriz: 177 ids rojos, los mismos de antes.

---

## GLB-028 — Los parsers Rust añaden errores falsos en cascada y enseñan sus tokens internos

**Estado:** **corregido** — la cascada el 2026-09-19 (paso 3.7); los nombres de token, decididos y corregidos el 2026-09-25 (paso G5.5), y el operador en ejecución (paso G5.6)
**Encontrado por:** pasos 2.1 y 2.3, 2026-09-15
**Gravedad:** media: el lector recibe dos errores donde hay uno, y el segundo nombra el lexer por dentro
**Decisión del autor (2026-09-19):** las tres causas, sólo la cascada.

Tras el error real, los dos Rust siguen leyendo e informan de algo que no está mal:

| forma | error real | lo que añaden |
|---|---|---|
| `?? c { 'a'..5 => "x" _ => "y" }` | `expected char after '..' in range pattern` | `unexpected token: RBrace` |
| `:! ## { … }` | `expected error type name after '##'` | `unexpected token: RBrace` |
| `>> "a{b" ¶` | `unterminated string interpolation` | `unterminated string literal` (vuelven a leer la comilla de cierre como apertura) |
| `b = #2` | `invalid boolean literal: digit 2 …` | `expected expression, found Error("invalid boolean literal")` |
| `x[1] 5` | — | `unexpected token: Integer(5)`, el nombre de la variante de Rust |

`zyjs` para en el primer error. En varias celdas de `syntax-*` el mensaje ya es
el mismo en los tres y quedan en `DIVERGE` sólo por esa línea de más: los dos
patrones de rango de `syntax-control-flow`, `syntax-lexer/unterminated-string-interpolation`,
`syntax-try-catch/error-type-without-a-name`.

### Lo que se midió antes de tocar nada

Barrido de los 1258 programas mal escritos que hay (`ZyDDT/generated/` más
`zyquality/reject/`), contando diagnósticos por motor:

| superficie | programas con 2+ errores |
|---|---|
| `zymbol run`, `zytw` y `zyvm` idénticos | 12 |
| `zymbol check` — lo que ve el LSP | **41** |
| `zyjs` | 1, y es correcto |

El analizador cascadeaba **tres veces más** que el ejecutor, que es justo la
superficie donde un lector lo encuentra. Y no era una causa: eran **cinco**.

### Las cinco causas

**1 — `skip_statement` contaba las llaves desde donde falló.** La `{` que abrió
el cuerpo ya quedaba detrás, así que `depth` arrancaba en 0 y el salto **se
paraba en la `}` de cierre** en vez de tragarla. Es el escenario que el propio
comentario de la función decía haber arreglado en GLB-007 — sólo se había
arreglado el caso en que el fallo ocurre ANTES de la `{`, en la condición. El
salto recibe ahora el token donde empezó la sentencia y cuenta desde ahí.

**2 — y se comía la `}` del bloque que lo contiene.** El avance obligatorio del
principio tomaba la `}` sobre la que había fallado la sentencia, así que
`parse_block` tomaba por suya la del bloque de fuera y el módulo quedaba sin
cerrar: «expected '}' to close module body». Ahora no toca una `}` de nivel 0
cuando hay un `parse_block` esperándola y la sentencia ya avanzó algo; en el
nivel superior, donde nadie la espera, se sigue consumiendo o la recuperación no
avanzaría.

**3 — el lexer releía la comilla de cierre.** Tras «unterminated string
interpolation» no consumía la `"` que había parado la lectura, así que el token
siguiente empezaba una segunda cadena ahí y esa corría hasta el final del
fichero: «unterminated string literal», y una ayuda que manda cerrar con una
comilla que ya está escrita.

**4 — el bucle de imports avanzaba un solo token.** Los otros dos bucles de
recuperación saltan la sentencia entera desde GLB-007; éste se quedó atrás, así
que `<# ./2malo => m` informaba del `=>` que el primer error ya había dado por
inalcanzable.

**5 — el parser hablaba del token que el lexer ya había refusado.** El lexer
emite su diagnóstico y devuelve un `TokenKind::Error` con su carga dentro;
`run` y `build` paran ahí, pero `check` y el LSP siguen a propósito, y el parser
decía `expected expression, found Error("invalid float: '1.0e+'")` — la cadena
interna del lexer, en la grafía `Debug` de Rust, a un lector que no la pidió. Un
diagnóstico del parser que señala un token que el lexer ya refusó es siempre un
duplicado, y se descarta. **Ésta sola explica 26 de los 41.**

### Antes y después

| | antes | ahora |
|---|---|---|
| `run` con 2+ errores | 12 | **1** |
| `check` con 2+ errores | 41 | **4** |
| celdas | — | **5 verdes, 0 nuevas rojas** (176 → 171 ids rojos) |
| goldens | — | 4 encogen: 2→1, 13→7, 6→3, 6→3 |

El único que queda en `run` es `refusal/undefined-name-in-string-interpolation`,
y son dos errores **reales**, uno por cada nombre indefinido: `zyjs` da los dos
también. Ningún programa pasó de tener un error a no tener ninguno.

### Lo que NO se arregló, y por qué

**Los nombres de token internos los enseñan los DOS motores.** La ficha sólo
acusaba a Rust y eso era la mitad de la medida:

| | |
|---|---|
| Rust | `unexpected token: RBrace`, `expected pattern, found Star`, `unexpected token: FatArrow`, `expected expression, found Error(…)` |
| `zyjs` | `Expected FAT_ARROW, got 'string'`, `expected expression, found FatArrow`, `expected expression, found LBrace`, `Expected IDENT, got '2'` |

Decidido por el autor: fuera de este paso. Son decenas de sitios en cada motor y
cada uno pide decidir cómo se llama ese token en el idioma del lenguaje.

**Cortar la cascada puso 4 celdas en verde, no 11.** Tres de `syntax-control-flow`
pasaron de `DIVERGE` a `WORDING`: ya no sobra ninguna línea, y lo que queda es
que `zyjs` **no tiene** los tres mensajes, que son los buenos —
`expected '=>' after pattern`, `expected ']' to close list pattern`,
`'_?' requires a condition` con su ayuda — y contesta con nombres de token. Eso
lo cuenta el inventario de `zyquality/messages/` y no es esta cascada.

**Y una quinta celda se puso verde de propina**, `runtime-modules-scripts/module-with-parse-errors`,
por la causa 2.

### Los nombres de token — medido, decidido y corregido el 2026-09-25 (paso G5.5)

**Medido** ejecutando los 1305 programas mal escritos que hay (`ZyDDT/generated`,
`zyquality/reject` y `corpus/errors`) por `zymbol check` y por `zyjs`, y buscando en
los diagnósticos cualquier variante del `TokenKind` de Rust o tipo de token de
`zyjs`. No era de un solo motor: `zyjs` **imitaba a propósito** los nombres de
Rust (`RUST_TOKEN_NAME`) para que el texto coincidiera, así que los dos enseñaban
lo mismo:

| frase | en los dos motores | sólo Rust | sólo `zyjs` |
|---|---|---|---|
| `expected expression, found X` / `unexpected token: X` / `expected pattern, found X` | `Assign` (3 programas), `Eq` (2), `RBrace`, `RBracket`, `RParen`, `Comma`, `Hash`, `And` | `Tilde`, `Integer(5)`, `Star` | `Lt` (el `</` sin implementar) |

Y en los goldens del corpus había más: `LBrace` (14), `Pipe` (6), `Dot`, `Output`.

**Decidido:** el token se cita **como se escribe**, entre comillas, como ya hacían
`expected ')' after expression` y los demás mensajes que citan un símbolo. Un
literal de carácter o de cadena lleva sus propias comillas y no se envuelve otra
vez.

**Corregido:** `TokenKind::quoted` y `TokenKind::spelling` en `zymbol-lexer`, con
la grafía canónica de cada una de las 129 variantes, en los cuatro sitios del
parser que citaban un token. `zyjs` usa la misma tabla (`Parser.tokenSpelling`) en
sus tres sitios, y `RUST_TOKEN_NAME` desaparece. `found Assign` es ahora `found
'='`; `unexpected token: Integer(5)`, `unexpected token: '5'`; `found RBrace`,
`found '}'`. Barrido de parseo de los 2908 `.zy`: estado idéntico, y sólo cambia el
texto de 35 errores que ya lo eran. Diez goldens de `corpus/i18n/` y el ejemplo de
`REFERENCE.md` se editaron a mano. Sale `unexpected token: §` de la línea base de
mensajes (595 → 594).

Al medir salió [`ZYJS-033`](zyjs.md), anterior a esto: ante `?? 3 { * => 1 }` Rust
dice `expected pattern` y `zyjs` `expected expression`. Y
`corpus/i18n/test_database.expected`, que nadie compara (`ENVIRONMENT`), no se
parece en nada a lo que el programa hace hoy: registra errores de un parser viejo,
y el programa corre.

### El operador en ejecución — corregido el 2026-09-25 (paso G5.6)

Los tres motores decían `cannot compare values with operator 'Lt': Char and Int`
—y `'Le'`, `'Gt'`, `'Ge'`—, en 47 programas del barrido: el nombre de la variante
de `BinaryOp`, en grafía `Debug` en el TW, como literal en la VM y copiado en
`zyjs`. Lo mismo en las cuatro frases de cadena contra número (`cannot compare
string 'a' with integer 5 using operator 'Lt'`). Decidido: el operador **como se
escribe**. Ahora es `operator '<'`, en los tres: el TW usa el `Display` que
`BinaryOp` ya tenía, la VM pasa el símbolo, y `zyjs` el operador que ya tenía en
la mano.

Esas cuatro frases imprimen el **valor** y no el tipo, y no es un descuido
frente a `GLB-033`: la comparación está definida cuando la cadena es un número
en cualquier escritura, así que el refuso habla de ese texto concreto. Lo dice el
comentario de `zyjs`, y se queda.

Ningún golden ni documento citaba el nombre viejo. Dos celdas nuevas en
`runtime-operators`, `cannot-compare-values-of-these-types` y
`cannot-compare-string-with-integer`; el eje queda 16 de 16.

---

## GLB-029 — Formatear una cadena que parece un número: el TW la rechaza y la VM la formatea

**Estado:** **corregido el 2026-09-15** (paso 2.15e): se acepta en los tres motores
**Encontrado por:** paso 2.8, 2026-09-15, al portar a `zyjs` las comprobaciones de los formatos

| forma, con `v = "12.5"` | `zytw` | `zyvm` | `zyjs` |
|---|---|---|---|
| `#,\|v\|` | error: `format expressions only work with numbers, got String("12.5")` | `12.5` | `12.5` |
| `#.2\|v\|` | `12.5` | `12.5` | `12.5` |
| `#!2\|v\|` | `12.5` | `12.5` | `12.5` |

El TW acepta una cadena numérica al redondear y al truncar (su texto dice «numbers
or numeric strings») y la rechaza al dar formato con separadores; la VM la acepta
en los tres. Una cadena que no es un número (`"x"`) y un Bool son error en los tres
motores desde el paso 2.8.

### Qué hay que decidir

¿Los operadores de formato (`#,`, `#^` y sus variantes) aceptan una cadena que se
lee como número, como ya hacen `#.` y `#!`? ¿O ninguno la acepta?

*Decidido el 2026-09-15:* **se acepta en todos los motores**, como ya hacen `#.` y
`#!`. Cambia el TW (paso 2.15e).

*Corregido el 2026-09-15 (paso 2.15e).* `eval_format` del TW acepta una cadena que
se lee como número, con la misma lectura que el redondeo: recortada y con cifras de
cualquier escritura. Los tres motores dan la misma salida con `"1234.5"`, `"1234"`,
`" 42 "`, `"१२३४"` y `"1e3"` en `#,`, `#,.2`, `#^` y `#.1`. Una cadena que no es un
número sigue siendo error en los tres, con texto y kind pendientes de 3.5 y 4.1. La
celda pasa a `AGREE`.

### Qué lo sujeta

`runtime-format-convert/format-a-numeric-string`, que sólo pide que coincidan.

---

## GLB-030 — Dentro de un bloque TUI (`>>| { … }`) el analizador de Rust no comprueba nada

**Estado:** **corregido 2026-09-19 (paso 3.8)** — y eran tres huecos, no uno
**Encontrado por:** el paso 2.17, 2026-09-15, al cargar `emoji.zy` en `zyjs`

`TypeChecker` de `zymbol-semantic` no desciende al cuerpo de un `>>| { … }`: su
único brazo para `Statement::TuiBlock` es `check_top_level_exit`. Todo lo que ese
paso comprueba queda apagado dentro del bloque. Medido con el mismo programa,
dentro y fuera:

| forma | fuera del bloque | dentro de `>>\| { … }` | `zyjs` |
|---|---|---|---|
| `x = f(1)` con `f(a, b)` | `error: function 'f' expects 2 argument(s), but 1 were provided` | nada | error |
| `a $+ "t"` con `a = [1, 2]` | `error: cannot append String to [Int]: type mismatch` | nada | error |
| `>> "{nada}" ¶` | `error: undefined variable 'nada' in string interpolation` | nada | error |
| `@ i:1..c` con `c` calculada | `warning: range direction is decided at runtime…` | nada | aviso |

Es la cuarta vez que aparece la misma forma de fallo: un brazo que no desciende
apaga TODAS las comprobaciones de ese paso, no una. `variable_analysis`,
`last_use`, `loop_context` y `def_use` sí bajan al cuerpo, y por eso los avisos
de variable no usada sí salen dentro del bloque — que es lo que hace difícil de
ver el hueco.

Sale a la luz porque `web/examples/graphics/mandelbrot/emoji.zy` es un programa
TUI entero: `zyjs` da allí dos avisos de dirección de rango correctos y Rust
ninguno, y `web/tests/test_check.mjs` lo cuenta como regresión de paridad
(0/1 → 0/2) desde que `zyjs` sabe leer `_🔑` (paso 2.17).

### Qué hay que decidir

¿Se hace descender al analizador de tipos por el cuerpo del bloque TUI —un
`self.check_block(&tb.body)` en ese brazo—, con lo que aparecerán diagnósticos
nuevos en los programas TUI del corpus y de los ejemplos? ¿O el bloque TUI queda
declarado como zona sin comprobar?

*Decidido el 2026-09-15:* **se corrige en F3**, con los demás textos y
comprobaciones de Rust, midiendo antes cuántos diagnósticos nuevos aparecen en el
corpus, en los ejemplos y en las aplicaciones LDV — un bloque TUI es el cuerpo
entero de varios programas.

La línea base de `web/tests/test_check.mjs` se regraba a `0 2` para `emoji.zy`
en el mismo paso 2.17, con esta causa escrita: los dos avisos son de `zyjs` y son
correctos; lo que falta es el lado Rust. La divergencia la sujetan esta ficha y
su celda, no un número en un fichero.

### Qué lo sujeta

`refusal/undefined-name-inside-a-tui-block`, roja: `zyjs` la refusa en estático y
los dos motores Rust llegan a intentar abrir la pantalla alterna.

### Lo que se midió antes de tocar nada: eran TRES huecos

`check_statement` no tenía brazo para `TuiBlock` —lo que decía la ficha— **ni
para `OutputPos` (`>>~`) ni para `Sleep` (`@~`)**. Los tres caían en el mismo
`_ => {}`. `>>~` se escribe **539 veces** en el corpus y los ejemplos y no había
nada mirando ni sus posiciones ni lo que imprime. `zyjs` comprueba los tres.

| forma | `zytw` antes | `zyjs` | `zytw` ahora |
|---|---|---|---|
| `>>\| { x = f(1) }` con `f(a,b)` | nada | error | error |
| `>>\| { >> "{nada}" ¶ }` | nada | error | error |
| `>>~ (nada, 1) > "A"` | nada | error | error |
| `>>~ (1,1) > f(1)` | nada | error | error |
| `@~ nada` | nada | error | error |
| `@~ f(1)` | nada | error | error |

El cuerpo del bloque entra con ámbito propio, porque `execute_block` empuja uno:
un nombre definido dentro no existe después, y este paso tiene que decir lo
mismo que los demás.

### Lo que apareció al encenderlo

Barrido de los 154 ficheros con `>>|`, `>>~` o `@~` (corpus, `project`,
ejemplos, generados de ZyDDT y las ocho aplicaciones): de 15 líneas de
diagnóstico a **239**, ninguna perdida. Son **tres hechos**:

**1. Los 110 ficheros de `mandelbrot`, dos avisos de dirección de rango cada
uno.** Es exactamente para lo que era el paso: `@ y:1..medio` con `medio`
sacado del tamaño del terminal. `zyjs` ya los daba y Rust no. **Ahora
coinciden**, que es lo que la ficha pedía.

**2. Los mismos 110, un `type mismatch: 'marca' was String but assigned Char`.**
También cierto: `trazo = " .:-=+*#%"` es String y `trazo[paso]` es Char. Ver
[[GLB-043]]: `zyjs` tiene la regla y no la dispara aquí porque sólo compara
literal contra literal.

**3. Un fallo real en ZyBank, a la primera.** `pantalla/tui.zy:595` escribía
`@! principal` donde el salto con etiqueta se escribe `@:principal!`. Ver
[[GLB-041]]. Corregido en el mismo paso, por decisión del autor.

Ningún fichero del corpus y ninguna otra aplicación cambian.

**Puertas:** `cargo test` 1040/0; consensus 660/0; reject 42/42; expect 634+26,
0 stale; messages, project, fmt y guide en línea base; las seis suites de `web/`
en verde. Matriz: 171 → 170 ids rojos, y la celda que sujetaba esta ficha en
verde.

---

## GLB-031 — Espacios dentro de un operador de formato: Rust los acepta y `zyjs` los refusa

**Estado:** **decidido y corregido el 2026-09-16** (paso 3.1c): el operador va junto
**Encontrado por:** el paso 3.1b, 2026-09-16, midiendo los vecinos de [[ZYJS-026]]

Con `v = 1234.5678`:

| forma | `zytw`, `zyvm` | `zyjs` |
|---|---|---|
| `#,. 2\|v\|` | `1,234.57` | refusa |
| `#. 2\|v\|` | `1234.57` | refusa (`expected a decimal count after '#.'`) |
| `#, .2\|v\|` | `1,234.57` | refusa (`expected '\|' after format operator '#,'`) |
| `#,.2 \|v\|` | `1,234.57` | refusa |
| `#.2 \|v\|` | `1234.57` | refusa (`expected '\|' after precision`) |

El lexer de Rust lee `#,`, `.`, `2` y `|` como tokens separados y el parser los
junta, así que cualquier espacio entre ellos pasa. El de `zyjs` lee el operador
entero, con su cuenta, de una pasada y sin espacios. Ningún documento dice si
`#. 2|v|` es una forma del lenguaje o una permisividad del parser: `GUIDE.md`
escribe siempre el operador junto.

No es una diferencia de texto: `zyjs` refusa programas que los dos motores Rust
ejecutan.

### Qué hay que decidir

¿Un operador de formato admite espacios entre sus piezas (`#.`, la cuenta, el
`|`)? Si sí, `zyjs` los salta. Si no, los dos Rust los refusan. Hasta decidirlo no
hay celda: cualquier verde elegiría por el autor.

*Decidido el 2026-09-16:* **no, el operador va junto.** `#.2|v|` es un símbolo,
como `$+` o `>>`.

### Corregido el 2026-09-16 (paso 3.1c)

Medido antes: ningún `.zy` del workspace ni ningún documento escribe un espacio
dentro de un operador de formato, así que nada dependía de la permisividad.

El parser de Rust comprueba ahora que las piezas se tocan —el fin de una en bytes
es el principio de la siguiente—: el operador, el `.` o `!` de la precisión, la
cuenta y el `|` que abre el valor. Un blanco o un comentario entre dos piezas se
refusa con el diagnóstico de la pieza que no está donde debe, que son los mismos
textos que `zyjs` ya daba: ningún mensaje nuevo.

| forma | los tres motores |
|---|---|
| `#. 2\|v\|`, `#! 2\|v\|`, `#./*c*/2\|v\|` | `expected a decimal count after '#.'` (o `'#!'`) |
| `#,. 2\|v\|`, `#^! n\|v\|` | `expected a decimal count after '#,'` (o `'#^'`) |
| `#.2 \|v\|` | `expected '\|' after precision` |
| `#, .2\|v\|`, `#,.2 \|v\|`, `#, \|v\|` | `expected '\|' after format operator '#,'` |
| `#.2\| v \|` | corre: los blancos son del valor |

Texto, ayuda y línea coinciden en los tres; en cinco formas la columna de `zyjs`
es la del operador y no la de la pieza, de la familia registrada en
[[ZYJS-024]]. `GUIDE.md` § Number Formatting lo documenta («An operator is
written together»). Las doce formas correctas —`#.2`, `#.n`, `#!2`, `#!n`,
`#,.2`, `#,.n`, `#,!2`, `#,!n`, `#^.2`, `#^.n`, `#^!2`, `#^!n`— siguen corriendo
igual en los tres. `cargo test` 1039/0, el formateador P1–P4 sin fallos.

### Qué lo sujeta

Cinco celdas en `syntax-format-convert`, verdes: `blank-inside-a-round-operator`,
`blank-before-the-bar-of-a-round`, `blank-inside-a-format-operator`,
`comment-inside-a-round-operator` y `blanks-inside-the-bars-are-the-value`.

---

## GLB-032 — REFERENCE y GUIDE prometen capturar un error blando con `:! ##Tipo`, y ningún motor lo hace

**Estado:** **decidido y corregido el 2026-09-16** (paso 3.2c): estaban mal las frases
**Encontrado por:** el paso 3.2, 2026-09-16

`interpreter/REFERENCE.md` (§ soft errors): *«test it with `$!`, propagate it with
`$!!`, or catch it with `!? … :! ##Kind`»*. `GUIDE.md` (§ standard library):
*«that you test with `$!` or catch with `!?`»*.

Medido en los tres motores, un error blando no se captura nunca con `:!`:

- dentro de un `!?`, el valor no se lanza y el `:!` no se ejecuta;
- con `v$!!` dentro de una función, el error vuelve al llamante **como valor**
  (`>> f()` imprime `##IO(…)`), y el `:!` que rodea la llamada no lo ve;
- con `v$!!` en el nivel superior, el programa termina ([[ZYJS-027]]).

`LLM.md` § 9 y la cabecera de `axes/runtime-errors.toml` (medida el 2026-09-14)
dicen lo contrario que las dos frases: un error blando es un valor, «a `:!`
never sees them, because nothing was thrown».

### Qué hay que decidir

¿Están mal las dos frases —se corrigen para decir que un error blando se
comprueba con `$!` y se propaga con `$!!`, pero no se captura con `:!`— o está mal
el comportamiento, y un `$!!` debería **lanzar** el error para que un `:!` lo
capture?

*Decidido el 2026-09-16:* **están mal las frases.** El comportamiento de los tres
motores es el del lenguaje, y es lo que ya decía `LLM.md` § 9.

### Corregido el 2026-09-16 (paso 3.2c)

Buscadas todas antes de tocar ninguna, eran **tres** y no dos:

- `REFERENCE.md` § soft errors: *«or catch it with `!? … :! ##Kind`»* → se
  comprueba con `$!` y se propaga con `$!!`; es un valor, así que un `:!` no lo ve,
  ni siquiera uno que rodee la llamada.
- `GUIDE.md` § convención de errores de la biblioteca: *«that you test with `$!` or
  catch with `!?`»* → se comprueba con `$!`; `!? … :!` no lo captura.
- `GUIDE.md` § `std/db`: *«catchable with `!? … :! ##DB`»*, la misma promesa para
  `##DB`, que no nombraba la ficha.

`REFERENCE.md` línea 526 dice que un error *lanzado* se captura con `!?`, y es
verdad; no se toca. El ejemplo de § Try / Catch / Finally tiene un `:! ##IO` entre
varios `catch` tipados: es sintaxis válida y no afirma nada sobre errores blandos.
La suite de GUIDE sigue con sus tres fallos de siempre.

---

## GLB-033 — Los mensajes de error nombran los tipos con un vocabulario que `#?` ya no usa

**Estado:** **corregido el 2026-09-18** (paso 3.5, en cinco sub-pasos)
**Encontrado por:** el paso 3.4, 2026-09-16, cerrando [[ZYTW-004]]

`#?` nombra los tipos igual en los tres motores. Los mensajes de la biblioteca
estándar y de varios operadores los nombran con otro vocabulario, también igual
en los tres:

| valor | `#?` | mensajes de error |
|---|---|---|
| `[1, 2]` | `##]` | `##[]` |
| `#[1, "x"]` | `##[` | `##[]` |
| `(1, 2)` | `##)` | `##()` |
| `#(k: 1)` | `##(` | `##(name:)` |
| `x -> x` | `##->` | `##fn` |

Los escalares (`###`, `##.`, `##"`, `##'`, `##?`, `##_`) coinciden. La diferencia
está en las colecciones y las funciones: la taxonomía de `#?` es la de v0.0.9
(`zymbol-design/COLLECTIONS.md`) y los helpers que construyen los mensajes
—`Value::type_name()` en el TW, `Value::zymbol_type_name()` en la VM, y seis
literales en `zyjs`— son anteriores. Se usan en unos 90 sitios de Rust.

No es una divergencia entre motores —las celdas están de acuerdo—, así que el
gate no lo ve. Es un diagnóstico que dice `cannot bind ##[]` a quien, preguntando
con `#?`, oye `##]`.

### Qué hay que decidir

¿Los mensajes pasan a nombrar los tipos como `#?` (`##]`, `##[`, `##)`, `##(`,
`##->`), en los tres motores? ¿O se quedan como están?

*Decidido el 2026-09-16:* **con nombres, como el analizador** —ni los símbolos
de `#?` ni los antiguos—. Y con él, lo que faltaba para escribirlos en ejecución:

| valor | nombre en un mensaje |
|---|---|
| escalares | `Int` `Float` `String` `Char` `Bool` `Unit` `Error` |
| `[1, 2]` | `[Int]`, calculado de los elementos |
| `#[1, "x"]` | `[Any]` |
| `[]` | `[?]` |
| `[[1], [2, 3]]` | `[[Int]]` |
| `(1, "a")` | `(Int, String)` |
| `#(k: 1)` | `#(k: Int)` — y el analizador pasa a decirlo así también |
| una función o una lambda | `Function` |

Decidido a la vez para el paso 3.5: los mensajes que el TW escribía con `{:?}`
(`got Float(1.5)`) usan **la redacción específica del TW con el nombre del tipo**
en los tres motores (`step must be an integer, got Float`); la VM deja su
genérico `this needs X and got Y`.

Sub-pasos: 3.5a nombrador y los `{:?}` del TW · 3.5b la VM · 3.5c `zyjs` · 3.5d la
biblioteca estándar (`##[]`, `##fn`) · 3.5e el diccionario en el analizador.

### 3.5a — 2026-09-16

`zymbol_common::typeword` guarda la tabla, con las reglas de las colecciones en
un solo sitio; el TW la usa con `Value::type_label()`. Los 39 mensajes del TW que
formateaban un valor con `{:?}` escriben su tipo: `map requires array, got
#(k: Int, j: [Int])`, `$/ requires a string on the left, got [?]`. Los otros
cuatro `{:?}` del TW no formatean un valor (un operador del AST, una ruta, la lista
de tipos de `mat::`, que es del 3.5d).

El TW tenía ya otros dos nombradores, y quedan para los sub-pasos que tocan a su
contraparte: `type_ident` (`Int`, `Array` — el de la VM) y `type_word` (prosa:
`integer`, `lambda`).

Medido: ZyDDT sigue en 258, como se esperaba —la VM aún dice otra cosa—; en tres
celdas `WORDING` el TW y `zyjs` ya dicen lo mismo (`index-must-be-an-integer-got`,
`range-bounds-must-be-integers-got-and`, `step-must-be-an-integer-got`).
`cargo test` 1040/0, consensus 660/0, `reject`, `expect`, el inventario y las
siete aplicaciones, en verde.

### 3.5b — 2026-09-16

La VM deja su genérico `this needs X and got Y` en 50 sitios y dice lo que dice
el TW, con `Value::type_label`. Lleva variante propia, `VmError::TypeMsg`, para
no perder la familia `##Type` que daba `TypeError`. Dos instrucciones nuevas de
comprobación —`CallableCheck`— dan las palabras del TW a `5 |> v` y a `v[1](2)`,
y map/filter/reduce comprueban la función **antes** del array, como el TW: eso
corrigió además un comportamiento, `[] $> 5` respondía `[]` en la VM.

Un texto por fallo (decidido el 2026-09-16): la VM compila `v[1]` y `v[1>1]` a
una sola instrucción, así que los dos textos que tenía el TW para cada fallo
pasan a ser uno —`cannot index into X — expected array, tuple, or string`,
`index must be an integer, got X`— y `a String addresses a dictionary key, and
this is X` cubre ahora también `v["k"]` sobre una lista. ZyDDT 258 → 226.

### 3.5c y 3.5d — 2026-09-18

`zyjs` dice ya, en los mismos términos, lo que dicen los dos Rust en los
operadores de colección y de orden superior: una tabla por operador sustituye a
`${op} not supported on ${tipo}` en veinte sitios, y `typeLabel` nombra el tipo
como el analizador.

Y la barrida de este hallazgo: **ningún mensaje de los tres motores nombra ya un
tipo con un símbolo**. Cambian los patrones de desestructuración (`[ … ]`,
`( … )`, `#(…)`), el punto sobre lo que no es un diccionario, `$~`, `$*`,
`term::width`, `@~`, `db: cannot bind` y `mat::`, que además volcaba el `Debug`
de una lista de símbolos (`["##\""]`). Un golden del corpus lo recogía y se
regrabó: `mat::sqrt: incompatible argument type(s) String`.

Por el camino, dos correcciones de camino y un hallazgo: en `zyjs`, `v[1]$~ 9`
sobre un Int llegaba a la aritmética de índices y decía `tuple index out of
bounds`, y ahora dice lo que dicen los otros dos; y [[ZYJS-028]], que **acepta**
`"ab"$* 1.5` y `"ab"$* -1`, que los dos Rust refusan.

ZyDDT 226 → 202. `cargo test` 1040/0, consensus 660/0, `reject` 42/42, `expect`
634+26 (con ese golden), el inventario sin nada nuevo, las siete aplicaciones,
los 216 ejemplos, `test_check`, `test_agents`, `test_manual` y el barrido de
parseo de los 1189 `.zy`, idéntico.

### 3.5e — 2026-09-18

El analizador nombra el diccionario `#(k: Int)`, como se escribe y como lo
nombran ya los mensajes de ejecución; decía `(k: Int)`, que se lee como una
tupla posicional con etiquetas. Cambia en los dos sitios que lo construyen: el
`ZymbolType::name` de `zymbol-semantic` y el `operandTypeName` de `zyjs`.

Con esto el hallazgo queda cerrado: **un solo vocabulario de tipos en los tres
motores, en los mensajes de ejecución y en los del analizador**. El eje
`operator`, que es el que más los nombra, está en 252 de 252.

Medida final del paso 3.5 completo: la matriz baja de 258 rojas a **198**.

---

## GLB-034 — Llamar a un nombre que no guarda una función: tres textos, y el del TW dice que no existe

**Estado:** **corregido el 2026-09-22 (paso G4.2)**, decidido por el autor el mismo día
**Encontrado por:** el paso 3.5b, 2026-09-16, dando a la VM los textos del TW

```zymbol
t(v) {
    <~ v(2)
}
>> t(5) ¶
```

| motor | |
|---|---|
| `zytw` | `undefined function: 'v'` |
| `zyvm` | `this needs Function and got Int` |
| `zyjs` | `'v' is not a function` |

`v` sí está definido: es un parámetro, y vale 5. El texto del TW manda a buscar
una función que no falta.

Cuando el callee es una **expresión** (`v[1](2)`) los tres dicen ya
`expression is not callable` (paso 3.5b). Este es el caso del **nombre**, que el
compilador de la VM distingue —no emite `CallableCheck` para él, a propósito—
porque los tres lo dicen de forma distinta y no hay decisión.

### Decidido y corregido — 2026-09-22 (paso G4.2)

**`'v' is not a function`, y familia `##Type` en los tres.** Nombrar el nombre
es lo único que sirve en una línea con varias llamadas; el tipo que resultó
tener, no.

Medir añadió algo que la ficha no decía: **la familia también divergía**. El TW
y `zyjs` contestaban `##_` y la VM `##Type`, así que un `!?` clasificaba el
mismo programa de dos maneras. `##Type` es lo que D1 manda.

| motor | qué cambió |
|---|---|
| `zytw` | distingue ahora el nombre que **existe** del que no: sólo el primero llega aquí, porque el analizador refusa el segundo, pero la distinción se hace igual — un diagnóstico que depende de que otro pase haya corrido antes está a un fallo de mentir |
| `zyvm` | el compilador **no emitía** `CallableCheck` para un nombre, a propósito, por no haber decisión. Ahora emite `CallableCheckNamed`, una instrucción nueva que lleva el nombre en el pool, porque la que había no tenía ninguno que imprimir |
| `zyjs` | lanzaba un `ZyError` pelado, sin familia |

### Qué lo sujeta

`runtime-functions-hof/a-name-that-holds-something-else-is-called`, roja.

---

## GLB-035 — `°x` indexado: los dos motores Rust hablan del prefijo y `zyjs` de la asignación indexada

**Estado:** **corregido el 2026-09-23 (paso G5.1)** en sus dos mitades; la tercera forma, `°x` suelto en `zyjs`, el 2026-09-25 (paso P4.4)
**Encontrado por:** paso 3.6, 2026-09-19, barriendo las formas vecinas de `GLB-027`
**Familia:** `GLB-027` (el nombre caliente indexado), pero el prefijo, no el sufijo

Con `x = [1, 2]`:

| forma | `zytw` / `zyvm` | `zyjs` |
|---|---|---|
| `°x[1] = 5` | `'°name' is only valid as an assignment target` <br> help: `use '°x += n' to anchor accumulation above the nearest loop` | `indexed assignment does not exist: 'x[…] =' is not a form of Zymbol` <br> help: `use 'x[i]$~ value' to modify in place …` |
| `°x[1] 5` | el mismo rechazo del prefijo | **lo ejecuta** y no dice nada |
| `>> °acc[1] ¶` dentro de `@` | imprime `10` | `` `°` has no effect in output context — use `>> x ¶` `` |

Tres desacuerdos en tres formas. El primero es el que importa: **el de `zyjs` es
el mejor de los dos** —`°x[1] = 5` es la asignación indexada, y lo que hay que
decirle al lector es que esa forma no existe, no dónde puede ir un `°`—, pero
el de Rust tampoco es falso. El segundo es la familia
`refusal/stray-literal-statement`. El tercero es una divergencia de
comportamiento: el TW lee `°acc[1]` y `zyjs` refusa el `°` en `>>`.

El paso 3.6 **no lo tocó**: `°x` no llega a `parse_expr_or_edit_statement` en
Rust —su rama no acepta operadores `$`— y el arreglo del sufijo no lo movió.

### Decidido y corregido — 2026-09-23 (paso G5.1)

**1. `°x[1] = 5` dice lo que dice `x[1] = 5`.** En palabras del autor: *«x[1] = 5
es incorrecto, lo correcto es x[1]$~ 5, entonces el °x[1] = 5 también es
incorrecto»*. Lo que estaba mal era el **orden**: el parser miraba el marcador
antes que la forma, así que el mismo fallo tenía una frase con `°` y otra sin
él. El caso del `[` ya estaba contemplado para un identificador normal; faltaba
en la rama del prefijo.

**2. `>> °acc[1] ¶` se rechaza**, como hacía `zyjs`. Un `°` ancla una
**definición** por encima del bucle, y una lectura no define nada.

Medirlo acotó mucho el trabajo: `>> °acc ¶` **ya lo rechazaban los tres**. La
divergencia era sólo con algo detrás del nombre, porque el guarda miraba la
expresión y no el nombre bajo ella.

**Y trajo una distinción que no estaba en la ficha.** El primer arreglo rompió
`syntax-variables/hot-index-edit`, que declara —y los tres motores cumplían— que
`acc°[1]` **sí se lee**: `x°[i]$~ v` es una edición legítima. Prefijo y sufijo no
son la misma pregunta: `°x` ancla **encima** del bucle y `x°` ancla **en** él, así
que leer a través del primero pide un anclaje que una lectura no puede dar. El
guarda distingue los dos.

| forma | los tres, ahora |
|---|---|
| `x[1] = 5` | `indexed assignment does not exist: 'x[…] =' …` |
| `°x[1] = 5` | **lo mismo** |
| `>> °acc ¶` | `` `°` has no effect in output context — use `>> acc ¶` `` |
| `>> °acc[1] ¶` | **lo mismo** |
| `>> acc°[1] ¶` | lee — es la mitad de lectura de `x°[i]$~ v` |
| `°n += i` en un bucle | sigue funcionando, que era la condición del autor |

`zyjs` decía `use '>> x ¶'` con una `x` **literal** en vez del nombre; ahora lo
saca del token siguiente, porque el prefijo lexea a un centinela sin nombre.

### Lo que queda

`°x` **suelto** como sentencia: Rust dice `'°name' is only valid as an assignment
target` y `zyjs` dice `undefined variable 'x'`. El intento de darle la regla a
`zyjs` no llegó a ejecutarse —su `undefined variable` sale de otra pasada,
anterior al punto donde el centinela se consume— y **el guarda se retiró en vez
de dejarlo muerto**, que es la lección de [[ZYTW-006]]. `syntax-expressions/hot-name-outside-an-assignment`
sigue roja por eso, y ahora se sabe dónde hay que mirar.

### Qué lo sujeta

Nada todavía: no hay celda. Las formas están medidas en los tres motores.

### `°x` suelto — corregido el 2026-09-25 (paso P4.4)

El guarda está ahora en `_parseStmt`, donde **entra** el centinela: `°x` lexea a un
`IDENT` vacío marcado `hot` seguido del nombre, y el parser lo leía como **dos**
sentencias. El error llegaba después, como `undefined variable`, desde una pasada
que ya no veía el `°`. Con el guarda, si detrás del nombre no viene un operador de
asignación ni un `[`, `zyjs` refusa con el texto y la ayuda de Rust. Barrido de
parseo de los 2926 `.zy`: cambia un solo fichero, el de la celda. Siguen funcionando
`°t += i`, `°t = i` y `°t++`, y `°x[1] = 5` dice lo mismo que `x[1] = 5`.

Al medir apareció una forma que ninguna decisión cubría: `y = °x + 1`, un `°`
prefijo en una lectura dentro de una expresión. Los tres motores la aceptan.

**Decidido el 2026-09-25: se permite.** Es el modismo del acumulador,
`filas = °filas$+ fila`, que tiene 30 usos en las aplicaciones LDV (ZyBank, la
serpiente, el curso). La regla de arriba queda como estaba: se refusan la salida
(`>> °acc ¶`) y la sentencia suelta. `zyjs` refusaba la lectura en la condición de
`?` y de `_?` (`expected '{' to start block`) porque ahí parseaba sin
yuxtaposición. Ahora `parseCond` usa el mismo camino que la parte derecha de una
asignación cuando la condición empieza por el centinela. Tres celdas en
`syntax-expressions`, que queda 18 de 18.

---

## GLB-036 — Un corchete de índice sin cerrar en posición de expresión: Rust y `zyjs` eligen distinta ayuda

**Estado:** **corregido 2026-10-05 (paso P3.1)** — sin decisión: la regla de Rust es la referencia
**Encontrado por:** paso 3.6, 2026-09-19
**Gravedad:** baja: el mismo texto, distinta ayuda; ninguna de las dos es falsa

`>> x[1 = 2 ¶` y `y = x[1 = 2` — el índice no trae `>`:

| | texto | ayuda |
|---|---|---|
| `zytw`, `zyvm` | `expected ']' after index` | `array indexing must use brackets: arr[index]` |
| `zyjs` | `expected ']' after index` | `array indexing must use brackets: arr[index] or arr[i>j]` |

Los dos motores tienen las **mismas dos** ayudas y las reparten distinto. Rust
decide con `is_nav_index`, una mirada adelante antes de consumir el `[`, así que
para un índice sin `>` da la ayuda llana; `closeNav` de `zyjs` da la del
navegador siempre que no sea un destino de tubería ni una extracción.

Con un `>` dentro (`>> m[1>1 ¶`) los dos dan la del navegador y coinciden — es
lo que hace verde a `syntax-index-nav/navigation-left-open`.

El paso 3.6 alineó las **rutas de sentencia** de los dos motores con esta misma
regla (`x[1 2] = 5`, `x°[1 = 2`, `x[1>2 3] = 5` coinciden ahora en los tres), y
al hacerlo dejó a la vista que la ruta de expresión no la sigue.

### Qué hay que decidir

Nada de diseño: es cuál de las dos reparte bien. Si la regla es la de Rust
—ayuda del navegador sólo cuando el índice navega—, `closeNav` tiene que
preguntar lo mismo que ya pregunta la rama de sentencia de `zyjs`.

### Qué lo sujetaba

Nada: `syntax-index-nav/navigation-left-open` sólo cubría el caso con `>`, que coincidía.

### Corregido el 2026-10-05 (paso P3.1)

Medido antes, en posición de expresión: `zyjs` daba la ayuda del navegador a **todo** índice sin
cerrar (`>> x[1 = 2 ¶`, `y = x[1`, `>> x[1 2] ¶`, `f(x[1 = 2)`…), y a un rango sin cerrar
(`>> x[1..2 ¶`) le daba el texto `expected ']' after flat extraction`, que en Rust sólo sale tras un
`;`. Las rutas de sentencia ya coincidían.

La causa: Rust decide con `is_nav_index` **antes** de leer el `[`, y `zyjs` decidía por lo que había
parseado, y construye el mismo nodo `flat` para un rango que para una lista con `;`. Ahora
`isNavIndexAhead` (`web/src/zymbol/zymbol.js`) es `is_nav_index` token a token —un `[` más, o un
entero, un nombre o una cadena literal seguidos de `>`, `;` o `..`, un `-entero` igual, o un `(…)`
seguido de `>`; un nombre caliente y una cadena con interpolación no son átomo, como en Rust—, y
`closeNav` elige con esa respuesta. Medido en los tres: 17 formas iguales (sin `>`, con `>`,
rango, `;`, `a + 1 ; 2`, paso calculado, clave literal, entero negativo, `Float`, doble corchete,
y las de sentencia). Barrido de parseo: ningún fichero del workspace cambia de estado ni de texto.

### Qué lo sujeta

`syntax-index-nav/navigation-left-open` y cinco celdas nuevas: `index-left-open-without-a-path`,
`index-left-open-in-an-assignment`, `range-left-open`, `flat-extraction-of-atoms-left-open` e
`index-left-open-after-an-expression-and-a-semicolon`.

---

## GLB-037 — El formateador sabe reimprimir `arr[i] = val`, una forma que ya no se puede construir

**Estado:** **corregido 2026-10-05 (paso P3.5)** — decidido por el autor: se borran
**Encontrado por:** paso 3.6, 2026-09-19, al borrar el desazucarado muerto
**Gravedad:** baja: código inalcanzable, pero es la forma retirada escrita en un motor

`AssignSugar::IndexedAssign` y `AssignSugar::IndexedCompound(op)`
(`zymbol-ast/src/variables.rs:29,31`) las construía **sólo** el desazucarado de
la asignación indexada, que el paso 3.6 retiró por muerto: la decisión 6 la había
dejado inalcanzable y nadie la había borrado. Las dos variantes siguen ahí, y
con ellas sus lectores:

- `zymbol-formatter/src/visitor.rs:553,565` — sabe reimprimir un `Assignment`
  marcado así **como `arr[i] = val`**, que es la forma que el parser refusa.
- `zymbol-compiler/src/lib.rs:1516` — las trata aparte.
- `zymbol-bytecode/src/lib.rs:401` — un comentario que explica cómo el TW las
  distingue.

Nada puede construirlas ya, así que no es un fallo observable. Es lo mismo que
GLB-027 una capa más abajo: una regla cuya razón se borró es indistinguible de
una que nadie puede justificar, y aquí lo que quedó escrito es la forma retirada.

### Qué hay que decidir

Si se borran las dos variantes y sus cuatro lectores, o se quedan con una nota
que diga que están muertas. Toca cinco crates, así que no se hizo dentro del
paso 3.6.

### Qué lo sujetaba

Nada: no había forma de provocarlas. `zymbol fmt` sobre el corpus no las alcanzaba.

### Borradas el 2026-10-05 (paso P3.5)

La prueba de que nada las alcanzaba, antes de borrar: ninguna línea de ningún crate las
**construía** —sólo la definición, dos brazos del formateador, un patrón del compilador y un
comentario de `zymbol-bytecode`—, y `AssignSugar` no deriva `serde`, así que tampoco podían nacer
de una deserialización. Se borraron las dos variantes (`zymbol-ast/src/variables.rs`, con una nota
de por qué no están), los dos brazos de `zymbol-formatter/src/visitor.rs` y el patrón de
`zymbol-compiler/src/lib.rs`, que queda en `matches!(sugar, AssignSugar::InPlaceEdit)`. Los
comentarios del compilador y de `DeepSetInPlace` describían el mecanismo con la forma retirada
`t[i] = val` y decían que el TW distinguía por `IndexedAssign`; ahora dicen `t[i]$~ val` escrito como
sentencia y `InPlaceEdit`, que es lo que el TW lee (`variables.rs:94`).

`cargo build` no da ningún aviso ni error: el compilador habría señalado cualquier construcción que
quedara, y no queda ninguna referencia. La guarda de la tupla, lo único que pasaba por ese patrón,
se midió igual en los tres: `u = t[1]$~ 9` da `(9, 2)`, la sentencia `t[1]$~ 9` se refusa y `t`
sigue siendo `(1, 2)`.

### Qué lo sujeta

El compilador de Rust: una variante borrada no se puede construir sin que el código deje de compilar.

---

## GLB-038 — La recuperación de cadena del lexer se come el resto del fichero, y el TW y la VM informan de errores distintos del mismo módulo

**Estado:** **corregido el 2026-09-23 (paso G5.3)**, decidido por el autor el mismo día
**Encontrado por:** paso 3.7, 2026-09-19, midiendo lo que quedaba de la cascada
**Familia:** `GLB-028`, pero no se arregla con ella

`skip_rest_of_string` corre hasta la comilla de cierre **o hasta el final del
fichero**. Cuando no hay comilla de cierre se lleva todo lo que queda, llaves
incluidas, y el parser se queda sin cerrar bloques que sí estaban cerrados:

```
# lexico {
    #> { f }
    f() {
        <~ "abc
    }
}
```

| | |
|---|---|
| `zytw` | `failed to parse module: 1 lexer error(s)` — `unmatched '}' in string` @4:12 |
| `zyjs` | lo mismo |
| `zyvm` | `failed to parse module: 1 parse error(s)` — `expected '}' to close block` @7:1 |

Los dos diagnósticos existen en los dos motores Rust; lo que difiere es **cuál
informa cada cargador de módulos**. El TW da el del lexer y para; la VM da el del
parser, que es el *segundo*. Con `zymbol check` salen los dos.

No lo cierra el filtro del paso 3.7 (causa 5): ese descarta lo que señala un
token `Error`, y éste señala el final del fichero.

Vecino, con la misma raíz y sin celda: `>> "a{b ¶` — sin comilla de cierre — da
`invalid character in string interpolation` en Rust (por el `¶`) y
`unterminated string interpolation` en `zyjs`.

### Decidido y corregido — 2026-09-23 (paso G5.3)

**La segunda mitad ya no existía**: cuál diagnóstico informa un cargador de
módulos se resolvió en el paso G4.7 ([[GLB-054]]), cuando la VM dejó de tirar
los errores del lexer. Los tres motores dan hoy la misma frase, palabra por
palabra, sobre el módulo de esta ficha.

**La primera se decidió nombrando la causa.** Una `}` sin pareja dentro de una
cadena sólo puede significar que la comilla no se cerró — nadie escribe una
llave suelta dentro de un texto sin escaparla — así que el error pasa a ser
`unterminated string literal` **en la comilla que abre**, y la cascada se calla.

| programa | antes | ahora, en los tres |
|---|---|---|
| `>> "abc` | Rust `unterminated string literal`; **`zyjs` imprimía `abc`** | `unterminated string literal` |
| `f() {` / `>> "abc` / `}` / `>> "fin" ¶` | `unmatched '}' in string` **+** `expected '}' to close block` | `unterminated string literal`, **un solo error** |
| `>> "a}b" ¶` | `unmatched '}' in string` | igual — la cadena **sí** cierra, la llave es el fallo |
| `x = "linea1` / `linea2"` | sin errores | igual |

**La señal es la línea, no el salto de línea.** Una cadena multilínea es
legítima, así que el tope no puede ser el fin de línea. Lo que distingue el
olvido es **dónde** aparece la llave: en la misma línea que la comilla, la
cadena cerró y la llave es el error; en una línea posterior, la comilla nunca
cerró y se llevó por delante una `}` que cerraba un bloque.

**La cascada se suprime donde se levanta, no filtrando por texto.** El segundo
error culpaba a una llave que el lector sí había escrito. Se calla dándole el
**span del token `Error` del lexer**, que el filtro de cascadas ya existente
descarta — reutilizar ese mecanismo evita comparar contra un literal, que es
justo lo que el inventario de mensajes no sabe distinguir de un mensaje.

### La trampa del inventario, dos veces seguidas

El texto de la ayuda tenía que nombrar una llave, y eso chocó con el método dos
veces en el mismo paso:

1. Con `format!`, una llave literal se escribe `}}`, así que el fichero guardaba
   `'}}'` donde `zyjs` guarda `'}'`. **Un mensaje nuevo de cada lado.**
2. Concatenando para esquivarlo, el literal quedó **partido en dos**, y ninguno
   de los dos trozos emparejaba con nada. **Dos mensajes nuevos.**

La salida fue **una plantilla completa sin ninguna llave literal**: la ayuda
dice «the closing brace» en palabras. No le cuesta nada al lector y deja una
sola frase en cada motor.

### Qué lo sujeta

Cuatro celdas nuevas en `syntax-lexer`, todas verdes:
`unterminated-string-at-end-of-file`, `unterminated-string-swallows-a-brace`,
`unmatched-brace-in-a-closed-string` y `a-string-may-span-lines` — la última
está ahí para que nadie vuelva a proponer el fin de línea como tope.

### El vecino, decidido el 2026-09-24

`>> "a{b ¶` tiene **dos** cosas abiertas: la comilla y la llave. Separarlas con
programas que fallan de una sola manera enseñó que los tres casos vecinos **ya
coincidían**, y que los dos mensajes que hacen falta **ya existían** en ambos
motores:

| programa | qué está abierto | los dos, ya antes |
|---|---|---|
| `>> "a{b} z" ¶` | nada | corre |
| `>> "a{b} ¶` | la comilla | `unterminated string literal` |
| `>> "a{b" ¶` | la llave | `unterminated string interpolation` |
| `>> "a{b ¶` | **las dos** | Rust culpaba al carácter; `zyjs`, a la llave |

El autor: *«el primer error está en el cierre del texto, que es lo primero que
encuentras: o muestras los dos errores o sólo muestras el primero»*. Decidido
**los dos, en orden de apertura** — la comilla primero, porque abre antes.

**Los tres dan los dos**, y para eso hubo que darle a `zyjs` algo que no tenía:
su lexer **lanza** en el primer error en vez de acumularlos, así que la celda
nació roja por diferencia de cuenta —dos errores contra uno— y el autor
autorizó el cambio en el acto.

**Cómo se hizo sin reescribir el lexer.** Los 32 sitios que lanzan siguen
lanzando; lo que cambia es que una refusa puede **llevar consigo** los demás
hallazgos del mismo punto, en un campo `zyMore`, y `checkSource` los convierte
en diagnósticos ordinarios. El canal para varios ya existía —devuelve una lista
y el runner la imprime entera—; lo que faltaba era que el lexer pudiera aportar
más de uno. Una lista vacía es el comportamiento de antes, exactamente.

**El segundo de los dos también tuvo que alinearse**, porque los dos lexers
tropiezan en sitios distintos: el de Rust para en el espacio de `{b `, el de
`zyjs` llega al final. Lo que los separa es si la interpolación **cierra en
algún momento**: `{b ` no cierra nunca, así que lo que le pasa es que está
abierta; `{b+c}` cierra, así que lo que le pasa es el carácter de dentro. Los
dos motores hacen ahora el mismo corte.

`invalid character in string interpolation` **no se retira**: tiene casos
propios donde la cadena sí cierra —`"a{b+c}"`, `"a{¶}"`— y en ellos los tres
coinciden.

`syntax-lexer/quote-and-brace-both-left-open` está **verde**.



---

## GLB-039 — Dos reglas del analizador sobre el mismo nombre: no puedes verlo, y además no existe

**Estado:** **corregido el 2026-09-25 (paso G5.7)**, revisado un día después de cerrarse: la prohibición de `°_` era media prohibición
**Encontrado por:** paso 3.7, 2026-09-19
**Gravedad:** baja: los dos textos son ciertos, pero el segundo desmiente al primero

```
? #1 { _t = 1 }
>> _t ¶
```

| | |
|---|---|
| `zytw`, `zyvm` | `cannot access underscore variable '_t' from outer scope` **y** `undefined variable '_t'` |
| `zyjs` | `undefined variable '_t'` |

El primero dice que el nombre existe y no se alcanza; el segundo, que no existe.
Un lector que arregle el segundo borra la declaración que el primero señala. Es
el analizador, no el parser: la cascada del paso 3.7 no lo toca.

La celda `isolation/underscore-is-invisible-outside` está **verde**: el gate
compara el veredicto y los dos motores llegan a `error`. Lo que no ve es que uno
llega con dos textos y el otro con uno.

### La ficha se equivocaba en su recomendación

Decía que *«el texto bueno es el primero de Rust»*. Medir con el programa de
control lo desmintió:

```
? #1 { _t = 1 }        ? #1 { t = 1 }
>> _t ¶                >> t ¶

rust: 2 errores         los tres: undefined variable 't'
```

**Sin el guión bajo falla igual.** Lo que esconde `_t` fuera del bloque no es el
`_` sino el bloque: [[MEM-6]] dice que un entorno ligero —`?`, `@`, `??`— hace
que *«lo que nace en él muera con él»*. El mensaje del `_` atribuía el fallo a
una causa que no era, y quien quitara el guión bajo seguía con el error. El
texto bueno era el **segundo**, el que ya daba `zyjs`.

### El caso donde el mensaje del `_` sí era cierto

Existía uno: `°_t += i` dentro de un bucle. El `°` ancla el nombre **por encima**
del bucle, así que `_t` sí existía fuera, y era el `_` lo que impedía leerlo.
Pero ahí los motores **discrepaban en dónde fallar**: Rust aceptaba la
acumulación y refusaba la lectura final; `zyjs` refusaba ya la acumulación, en
ejecución.

La combinación pide dos cosas opuestas: MEM-6 dice que `°` es *«la marca para
que un valor sobreviva al bloque»*, y `_` dice que no sale de él.

### Decidido — 2026-09-24

1. **Leer desde fuera una `_t` del bloque da sólo `undefined variable '_t'`**,
   lo mismo que sin guión bajo.
2. **`°_t` y `_t°` son error estático**: *«'°_t' anchors the name above the loop
   and '_' keeps it inside its block — the two markers contradict each other»*.
   Ningún programa del workspace la usaba — la única aparición era un
   comentario.
3. **Con eso, el mensaje «from outer scope» se quedó sin ningún caso propio y se
   retiró.** Y retirarlo destapó una tercera cuestión que el autor también
   decidió: **asignar** `_value = 20` fuera del bloque dejaba de ser error.

   ```
   ? #1 { _value = 10 }
   _value = 20
   >> _value ¶          antes: error, dos veces   ahora: 20
   ```

   El autor: **`_` significa privado, no reservado.** La variable no escapa de su
   bloque, y al cerrarlo el nombre queda libre — igual que sin guión bajo. Es
   exactamente lo que MEM-6 dice.

`cannot access underscore variable '_t' from inner scope` **se queda**: leer
desde un bloque anidado una `_t` de fuera sí es el caso propio del `_`, y los
tres coinciden.

### Revisado — 2026-09-25: el sufijo sí, el prefijo no

La decisión 2 prohibió las dos grafías, `°_t` y `_t°`, con el argumento de que
«las dos marcas se contradicen». **El argumento era mío y era falso para una de
las dos.** El autor lo reabrió con su caso:

```zymbol
@ {
    _k° += 1
    >> _k ¶
    ? _k == 5 { @! }
}
```

Un acumulador que **no se puede escribir de otra forma**: inicializado fuera del
bucle, el cuerpo no lo vería; dentro, se reiniciaría en cada vuelta. `°` decide
**cuánto vive** y `_` **quién lo ve**: dos ejes, no una contradicción.

Pero las dos grafías no piden lo mismo:

- **`_k°`** (sufijo) ancla **en** el bucle: vive todas las vueltas y **muere con
  él**. Con `_`, sólo lo ve el cuerpo del bucle. Coherente. **Se permite.**
- **`°_k`** (prefijo) ancla **encima**: sigue existiendo **después** del bucle,
  donde `_` impide que nada lo lea. Un valor vivo e inalcanzable. **Se refusa**,
  con una ayuda que apunta al sufijo.

| | los tres, ahora |
|---|---|
| `_k°` y leer en el cuerpo | `1 2 3 4 5` |
| `_k°` y leer en un bloque hijo | `cannot access underscore variable '_k' from inner scope` |
| `_k°` y leer después del bucle | `undefined variable '_k'` — murió con el bucle |
| `°_k` | `'°_k' anchors the name above the loop, where '_' makes it unreadable` |

**Y con el prefijo refusado se mantiene intacta la decisión 3**: ninguna `_`
existe nunca fuera de su bloque, así que «from outer scope» sigue sin casos. En
este paso se restauró un rato —para `°_k`— y se volvió a quitar al entender que
el prefijo no debía existir.

**`zyjs` tenía dos defectos en ejecución**, ambos tapados hasta hoy por la
prohibición: `hotDef` guarda todo anclaje en la función o la raíz, y la regla de
`_` de `Env.get` refusaba leerlo desde el bucle («from inner scope»); y `Env.set`
tenía la misma regla y **perdía la escritura en silencio**, porque la asignación
compuesta no mira lo que `set` devuelve — `_k` se quedaba en 0 y el bucle que
esperaba el 5 no terminaba nunca. Los dos reconocen ahora un anclaje hecho a
propósito (`hotNames`).

Queda roja una celda, `suffix-anchored-underscore-is-not-seen-by-inner-blocks`:
mismo comportamiento y mismo mensaje en los tres, pero Rust añade una nota y una
ayuda que `zyjs` no da. **Es la misma diferencia** que la celda vecina
`underscore-is-invisible-inside`, que está aceptada en `wording.baseline`; no se
regrabó esa línea base, por lo que dice [[GLB-040]].

### Cuatro tests que medían el texto retirado

`crates/zymbol-semantic/tests/underscore_semantics.rs` comprobaba el mensaje de
«outer scope» con el analizador del `_` aislado. Se reescribieron al contrato
nuevo y se renombraron para que digan lo que comprueban: el analizador del `_`
no dice nada en esos casos, y el chequeo **completo** sigue diciendo
`undefined variable` — un ayudante nuevo, `full_check_errors`, lo verifica para
que no se pierda la garantía de que siguen siendo error.

### Y un defecto del inventario de mensajes

Al reescribir esos tests, el inventario cantó **cinco mensajes nuevos de un solo
lado**: eran las cadenas de los `assert!`. El extractor sólo excluía los ficheros
cuyo nombre empieza por `test`, y leía **los directorios `tests/` enteros** como
si fueran motor. Corregido: **149 «mensajes» que se atribuían a Rust venían de
tests de integración**. Es la misma familia que ya había encontrado la memoria
(*«el inventario medía sus propios tests»*), cuando sólo se quitaron los módulos
`#[cfg(test)]`.

### Qué lo sujeta

Cuatro celdas nuevas en `isolation`, bajo MEM-6 y verdes:
`a-block-name-is-gone-with-or-without-underscore` (el control),
`underscore-name-is-free-again-outside`, `hot-anchor-and-underscore-contradict`
y `suffix-anchor-and-underscore-contradict`. MEM-6 pasa de 8 a 12 celdas, y el
eje de 5 a 4 `WORDING`.

---

## GLB-040 — `wording.baseline` lleva 23 líneas sin decidir

**Estado:** **decidido y corregido el 2026-09-25** (pasos G5.2, G5.3 y G5.4)
**Encontrado por:** paso 3.7, 2026-09-19

`ZyDDT/wording.baseline` dice de sí mismo que «puede encoger sola, y nunca puede
crecer sola: una línea que aparezca aquí sin haberse escrito a propósito es un
mensaje nuevo de un solo lado». Tiene 9 entradas. Hoy hay **23** celdas en
`WORDING`, y **8** de las 9 registradas ya no lo están.

O sea: el fichero no se regraba desde hace varios pasos, y las 23 «NEW WORDING»
que imprime `zyddt axis` son 23 decisiones que nadie ha tomado. Tres son del
paso 3.7 (las tres de `syntax-control-flow` que pasaron de `DIVERGE` a `WORDING`
al retirarse la cascada); las otras 20 vienen de antes.

No se regrabó en el paso 3.7 **a propósito**: `--regen-baseline` absorbería de
una vez las 20 ajenas, que es exactamente contra lo que el fichero avisa.

### Qué hay que decidir

Si se regraba la línea base entera —y entonces las 23 quedan aceptadas de golpe—
o se repasan una a una. Y, si es lo segundo, si el gate debería quejarse de que
lleva 23 pendientes, porque hoy no se queja de nada.

### Medido el 2026-09-25, antes de decidir

La cuenta de arriba era vieja. Preguntadas con `zyddt ask`, que no consulta la
lista, de las **8** entradas **7 siguen vivas** y **1 estaba caducada**
(`isolation/underscore-is-invisible-outside`, que curó GLB-039). Las `WORDING` de
fuera de la lista eran 9: una con la misma forma que la lista
(`isolation/suffix-anchored-underscore-is-not-seen-by-inner-blocks`), tres
declaradas por `GLB-055` y cinco de P4 (subscript, texto del sistema operativo,
`$+[0]`).

Las 7 vivas son de dos clases:

- **A — 5 entradas, más la de fuera:** los tres dicen la misma frase, y los dos
  Rust añaden la ayuda y, en las de `_`, dos notas. Son textos fijos.
- **B — 2 entradas, la aridad:** Rust añade `help: expected signature: g(Number,
  Number)`, con tipos **inferidos** del cuerpo (`g(Any, Any)` si no infiere nada).
  `zyjs` no infiere, y ni `Number` ni `Any` son tipos de Zymbol (GLB-033).

Y el gate: una `NEW WORDING` ya era roja, pero una entrada **caducada** sólo
imprimía una nota verde, así que su celda podía volver a separarse en silencio.

### Decidido el 2026-09-25

1. **Grupo A: se alinea `zyjs`**, con la misma ayuda y las mismas notas.
2. **Grupo B: la firma se escribe con los nombres de los parámetros**,
   `expected signature: g(a, b)`, en los dos motores.
3. **Una entrada caducada es roja** (`STALE WORDING`).
4. **`--regen-baseline` se retira**: el fichero se edita a mano.

### Corregido el 2026-09-25 (paso G5.2): el arnés

`zyddt axis` da `STALE WORDING` y rc=1 por cada entrada de un eje que ha corrido
cuya celda ya coincide o ya no existe. La opción `--regen-baseline` y la función
que reescribía el fichero ya no existen. La entrada caducada se quitó a mano.
`VERDICTS.md` y la cabecera de `wording.baseline` dicen las reglas nuevas.

### Corregido el 2026-09-25 (paso G5.3): el grupo A

`zyjs` da la misma ayuda que los dos Rust en las seis formas de escribir en una
constante (asignación, `+=`, `++`, `<< C`, iterador y desestructuración), en las
dos mitades de la marca `<~` y en `needs a variable, not an expression`. Y, en las
de `_`, la misma nota, `'_t' was declared at 1:8`: el `Checker` acepta ya
`notes`, y `run_one.mjs` las imprime como `= …` antes de la ayuda, como el CLI.

Al medir salió que la ayuda de Rust para `_` llevaba un `\n` dentro, y su segunda
mitad se imprimía **suelta y sin sangría** después del bloque, donde parecía una
línea perdida. Ahora es una frase, con las mismas palabras:
`underscore variables are strictly local to their declaration block: '_t' was
declared in an outer scope and cannot be accessed from nested blocks`. Los tres
goldens que la llevaban se editaron a mano.

Salen de `wording.baseline` las 5 entradas de la clase A, y la celda de fuera
(`isolation/suffix-anchored-underscore-is-not-seen-by-inner-blocks`) pasa a
verde. Seis celdas nuevas miden lo que nadie medía: las cinco otras formas de
escribir en una constante y `output-argument-must-be-a-variable`. Dos de ellas
quedan rojas por cosas que el paso encontró y no tocó: [`GLB-056`](GLOBAL.md) y
[`ZYJS-032`](zyjs.md). La línea base de `zyquality/messages/` baja de 603 a 596:
las siete ayudas las definen ya los dos motores.

`interpreter/AGENTIC.md` (derivado) cita todavía `cannot access underscore
variable '_t' from outer scope` con su ayuda de antes: ese mensaje ya no existe.
Anotado, sin tocar.

### Corregido el 2026-09-25 (paso G5.4): la firma de la aridad

`expected signature: g(a, b)`: los parámetros tal como los escribe **quien
llama**, en los dos motores. `<~` aparece, porque la llamada tiene que escribir
esa marca; `~` no, porque la copia de trabajo nunca llega al llamante —y además
el lexer de `zyjs` todavía tira un `~` suelto (`refusal/lone-tilde`), así que no
podría darlo—. Una función sin parámetros da `g()`. La llamada `alias::f` sigue
sin firma en los dos, como antes.

Salen de `wording.baseline` las 2 entradas de la clase B, y **el fichero se queda
sin entradas**. El golden `corpus/arity/local_call_too_many.expected` pasa de
`f(Any)` a `f(nombre)`, editado a mano. La línea base de mensajes baja a 595.
Tres celdas nuevas en `refusal`: la firma con `<~`, la función sin parámetros y
la de un módulo.

### Qué lo sujeta

`zyddt axis` en rojo ante una entrada caducada, y `wording.baseline` vacío.

---

## GLB-041 — `@! etiqueta` parece un salto con etiqueta y es un salto pelado más un nombre tirado

**Estado:** **corregido el 2026-09-23 (paso G5.2)**, decidido por el autor el mismo día
**Encontrado por:** paso 3.8, 2026-09-19, al encender el analizador dentro de `>>| { … }`
**Clase:** 1 — los tres coinciden, y los tres se quedan cortos

El salto con etiqueta se escribe **`@:etiqueta!`** y **`@:etiqueta>`**: la
etiqueta va DENTRO del salto, y el lexer la lee como un solo token
(`AtColonLabelBreak`). Escrita aparte, `@! etiqueta` es otra cosa: un `@!`
pelado —que sale sólo del bucle más interno— seguido de un identificador suelto
que se lee y se tira.

| lo escrito | lo que pasa |
|---|---|
| `@:principal!` | sale de los dos bucles. `n` = 1 |
| `@!` | sale sólo del interno; el `@:principal {` sin condición no termina nunca |
| `@! principal`, con `principal` **sin definir** | `undefined variable 'principal'` en ejecución, en los tres motores |
| `@! principal`, con `principal` **definido** | `warning: this statement does nothing: 'principal' is read and discarded`, y corre haciendo lo del `@!` pelado |

La última fila es la que importa: **el programa corre, hace lo que no se quiso,
y el único aviso habla de una lectura inútil sin mencionar que a dos caracteres
de ahí está el salto que el lector creía escribir.** Los tres motores dan el
mismo aviso, así que ningún diferencial lo ve.

Apareció porque `ZyBank/pantalla/tui.zy:595` lo escribía así, en la tecla `q`
de salir y **dentro de un `>>| { … }`**, que es justo donde el analizador de
Rust no entraba ([[GLB-030]]). Corregido allí el 2026-09-19 por decisión del
autor: comprobado que `@:principal!` sale de los dos bucles y que `@!` deja el
exterior girando. Es la **única** ocurrencia en todo el workspace; las otras
cuatro coincidencias son comentarios.

### Decidido y corregido — 2026-09-23 (paso G5.2)

El autor, sobre los tres casos medidos:

> «el 1 es correcto, el 2 también es correcto pero mal programado —sale sólo del
> interno, error de programador que no podemos evitar—. El 3 se debe rechazar
> en la verificación.»

Así que `@! nombre` y `@> nombre` en la misma línea son **error estático** en los
tres motores, con la forma correcta en la ayuda. `@:principal!` y `@!` pelado no
cambian.

**Lo que el cuelgue costaba.** Medido con los tres programas enteros: con
`principal` definido, los **tres motores giran para siempre**. No es un valor
mal, es un programa que no termina, y el único aviso hablaba de «una lectura que
se descarta». Si el nombre **no** existe, los tres dan `undefined variable` y
salvan al lector por accidente.

**Y una divergencia que nadie medía**: en `zyjs`, `CONTINUE` **sí se comía** el
identificador siguiente y lo trataba como etiqueta, así que `@> principal`
funcionaba en el navegador y colgaba en el CLI. Una forma, dos significados.
Retirado.

**Ningún programa se rompe**: las 5 apariciones de la forma en todo el workspace
son comentarios, incluida `ZyBank/pantalla/tui.zy:595`, que hoy es el comentario
que explica el caso.

**De propina**, el guarda cerró `refusal/modality-before-its-label`
(`@:outer _i:1..3 { @!outer }`), que estaba roja porque `zyjs` la aceptaba.

**El barrido de parseo** de los 2853 `.zy`: 2601 parsean y 309 no, los mismos.
Los dos cambios son esa celda —que pasa a refusarse, que es el punto— y
`zyV.zy`, que el autor editó durante la sesión.

### Lo que decía la ficha antes

Si `@!` o `@>` seguidos de un identificador **en la misma línea** se refusan,
con una ayuda que enseñe `@:nombre!`. Hoy son dos sentencias legales que juntas
no hacen nada de lo que parecen.

### Qué lo sujeta

Nada todavía: no hay celda, y el aviso que sale no distingue este caso de
cualquier otro nombre tirado.

---

## GLB-042 — Los mensajes de `>>~` nombran el valor, y la VM llama «ms» a lo que los otros dos llaman «duration»

**Estado:** **corregido 2026-10-05 (paso P3.3)** — confirmado por el autor: el tipo y no el valor, y `##Type`
**Encontrado por:** paso 3.8, 2026-09-19, midiendo las formas vecinas de `>>~` y `@~`
**Familia:** `GLB-033` (los tipos en los mensajes), cerrado en el paso 3.5

Dos restos en la misma zona:

| forma | `zytw` | `zyvm` | `zyjs` |
|---|---|---|---|
| `>>~ ("fila", 1) > "A"` | `>>~ slot expects Int, got fila` | igual | igual |
| `>>~ (2.5, 1) > "A"` | `>>~ slot expects Int, got 2.5` | igual | igual |
| `@~ -5` | `@~ requires non-negative **duration**, got -5` | `@~ requires non-negative **ms**, got -5` | como el TW |
| `@~ "medio"` | `@~ requires integer milliseconds, got String` | igual | igual |

1. **`>>~ slot` nombra el valor.** GLB-033 lo dejó escrito: los mensajes dicen el
   tipo, nunca el valor. Debería ser `got String` y `got Float`. Los tres lo
   hacen igual —`to_display_string()`, `{got}`, `this.display(v)`— así que
   ningún diferencial lo ve.
2. **La VM dice «ms» donde el TW y `zyjs` dicen «duration».** Una palabra, en un
   mensaje de ejecución que el gate no compara.

`@~ requires integer milliseconds, got String` sí está bien en los tres.

### Qué hay que decidir

Nada de diseño: es aplicar GLB-033 a `>>~ slot` y que la VM copie la redacción
del TW, que es la regla («un mensaje se redacta como el TW redacta esa
operación»).

### Medido otra vez (2026-10-05)

- **La parte 2 ya estaba corregida**: el commit `0e0d766` del 2026-09-23 («vm: name what the reader
  wrote…») cambió «ms» por «duration», y la ficha no se actualizó. Los tres dicen hoy
  `@~ requires non-negative duration, got -5`. Ese mensaje nombra el valor, y está bien: es un
  error de **valor** (el tipo es correcto), como `replacement count must be non-negative, got -1`.
- **La parte 1 sigue en los tres**: `>>~ slot expects Int, got fila`, `got 2.5`, `got #1`,
  `got [1]` — nombra el valor en un error de **tipo**. Los vecinos del mismo `@~` nombran el tipo:
  `@~ requires integer milliseconds, got String` / `Float` / `Bool`.
- **Y el kind es `##_`** en los tres: D1 dice `##Type` para un tipo equivocado. La celda
  `positioned-output-slot-must-be-int-met` lo imprime, pero sólo pregunta si coinciden.

### Qué lo sujeta

`runtime-io/positioned-output-slot-is-a-type-error` (un único `:! ##Type`, `expect = "ok"`), que
hasta la corrección llevaba `open_finding = "GLB-042"`, y el golden de
`zyquality/corpus/errors/runtime/output_slot_type.zy`, que sujeta el texto.

### Corregido el 2026-10-05 (paso P3.3)

`>>~ slot expects Int, got String` (`Float`, `Bool`, `Array`, `Unit`, `Char`, `Tuple`, `Dict`) y kind
`##Type` en los tres: TW `io.rs` con `type_ident()` y `kinded("Type")`, VM `OutputSlotCheck` con
`type_name()` y `VmError::TypeMsg`, `zyjs` con `typeIdent` y `'##Type'`. Barrido de ocho tipos en las dos
posiciones, 16 casos, idéntico en los tres.

---

## GLB-043 — El aviso de cambio de tipo: Rust infiere el lado derecho y `zyjs` sólo compara literales

**Estado:** **corregido el 2026-09-25 (paso G5.6)**, dos decisiones del autor
**Encontrado por:** paso 3.8, 2026-09-19, al medir el impacto de [[GLB-030]]
**Decisión del autor (2026-09-19):** aceptar y regrabar la línea base de paridad.

```zymbol
trazo = " .:-=+*#%"
marca = "@"
marca = trazo[1]      // String → Char
```

| | |
|---|---|
| `zytw`, `zyvm` | `warning: type mismatch: 'marca' was String but assigned Char` |
| `zyjs` | nada |

Los dos tienen la regla. `zyjs` sólo la aplica **literal contra literal**, y lo
declara en su propio comentario: *«Only literal-to-literal is decided without
inference, which is the same limit the condition check works under»*. Rust
infiere el lado derecho, así que ve el `trazo[1]`.

Sale a la luz con [[GLB-030]]: la asignación vive dentro de un `>>| { … }` en
los **110** ficheros de `mandelbrot`, y al encender el analizador allí la
paridad de cada uno pasa de `0 2` —dos avisos de rango que sólo daba `zyjs`— a
`1 0`, el de cambio de tipo que sólo da Rust. **Por fichero la divergencia baja
de dos a una**, pero `web/tests/test_check.mjs` cuenta cualquier dirección y
cantó 110 regresiones.

La línea base se regrabó el 2026-09-19 con esta causa escrita aquí, igual que se
hizo con `emoji.zy` en el paso 2.17: la divergencia la sujeta esta ficha, no un
número en un fichero. El diff son exactamente 110 filas, todas de `mandelbrot`,
y ninguna otra se movió.

### Lo que se midió antes de decidir

**El aviso tiene fundamento.** Un String de un carácter y un Char se imprimen
igual, pero son tipos distintos (`##"` y `##'`) y **`"@" == '@'` es falso en los
tres motores**. Una variable que a veces es uno y a veces otro puede fallar una
comparación sin que se note. Silenciar el caso —tratar String y Char como
compatibles, igual que Int y Float— habría quitado un aviso cierto.

**Rust es preciso.** Infiere el lado derecho en seis formas —literal, variable,
índice, aritmética, llamada y `$#`— y en los controles calla donde debe: una
función que devuelve Int por un camino y String por otro es *cannot tell*, e Int
con Float es compatible.

**Y en la práctica el aviso sale en un solo sitio.** En los 998 ficheros del
corpus y los ejemplos, lo dan exactamente los 110 mandelbrot, siempre por la
misma línea: el glifo por defecto guardado como String (`marca = "@"`) y
reemplazado luego por un carácter de la paleta.

### Decidido — 2026-09-24

1. **`zyjs` infiere como Rust, las seis formas.** Cada rama es la de
   `infer_expr`, incluida donde no es conservadora — `n / 4` es Int aunque `n` no
   se conozca, porque eso contesta Rust —, y la compatibilidad es
   `is_compatible_with`. El tipo de una llamada sale de los `<~` de la función,
   unificados como en `unify_types_static`. El registro es un campo propio,
   `infType`, separado de `litType`: el chequeo de condiciones lee `litType` y
   este paso no lo toca.
2. **Los 110 ejemplos guardan el glifo por defecto como Char** (`'@'`): la
   variable sólo guarda caracteres, así que su valor inicial también lo es.

### Corregido

Medido sobre los 998 ficheros **antes** de tocar los ejemplos: `zyjs` avisaba en
**exactamente los mismos 110** que Rust, ni uno más ni uno menos. Después de
tocarlos: **cero avisos en los dos**.

`test_check` pasa de 220 a **330 de 332 ficheros en acuerdo completo (99,4 %)**.
La línea base de paridad se regrabó comprobando que el diff son **exactamente**
110 filas, todas de mandelbrot, todas de `1 0` a `0 0`, y ninguna otra.

**Dos copias que nadie esperaba.** `index.html` lleva el mandelbrot en inglés en
línea —lo que se ve si la carga falla— y `test_i18n_atlas` exige que sea idéntico
a `english.zy`; su gemelo `index.md` lleva el español. Actualizadas las dos, en
el mismo commit, como pide la regla del gemelo.

### Qué lo sujeta

Un eje nuevo, `type-change`, **9 de 9 en verde**: las seis formas avisando igual
en los tres, y tres controles que tienen que seguir callando.

### Lo que queda abierto

`x = 1` seguido de `x = ##_` avisa `was Int but assigned Unit` en los tres. Es la
regla de Rust y ahora `zyjs` la sigue, pero asignar Unit puede ser la forma
legítima de vaciar una variable. No se decidió; está aquí para cuando se decida.

### El caso Unit — decidido y corregido el 2026-09-25

**Medido:** `zymbol check` sobre los 2913 `.zy` del workspace: **ningún** aviso con
Unit a ningún lado; nadie usaba `##_` para vaciar una variable, así que la decisión
fue de diseño puro. Los ejemplos, en `scratchpad/decisiones/2_unit/`.

**Decidido:** Unit es la ausencia de un valor y no cambia el tipo, como un `NULL`
de SQL no cambia el de su columna. Entre las tres formas de implementarlo, el autor
eligió la que no pierde ninguna forma vecina:

| forma | antes | ahora |
|---|---|---|
| `x = 1`, `x = ##_` | avisa Int → Unit | sin aviso |
| `x = ##_`, `x = 1` | avisa Unit → Int | sin aviso |
| `x = 1`, `x = ##_`, `x = "a"` | avisa dos veces | avisa **Int → String**, una |
| `x = 1`, `x = ##_`, `? x { … }` | `if condition should be Bool, got Unit` | igual: la condición sigue viendo Unit |

**Corregido:** el aviso compara con el **último tipo real**, el que no fue Unit. En
Rust, `TypeEnv::real_types`, ámbito a ámbito junto a `scopes`; en `zyjs`,
`info.realType` junto a `infType`. Seis celdas nuevas en `type-change`: cuatro
verdes, y dos rojas por lo que salió al medir los ámbitos y la condición:
[`GLB-058`](GLOBAL.md) y [`ZYJS-036`](zyjs.md).

---

## GLB-044 — La familia `##` de un error: el TW la leía de las palabras y los otros dos la llevaban

**Estado:** **corregido 2026-09-19 (paso 4.1)**
**Encontrado por:** el eje `runtime-collection-ops` lo declaraba en su propia
cabecera desde que se escribió: *«which family these belong to is not decided
(the tree-walker answers `##_`, the VM `##Type`)»*
**Decisión del autor:** D1 — tipo equivocado → `##Type`, valor equivocado →
`##Index`. Y el mandato del paso: **alinear los tres motores**.

### Lo que se midió antes de tocar nada

Las 84 celdas `-met` rojas —la mitad de toda la matriz— no eran un problema sino
**dos**:

| | celdas | |
|---|---|---|
| **A — sólo discrepan en la familia** | **44** | este paso |
| **B — algún motor no falla** (`zyjs` imprime `[1, 2]`, `abc`, `[]`…) | 40 | la tabla de tolerancia de D2, paso 4.3 |

Aplicando D1 a las 44, la tabla sale sin ambigüedad: **41 son `##Type`** —
`filter requires array, got X`, `cannot index into X`, `expression is not
callable`, `index must be an integer, got X`— y **3 son `##Index`**, porque el
tipo es correcto y el valor no: `$* repetition count must be non-negative`,
`decimal count must not be negative`, y `range indices in nav path must be
positive integers` (`v[1>-1..2]`).

Frente a ese objetivo:

| motor | ya correcto | había que cambiar |
|---|---|---|
| `zytw` | **0** | 44 |
| `zyvm` | 40 | 4 |
| `zyjs` | 1 | 43 |

### Por qué el TW estaba a cero

Los tres motores comparten **una regla por palabras** —
`zymbol_common::errkind` y `errorKindOfMessage`— documentada como el único sitio
donde vive esa fragilidad. Pero los otros dos llevan **además** la familia en el
sitio donde se levanta el error: la VM en la variante (`VmError::TypeMsg`) y
`zyjs` en `ZyRuntimeError(msg, kind)`. Cuando hay familia declarada, gana; si no,
se leen las palabras.

**Al TW le faltaba esa mitad entera.** Y la regla por palabras no puede
distinguir `index must be an integer` —un TIPO equivocado— de `index out of
bounds` —un VALOR—: «index» casa antes que «type», y por eso siete celdas de
tipo caían en `##Index` sin que nadie pudiera corregirlas sin romper las otras.

### Lo que se hizo

- **`zytw`**: variante `RuntimeError::Kinded { kind, inner }`, que **envuelve**
  en vez de añadir un campo, para que los ~200 sitios que no tienen nada que
  declarar sigan sin declarar nada y los lea la regla por palabras. Anotados
  **57 sitios**, con `RuntimeError::kinded("Type"|"Index", …)`.
- **`zyvm`**: variante `IndexMsg(String)`, la gemela de `TypeMsg` para el valor
  equivocado — no existía ninguna que llevara un mensaje a `##Index`, así que
  los dos casos de valor contestaban `##Type`. Y cuatro sitios más movidos de
  `Generic` a `TypeMsg`.
- **`zyjs`**: 37 sitios pasan de `ZyError` a `ZyRuntimeError(msg, '##Type')`,
  incluida la tabla `NOT_SUPPORTED` entera, que da trece mensajes desde un solo
  `throw`, y las ocho llamadas a `notPositionalMsg`. Un sitio que ya declaraba
  `'##_'` a mano pasa a `'##Type'`.

### Resultado

**`zytw` 44/44, `zyvm` 44/44, `zyjs` 43/44.** Matriz: **43 celdas en verde,
ninguna nueva roja**, 170 → **127** ids rojos. `runtime-format-convert` pasa de
8 divergencias a **0**.

La que queda es `cannot-index-into-during-deep-update`, y no es de familia: ver
[[GLB-045]].

**Puertas:** `cargo test` 1040/0; consensus 660/0; reject 42/42; expect 634+26,
0 stale; messages, project, fmt y guide en línea base; las seis suites de `web/`
en verde; barrido de parseo de `zyjs` idéntico sobre 2810 `.zy`.

---

## GLB-045 — Escribir en profundidad dentro de algo que no es colección: tres motores, tres mensajes, y el de `zyjs` es falso

**Estado:** **corregido el 2026-09-22 (paso G4.2)**, decidido por el autor el mismo día
**Encontrado por:** paso 4.1, 2026-09-19, la única celda `-met` que no se alineó
**Clase:** 2 — los tres difieren entre sí

Con `v = [1, 2]`:

| forma | `zytw` | `zyvm` | `zyjs` |
|---|---|---|---|
| **leer** `>> v[1>1] ¶` | `cannot index into Int — expected array, tuple, or string` | igual | igual |
| **escribir** `v[1>1]$~ 9` | `cannot index into Int during deep update` | `$~ writes into a collection, and this is Int` | `tuple index out of bounds: index 1 for tuple of length 0` |

La lectura la unificó el paso 3.5b y coincide palabra por palabra. La escritura
no la unificó nadie, y **el mensaje de `zyjs` es falso**: habla de una tupla
donde hay un array, de longitud 0 donde hay dos elementos, y de un índice fuera
de rango cuando el índice 1 existe. Lo que pasa es que el segundo paso del
camino (`>1`) cae sobre el `Int` que hay en la posición 1.

Con un `v` realmente anidado (`[[1, 2], [3, 4]]`) los tres escriben igual y bien.

Por eso su celda `-met` es la única de las 44 que no se pudo alinear: no es la
familia lo que difiere, es el fallo.

### Decidido y corregido — 2026-09-22 (paso G4.2)

**El mismo texto que ya tiene la lectura**, porque es el mismo fallo: un paso
que cae sobre algo que no es colección. `cannot index into Int — expected array,
tuple, or string`, familia `##Type`, en los tres.

El caso vecino se mantiene aparte y con su propio texto: cuando **el receptor
entero** no es colección (`5[1]$~ 9`), sigue diciendo `$~ writes into a
collection, and this is Int`, porque ahí nombrar `$~` es lo que ayuda. La VM ya
llevaba un parámetro `single` que distingue los dos, así que no hizo falta
inventar la distinción.

La causa en `zyjs` era de orden: `deepUpdateValue` comprobaba el tipo **al
final**, después de calcular longitud e índice. Un `Int` no tiene `.v`, así que
la longitud caía a 0 y el lector leía `tuple index out of bounds: index 1 for
tuple of length 0` — una tupla que no está, una longitud que no es y un índice
que sí existe. El guarda va ahora antes de indexar.

### Y dos más que la ficha no tenía

Medir las formas vecinas del mismo operador encontró otros dos, ninguno con
celda:

**`v["k"]$~ 9` sobre un array.** Los dos Rust dicen `array update index must be
an integer, got String`; `zyjs` decía `$~ writes into a collection, and this is
[Int]`, **falso**: un array sí es colección, lo que falla es la clase de
dirección. Corregido copiando el texto de los Rust — y con plantillas
**completas** por contenedor, porque la que había llevaba un hueco
(`${container} update index …`) que no emparejaba con ninguno de los tres
literales de Rust. Eso cerró de paso `tuple-update-index-must-be-an-integer`.

**`"abc"[1]$~ "z"`.** Los dos Rust refusan escribir en una cadena; `zyjs`
reescribía el carácter y contestaba `zbc`. **El mismo programa cambiaba una
cadena en el navegador y se negaba en el CLI**, y ninguna celda preguntaba.
`zyjs` se alineó con ellos ese día — y al día siguiente resultó ser al revés: el
autor decidió que una cadena es un arreglo de caracteres y **sí** se escribe en
ella, así que los dos Rust crecieron la escritura y `zyjs` recuperó la suya, ya
estricta. Es [[GLB-050]].

### Qué lo sujeta

`runtime-collection-ops/cannot-index-into-during-deep-update` y su `-met`, las
dos rojas.

---

## GLB-046 — Las colecciones pasan a ser ESTRICTAS (D2 derogada), medido

**Estado:** **implementado 2026-09-20 (paso 4.3)**, salvo dos formas — ver [[GLB-048]]
**Encontrado por:** paso 4.2, midiendo las 40 celdas del grupo B
**Deroga:** D2 («colecciones tolerantes»). El autor: *«la permisividad es un
error, debería ser más estricto y solicitar expresiones correctas a sus valores;
eso hará que deban calcular más pero que sean más exactas las solicitudes»*.
**No se tocó ningún motor en este paso.**

### El sistema estricto ya existe: es el tree-walker

| motor | acepta, de las 40 formas |
|---|---|
| **`zytw`** | **0** |
| `zyvm` | 13 |
| `zyjs` | 34 |

Tres veces me engañó el arnés leyendo la PRIMERA línea de la salida: el TW
refusa `@ i:1..1.5` (`range end must be an integer, got Float`) y refusa
`C := 1` seguido de `C := 2` (`constant 'C' already declared`); lo que se veía
delante era un aviso. Con la última línea, el TW refusa las 40.

**Así que «estricto» no es un diseño nuevo: es hacer que la VM y `zyjs` se
comporten como el tree-walker.**

### Impacto en código real: cero

Barrido de **1164 programas** — corpus, ejemplos, `zyquality/project` y las
siete aplicaciones (GO, Chaturanga, serpiente, klingon_galaxy, ZyAudit, ZyBank,
GoL):

| | |
|---|---|
| pasan en el TW y en `zyjs` | 769 |
| pasan en el TW, fallan en `zyjs` por entorno (shell, `std/db`, TUI) | 207 |
| ficheros de módulo | 188 |
| **fallan en el TW** | **0** |
| **pasan en la VM o en `zyjs` y el TW los refusa** | **0** |

Ni un programa del workspace se apoya en la permisividad. Ninguna constante se
redeclara en código real. Ningún bucle real emite el aviso de límites.

### Lo que hay que cambiar, por motor

**`zytw`: nada.** **`zyvm`: 13 formas.** **`zyjs`: 34 formas.**

Las 40, agrupadas por lo que son:

**1 — El índice tiene el tipo equivocado** (8): `[1,2][1.5]$~ 9`,
`[1,2]$+["x"] 9`, `[1,2]$-["x"]`, los cuatro rangos con un extremo `"x"`,
`"abc"$~~["a":"b":"x"]`. La permisividad de `zyjs` aquí **destruye datos**:
`[1,2]$-["x"]` lee `"x"` como 0, resuelve la posición 1 y **borra un elemento**.

**2 — La operación no existe para esa colección** (3): `#(a:1)$+ 5`,
`#(a:1)$+[1] 2`, `#(a:1)$? 5`. `zyjs` **se inventa una clave llamada `null`**.

**3 — El índice está fuera de rango, con el tipo correcto** (7): `[1]$+[9] 2`,
`[1,2]$-[9]`, `[1,2]$[1..9]`, `[1,2]$-[1..9]` y sus gemelos de cadena y tupla.

**4 — El valor está mal con el tipo bien** (4): cuenta negativa, índice 0.
La VM lee `-1` como «todas» y **reemplaza la cadena entera**; lee el `0` como un
inicio válido y **borra todo**.

**5 — El operando tiene el tipo equivocado** (9): tanto las de escritura
(`"ab"$+ 5` → `ab5`) como las de consulta (`"ab"$? 5` → `#0`, `"a,b"$/ 5` →
`[a,b]`). **Las dos mitades pasan a error**: preguntarle a una cadena si
contiene un `5` no es una pregunta bien escrita.

**Y dos que no son tolerancia y entran igual** (decidido por el autor):

- `C := 1` / `C := 2` — el TW refusa, **la VM y `zyjs` imprimen `2`**.
- `@ (a, b):1..3` — desestructurar sobre un rango: la VM dice
  `unsupported construct: range outside loop` sobre un rango que **sí** está en
  un bucle, y **`zyjs` ni lo parsea** (`expected '{' to start block`). Es una
  forma del lenguaje que le falta a dos motores.

### El corte descendente: D3 sigue, sin marca nueva

Decidido: **el reverso es el reverso y el resto es error.** `a$[3..1]` construye
`[30, 20, 10]` en los tres; no se inventa ninguna grafía. El paso 4.4.

Medido en el camino, y hay un choque que decidir al implementarlo:

| forma | `zytw` | `zyvm` | `zyjs` |
|---|---|---|---|
| `a$[2..1]` (fin = inicio−1) | `[]` | `[]` | `[]` |
| `a$[2:0]` (cuenta 0) | `[]` | `[]` | `[]` |
| `a$[3..1]`, `a$[4..2]`, `a$[5..1]` | **error** | `[]` | `[]` |

El TW tiene un caso especial: **`fin = inicio−1` es el modismo de corte vacío**,
y `corpus/collections/16_slice_count_based.zy` lo empareja a propósito con
`$[2:0]` — su cabecera dice *«Every :count scenario is paired with its ..end
equivalent; outputs must match»*. Bajo D3, `a$[2..1]` pasa a `[20, 10]` y ese
par deja de ser equivalente. Los tres cortes descendentes que hay en todo el
código real son ese modismo (`$[2..1]`, `$[2..1]`, `$[4..3]`), así que es **un
fichero del corpus** el que hay que reescribir, no una aplicación.

### El bucle NO se toca

`@ i:3..1` cuenta hacia atrás y está bien. Comprobado: `3 2 1`. Hay seis bucles
descendentes literales en el corpus y ninguno en una aplicación. El autor:
*«ya esto está correctamente implementado»*.

### Implementado (paso 4.3, 2026-09-20)

| motor | aceptaba | acepta | idénticas al TW |
|---|---|---|---|
| `zyvm` | 13 | **2** | 18 → **34** de 40 |
| `zyjs` | 34 | **2** | **35** de 40 |

La segunda tanda cerró las redacciones de la VM: `as_int_for` nombra la
operación que pregunta (siete sitios donde decía `this needs Int and got
String`), la inserción y el borrado recuperan sus dos formas distintas, el
diccionario tiene sus propias palabras para `$+` y `$+[i]`, y `vm_deep_set`
distingue una escritura de UN paso de un camino.

Las dos que quedan son las mismas en los dos motores y están en [[GLB-048]]: el
rango de navegación y la constante redeclarada, que piden decisión y no puerto.

Lo sostienen guardas compartidos en cada motor —`needInt`, `needCharStr`,
`needInBounds` y `rangeBounds` en `zyjs`, `range_bounds` en la VM— para que los
operadores no puedan volver a separarse.

Matriz: **45 celdas en verde, ninguna nueva roja**, 127 → **82** ids rojos.
Puertas: `cargo test` 1040/0, consensus 660/0, reject 42/42, expect 634+26 sin
stale, project 7/7, fmt, examples 216/0, `test_check` sin regresiones, barrido
de parseo de `zyjs` idéntico sobre 2810 `.zy`.

### Qué lo sujeta

Las 40 celdas del grupo B: `runtime-collection-ops` 31, `runtime-index-nav` 5,
`runtime-loops-ranges` 3, `runtime-operators` 1.

---

## GLB-047 — Los mensajes de corte y de borrado por rango imprimían el desplazamiento interno

**Estado:** **corregido 2026-09-20 (paso 4.3)**
**Encontrado por:** paso 4.3, al ir a copiar los textos del TW a los otros dos

Cuatro mensajes del tree-walker nombraban números que el lector no había escrito:

| escrito | decía | dice ahora |
|---|---|---|
| `a$[3..1]` | `slice start (2) cannot be greater than end (1)` | `slice start (3) cannot be greater than end (1)` |
| `a$[4..2]` | `slice start (3) … end (2)` | `slice start (4) … end (2)` |
| `a$[1..9]` | `slice indices out of bounds: [0..9]` | `[1..9]` |
| `a$-[1..9]` | `$-[0..9] out of bounds for collection of length 3` | `$-[1..9] …` |

El **inicio** salía como el desplazamiento 0-based en que la función lo había
convertido y el **fin** salía crudo, así que la pareja mezclaba dos sistemas de
numeración y la relación que afirmaba —«2 no puede ser mayor que 1»— era cierta
sobre valores que no estaban en el programa.

Se corrigió **antes** de copiar los textos a la VM y a `zyjs`, que es lo que el
paso 4.3 hace: alinear sobre el TW habría extendido el defecto a dos motores
más. Los sitios guardan ahora lo escrito antes de normalizar.

Ningún golden los graba: son diagnósticos que ningún programa provoca, que es
para lo que existen los ejes de ZyDDT.

### El hermano que faltaba — 2026-09-22 (paso G3)

Esta corrección tocó la forma de **rango** y dejó intacta la de **cuenta**, que
seguía imprimiéndose con la grafía del rango: quien escribía `a$-[2:3]` leía
`$-[2..3] out of bounds for collection of length 3`, y `[2..3]` son dos
posiciones que sí caben en tres. No era el número lo que mentía esta vez, sino
el **signo entre los números**: `[i:n]` y `[i..j]` piden cosas distintas. Los
tres motores lo escriben ya como el lector lo escribió. Ver [[GLB-048]].

---

## GLB-048 — Lo que falta para que la VM sea estricta: dos formas que piden decisión

**Estado:** **cerrado el 2026-09-22.** Los puntos 1, 2 y 4 en el paso G2; el punto 3 en el G3, donde resultó ser **cinco** defectos y no uno
**Encontrado por:** paso 4.3, 2026-09-20

La VM pasó de aceptar 13 de las 40 formas a aceptar **2**. Las dos que quedan no
son puerto mecánico:

**1 — `v[1>3..1]`, el rango de navegación.** El TW dice
`invalid nav range 3..1 — indices are 1-based and start must be ≤ end`; la VM
devuelve `[]`. El compilador baja el paso con rango a un bucle
`i = inicio … fin` y, si el inicio supera al fin, el bucle sencillamente no
corre. Para refusarlo con el texto del TW hace falta **una instrucción nueva**:
la única que lanza, `RaiseError(StrIdx)`, sólo lleva una cadena fija del pool y
el mensaje necesita los dos números en ejecución.

*Qué hay que decidir:* una instrucción que lance con valores, o un texto sin los
números (y entonces el TW también lo pierde, porque el texto es uno).

**2 — `C := 1` seguido de `C := 2`.** El TW lo refusa en **ejecución**
(`constant 'C' already declared`); la VM y `zyjs` imprimen `2`. El compilador
trata `ConstDecl` como una asignación cualquiera: la constancia no existe en la
VM.

*Qué hay que decidir:* **dónde vive la regla.** Si va a `zymbol-semantic` la
heredan los tres motores y `check` la ve —es lo que se hizo con E014— pero pasa
a ser un error ESTÁTICO, y entonces la celda `-met` deja de poder atraparlo con
`!?`, porque un error estático no se atrapa. Si se queda en ejecución hay que
llevar la constancia hasta la VM.

**3 — `[1,2,3]$-[1:-1]`, la cuenta negativa.** El TW dice
`$-[..] count must be non-negative, got -1`; la VM informa de la otra mitad del
rango (`end must be positive`). El compilador **funde la cuenta en el fin**
(`AddInt` + `SubIntImm`), así que la VM no puede distinguir `$-[1:-1]` de
`$-[1..0]`. Es la misma falta que la 1: un guarda que lance con un valor de
ejecución, o una instrucción propia para la forma con cuenta.

**4 — `@ (a, b):1..3` y `v..3` sueltos.** La VM dice
`unsupported construct: range outside loop` sobre un rango que **sí** está en un
bucle, y `zyjs` ni lo parsea. Es una forma del lenguaje que le falta a dos
motores, no una permisividad.

### Medido en el paso G2 — 2026-09-22

**El punto 4 está cerrado, y el 2 también.** D4 y D5 (F5) hicieron estáticas las
dos formas: `zymbol check` refusa `@ (patrón):rango` en las cuatro grafías
—literal, agrupada, con paso, y con límites enteros válidos— y refusa el rango
suelto y la constante redeclarada. Sus tres celdas `-met` de `runtime-loops-ranges`
pasaron a `expect = "error"` en G2 y están verdes. Lo que ese camino dejó muerto
en el tree-walker es [[ZYTW-006]].

**El punto 1 no es lo que dice esta ficha, y hay que resolver la contradicción
antes de implementar nada.** Medido en los tres motores:

| forma | `zytw` | `zyvm` | `zyjs` |
|---|---|---|---|
| `[10,20,30,40]$[3..1]` corte descendente | `[30, 20, 10]` | `[30, 20, 10]` | `[30, 20, 10]` |
| `v[1>3..1]` navegación descendente | **error** `invalid nav range 3..1 …`, familia `##_` | `[]` | `[]` |
| `v[1>1..3]` navegación ascendente | `[10, 20, 30]` | `[10, 20, 30]` | `[10, 20, 30]` |

**D3 ya decidió esta forma, y dice lo contrario que esta ficha.** [[GLB-012]]
punto 2, decidido el 2026-09-15, en sus palabras: *«ni error ni vacío, sino
selección descendente … `[10, 20, 30, 40]$[3..1]` → `[30, 20, 10]`, **y
`v[1>3..1]` invierte igual, dando un array**»*. El paso 4.4 implementó D3 en el
**corte** y dejó fuera la **navegación**: hoy ningún motor cumple D3 ahí — el TW
la refusa y los otros dos dan vacío.

Así que lo que este punto 1 pide —una instrucción de la VM que lance con los dos
números para copiar el texto del TW— **implementaría un mensaje que D3 dice que
no debe existir**. Y la celda `runtime-index-nav/invalid-nav-range-indices-are-1-based`
pide `expect = "error"`, que es una premisa que D3 retiró: por eso no es del
grupo C del plan (una refusa que pasó a estática) sino una celda cuyo `expect`
contradice una decisión ya tomada.

**Resuelto el mismo día: vale D3 tal como está escrita.** La inversión se
implementó en los tres motores y el punto 1 queda cerrado — sin la instrucción
que lanza con valores que esta ficha pedía, porque con D3 ya no hay nada que
lanzar ahí. El detalle está en [[GLB-012]].

La celda pasó a `nav-range-written-downwards-selects-descending`, que pide `ok`,
y la mitad de la refusa que sobrevive —un límite 0— se quedó en una celda propia,
`nav-range-indices-are-1-based`. Esa nace **roja**, y no es una regresión: cae en
el mismo `WORDING` que `range-indices-in-nav-path-must-be` ya registraba, el TW
diciendo lo suyo y los otros dos `index 0 is invalid`. Es un camino que hasta
ahora no medía nadie.

**El punto 3 se cerró en el paso G3, y medirlo lo multiplicó por cinco.** La
ficha decía «la VM informa de la otra mitad del rango». Barrer las formas
vecinas —inicio y cuenta, en array, cadena y tupla, 23 casos— enseñó que los
**tres** motores estaban mal, cada uno de una manera:

| caso | `zytw` antes | `zyvm` antes | `zyjs` antes |
|---|---|---|---|
| `a$-[1:-1]` | correcto | **A**: dice `end must be positive, got -1` | correcto |
| `a$-[1:0]` | `[1,2,3]` | **B**: error, donde borrar nada es lo que pide | correcto |
| `a$-[2:3]` fuera | **E**: dice `$-[2..3]` | **C**: dice `$-[2..4]` | **D**: contesta `[1]` |
| `a$-[-1:1]` | correcto | correcto | **D**: borra desde el final |
| `a$-[4:1]` | correcto | correcto | **D**: deja el array intacto |

**A, B y C son la misma causa**, la que la ficha nombraba: el compilador fundía
la cuenta en el fin con `AddInt` + `SubIntImm`, así que la VM no podía
distinguir `$-[1:-1]` de `$-[1..0]` ni `$-[1:0]` de `$-[1..0]`. Y `B` dependía
del inicio — `$-[2:0]` pasaba y `$-[1:0]` no—, que es la firma de una cuenta
fundida. Se resolvió como el paso 4.4 resolvió el gemelo del corte: una
instrucción propia, `ArrayRemoveCount`, donde la cuenta viaja **como cuenta**.

**D es la estrictez de [[GLB-046]] sin aplicar**: `zyjs` usaba `splice`, que
recorta en silencio, así que un inicio o una cuenta que se pasan del final no
eran error. Ahora los refusa, con las palabras de los Rust.

**E es [[GLB-047]] sin aplicar a esta forma.** Aquella corrigió el rango; la
cuenta se quedó imprimiéndose con la grafía del rango. Quien escribía
`a$-[2:3]` leía «`$-[2..3]` out of bounds for collection of length 3», y
`[2..3]` son dos posiciones que **sí** caben en tres: el mensaje negaba lo que
el lector podía comprobar. Una cuenta se escribe `[i:n]` y un rango `[i..j]`
porque piden cosas distintas, y ahora el mensaje lo respeta en los tres motores.

Los 23 casos coinciden ahora en los tres.

### Qué lo sujeta

`runtime-collection-ops/remove-range-count-must-be-non-negative` pasó a verde en
G3, y con ella **cinco celdas nuevas** para la forma con cuenta, que no tenía
ninguna: `remove-count-out-of-bounds-for-collection` y su `-met`,
`remove-count-of-zero-removes-nothing`, `remove-count-start-must-be-positive` y
su `-met`. Las cinco nacen verdes, que es lo que se pide de una celda escrita
después de arreglar: sujeta el arreglo, no lo anuncia.

`runtime-index-nav/nav-range-written-downwards-selects-descending` y su `-met`
están verdes desde G2; `runtime-operators/constant-already-declared` y las tres
de `runtime-loops-ranges` también, porque sus formas son estáticas.

---

## GLB-049 — Los operadores de orden superior: `zyjs` decía tres frases genéricas, y los tres motores recorrían colecciones distintas

**Estado:** **corregido el 2026-09-22 (paso G4.1)**, decidido por el autor el mismo día
**Encontrado por:** paso G4, al agrupar las 48 rojas por quién es el distinto
**Clase:** 7 celdas `WORDING` con una sola causa, más una divergencia de comportamiento que ninguna celda veía

### Qué se observa

`zyjs` tenía **tres** frases para lo que los dos Rust dicen con **siete**:

| lo que pasa | `zytw`, `zyvm` | `zyjs` |
|---|---|---|
| `[1,2]$> v`, `v` no es lambda | `map requires lambda function` | `Expected a function for collection operator` |
| lo mismo con `$|` y `$<` | `filter…` / `reduce requires lambda function` | la misma frase, para los tres |
| `7$> (x -> x)` | `map requires array, got Int` | `collection op not supported on int` |
| lo mismo con `$|` y `$<` | `filter…` / `reduce requires array, got Int` | la misma frase, para los tres |
| `v[1](2)`, `v = [5]` | `expression is not callable` | `Expression is not a function` |

Un solo texto para tres operadores no dice **cuál** falló, que es lo que el
lector necesita en una línea con varios.

### Y debajo, lo que las celdas no veían

Medir las cuatro colecciones —no sólo el `Int` que las celdas provocan— enseñó
que **los tres motores recorrían cosas distintas**:

| | `zytw`, `zyvm` | `zyjs` |
|---|---|---|
| array | `[1, 2]` | `[1, 2]` |
| tupla `(1, 2)` | **error** | `(1, 2)` |
| cadena `"ab"` | **error** | `ab` |
| diccionario | **error** | `(1, 2)` — los **valores** |

Lo del diccionario es lo peor de los tres: `zyjs` entregaba los **valores**,
cuando su propio `@ k:d` entrega las **claves**. El mismo motor contestaba dos
cosas distintas a la misma pregunta.

### Decidido — 2026-09-22

**Un operador de orden superior recorre lo que `@` recorre.** En palabras del
autor, «todo lo iterable». Es una regla en vez de una lista: *lo que `@ e:v` te
entrega es lo que `v$> (e -> …)` transforma*. De ahí sale todo lo demás sin
inventar nada — el diccionario entrega **claves**, porque eso es lo que entrega
en `@ k:d` desde la decisión 8.

| | los tres, ahora |
|---|---|
| `[1,2]$> (x -> x)` | `[1, 2]` |
| `(1,2)$> (x -> x)` | `(1, 2)` — entra tupla, sale tupla |
| `"ab"$> (c -> c)` | `ab` — entra cadena, sale cadena |
| `#(x:1,y:2)$> (k -> k)` | `[x, y]` — las claves, como `@` |
| `7$> (x -> x)` | `map requires array, tuple, string or dictionary, got Int` |

La forma vuelve a la que entró; un diccionario recorrido por clave no tiene
forma a la que volver, así que contesta un array.

### Una corrección en el camino

El cuadro que se llevó a la decisión tenía una fila falsa: decía que los tres
aceptaban tupla y que el texto «requires array» mentía. `#[1, 2]` **es un
array** (`##]`), no una tupla —la tupla es `(1, 2)`, `##)`— así que los Rust
sólo aceptaban array y su texto era exacto. La decisión de ampliar se tomó
igualmente, pero el argumento que la acompañaba era erróneo y queda dicho.

### La trampa del inventario, en vivo

El primer intento dio a `zyjs` una plantilla con hueco,
`${what} requires array, tuple, string or dictionary`, frente a las tres
completas de Rust. El gate cantó **cinco mensajes nuevos de un solo lado** que
no eran nuevos. Se escribieron las tres plantillas **completas** por operador
(`HOF_NEEDS`, `HOF_LAMBDA`), que es exactamente lo que el método ya advertía.
Y hubo un segundo tropiezo propio: las tablas nacieron dentro de
`evalCollectionOp`, y `evalCallable` es un método aparte, así que el camino de
«falta la lambda» moría con `HOF_LAMBDA is not defined` — un camino que el
fichero de sondas no tocaba y que hubo que provocar aparte.

`messages/baseline.txt` se editó a mano: **614 de 932 → 607 de 923**. Siete
salen porque ya no son de un solo lado (las tres `requires array` en su forma
larga, las tres `requires lambda function` y `expression is not callable`).

### Qué lo sujeta

Las 7 celdas `WORDING` de `runtime-functions-hof` pasaron a verde, y tres
nuevas sujetan lo que nadie medía: `map-over-a-tuple-keeps-the-tuple`,
`map-over-a-string-keeps-the-string` y
`map-over-a-dictionary-yields-its-keys`. El eje va de 18 de 28 de acuerdo a
**28 de 31**.

---

## GLB-050 — `$~` no escribía en una cadena, y el texto con que lo decía afirmaba que una cadena no es colección

**Estado:** **corregido el 2026-09-22 (paso G4.3)**, decidido por el autor el mismo día
**Encontrado por:** paso G4.2, 2026-09-22, midiendo las formas vecinas de [[GLB-045]]
**Gravedad:** baja — el comportamiento ya está homologado; lo que queda es un texto que afirma algo falso

### Qué se observa

Los dos motores Rust refusan escribir en una cadena por posición, y lo dicen
así:

```zymbol
t(v) { v[1]$~ "z"  <~ v }
>> t("abc") ¶
```

| motor | |
|---|---|
| `zytw`, `zyvm` | `$~ writes into a collection, and this is String` |
| `zyjs` | contestaba `zbc` — escribía. **Homologado en el paso G4.2** |

El comportamiento ya coincide en los tres. El problema es la frase: **una cadena
SÍ es una colección** —`$#` la mide, `@` la recorre carácter a carácter, `$[..]`
la corta y, desde el paso G4.1, `$>` la transforma—, así que decirle al lector
«esto es String» como razón de que no se pueda escribir en ella no le dice lo
que pasa. Lo que pasa es que la escritura por posición no está entre lo que una
cadena admite.

Es el mismo modo de fallo que [[GLB-047]] y que el mensaje de `zyjs` que
[[GLB-045]] retiró: una frase que el lector puede comprobar que no es cierta.

### Decidido — 2026-09-22

No era un texto: era una **función que faltaba en dos motores**. En palabras del
autor:

> «todo string es una cadena o arreglo de caracteres y en zymbol eso también se
> mantiene y por eso se ejecuta como un arreglo»

Así que `$~` **sí escribe** en una cadena, y `zyjs` era el que tenía razón. La
homologación del paso G4.2 iba en la dirección contraria y duró unas horas: se
había alineado el motor correcto con los dos equivocados, por la regla de que
los Rust son la referencia. La regla sigue valiendo para la **redacción**; para
lo que el lenguaje **hace**, decide el autor.

| forma | los tres, ahora |
|---|---|
| `"abc"[1]$~ "z"` | `zbc` |
| `"abc"[1]$~ 'z'` | `zbc` — un char vale igual |
| `"abc"[2]$~ "xy"` | `axyc` — un valor más largo ocupa el lugar del carácter |
| `"abc"[-1]$~ "z"` | `abz` |
| `"abc"[0]$~ "z"` | `index 0 is invalid — …` |
| `"abc"[9]$~ "z"` | `string index out of bounds: index 9 for string of length 3` |
| `"abc"[1]$~ 5` | `$~ on string requires char or string value, got Int` |
| `"abc"["k"]$~ "z"` | `string update index must be an integer, got String` |
| `["ab","cd"][1>1]$~ "z"` | `[zb, cd]` — se entra en la cadena anidada |
| `"abc"[1>1]$~ "z"` | `cannot index into Char — expected array, tuple, or string` |

**Un carácter es la hoja.** Una cadena es un arreglo de caracteres, y dentro de
un carácter no hay nada a lo que descender.

**Es ESTRICTO**, y ahí `zyjs` tampoco estaba bien: pasaba el valor por `display`,
así que `"abc"[1]$~ 5` contestaba `5bc` en silencio. Sólo entra un char o una
cadena, que es la regla que `$+ on string requires char or string element` ya
decía ([[GLB-046]]).

**Y otro hueco que apareció al implementarlo:** el camino **profundo** del
tree-walker no tenía brazo de cadena, así que `["ab","cd"][1>1]$~ "z"` funcionaba
en la VM y fallaba en el TW. Ninguna celda lo preguntaba.

### Qué lo sujeta

Seis celdas de `runtime-collection-ops`, todas verdes:
`update-on-a-string-writes-at-that-position`,
`update-on-a-string-takes-more-than-one-character`,
`update-on-a-string-requires-char-or-string` y su `-met`,
`update-through-a-string-nested-in-an-array` y `a-character-is-a-leaf`.

---

## GLB-051 — Los índices se decían de dos maneras dentro del tree-walker, y el rango de navegación mentía en los otros dos

**Estado:** **corregido el 2026-09-22 (paso G4.4)**
**Encontrado por:** paso G4.4, agrupando las 37 rojas por quién es el distinto
**Clase:** 4 celdas `WORDING` de `runtime-index-nav`, dos causas

### Lo primero que enseñó medir

De ocho formas de fallar un índice, **seis ya coincidían** en los tres motores.
Las celdas rojas no medían ninguna de esas seis: medían el camino de
**escritura**, y ahí el tree-walker tenía un segundo juego de palabras.

| lo mismo, leído y escrito | leyendo (los tres) | escribiendo (`zytw`) |
|---|---|---|
| posición 0 | `index 0 is invalid — Zymbol uses 1-based indexing (use 1 for the first element, -1 for the last)` | lo mismo **sin la ayuda** |
| posición 9 de 2 | `array index out of bounds: index 9 for array of length 2` | `index out of bounds: 9 for collection of length 2` |

Un motor con dos redacciones para un fallo, y sólo una alineada: la mitad de
escritura nunca se trajo. Es el mismo modo de fallo que [[GLB-045]] y que
[[GLB-047]], que también aparecieron al mirar el lado que nadie había mirado.
`resolve_idx` lleva ahora el nombre del contenedor y dice lo que dice la
lectura, con **un literal completo por colección**.

### Lo segundo: el rango de navegación

| forma | `zytw` | `zyvm`, `zyjs` |
|---|---|---|
| `v[1>0..2]` | `invalid nav range 0..2 — indices are 1-based` | `index 0 is invalid — …` |
| `v[1>-1..2]` | `range indices in nav path must be positive integers` | `index 0 is invalid — …` |

**El de los otros dos es falso en la segunda fila**: dice que el índice 0 es
inválido sobre un programa donde el índice es −1. Pasaba porque ninguno de los
dos comprobaba los límites: bajaban el rango a un bucle y dejaban que
`ArrayGet` se quejara de la posición 0 a la que el bucle llegaba. El tree-walker
los comprueba antes, y por eso era el único que no mentía.

Los dos los comprueban ahora antes de caminar —`NavRangeCheck` en la VM,
tercera instrucción nueva de esta tanda tras `ArrayRemoveCount` y
`CallableCheckNamed`— y en **el orden del tree-walker**: un límite negativo es
su propio fallo, y sólo después lo es un cero. Invertirlos volvía a producir el
índice 0 que no está en el programa.

### La trampa, otra vez

El primer intento etiquetó las dos lecturas como `nav range start`, y el ayudante
que las lee **construye el mensaje con esa etiqueta**: salió
`nav range start must be an integer, got Float` donde los otros dos dicen
`index must be an integer, got Float`, y una celda que estaba verde se puso
roja. La etiqueta ES el mensaje.

### Qué lo sujeta

`runtime-index-nav` queda **46 de 46**, el eje entero en verde. La línea base de
mensajes baja de 607 de 923 a **604 de 920**: sale la segunda redacción del
tree-walker, y salen los dos textos de rango porque ya no son de un solo lado.

---

## GLB-052 — El parser de `zyjs` nombraba su propio token donde los dos Rust nombran la equivocación

**Estado:** **corregido el 2026-09-22 (paso G4.5)**
**Encontrado por:** paso G4.5, agrupando las 33 rojas por quién es el distinto
**Clase:** 4 celdas `WORDING`, una causa de parser y una de etiqueta

### Qué se observa

Tres sitios del parser dejaban salir el error genérico, que nombra el token en
que **este** motor se paró y no lo que el lector escribió mal:

| escrito | `zytw`, `zyvm` | `zyjs` |
|---|---|---|
| `_? {` sin condición | `'_?' requires a condition` <br> help: `use '_' (without '?') for an unconditional else branch` | `expected expression, found LBrace` |
| `?? v { 1 "uno" … }` | `expected '=>' after pattern` <br> help: `match case syntax: pattern => [value] [{ block }]` | `Expected FAT_ARROW, got 'string'` |
| `?? v { [1, 2 => "a" … }` | `expected ']' to close list pattern` | `expected expression, found FatArrow` |

El mecanismo para decirlo bien ya existía —`eat(type, msg, help)`—; a estos tres
sitios no se les habían dado las palabras. El tercero no estaba donde parecía:
el fallo ocurre al leer el **elemento siguiente** del patrón, no al cerrar el
corchete, así que el guarda va donde el `=>` aparece, no en el `eat`.

Y una cuarta, de otra clase: `decimal count must be a whole number, got float`
—en minúscula— porque el sitio usaba `pv.type`, la etiqueta interna, en vez de
`typeLabel`. Un barrido del fichero por `${…​.type}` en un mensaje encontró **dos**
sitios en total; el otro es un fallback al que hoy no llega ningún operador.

### Lo que NO era redacción

Dos celdas de este grupo —`syntax-io/execute-without-a-path` y
`syntax-lexer/unterminated-execute-expression`— parecían el mismo caso y no lo
son: `</ path />` **no está implementado en `zyjs`**, así que no hay dónde poner
las palabras. Siguen rojas, y por la razón que ya estaba registrada.

### El barrido que exige tocar el parser

Antes y después, lexer + parser sobre los **2853 `.zy`** del workspace: 2601
parsean y 309 no, **los mismos**, con el AST del mismo tamaño. Cambiaron cuatro
líneas, todas `ERR` → `ERR`: las tres celdas y un fichero de `_staging` que
fallaba con `Expected FAT_ARROW, got ':'` y ahora falla con
`expected '=>' after pattern`. Ningún programa que parseaba dejó de hacerlo.

### Qué lo sujeta

Las cuatro celdas, verdes. La matriz pasa de 33 a **29** ids rojos.

---

## GLB-053 — La VM nombraba el dato interno donde los otros dos nombran lo que el lector escribió

**Estado:** **corregido el 2026-09-23 (paso G4.6)**
**Encontrado por:** paso G4.6, agrupando las 29 rojas por quién es el distinto
**Clase:** 3 celdas `WORDING`, una causa — y dos defectos más que ninguna celda veía

### Qué se observa

En los tres casos el tree-walker y `zyjs` coincidían, y la VM decía lo suyo:

| escrito | `zytw`, `zyjs` | `zyvm` |
|---|---|---|
| `0x\|"zz"\|` | `failed to parse 'zz' as hexadecimal number` | `… as base-16 number` |
| `##!"x"` | `##! requires a numeric value or Char, got String` | `##! requires a numeric value, got String` |
| `@~ -1` | `@~ requires non-negative duration, got -1` | `@~ requires non-negative ms, got -1` |

Las tres son la misma costumbre: **nombrar el dato que el motor tiene a mano en
vez de lo que el lector escribió.** `base-16` es el radix que la VM lleva en un
registro; `hexadecimal` es lo que hay en el programa. `ms` es la unidad en que
la VM mide; `duration` es lo que `@~` recibe. Y `##!` **sí** acepta un Char
—contesta su punto de código—, así que omitirlo del mensaje describía mal la
propia operación.

### Lo que la celda no veía

**Las bases eran cuatro, no una.** La celda sólo provocaba la hexadecimal; la
VM decía `base-N` en las cuatro. Medirlas todas convirtió un arreglo en cuatro.

**Y `##.` daba `##_` en el tree-walker.** `CastError` sirve a tres operadores
—`##.`, `###`, `##!`— y sólo `##!` acepta Char, así que había que separarlos
antes de tocar el texto. Al medirlos aparte salió que el sitio de `##.` en el
tree-walker no llevaba kind: el clasificador por palabras no encuentra «type» en
`##. requires a numeric value` y contestaba `##_`, mientras `###`, dos líneas más
abajo, contestaba `##Type`. **El mismo `!?` clasificaba dos conversiones de dos
maneras.** Es el resto de [[GLB-011]] en otro fichero.

### Qué lo sujeta

`runtime-format-convert` queda **32 de 32**. Tres celdas pasaron a verde y cinco
son nuevas: las tres bases que nadie medía, y `float-cast-requires-a-numeric-value`
con su `-met`, que es la que sujeta la familia. La matriz pasa de 29 a **26**.

---

## GLB-054 — La VM tiraba los errores del lexer, y el tree-walker tenía dos grafías para contarlos

**Estado:** **corregido el 2026-09-23 (paso G4.7)** en lo medido; el subscript de la VM queda abierto
**Encontrado por:** paso G4.7, al abrir el bloque de módulos y subscripts
**Clase:** 1 celda `DIVERGE`, y de paso la plantilla con hueco de las conversiones

### Qué se observa

Un módulo con un error de **léxico** —una cadena sin cerrar, una llave sin
pareja— se anunciaba así:

| motor | |
|---|---|
| `zytw`, `zyjs` | `failed to parse module: 1 lexer error(s) in 'm/lexico.zy'` |
| `zyvm` | `failed to parse module: 1 **parse** error(s) in 'm/lexico.zy'` |

No era una palabra distinta: el compilador escribía
`let (tokens, _lex_errs) = lexer.tokenize();` y **tiraba los errores del
lexer**, dejando que el parser tropezara con los tokens rotos. Contaba la
consecuencia en vez de la causa. Ahora los mira, como `load_module` los mira, y
con el mismo detalle: fichero, línea, columna y la ayuda.

### Y el tree-walker, dos grafías para lo mismo

Al medir el gemelo del subscript salió que el propio tree-walker decía el mismo
fallo de dos maneras, según por qué puerta se entrara al lexer:

| | |
|---|---|
| `<# ./m/lexico` (módulo) | `1 lexer error(s) in 'm/lexico.zy'` + la línea ofensora |
| `</ ./sub/lexico.zy />` (subscript) | `1 lexer errors in ./sub/lexico.zy`, sin detalle |

Ni el plural ni las comillas ni el detalle coincidían, y la segunda no decía
**dónde** del fichero. Correr un script e importar un módulo son dos puertas al
mismo lexer. Unificadas. Es el tercer caso de esta tanda —tras [[GLB-045]] y
[[GLB-051]]— en que un motor guardaba dos redacciones y sólo una estaba
alineada.

### La plantilla con hueco de las conversiones

Buscando qué mensajes había cerrado el paso anterior apareció `CastError`, con
`{op} requires a numeric value, got {got}`: **una plantilla con hueco para el
operador**, donde el tree-walker escribe tres literales completos (`##.`, `###`,
`##!`). Por construcción no emparejaba con ninguno, así que figuraba como
mensaje de un solo lado sin serlo. La variante se retiró y los dos sitios que la
usaban escriben su literal.

### Lo que queda abierto

`subscript-lexer-errors` sigue roja por **dos** razones ajenas a la redacción:
la VM baja `</ path />` por una vía que propaga el error del sub-programa ya
formateado (`error: unterminated string literal` con su propio `-->`), y `zyjs`
**no implementa `</ path />`** en absoluto, así que no hay dónde poner las
palabras. Lo segundo ya estaba registrado; lo primero se registra aquí.

### Qué lo sujeta

`runtime-modules-scripts/module-with-lexer-errors`, verde. La matriz pasa de 26
a **25**, y la línea base de mensajes de 604 de 920 a **603 de 916**.

---

## GLB-055 — `\ nombre` sobre un nombre que no existe: Rust lo acepta en silencio

**Estado:** **decidido y corregido el 2026-09-25** (paso P1)
**Encontrado por:** paso G5.7, 2026-09-25, en el fichero de pruebas del autor
**Gravedad:** media — un `\` que no destruye nada es un error de programa que un motor calla

### Qué se observa

```zymbol
\nada
>> "fin" ¶
```

| motor | |
|---|---|
| `zytw`, `zyvm` | `check` sin nada; corre e imprime `fin` |
| `zyjs` | `error: undefined variable 'nada'` |

Apareció con esto, en el fichero del autor:

```zymbol
@ {
    i° += 1
    ? i == 5 { @! }
}
\i
```

`i°` muere con su bucle, y los tres motores lo reconocen si se **lee** después
(`undefined variable 'i'`). Rust, en cambio, acepta **destruirlo**. `zyjs`
refusa; Rust corre. Destruir dos veces el mismo nombre (`x = 1`, `\x`, `\x`) lo
aceptan los tres.

### Qué hay que decidir

[[MEM-8]] tira en dos direcciones:

- *«A statement nobody can be wrong about is not a statement»*: `\nada` es
  justo una afirmación equivocada, y callarla la vacía.
- Pero la misma premisa hizo que el error de uso tras `\` sea **en ejecución**,
  porque un `\` dentro de una rama que no corre no destruye nada, y un chequeo
  estático sin análisis de flujo no distingue lo destruido de lo escrito.

Así que: ¿`\` sobre un nombre que no existe es error, y si lo es, estático o en
ejecución? Y el caso del doble `\x`, que hoy aceptan los tres, ¿entra en la
misma regla?

### El programa de control

Leer un nombre que no existe es error **estático** en los tres motores, también
dentro de una rama que no corre:

```zymbol
? #0 { >> nada ¶ }
>> "fin" ¶
```

`undefined variable 'nada'`, con `check` en rc=1. Lo que MEM-8 obliga a decidir
en ejecución es si un `\` que **existió** llegó a correr; si un nombre **se ve**
en un punto es otra pregunta, y la lectura ya la contestaba antes de ejecutar.

### Lo que se midió (46 programas, los tres motores, `check` y ejecución)

| forma | `zytw`, `zyvm` | `zyjs` |
|---|---|---|
| `\nada`, también en `? #0 { }` | corre | `undefined variable` estático |
| `\y` tras `? #1 { y = 1 }`, `\i` tras su bucle | corre | `undefined variable` |
| `x = 1`, `\x`, `\x` | corre | corre |
| `\x` en una función sobre la `x` del fichero | no hace nada | **destruye la del fichero** |
| `\x` en una lambda sobre la `x` del fichero | destruye la copia de la lambda | **destruye la del fichero** |
| `\f` sobre una función con nombre | no hace nada: `f()` sigue | la destruye |
| `\m` sobre un alias de módulo | no hace nada | no hace nada |
| `\K` sobre una constante, en el fichero | la destruye; `K = 2` y `K := 2` ya no valen | igual |
| `\K` en una función | no hace nada | **destruye la global** |

### Decidido el 2026-09-25

1. `\` sobre un nombre que no se ve en ese punto es **error estático**, el de la
   lectura: `undefined variable 'nada'`. Desde una función, sobre un nombre de
   fuera: `'x' is destroyed from outside this function`.
2. El doble `\x` es **error en ejecución**: `use after destruction`, el texto y el
   momento de la lectura. En ejecución, porque `? #0 { \x }` seguido de `\x` es
   legítimo.
3. `\f` y `\m`: **error estático**. Sólo se destruyen variables:
   `cannot destroy function 'f'`, `cannot destroy module alias 'm'`.
4. `\K`: **error estático siempre** (MEM-1): `cannot destroy constant 'K'`.

Lo que no se preguntó porque lo zanja MEM-6: una lambda escribe sólo lo que
declara, así que su `\x` acaba con **su copia**. Es lo que ya hacían los dos Rust.

### Corregido el 2026-09-25 (paso P1)

- `zymbol-semantic`: `check_lifetime_end`, y la frontera de MEM-2 sale a un
  predicado que comparten la lectura y el `\` (`crosses_strong_boundary`).
- `zytw`: `destroy_variable` refusa un nombre ya destruido.
- `zyvm`: `DestroyLocal` y `DestroyGlobal` refusan un hueco ya destruido. Al
  medirlo salieron dos defectos de la VM, en [`ZYVM-006`](zyvm.md).
- `zyjs`: el `Checker` con el mismo orden que Rust y códigos propios
  (`E_DESTROY_*`), el doble `\` en ejecución, y lo de [`ZYJS-029`](zyjs.md). El
  nodo `LifetimeEnd` guarda su línea y su columna. Barrido de parseo de los 2895
  `.zy`: estado idéntico, y sólo cambia el tamaño del AST en los 27 que tienen `\`.

Salieron tres diferencias de texto que ya existían, registradas y sin tocar:
[`ZYJS-030`](zyjs.md), [`ZYTW-007`](zytw.md) y, en el playground,
[`ZYJS-031`](zyjs.md).

### Qué lo sujeta

`lifetime/destroy-a-name-that-does-not-exist` en verde, y 13 celdas nuevas del
eje `lifetime` en verde: la rama que no corre, el local de bloque, el contador
del bucle, el doble `\` (suelto y en bucle), el control con la rama que no corre,
la constante (en el fichero y en una función), la función, el alias de módulo,
la variable del fichero desde una función, la copia de la lambda, y la función y
la lambda llamadas dos veces. El eje queda en 20 de 23: las tres rojas son las
fichas abiertas.


---

## GLB-056 — Rust avisa `unused variable` sobre una constante usada de iterador

**Estado:** **corregido el 2026-09-25** (paso P4.7)
**Encontrado por:** paso G5.3, 2026-09-25, midiendo las formas de escribir en una constante

```zymbol
PI := 3
@ PI:1..2 { >> "x" ¶ }
>> PI ¶
```

| motor | |
|---|---|
| `zytw`, `zyvm` | `warning: unused variable 'PI'` (en la línea 1), y el error `cannot reassign constant 'PI'` |
| `zyjs` | sólo el error |

La última línea **lee** `PI`, así que el aviso es falso. Sin esa línea, Rust avisa
**dos** veces, en las líneas 1 y 2. Con la desestructuración (`[PI, b] = [1, 2]`)
no avisa. El análisis de variables parece tratar el iterador como una declaración
nueva que tapa la constante.

### Qué lo sujeta

`isolation/const-refuses-to-be-an-iterator`, roja (`DIVERGE`: un aviso es parte
de la forma).

### Corregido el 2026-09-25 (paso P4.7)

El análisis de variables no declara el iterador cuando nombra una constante, por la
misma razón por la que `ConstDecl` se salta una segunda declaración: el comprobador
de tipos refusa ese bucle, así que el iterador nunca llega a existir. Declararlo
retiraba la constante y la daba por no usada. La celda pasa a verde. Una constante
que de verdad nadie lee sigue avisando, que es [`GLB-061`](GLOBAL.md).

---

## GLB-057 — Caracteres de nombre que se confunden con un símbolo

**Estado:** **decidido y corregido el 2026-09-25**
**Encontrado por:** el autor, con su teclado: escribió `ºtotal += i` queriendo `°total`

### Qué se midió

Los 19 caracteres (`º ª ⁿ ᵒ ₒ ∘ ◦ ＠ ？ ！ ＃ ¿ ¡ § · • ¹`, la `о` cirílica y la `ο`
griega) sirven de nombre en los tres motores, al principio y al final. Con `º` en
lugar de `°` el error era `undefined variable 'ºtotal'`, sin decir por qué; con
`contadοr` (ο griega) el programa **corría e imprimía `0`**. Los ejemplos están en
`scratchpad/decisiones/1_confundibles/`.

Sobre los 2913 `.zy` del workspace:

- los 16 símbolos parecidos aparecen en **un** nombre, una sonda;
- la `о` y la `ο` están en 1736 nombres, todos griegos o cirílicos legítimos, y
  **ninguno** toca una letra latina;
- «un nombre no mezcla escrituras» rompería 33 nombres en 21 ficheros que lo hacen
  a propósito (`言語_English`, `πλ_el`).

### Decidido por el autor

**Ninguna restricción**: son caracteres de nombre válidos, porque escribir en
cualquier escritura, aunque parezca cifrado, es libertad de quien programa. Solo
el **editor** avisa, y la terminal (`zymbol check`, `zymbol run`) calla. Avisan el
LSP y el panel del playground. `·` queda fuera, porque en catalán es letra.

### Corregido el 2026-09-25

- `zymbol-analyzer/src/confusables.rs`: un aviso `confusable-character` por
  carácter, sobre el propio carácter (columna UTF-16):
  `'º' (U+00BA) looks like '°' (U+00B0) — did you mean '°total'?`.
- `zyjs`: `confusableHints`, con la misma tabla y el mismo texto, que solo llama
  `problems.js`, nunca `checkSource`. Se añaden `chk.W_CONFUSABLE` en inglés y en
  español.
- Pruebas: 4 en el analizador, y `web/tests/test_confusables.mjs`, que entra en el CI.

La regla escrita queda para el autor en `zymbol-design/SYMBOLS.md` §2.

Y al pasar las puertas salió un fallo de **P1**: los cuatro códigos `E_DESTROY_*`
no tenían entrada en el catálogo del playground, y `test_i18n_playground.mjs`, que
no estaba en la lista de puertas del paso, lo refusaba. Ya la tienen, en los dos
idiomas.

---

## GLB-058 — Rust compara la variable local de una función con la del fichero

**Estado:** **corregido el 2026-09-25** (paso P4.7)
**Encontrado por:** midiendo los ámbitos del caso Unit de [`GLB-043`](GLOBAL.md), 2026-09-25

```zymbol
x = "s"
f() {
    x = 1
    <~ x
}
>> f() ¶
>> x ¶
```

| motor | |
|---|---|
| `zytw`, `zyvm` | `warning: type mismatch: 'x' was String but assigned Int` |
| `zyjs` | ningún aviso |

La `x` de `f` es suya (MEM-2: una función es un espacio aislado, y escribir en ella
crea un local), y los dos Rust la comparan con la del fichero porque
`lookup_var` del entorno de tipos cruza la frontera de la función. Es anterior al
caso Unit: sin ningún `##_` de por medio avisa igual.

### Qué lo sujeta

`type-change/a-function-local-is-not-the-file-name`, roja.

### Corregido el 2026-09-25 (paso P4.7)

El aviso de cambio de tipo pregunta primero `crosses_strong_boundary`, el mismo
predicado de MEM-2. Si el nombre está al otro lado de la frontera de la función, la
asignación crea un local y no hay tipo anterior con que comparar. Siguen avisando un
cambio dentro de la propia función, uno en el fichero y la escritura del estado de un
módulo (MEM-4). `type-change` queda 16 de 16.

---

## GLB-059 — `x + 1` con `x` vacía habla de concatenar cadenas

**Estado:** **corregido 2026-10-05 (paso P3.2)** — decidido por el autor: el `+` nombra los tipos salvo cuando hay texto
**Encontrado por:** midiendo las formas vecinas del caso Unit de [`GLB-043`](GLOBAL.md), 2026-09-25

```zymbol
x = ##_
>> (x + 1) ¶
```

Los tres motores dicen `+ is arithmetic only — use juxtaposition to concatenate
strings: "a" b "c"`. No hay ninguna cadena en el programa: el operando izquierdo es
Unit. La guía es la de otro fallo, `"a" + "b"`, que comparte rama.

### Qué lo sujetaba

Nada: los tres decían lo mismo, así que una celda habría salido verde.

### Decidido el 2026-10-05 (paso P3.2)

Medido antes: el `+` daba la guía de concatenar cadenas con **cualquier** operando que no fuera
número — Unit, Bool, un array, un Char —, mientras `-`, `*` y `%` ya nombraban los tipos
(`arithmetic requires numeric operands: Unit, Int`). Opción 1 de tres: el `+` habla como su familia
cuando **ningún** operando es texto, y la guía de la yuxtaposición se queda para el caso para el que
se escribió, `"a" + b`. Las otras eran el texto de la familia también con cadenas (perdiendo la
pista) y dejarlo.

Los tres motores, el mismo día y en el mismo paso que el kind de [`GLB-088`](GLOBAL.md): TW
`eval_add`, VM `arith_type_error`, `zyjs` `applyOp`. Barrido de 65 casos (seis operadores, cinco tipos
no numéricos a cada lado, `s + s` y los unarios), idéntico en los tres.

### Qué lo sujeta

El golden de `zyquality/corpus/errors/runtime/arithmetic_type_errors.zy`, que imprime `_err` de cada
familia: el texto y el kind.

---

## GLB-060 — El aviso de dirección del rango saltaba con constantes y con `-1`

**Estado:** **decidido y corregido el 2026-09-25**
**Encontrado por:** el autor, en `zyV.zy`

```zymbol
LIM_INI := 1
LIM_FIN := 5
@ i:LIM_INI..LIM_FIN {
    >> i ¶
}
```

Los tres motores avisaban `range direction is decided at runtime…`, igual que con
dos variables. El autor: *«por qué tiene que dar un warning si este valor es un
límite fijo, no una variable»*.

### Qué se midió

La regla callaba solo si los dos extremos eran un entero escrito en el fuente. Diez
formas vecinas, los tres motores igual:

| forma | antes | ahora |
|---|---|---|
| `A := 1`, `B := 3`, `@ i:A..B` | avisa | calla |
| `B := 3`, `@ i:1..B` | avisa | calla |
| `A := 3`, `B := 1`, `@ i:A..B` (hacia abajo) | avisa | calla, como `@ i:3..1` |
| `A := -1`, `B := 1` | avisa | calla |
| `@ i:-1..1` (literales) | **avisa**: `-1` es una expresión | calla |
| una constante dentro de una función | avisa | calla |
| `A := 1`, `b = 3`, `@ i:A..b` | avisa | avisa |
| `B := 1 + 2` (constante calculada) | avisa | avisa |
| `@ i:1..l.MAX` (constante de módulo) | avisa | avisa |

### Decidido

Un extremo es conocido si su valor **se lee en el fuente**: un entero escrito
(también con `-`) o una constante del fichero declarada con uno. Una variable o una
constante calculada siguen avisando, porque ahí el valor no se ve al leer. La
constante de módulo queda para otro paso: el analizador de Rust no conoce hoy los
valores de las constantes de otro módulo.

### Corregido

`TypeEnv::is_known_int_bound` y `literal_int_consts` en Rust; `Checker.isIntLiteral`
y `literalIntConsts` en `zyjs`. Cinco celdas nuevas en `runtime-loops-ranges`: tres
que ya no avisan y dos que sí.

---

## GLB-061 — Una constante sin usar: Rust avisa «unused variable», `zyjs` calla

**Estado:** **decidido y corregido el 2026-09-26**
**Encontrado por:** paso P4.3, al quedar roja `isolation/const-refuses-to-be-destructured-into` por otra causa

```zymbol
K := 1
>> "x" ¶
```

| motor | |
|---|---|
| `zytw`, `zyvm` | `warning: unused variable 'K'` |
| `zyjs` | nada |

Con una variable (`k = 1`) avisan los tres. Hay que decidir si una constante que
nadie lee avisa, y si el aviso la llama *variable*.

### Qué lo sujeta

`isolation/an-unused-constant` (`expect = "ok"`, roja en los dos Rust) y
`isolation/const-refuses-to-be-destructured-into`.

### Decidido y corregido el 2026-09-26

**Medido:** en todo el workspace hay una sola constante sin usar, en el test del corpus
escrito para esto (`analysis/unused_variable.zy`). Los ejemplos están en
`scratchpad/decisiones/p4/1_constante_sin_usar/`.

**Decidido:** avisan los tres, y la llaman constante: `unused constant 'K'`, con la ayuda
`consider removing this constant`.

**Corregido:**

- Rust (`variable_analysis.rs`): una constante que nadie lee da ese aviso. Cubre también
  la rama de «asignada pero nunca leída», porque asignar a una constante ya es un error.
- `zyjs`: la rama nueva, con el código propio `W_UNUSED_CONST` y su entrada en inglés y en
  español. Además, los cuatro sitios que refusan escribir en una constante (asignación,
  `<<`, iterador y desestructuración) la consultaban con `lookup`, que la **marcaba como
  usada**, así que nunca avisaba. Ahora usan `peekVar`.

Medido en 13 formas: igual en los dos analizadores. `K += 2` y `K++` no avisan en
ninguno, porque leen la constante. `isolation` queda 45 de 45.

Una puerta que no pasé en ese paso lo encontró después: la prueba del navegador
`web/tests/dom/reading-help.html`, cuyo programa de ejemplo declara `PI` y no lo lee nunca,
esperaba exactamente dos avisos. Ahora son tres, los mismos que da Rust. Actualizada en el
paso P4-3 E5.

---

## GLB-062 — `-1 =>` y `(3) =>` como patrón: Rust los refusa, `zyjs` los acepta

**Estado:** **decidido y corregido el 2026-09-26**
**Encontrado por:** paso P4.5, al medir las formas vecinas de ZYJS-033

```zymbol
x = -1
r = ?? x { -1 => "menos uno"  _ => "otro" }
>> r ¶
```

| motor | |
|---|---|
| `zytw`, `zyvm` | `expected pattern, found '-'` |
| `zyjs` | `menos uno` |

Con `(3) => …` pasa lo mismo: Rust dice `expected pattern, found '('` y `zyjs`
empareja. `parse_pattern_primary` no tiene rama para `-` ni para `(`. Hay que
decidir si un literal negativo, y un paréntesis, pueden ser un patrón.

### Qué lo sujeta

`runtime-match-patterns/match-arm-with-a-negative-literal`, sin `expect`: solo
pregunta si los motores coinciden, hasta que se decida.

### Decidido y corregido el 2026-09-26

**Decidido:** `-1 =>` es un patrón, porque un número negativo es un literal. `(3) =>` no lo
es, porque un patrón no es una expresión.

**Corregido:**

- Rust (`parse_pattern_primary`): un `-` seguido de un número empieza un patrón, entero o
  decimal, y un rango puede llevar signo en cualquiera de sus extremos (`-5..-1`,
  `-3..3`). La lectura del rango sale a `finish_int_pattern`, que sirve al número con
  signo y al número sin signo. `-y =>` sigue refusándose.
- `zyjs`: `(` sale de lo que puede empezar un patrón, y `-` solo entra si le sigue un
  número.

Diecisiete formas iguales en los tres motores, incluido un negativo dentro de una lista
(`[-1, 2]`). El formateador conserva `-1`, `-1.5` y `-5..-1`. Barrido de parseo: idéntico.
Al medir el decimal salió [`ZYVM-007`](zyvm.md), corregida en el mismo paso.

---

## GLB-063 — Una función en una variable, llamada con otro número de argumentos

**Estado:** **corregido el 2026-09-25** (paso P4.6)
**Encontrado por:** la celda `runtime-functions-hof/lambda-expects-arguments-got`, al medir sus formas vecinas

| programa | `zytw` | `zyvm`, `zyjs`, antes |
|---|---|---|
| `f = (a, b) -> a + b`, `f(1)` | `lambda expects 2 arguments, got 1` | el error sale luego, en la suma |
| `f = (a) -> a`, `f(1, 2)` | `lambda expects 1 arguments, got 2` | **imprime `1`** |
| `f = () -> 1`, `f(5)` | `lambda expects 0 arguments, got 1` | **imprime `1`** |
| `h = g` (función con nombre), `h(1)` | `lambda expects 2 arguments, got 1` | el error sale luego, en la suma |

La celda solo miraba la primera fila. En las otras, la VM y `zyjs` **daban un resultado**
sin avisar, y la VM además copiaba el argumento de más encima de los registros que
la lambda había capturado. Ahora `CallDynamic` en la VM, y `checkCallArity` en `zyjs`,
lo refusan con el texto del TW antes de llamar. Tres celdas nuevas en
`runtime-functions-hof`. La forma vecina de un HOF quedó en [`ZYJS-039`](zyjs.md).

---

## GLB-064 — Un error de módulo en el TW: sin línea, y otra frase en `_err`

**Estado:** **corregido el 2026-09-25** (paso P4.7)
**Encontrado por:** las celdas `modularity/undeclared-item-does-not-leave` y
`runtime-modules-scripts/unexported-function-as-an-error-value`

Al llamar a una función que el módulo no exporta, el TW imprimía `module 'Z' does not
export function 'privada'` **sin** la línea `-->` que dan la VM y `zyjs`. Y, capturado
con `!?`, su `_err` decía **otra frase**, `function 'privada' not exported from module
'Z'`: dos textos para un mismo fallo dentro del mismo motor. La causa era una variante
propia, `FunctionNotExported`, que `locate` no sabía situar y que tenía su propia
redacción para `_err`. Ahora el error es un `Generic` con la frase que se imprime.
`ConstantNotExported`, que no se construía en ningún sitio, se retira con ella. Las
dos celdas pasan a verde, y salen tres frases de un solo lado de la línea base de
mensajes (588 → 585).

---

## GLB-065 — Un diccionario por posición: el texto plano (E1) y la navegación anidada

**Estado:** **decidido y corregido el 2026-09-26** (paso P4-3, E1)
**Encontrado por:** la celda `runtime-collection-ops/named-tuple-update-index-must-be-an`, y al medir sus formas vecinas

**E1, decidido:** el texto de la VM y de `zyjs`, `a dictionary is addressed by key, not by
position: …`, que llama *diccionario* a lo que ahora se llama así. El TW decía
`named tuple update index must be…` para un índice Float, Bool o Char. Ahora usa la misma
frase que ya daba para un Int.

**Al medir la forma anidada salió un defecto de comportamiento**, arreglado con permiso
del autor. Con `v = [#(a: 1)]` y `k = 1`, el TW **leía `v[1>k]` por posición** y devolvía
`1`, cuando la decisión 11 dice que un diccionario se lee por clave, y la forma plana `d[1]`
ya se refusaba. Los textos de la navegación, además, diferían en los tres:

| forma | TW, antes | VM, antes | ahora, los tres (lo que ya hacía `zyjs`) |
|---|---|---|---|
| leer, Int | **devuelve `1`** | la frase de `d[1]` | `… \`d[n>…]\` has no meaning here` |
| leer, Float | la frase de la navegación | `index must be an integer` | `a navigation step is a position (Int) or a dictionary key (String), got Float` |
| editar, Int | `d[n>…]` | `d[n]$~ value` | `d[n>…]$~ value` |
| editar, Float o Bool | la frase de la navegación | la frase del diccionario | la frase de la navegación |

**Corregido:**

- TW: `descend` refusa el diccionario en vez de leerlo por posición. `deep_update_value`
  refusa un paso por posición con el texto de la edición, en lugar de leerlo antes.
- VM: una instrucción nueva, `NavStepCheck`, antes de cada `ArrayGet` de una navegación.
  La VM compilaba la navegación como índices planos, y en ejecución no sabía que estaba
  navegando. En la edición, `vm_deep_set_at` usa su marca `single` para distinguir la
  forma plana de la anidada.

Cuatro celdas nuevas en `runtime-index-nav`, que queda 50 de 50. El banco de rendimiento
pasa (16 de 16) con la instrucción nueva.

---

## GLB-066 — El TW tomaba todo `x.f(…)` por la llamada a un módulo (E2, E3)

**Estado:** **decidido y corregido el 2026-09-26** (paso P4-3, E2 y E3)
**Encontrado por:** las celdas `member-function-calls-not-supported` y `undefined-module-alias`

**E2 y E3, decidido:** el texto de la VM y de `zyjs`, `the dot reaches a dictionary key, and
this is Int`, que dice lo que pasa. El TW decía `member function calls not supported` para
`v[1].f(2)`, y `undefined module alias: 'v'` para `v.f(1)`, con `v` un Int. Este segundo
texto es falso: `v` es una variable.

**Al medir salió la causa, y un defecto de comportamiento**, arreglado en el mismo cambio.
El TW trataba **todo** `x.f(…)` como una llamada a un módulo:

| programa | TW, antes | VM y `zyjs`, y ahora el TW |
|---|---|---|
| `d = #(f: x -> x + 1)`, `d.f(1)` | `undefined module alias: 'd'` | `2` |
| `#(a: 1)`, `.f(1)` | `undefined module alias` | `no key 'f' in dictionary`, de la familia `##Key` |
| `5`, `"ab"`, `[1, 2]` o `1.5`, `.f(1)` | `undefined module alias` | `the dot reaches a dictionary key, and this is …` |

Ahora, si `x` es un alias de módulo, se llama al módulo, como antes. Si no, `x.f` se evalúa
como cualquier valor, con los errores que ya da su lectura, y el resultado se llama
(`call_evaluated`, compartido con la rama de «cualquier otra expresión»). Los módulos siguen
funcionando con `.` y con `::`. Al medir apareció también [`ZYJS-040`](zyjs.md).

---

## GLB-067 — Insertar en la posición 0 o en una negativa (E4)

**Estado:** **decidido y corregido el 2026-09-26** (paso P4-3, E4)
**Encontrado por:** la celda `runtime-collection-ops/insert-index-must-be-positive-1-based`

**Decidido:** el texto del TW, `$+[i] index must be positive (1-based, use 1 to insert at the
beginning), got 0`, que nombra la operación, da la regla y dice cómo insertar al principio.
La VM decía `$+[0] index out of bounds for array of length 2`, y `zyjs` `index 0 is invalid —
Zymbol uses 1-based indexing (…)`.

**Al medir, el negativo**: el TW y la VM refusaban `$+[-1]`, y `zyjs` lo aceptaba e
insertaba delante del último (`[1, 9, 2]`). El texto elegido ya fija la regla («must be
positive»), así que `zyjs` pasa a refusarlo. Corregido en la VM y en `zyjs` con un guarda antes
de la comprobación de límites. Doce formas iguales en los tres, en lista y en cadena: 0,
`-1`, `-5`, el final, pasado el final y un decimal. Una celda nueva para el negativo; el eje
queda 117 de 117.

---

## GLB-068 — `>>|` sin terminal: el TW y la VM daban el texto del sistema operativo (E5)

**Estado:** **decidido y corregido el 2026-09-26** (paso P4-3, E5)
**Encontrado por:** la celda `runtime-io/alternate-screen-without-a-terminal`

**Decidido:** el texto de `zyjs`, `failed to enable raw mode: not a terminal`. El TW y la VM
decían `No such device or address (os error 6)`, que es lo que devuelve Linux y en Windows
o en macOS diría otra cosa.

**Corregido:** los dos motores de Rust comprueban con `IsTerminal` que la entrada y la salida
sean una terminal antes de activar el modo raw, que es la misma comprobación que hace el
arnés `run_one.mjs`. Si falla por otra razón, se conserva el texto del sistema. En `zyjs`, la
frase entera vive ahora en `zymbol.js`: antes el motor decía `no terminal` y el resto venía
del arnés, así que no emparejaba en el inventario de mensajes. `tui/` (un pty de verdad) sigue
3 de 3. El golden `corpus/manual/tui/06_tui_block.expected` se editó a mano.

---

## GLB-069 — Un módulo que exporta una variable: cuatro respuestas (E6)

**Estado:** **decidido y corregido el 2026-09-26** (paso P4-3, E6)
**Encontrado por:** la celda `modularity/module-state-is-not-exportable`

Un módulo con `#> { n }`, donde `n = 0` es una **variable**, tenía cuatro respuestas:

| dónde | qué decía |
|---|---|
| `zymbol check` | `E005: Item 'n' not found in module`, sobre el módulo. **Falso**: `n` existe |
| `run`, TW y `zyjs` | `Module 'E' has no constant 'n'. Available constants: none`, en ejecución, donde se lee |
| `run`, VM | el mismo texto, antes de ejecutar |

**Decidido:** se refusa en el bloque `#>` del propio módulo, antes de ejecutar, en los tres:
`'n' is a variable: a module exports constants and functions`, con la ayuda `declare it
with ':=' if it never changes, or export a function that returns it`.

**Corregido:**

- Rust: `check_exported_variables` en `TypeChecker`, que es el análisis que corren sobre un
  módulo la carga del TW, el compilador de la VM, `zymbol check` y el LSP. `modules.rs` ya
  no dice `E005` cuando el nombre es una variable.
- `zyjs`: la misma regla en el `ModuleBlock` del `Checker`, con el código `E_EXPORT_VAR` y
  su entrada en inglés y en español. El parser guarda ahora la línea y la columna de cada
  nombre exportado, para señalarlo en 2:10 como Rust. Barrido de parseo quitando las
  posiciones: idéntico.

En `run`, los tres lo refusan al cargar el módulo, con la forma de cualquier error
semántico de un módulo (`failed to parse module: 1 semantic error(s) in …`). Siguen
exportándose una constante y una función, y se refusan una variable privada (`_n`) y dos
variables a la vez.

---

## GLB-070 — Una variable local con el nombre de un alias: `m.x` lee cosas distintas

**Estado:** **decidido y corregido el 2026-09-26**
**Encontrado por:** la celda de control de [`ZYVM-008`](zyvm.md)

```zymbol
<# ./m/saludo => m
f() {
    m = #(x: 7)
    <~ m.x
}
>> f() ¶
```

| motor | |
|---|---|
| `zytw` | `Runtime error: Module 'm' has no constant 'x'. Available constants: none` |
| `zyvm` | el mismo texto, al compilar |
| `zyjs` | `7` |

`f` es un entorno fuerte, así que MEM-7 le deja reutilizar el nombre `m`. Dentro de él,
`m` es el diccionario. El TW y la VM miran antes la tabla de alias y leen el módulo.
`zyjs` resuelve el nombre por ámbito, y el más cercano es la variable. El comprobador de
tipos de Rust, desde ZYVM-008, también da la razón a la variable: no refusa el `m.x`, y
el refuso llega después, del motor.

Es la mitad de `.` de un caso que `zyjs` ya corrigió para `::` (`duj::bIj` en
zyKlingonGalaxy, donde una variable `duj` tapaba el módulo). Decidir qué gana es del autor.

### Decisión del autor (2026-09-26): opción C

Se le presentaron tres salidas (`scratchpad/decisiones/las10/LEEME.md` § 3):

- **A**, la que se implementó primero: en una función gana la variable y en el fichero el
  módulo. Así `m.K` significaba dos cosas según dónde estuviera: con `m = #(K: 5)` en el
  fichero daba `1`.
- **B**: tras un `.` gana siempre la variable.
- **C**: MEM-7 alcanza también al alias.

**Eligió C.** Dentro de un entorno fuerte un nombre designa una sola cosa, y el fichero
(o el módulo) es uno, así que ahí una variable, una constante o una función no puede
llamarse como un alias. Se refusa antes de ejecutar, una vez por nombre y en su primer
enlace, con este texto:

    'm' is both a module alias and a variable in this file
      = help: a file is one strong environment and a name designates one thing in it
        (the import is at line 1) — rename the variable; inside a function the name is free

Dentro de una función, o en los parámetros de una lambda, el nombre queda libre, y allí la
variable tapa al alias tras un `.`. Tras `::` se nombra siempre el módulo.

### Lo que costó

- `klingon_galaxy/hov_veS.zy`: `duj` era a la vez el alias del módulo de la nave y su
  posición, dentro del bucle principal del fichero. Se renombró la variable a `duj_Daq`
  (18 apariciones; el alias y sus dos `duj::` quedan igual), se probó una partida en un
  pty en los dos motores y se regeneró `web/examples/games/arcade/klingon_galaxy.zyp`. La
  primera medida, hecha con una expresión regular, lo había descartado como ruido por la
  escritura pIqaD: el barrido con `zymbol check` lo encontró.
- `GO/集計.zy:136`: la variable del bucle `道` tiene el nombre del alias `道` de la línea
  36. No se toca: es del autor.
- `corpus/modules_scope/alias_shadowed_by_variable.zy` se reescribió con la variable
  dentro de una función, que es la forma permitida. La forma del fichero pasó a
  `reject/modules/05_file_variable_takes_an_alias_name.zy`.

### Qué se cambió

- Rust: `check_alias_name` en el comprobador de tipos, llamado en cada enlace del nivel
  del fichero (asignación, constante, `<<`, `><`, `<<|`, variable y patrón de bucle,
  desestructuración, nombre de función).
- `zyjs`: `refuseAliasName`, desde `define` y `defineOrKeep`, con el código `E_NAME`.
- TW: `variable_hides_alias` pasa a ser cualquier variable visible con ese nombre. En el
  fichero ya no puede haberla, y así cubre también el parámetro de una lambda: `p5`, que el
  TW leía del módulo.
- VM: `local_hides_alias`, en la lectura y en los dos caminos de llamada.
- `zyjs`: `Env.hidesAlias`. Además se quitó el recurso al módulo que hacía la lectura con
  `.` cuando el módulo tenía el campo: con una variable local `m` y la clave `K`, `m.K`
  daba el `K` del módulo.

### Qué lo sujeta

`runtime-modules-scripts/`: `variable-that-shares-an-alias-name-is-not-a-module`,
`variable-that-shares-an-alias-name-calls-its-own-lambda`,
`scope-operator-reaches-the-module-through-a-shadowing-variable`,
`function-variable-hides-a-constant-the-module-does-have`,
`file-variable-cannot-take-an-alias-name` y `lambda-parameter-hides-an-alias-of-its-name`,
todas en verde, y la forma de `reject/`.

De paso salieron [`ZYJS-042`](zyjs.md) y [`ZYJS-043`](zyjs.md), dos avisos que solo da
`zyjs`. Están registrados y sin tocar.

---

## GLB-071 — `#|texto|` se tipaba como Float: un índice correcto se refusaba antes de ejecutar

**Estado:** **corregido el 2026-09-26**
**Encontrado por:** la revisión de las nueve LDV tras GLB-070: `GO/集計.zy` seguía refusado
con ocho `array index must be Int, got Float` después de renombrar su variable

```zymbol
a = [10, 20, 30]
s = "2"
>> a[#|s|] ¶
```

| motor | antes |
|---|---|
| `zytw`, `zyvm` | `array index must be Int, got Float`, antes de ejecutar |
| `zyjs` | `20` |

`#|s|` da un Int o un Float según lo que diga el texto, y eso solo se sabe al ejecutar. El
analizador de Rust lo tipaba siempre como `Float`, y además no miraba el operando: un
nombre sin definir dentro de `#|…|` no se refusaba (la cuarta aparición de la zona ciega
de `infer_expr`).

### Qué se cambió

`Expr::NumericEval` se infiere como `Number`, que es el tipo que ya existía para «numérico
sin determinar», y su operando se infiere como cualquier otro. `GO/集計.zy` pasa `check`
sin errores ni avisos.

### Qué lo sujeta

`runtime-format-convert/numeric-eval-of-text-is-a-valid-index` y
`numeric-eval-of-an-undefined-name`, en verde.

---

## GLB-072 — Una excepción hecha para conservar un mensaje abrió un hueco en la regla: `arr[1][1] $~ 0` devolvía la fila cambiada

**Estado:** **corregido el 2026-09-07** — archivado el 2026-10-02, con retraso: hasta entonces
sólo existía su chincheta, con el id `ZYQ-002`, de una serie que nadie declaró
**Encontrado por:** el cierre de `arr[i][j]` (2026-09-06), al cruzar receptor × acción en
`axes/chained-index.toml` y `axes/addressing.toml`

### Qué se observa

`arr[i][j]` se cerró el 2026-09-06. El primer corte dejaba pasar `$~`, para que
`d["x"]["y"]$~ 9` siguiera imprimiendo la redacción ya grabada en ZyQuality
(`reject/collections/11`, «this edit has nothing to write into»). Esa excepción abrió
dos puertas, y son las dos formas que **sí** tienen dónde poner su resultado — por eso
ninguna llegaba al rechazo de la edición que debía pararlas:

```zymbol
arr = [[1,2,3],[4,5,6],[7,8,9]]
arr[1][1] $~ 0            // la sentencia
x = arr[1][1] $~ 0        // reject/collections/15 en ZyQuality
```

| motor | antes |
|---|---|
| `zytw`, `zyvm`, `zyjs` | `[0, 2, 3]` — la fila 1 con su primer elemento cambiado —, salida 0, sin diagnóstico |

Un valor plausible por una forma que no existe. Ningún diferencial podía verlo: los tres
motores coincidían perfectamente, que es la clase que § 3 de `INDICE.md` reserva a este
fichero.

### Qué se cambió

Se retiró la excepción: la cadena se rechaza en cuanto se **lee**, siga lo que siga al
grupo. `d["x"]["y"]$~ 9` informa ahora de la cadena, que es su primera causa;
`f()[1]$~ 5` conserva su redacción, porque ahí no hay cadena sino una llamada que nada
sujeta.

La lección es la que vale la chincheta: una excepción tallada para proteger un
**mensaje** es una excepción en la **regla**.

### Qué lo sujeta

[`GLB-072_accion_sobre_cadena.zy`](../cases/pin/GLB-072_accion_sobre_cadena.zy), y en
ZyQuality `reject/collections/15`.

---

## GLB-073 — Empates en `$^`: cada motor deja los elementos iguales en un orden distinto, y el lenguaje no dice cuál

**Estado:** **corregido 2026-10-03 (paso P2, GLB-073)** — decidido por el autor: `$^` es estable
**Encontrado por:** reescribir el fósil `corpus/collections/22_sort_named.zy` (2026-10-02):
llevaba sin ejecutarse en ningún motor desde la importación del corpus, tapado para `zyjs`
por una exclusión `ANSI_FORMAT`, y la primera ejecución real divergió

```zymbol
p = [#(n: "Zara", s: 88), #(n: "Inti", s: 72), #(n: "Luna", s: 95),
     #(n: "Omar", s: 72), #(n: "Mia", s: 60)]
q = p$^ (a, b -> a.s > b.s)
>> q[3].n " " q[4].n ¶
```

| motor | empate a 72 |
|---|---|
| `zytw`, `zyvm` | `Inti Omar` — el orden de entrada |
| `zyjs` | `Omar Inti` |

### Causa

Los dos algoritmos intercambian una pareja cuando el comparador responde `#0`, y con un
comparador estricto (`>`) un empate responde `#0` en los dos sentidos. Qué empate acaba
delante depende entonces del algoritmo: burbuja en el TW
(`zymbol-interpreter/src/collection_ops.rs:942`, cuyo comentario dice *«stable»* y con esa
regla de intercambio no lo es) e inserción en `zyjs` (`web/src/zymbol/zymbol.js`, `case
'$^'`). Con tres elementos los dos coinciden por casualidad; con estos cinco, no.

`GUIDE.md` § Sort dice que el comparador responde `#1` si el primero va antes, y nada de los
empates. `REFERENCE.md`, `COLLECTIONS.md` y `LLM.md` tampoco.

### Lo que midió la decisión (2026-10-03)

El ejemplo de cinco elementos coincidía por casualidad. Con nueve y tres grupos de empates
(`a`…`i`, claves 2,1,2,1,2,1,3,1,2), **ningún** motor era estable con un comparador
estricto — el TW daba `giacehfdb` donde lo estable es `gaceibdfh`, mezclando los empates, no
conservándolos —, y **los tres** lo eran ya con uno no estricto (`>=`, `<=`). Los 13
comparadores que escriben los seis programas del workspace que usan `$^` son estrictos, y
`GUIDE.md` sólo muestra estrictos.

Tres reglas simuladas contra `sorted` de Python, 300 arrays de 9 elementos:

| regla | estricto | no estricto |
|---|---|---|
| la de antes: intercambiar si el primero no va antes | 0/300 | 300/300 |
| A: intercambiar si el segundo va antes | 300/300 | 0/300 — invierte los empates |
| B: intercambiar si el primero no va antes **y** el segundo sí | 300/300 | 300/300 |

### Decidido: regla B, en los tres

Opción 1 de tres (las otras: regla A, más barata, que rompía los comparadores no estrictos;
y unificar el algoritmo sin garantizar nada sobre los empates). El TW y la VM preguntan al
comparador la segunda vez sólo cuando la primera responde `#0`; `zyjs` dejó su ordenación por
inserción y corre la misma burbuja, llamada por llamada. Medido: los cuatro comparadores
(`>`, `>=`, `<`, `<=`) dan el orden de `sorted` en los tres; un comparador que imprime
imprime lo mismo en los tres; `[]`, un elemento, cadenas y Float, iguales; el comparador que no
responde un Bool sigue siendo `##Type`. `GUIDE.md` § Sort documenta la garantía.

### La propuesta, tal como estaba

Decidir que `$^` es **estable** — es lo que el comentario del TW ya afirma y lo que garantiza
`Array.prototype.sort` desde ES2019 — y que los tres motores intercambien sólo cuando el
segundo debe ir antes que el primero, no cuando el primero no debe ir antes. Propuesta, no
decisión.

### Qué lo sujeta

`runtime-collection-ops/sort-ties-under-a-strict-comparator`, ya sin `open_finding` y con un
oráculo (`sorted` de Python es estable), más `sort-many-ties-under-a-strict-comparator`,
`sort-many-ties-under-a-non-strict-comparator` (los dos con oráculo) y
`sort-comparator-calls-in-the-same-order`. Antes de la decisión la sujetaba, con
`open_finding = "GLB-073"`, en KNOWN hasta el 2026-10-03, cuando salió DEBT PAID y pasó a
afirmar el orden decidido. El fichero del corpus perdió sus empates
a propósito: un fichero pregunta sólo lo que el lenguaje ha decidido.

---

## GLB-074 — Los motores Rust avisan `unused variable` de una variable que se lee, si un parámetro de lambda se llama igual

**Estado:** **corregido 2026-10-02 (paso P1.1)** — era un falso positivo, sin decisión pendiente
**Encontrado por:** el cruce del 2026-10-01 de las exclusiones `ANSI_FORMAT` de ZyQuality con
`zyddt ask`: `corpus/memory_correct_01_lambdas.zy` divergía en el aviso

```zymbol
base = 100
f = (base, x) -> base + x
>> f(base, 2) ¶          // imprime 102: `base` se lee
```

| motor | avisa |
|---|---|
| `zytw`, `zyvm`, `zymbol check` | `unused variable 'base'` en la línea 1 |
| `zyjs` | nada — y tiene razón |

Con el parámetro renombrado (`(b, x) -> b + x`) ninguno avisa.

### Causa

`variable_analysis.rs`, brazo `Expr::Lambda`: el parámetro se declaraba en `variables`
(indexado por nombre) y se quedaba allí al salir de la lambda, así que la lectura posterior
`f(base, 2)` se acreditaba al parámetro. Ahora se aparta la entrada de fuera y se repone al
salir. Es la forma de [`GLB-003`](GLOBAL.md) — declaraciones indexadas por NOMBRE, de
modo que la segunda pisa a la primera —, aquí con el parámetro de la lambda pisando a la
variable de fuera: la lectura de la línea 3 no se le acredita a la primera `base`.
Medido con una colección (`base = [1, 2, 3]`, `base$#` en la lambda): `last_use.rs` NO
comparte la confusión; `base` sigue vivo y se imprime tras la llamada, en `zytw` y `zyvm`.

### Alcance

`corpus/memory_correct_01_lambdas.expected` graba el aviso falso como correcto. Al corregirlo,
ese golden salió STALE y se regrabó: sólo se fue el aviso.

### Qué lo sujeta

`unused/lambda-parameter-shadowing-a-read-variable`, sin
`open_finding` desde la corrección, más las celdas de colección y de lambda de bloque y las
de control del mismo eje.

---

## GLB-075 — `<\ ls \>`: cuatro respuestas para un nombre sin definir dentro de una orden de shell

**Estado:** **corregido 2026-10-02 (paso P1.2)** — sin decisión pendiente: `GLB-004` ya fijó
que cada argumento de `<\ … \>` es una expresión
**Encontrado por:** el análisis de los arneses del 2026-10-01, al ver por qué seis ficheros
`i18n/test_*` del corpus no parseaban en el CLI y sí en `zyjs`

```zymbol
_x = <\ ls \>
>> "fin" ¶
```

| camino | respuesta |
|---|---|
| `zymbol check` | nada |
| `zytw` | error **de ejecución**: `'ls' is undefined — did you mean 'ls°' (hot definition)?` |
| `zyvm` | error **estático**: `undefined variable 'ls'` |
| `zyjs` | error de ejecución: `cannot run 'ls'` — lo toma como texto de shell |

`_x = ls`, fuera de `<\ … \>`, es el mismo error estático en los cuatro. Y
`_x = <\ ls | wc -l \>` lo rechazan al parsear los motores Rust (`expected expression,
found '|'`) mientras `zyjs` lo parsea y falla al ejecutar: la dirección permisiva del
navegador.

### Causa

- **Rust:** `zymbol-semantic/src/type_check.rs:3520` responde `String` para
  `Expr::Execute(_) | Expr::BashExec(_)` sin inferir los argumentos, así que ninguna
  comprobación entra ahí. Es la **quinta** aparición de la zona ciega de `infer_expr` (los
  operandos de `$`, el cuerpo de bloque de una lambda, `#|…|` en [`GLB-071`](GLOBAL.md), …).
  La VM lo ve porque su compilador resuelve el nombre al compilar.
- **zyjs:** su lexer captura `<\ … \>` como **un** token de texto (`zymbol.js`, línea ~800),
  sin parsear expresiones: una palabra suelta es texto y `|` no es un error.

### Arreglo

Hecho: `type_check` infiere cada argumento como cualquier otra expresión, y el lexer de
`zyjs` emite `BASHOPEN`/`BASHCLOSE` y lexea el contenido normalmente; el intérprete evalúa y
concatena los argumentos (`expr.args`), y las sustituciones del navegador (`date`, `echo`)
se reconocen sobre el resultado. Barrido de parseo de los 3107 `.zy` antes y después: el
estado sólo cambia en `bare-word-pipe-does-not-parse` (OK → ERR, que es lo buscado).
`check` de todos los ficheros con `<\`: sólo rechaza los de las celdas y
`corpus/i18n/matematicas/http.zy`, que tenía `'%{http_code}'` — una interpolación de una
variable inexistente en una función que nadie llama —; escapado a `%\{http_code\}`.
Con `<\ cmd \>` y `cmd` definida, `zyjs` ya da el valor, no el texto «cmd».

### Qué lo sujeta

`environment/bare-word-is-a-variable` y `environment/bare-word-pipe-does-not-parse`, ya sin
`open_finding`, y tres celdas nuevas: `bare-word-call-arity-is-checked`,
`bare-word-call-output-mark-is-checked` y `bare-word-defined-variable-is-its-value`. No se llaman `shell-*` a propósito: esa regla de
`exclusions.toml` excusa a `zyjs`, y aquí `zyjs` es la mitad de la pregunta.

---

## GLB-076 — Un `(…)` o un `[…]` suelto tras una expresión completa: los motores Rust lo rechazan al parsear, `zyjs` lo lee como otra cosa

**Estado:** **corregido 2026-10-03 (paso P2, GLB-076)** — decidido por el autor: rechazo estático
en todo contexto tras un operador sin operando
**Encontrado por:** los fósiles `corpus/collections/22_sort_named.zy` y
`corpus/strings/09_length.zy`, el 2026-10-02: eran los únicos ficheros que provocaban estos
diagnósticos, y su exclusión `ANSI_FORMAT` tapaba la divergencia desde la importación

```zymbol
x = [3, 1]$^+ (1)        // forma antigua: $^+ con comparador
t = s$++[1:"x"]          // forma antigua: inserción en una cadena
```

| programa | `zytw`, `zyvm` | `zyjs` |
|---|---|---|
| `x = [3, 1]$^+ (1)` | estático: `unexpected '(' at statement level` · help `use '(a, b) = expr' for tuple destructuring` | **ejecución**: `expression is not callable` |
| `t = s$++[1:"x"]` | estático: `unexpected '[' at statement level` · help `use '[a, b] = expr' for array destructuring` | estático: `expected ']' after index` · help `array indexing must use brackets…` |

### Arreglo propuesto

Que la expresión de una sentencia termine donde termina en Rust, y que `zyjs` lo refuse al
parsear con el mismo texto; y que la ayuda deje de proponer desestructurar cuando lo que hay
delante del grupo no es un nombre. Propuesta, no decisión.

### Qué lo sujeta

`syntax-expressions/stray-group-after-an-expression` y
`syntax-expressions/stray-bracket-after-an-expression`, que hasta la decisión llevaban
`open_finding = "GLB-076"`.

### Lo que midió la decisión (2026-10-03)

La incoherencia estaba también **dentro** de Rust: en una asignación la sentencia terminaba tras
el operador y el `(`/`[` sobrante se rechazaba; dentro de `>>` se llamaba o se indexaba el
resultado.

| programa | `zytw`, `zyvm` | `zyjs` |
|---|---|---|
| `x = [3, 1]$^+ (1)` | estático, ayuda de desestructurar | ejecución: `expression is not callable` |
| `>> [3, 1]$^+ (1) ¶` | ejecución: `expression is not callable` | ídem |
| `x = [3, 1]$^+ [1]` | estático | `1` |
| `>> [3, 1]$^+ [1] ¶` | `1` | `1` |
| `a = [3, 1]` · `x = a$# [1]` | estático | ejecución: `cannot index into Int` |

Ningún programa del workspace escribía `(`/`[` tras `$#`, `$^+` o `$^-` (la única coincidencia
era un comentario).

### Decidido: rechazo estático (opción 1 de tres)

Un `(` o un `[` en la misma línea justo después de un operador que **no lleva operando** —
`$#`, `$^+`, `$^-`, y `$++` cuando no lleva ningún elemento (el segundo fósil; se incluyó por
ser, sin elementos, un operador sin operando) — se rechaza al parsear, en todo contexto y en los
tres motores, con un texto por caso y una ayuda que dice lo que el programa quería:
`(c$^+)[i]` para indexar, `c$^ (a, b -> a < b)` para ordenar con comparador, `c$+[i] value`
para insertar. Las otras opciones eran continuar la expresión en todas partes (la forma vieja
`$^+ (comparador)` habría fallado sólo al ejecutar) y dejar cada contexto como estaba.

Rust: `Parser::refuse_after_operandless` en `zymbol-parser/src/collection_ops.rs`, llamado desde
`parse_collection_length`, `parse_collection_sort` y `parse_string_insert`; el camino en línea de
`$#` en `lib.rs` pasó a llamar a `parse_collection_length`. `zyjs`: `refuseAfterOperandless`,
con los mismos textos (`messages`: 499 → 506 en común). Barrido de parseo de `zyjs` sobre los
3126 `.zy`: sólo cambian las dos celdas de este hallazgo. `check` de todo el workspace: los
mensajes nuevos sólo salen en esas celdas.

Los dos diagnósticos de nivel de sentencia (`unexpected '(' / '[' at statement level`) siguen
siendo alcanzables — una sentencia que es sólo `(1)` o `[x]` — y tienen ahora celda propia
(`statement-opening-with-a-group`, `statement-opening-with-a-bracket`). Lo sujetan además
`stray-group-inside-output`, `stray-bracket-after-a-sort-ascending`,
`stray-bracket-after-a-sort-descending`, `stray-group-after-a-sort-descending`,
`stray-bracket-after-a-length`, `stray-group-after-a-length` y el control
`parenthesized-operation-is-indexed`, con oráculo.

Al medir salieron dos más: [`GLB-085`](GLOBAL.md) (un pánico de la VM, corregido) y
[`GLB-086`](GLOBAL.md) (un `(` tras un operador **con** operando, abierto).

---

## GLB-077 — Una edición sobre un camino con rango: Rust la refusa por una razón y `zyjs` por otra; y dos ayudas del parser no se muestran nunca

**Estado:** **corregido 2026-10-03 (paso P2, GLB-077)** — decidido por el autor: rechazo en los tres con la razón del rango
**Encontrado por:** buscar qué provoca las ayudas `CHAINED_BRACKETS` y `RANGE_IN_PATH`, que
`reach.py` lista como no provocadas (2026-10-02)

```zymbol
m = [[1, 2], [3, 4]]
m[1..2>1]$+ 5
```

| motor | respuesta |
|---|---|
| `zytw`, `zyvm` | `this edit has nothing to write into` · help `this edits what the expression produced, and nothing holds it — assign the result to a name first` |
| `zyjs` | `expected ']' after index` (columna 6): no parsea la forma |

La **lectura** `>> m[1..2>1] ¶` funciona en los tres (`[1, 3]`); es la sentencia de edición
la que diverge. `m[1>1..2]$+ 5` da lo mismo, y `m[1..2>1]$~ 9` da en Rust
`collection update ($~) requires a place to write` y en `zyjs` el mismo error de parseo.

### Las dos ayudas que nadie ve

`zymbol-parser/src/lib.rs:1974-1975` define `CHAINED_BRACKETS` («a bracket after a bracket is
what the navigator is for…») y `RANGE_IN_PATH` («a write reaches one place, so its path has
no ranges») como ayuda de `this edit has nothing to write into`. Ninguna sale:

- una cadena `d["x"]["y"]` se rechaza ya al **leerla** desde [`GLB-072`](GLOBAL.md), antes de
  que `flatten_receiver` la vea;
- los caminos con rango probados llegan a la ayuda `NO_NAME`, no a `RANGE_IN_PATH`.

### Arreglo propuesto

Decidir si una edición sobre un camino con rango debe nombrar el rango — es lo que el parser
quería decir con `RANGE_IN_PATH` — y encaminarla ahí, o borrar las dos constantes; y que
`zyjs` parsee la forma y la refuse con la misma regla. Propuesta, no decisión.

### Qué lo sujeta

`syntax-index-nav/edit-on-a-ranged-path`, que hasta la decisión llevaba
`open_finding = "GLB-077"`.

### Lo que midió la decisión (2026-10-03)

Por qué no salían las dos ayudas, en el código: el parser **nunca** construye un `DeepIndex` con
rango — un paso con rango, simple (`a[1..2]`) o en un camino (`m[1..2>1]`), se vuelve un
`FlatExtract` —, así que `flatten_receiver` caía en su brazo genérico y respondía `NO_NAME`
(«asigna el resultado a un nombre primero», un consejo que lleva a editar una copia).
`CHAINED_BRACKETS` era inalcanzable: la cadena se rechaza al **leerla** (`GLB-072`), y a nivel de
sentencia `(m[1])[2]$~ 9` se rechaza antes por empezar con `(`. El rango simple estaba en el
mismo caso que el del camino, y `zyjs` no parseaba ninguno de los dos como receptor.

`COLLECTIONS.md` § 1 pone el corte `$[..]` entre los consultores (selecciona un subconjunto y
construye) y dice que *«every editing `$` writes back at its receiver's path»*: un receptor con
rango no es un camino a un lugar.

### Decidido: la razón del rango (opción 1 de tres)

Un receptor cuyo corchete tiene un rango se rechaza en los tres con la ayuda `a write reaches one
place, so its path has no ranges`: la familia `$+`… con `this edit has nothing to write into`, y
`$~` con su propio titular, `collection update ($~) requires a place to write`. `CHAINED_BRACKETS`
se borró en Rust y su gemela `CHAINED` en `zyjs`. Las otras opciones eran borrar las dos ayudas y
dejar `NO_NAME`, y que una edición sobre un rango escribiera en cada lugar (una funcionalidad que
contradice `COLLECTIONS.md`).

Rust: `is_ranged_path` en `zymbol-parser/src/lib.rs`, usado por `flatten_receiver` y por
`parse_collection_update`. `zyjs`: `bracketHasRange` desvía la sentencia `name[…]` con rango al
camino de expresión, que ya sabía leerlo, y `flatten` reconoce el `NavIndex` `flat` con rango.
Medido en los tres: `$+` y `$~` con rango en camino y simple, iguales; las lecturas, las ediciones
sin rango, las cadenas y `a[1:2]$+ 5`, sin cambios. Barrido de parseo de `zyjs`: sólo cambia la
celda de este hallazgo (de un error de parseo al rechazo).

Lo sujetan, en `syntax-index-nav`: `edit-on-a-ranged-path`, `update-on-a-ranged-path`,
`edit-on-a-range`, `update-on-a-range` y el control `edit-on-one-place-of-a-path`. Al medir salió
[`GLB-087`](GLOBAL.md).

---

## GLB-078 — Buscar todas las posiciones de la cadena vacía: el TW no encuentra ninguna, la VM y `zyjs` seis

**Estado:** **corregido 2026-10-03 (paso P2, GLB-078/079)** — decidido por el autor: un patrón vacío es error `##Index`
**Encontrado por:** el análisis de los arneses del 2026-10-02, al leer
`zyquality/cases/collect/findall_empty_pattern.zy`: uno de los ocho casos sembrados el
2026-08-07 para unos oráculos que nunca se construyeron. Nada ejecutaba `cases/`, así que
esta divergencia lleva viva desde ese día sin que nada la pregunte

```zymbol
>> ("hello"$?? "") ¶
```

| motor | respuesta |
|---|---|
| `zytw` | `[]` |
| `zyvm`, `zyjs` | `[1, 2, 3, 4, 5, 6]` |

### Qué hay que decidir

Hay tres respuestas defendibles: ninguna posición (la cadena vacía no es algo que se
encuentre), todas (antes de cada carácter y al final: seis, que es lo que da casi cualquier
lenguaje), o un error (un patrón vacío no es una búsqueda). Ningún documento lo dice. El
caso hermano es [`GLB-079`](GLOBAL.md), y conviene decidir los dos juntos.

### Qué lo sujeta

`runtime-collection-ops/find-all-of-the-empty-string`, que hasta la decisión llevaba
`open_finding = "GLB-078"` sin `expect` y sólo preguntaba si coincidían; ahora afirma el
rechazo (abajo).


### Decidido el 2026-10-03, junto con [`GLB-079`](GLOBAL.md)

Medido antes de decidir, con las formas vecinas (cada una, un programa `>> (…) ¶`):

| expresión | `zytw` | `zyvm` | `zyjs` |
|---|---|---|---|
| `"hello"$?? ""` | `[]` | `[1, 2, 3, 4, 5, 6]` | `[1, 2, 3, 4, 5, 6]` |
| `""$?? ""` | `[]` | `[1]` | `[1]` |
| `"hello" $/ ""` | `[, h, e, l, l, o, ]` | `[, h, e, l, l, o, ]` | `[h, e, l, l, o]` |
| `"" $/ ""` | dos cadenas vacías | dos cadenas vacías | `[]` |
| `"hello"$~~["":"X"]` | `hello` | `XhXeXlXlXoX` | **no termina** |
| `"hello"$~~["":"X":1]` | `hello` | `Xhello` | `Xhello` |
| `"hello"$? ""` | `#1` | `#1` | `#1` |
| `"hello"$- ""`, `$-- ""` | `hello` | `hello` | `hello` |

Ningún programa del workspace usa un patrón vacío, ni literal ni por una variable.

Opción 1 de tres: **error `##Index`** (tipo correcto, valor que no sirve: D1) en los tres
operadores que *localizan* apariciones — `$??` (`$?? pattern must not be empty`), `$/`
(`$/ delimiter must not be empty`) y `$~~` (`$~~ pattern must not be empty`). Las otras eran
«el vacío está en cada frontera» (la respuesta de la VM) y «caracteres sin extremos, ninguna
posición». Se quedan como estaban, porque su respuesta no depende de cómo se lea el vacío:
`$? ""` es `#1` y `$-`/`$--` con `""` no quitan nada.

Implementado en los tres; en la VM, en `StrSplit` y en sus cuatro fusiones (`Count`, `Map`,
`Filter`, `Reduce`). El cuelgue de `zyjs` con `$~~` desaparece con el rechazo:
`indexOf('', i)` es siempre `i`, y el bucle volvía a encontrar el vacío delante del mismo
carácter. Con una cuenta negativa y un patrón vacío, los tres nombran primero la cuenta.

Lo sujetan, en `runtime-collection-ops`: `find-all-of-the-empty-string`,
`split-by-the-empty-string`, `replace-the-empty-string`, `replace-the-empty-string-first-n`,
`split-by-the-empty-string-then-count` (un `!?` con un único `:! ##Index`; el camino que no
rechaza llega a `1 / 0`, un `##Div` que escapa) y `the-empty-string-is-contained`, con oráculo.
Al medir salieron cuatro más: [`GLB-081`](GLOBAL.md) a [`GLB-084`](GLOBAL.md).

---

## GLB-079 — Partir una cadena por la cadena vacía: los motores Rust dejan una cadena vacía en cada extremo, `zyjs` no

**Estado:** **corregido 2026-10-03 (paso P2, GLB-078/079)** — decidido por el autor: un separador vacío es error `##Index`
**Encontrado por:** el mismo caso abandonado que [`GLB-078`](GLOBAL.md),
`zyquality/cases/collect/split_empty_separator.zy`, del 2026-08-07

```zymbol
>> ("hello" $/ "") ¶
```

| motor | respuesta |
|---|---|
| `zytw`, `zyvm` | `[, h, e, l, l, o, ]` |
| `zyjs` | `[h, e, l, l, o]` |

### Causa

Cada motor responde lo que responde la biblioteca de su anfitrión: el `split("")` de Rust
produce una cadena vacía al principio y otra al final, y el de JavaScript, no. Es la clase
que el proyecto ya ha visto otras veces: el lenguaje anfitrión decidiendo por Zymbol.

### Qué hay que decidir

Los caracteres sin extremos vacíos (lo que la mayoría espera, y lo que da `zyjs`), los
extremos (lo que da Rust), o un error, como en [`GLB-078`](GLOBAL.md). Ningún documento lo
dice.

### Qué lo sujeta

`runtime-collection-ops/split-by-the-empty-string`, que hasta la decisión llevaba
`open_finding = "GLB-079"` sin `expect`; ahora afirma el rechazo.

### Decidido el 2026-10-03

Con [`GLB-078`](GLOBAL.md), donde están la medición, las opciones y las celdas: un separador
vacío es error `##Index` (`$/ delimiter must not be empty`).

---

## GLB-080 — Un predicado de `$|` que no devuelve un Bool: el TW lo rechaza como `##Type`, la VM y `zyjs` lo leen como verdadero o falso

**Estado:** **corregido 2026-10-03 (paso P2, GLB-080)** — decidido por el autor: error `##Type` en los tres, como [`GLB-024`](GLOBAL.md)
**Encontrado por:** al medir las formas vecinas de `GLB-024` (paso P1.3, 2026-10-03)
**Familia:** las reglas de la v0.0.9 sin truthiness

```zymbol
a = [3, 1, 2]
!? {
    >> (a$| (x -> x + 1)) ¶
} :! ##Type {
    >> "Type" ¶
} :! {
    >> "otro" ¶
}
```

| predicado | `zytw` | `zyvm` | `zyjs` |
|---|---|---|---|
| `x -> x + 1` (Int) | `##Type`: `filter lambda must return boolean, got Int` | `[3, 1, 2]` | `[3, 1, 2]` |
| `x -> 0` | `##Type` | `[]` | `[]` |
| `x -> "si"` / `x -> ""` | `##Type` | todo / nada | todo / nada |
| `x -> [1]` / `x -> []` | `##Type` | todo | todo |
| `x -> #1` (Bool) | `[3, 1, 2]` | `[3, 1, 2]` | `[3, 1, 2]` |

Los dos Rust y `check` avisan en tiempo de análisis (`filter lambda should return Bool, got
Int`), pero la VM sigue ejecutando con truthiness.

### Decidido el 2026-10-03

Opción 1 de tres (error `##Type`; las otras eran truthiness en los tres y aviso sin error).
La VM tenía dos sitios de filtro con `is_truthy()` — el de colección y el fusionado
`s$/ sep$| f` —, y `zyjs` uno con `truthy()`; los tres lanzan ya `filter lambda must return
boolean, got {tipo}`, el texto del TW. Barrido 4 colecciones (array, tupla, cadena,
diccionario) × 7 predicados (`1`, `0`, `1.5`, `""`, `[]`, `#1`, `x > 1`): iguales en los
tres. Ningún programa del workspace usaba un predicado que no fuera Bool.

### La pregunta, tal como se planteó

Si `$|` sigue a `$^` (error `##Type` en los tres, que es lo que ya hace el TW) o si un
predicado tiene otro significado. Ningún documento lo dice para `$|`; la regla general de
v0.0.9 («sin truthiness») apunta a lo primero.

### Qué lo sujeta

`runtime-functions-hof/filter-predicate-not-a-bool-is-a-type-error`, sin
`open_finding` desde la corrección, y `filter-after-split-predicate-not-a-bool-is-a-type-error`
para el camino fusionado de la VM.

---

## GLB-081 — Coincidencias solapadas en `$??`: la VM las saltaba

**Estado:** **corregido 2026-10-03 (paso P2, GLB-078/079)** — decidido por el autor: solapadas
**Encontrado por:** al medir las vecinas de `GLB-078`

```zymbol
>> ("aaa"$?? "aa") ¶
>> ("aaaa"$?? "aa") ¶
```

| | `zytw` | `zyvm` | `zyjs` |
|---|---|---|---|
| `"aaa"$?? "aa"` | `[1, 2]` | `[1]` | `[1, 2]` |
| `"aaaa"$?? "aa"` | `[1, 2, 3]` | `[1, 3]` | `[1, 2, 3]` |

La VM usaba `match_indices` de Rust, que no solapa. Decidido: **cada posición donde empieza el
patrón** — la lectura literal de *«all positions of a pattern»* (`GUIDE.md`) y lo que ya hacían
el TW y `zyjs`; la otra opción era no solapar, como cuenta `$~~`. La VM recorre ahora ventanas
(`windows`) sobre bytes en ASCII y sobre caracteres si no. Lo sujeta
`runtime-collection-ops/find-all-overlapping`, con oráculo.

---

## GLB-082 — `$??` con un patrón más largo que la cadena: el TW entraba en pánico

**Estado:** **corregido 2026-10-03 (paso P2, GLB-078/079)** — sin decisión: la VM y `zyjs` ya daban `[]`
**Encontrado por:** leyendo `eval_collection_find_all` del TW al medir `GLB-078`

```zymbol
>> ("ab"$?? "abc") ¶
```

`thread 'zymbol-program' panicked … range end index 3 out of range for slice of length 2`.
`saturating_sub` daba 0 y el bucle cortaba `string_chars[0..3]`. Ahora un patrón más largo que
la cadena no está en ninguna parte. Lo sujeta
`runtime-collection-ops/find-all-of-a-pattern-longer-than-the-text`, con oráculo.

---

## GLB-083 — `$??` de un carácter en un texto no ASCII: la VM numeraba las coincidencias

**Estado:** **corregido 2026-10-03 (paso P2, GLB-078/079)** — sin decisión
**Encontrado por:** leyendo `StrFindPos` de la VM al medir `GLB-078`

```zymbol
>> ("ñaña"$?? 'a') ¶
```

La VM daba `[1, 2]` —el ordinal de cada coincidencia: `.filter().enumerate()`— donde el TW y
`zyjs` dan `[2, 4]`. Sólo en el camino no ASCII con un carácter como patrón; el de cadena ya
convertía bytes a posiciones. Lo sujeta
`runtime-collection-ops/find-all-of-a-char-in-a-non-ascii-text`, con oráculo.

---

## GLB-084 — `$~~[p:r:N]` en el TW volvía a buscar desde el principio y reemplazaba lo que acababa de escribir

**Estado:** **corregido 2026-10-03 (paso P2, GLB-078/079)** — sin decisión: la VM y `zyjs` ya acertaban
**Encontrado por:** leyendo `eval_string_replace` del TW al tocarlo para `GLB-078`

```zymbol
>> ("hello"$~~["l":"Ll":2]) ¶
```

El TW daba `heLLllo`; la VM y `zyjs`, `heLlLlo`. Tras cada reemplazo buscaba desde el inicio de
la cadena ya modificada, así que encontraba la `l` del reemplazo. Si el reemplazo no contiene el
patrón (`"l"` → `"L"`) no se nota, y por eso nadie lo vio. Ahora usa `str::replacen`, de
izquierda a derecha y sin volver sobre lo escrito. Lo sujeta
`runtime-collection-ops/replace-first-n-does-not-look-at-what-it-wrote`, con oráculo.

---

## GLB-085 — `x = n 1`: la VM entraba en pánico al compilar una yuxtaposición con un entero literal a la derecha

**Estado:** **corregido 2026-10-03 (paso P2, GLB-076)** — sin decisión: el autor confirmó que es
una yuxtaposición válida y que `x` es el texto `"51"`, lo que ya daban el TW y `zyjs`
**Encontrado por:** al medir las vecinas de `GLB-076`

```zymbol
n = 5
x = n 1
>> x ¶
```

| | `zytw` | `zyvm` | `zyjs` |
|---|---|---|---|
| `x = n 1`, `x = 5 1`, `x = 5 (1)` | `51` (String, `$#` 2) | `panicked … internal error: entered unreachable code` | `51` (String) |

### Causa

`zymbol-compiler/src/lib.rs`: la yuxtaposición es un `BinaryOp::Concat`, y con un literal `Int`
a la derecha tomaba la vía rápida de «inmediato», que sólo tiene instrucción para
`+ - * / % ^` y las comparaciones; con `Concat` caía en el `unreachable!()`. Ahora esa vía sólo
se toma para los operadores que conoce. Con un texto a la izquierda (`"v" n 1`) no pasaba,
porque el registro no era `Int`.

### Qué lo sujeta

`runtime-operators/juxtaposition-with-an-int-literal`, con oráculo: imprime `x`, `x$#` (que
sobre un `Int` sería error, así que afirma que es texto) y `5 (1)`.

---

## GLB-086 — Un `(` tras un operador cuyo operando está completo: Rust termina la sentencia, `zyjs` llama al resultado

**Estado:** **corregido 2026-10-03 (paso P2, GLB-086)** — decidido por el autor: el `(` es una llamada, en todo contexto
**Encontrado por:** al buscar si los diagnósticos de nivel de sentencia seguían siendo
alcanzables tras `GLB-076` (2026-10-03)

```zymbol
a = [1]
x = a$? 1 (2)
>> x ¶
```

| programa | `zytw`, `zyvm` | `zyjs` |
|---|---|---|
| `x = a$? 1 (2)` | estático: `unexpected '(' at statement level`, ayuda de desestructurar | ejecución: `expression is not callable` |
| `x = a$- 1 (2)` | ídem | ídem |
| `x = a$+ 3 [1]` | ejecución: `cannot index into Int` | ídem |
| `x = #1 (1)` | `#11` (yuxtaposición) | `#11` |

Es la familia de `GLB-076`, pero con un operador que **sí** lleva operando, y queda fuera de lo
que se decidió allí. Que `a$+ 3 [1]` indexe el `3` y que `#1 (1)` concatene coincide en los
tres; sólo diverge el `(` tras `$?` y `$-`.

### Decidido el 2026-10-03

Opción 1 de tres: un `(` en la misma línea tras una operación `$` es una **llamada sobre su
resultado** en todo contexto — lo que ya hacían `>>` y `zyjs` —, y como un literal nunca se
llama (`BUG-06`: `>> "label" (expr) ¶` es otro elemento), con `1` como operando lo que se llama es
el resultado de `a$? 1`: `expression is not callable` en ejecución en los tres. Con un nombre como
operando (`a$? f (2)`) la llamada sigue dentro del operando, como antes. Las otras opciones eran
un error estático cuando lo llamado no puede ser una función (una comprobación nueva y más ancha,
que tocaría formas que hoy coinciden) y conservar el corte de sentencia de Rust.

En Rust, `Parser::parse_postfix` (`zymbol-parser/src/lib.rs`) tenía dos bucles —llamadas e
índices, y después operadores `$`— y el segundo terminaba ante un `(`; ahora vuelven a alternar
mientras siga un `(` en la misma línea tras algo que no es un literal. `zyjs` no cambia. Medido
en los tres: `$?`, `$-`, `$--`, `$+`, `$??`, `$/`, `$+ (3)`, dentro y fuera de `>>`, iguales; los
controles (`a$? f (2)`, `a$? (1)`, una desestructuración `(p, q) = …` en la línea siguiente,
`$>` con lambda, `[3, 1]$^+ (1)` de `GLB-076`, `(1)` como sentencia y `5 (1)`) no cambian.

Lo sujetan `stray-group-after-an-operand`, `stray-group-after-an-append` y el control
`call-in-the-operand-of-a-dollar-operator`, en `syntax-expressions`.

### La pregunta, tal como se planteó

Si `(…)` tras el operando de un operador `$` es un error estático en los tres (lo que hace Rust
en una asignación), una llamada sobre el operando (lo que hace `zyjs`), o una yuxtaposición
como tras un literal.

### Qué lo sujeta

`syntax-expressions/stray-group-after-an-operand`, que hasta la decisión llevaba
`open_finding = "GLB-086"`.

---

## GLB-087 — `(m[1])[2]`: los motores Rust leen el índice tras un índice entre paréntesis, `zyjs` lo rechaza como cadena

**Estado:** **corregido 2026-10-03 (paso P2, GLB-087)** — decidido por el autor: se rechaza, como la cadena
**Encontrado por:** al comprobar que la ayuda `CHAINED_BRACKETS` era inalcanzable (`GLB-077`, 2026-10-03)

```zymbol
m = [[1, 2], [3, 4]]
>> (m[1])[2] ¶
```

| motor | respuesta |
|---|---|
| `zytw`, `zyvm` | `2` |
| `zyjs` | `chained index does not exist: 'm[…][…]' is not a form of Zymbol` |

`GLB-072` cerró la lectura encadenada `m[1][2]`, y los tres la rechazan. Con paréntesis, Rust la
lee: `reject_chained_index` no mira a través del grupo, y `zyjs` sí. A favor de leerla: en
`GLB-076` la ayuda propone justamente `(c$^+)[i]` —indexar el resultado de una expresión entre
paréntesis—, y `m[1]` es una expresión. A favor de rechazarla: `m[1>2]` es la forma, y los
paréntesis son la segunda grafía de la misma navegación que `GLB-072` retiró.

### La pregunta

Si un índice detrás de un índice entre paréntesis es la lectura del resultado (Rust) o la cadena
retirada (`zyjs`).

### Qué lo sujeta

`runtime-index-nav/index-after-a-parenthesized-index`, que hasta la decisión llevaba
`open_finding = "GLB-087"` sin `expect`; ahora `expect = "error"`, con
`index-after-a-parenthesized-call-index` y el control `index-after-a-parenthesized-result`.

### Decidido el 2026-10-03

Opción 1 de dos: **se rechaza**, como lo hacía `zyjs`. Si lo que hay entre paréntesis es en sí un
índice, es la cadena con un grupo alrededor de su primera mitad, y la regla de `COLLECTIONS.md` § 4
gobierna *«how an element is addressed»*: una sola grafía, `m[1>2]`. Indexar el resultado de una
operación, de una llamada o de un corte entre paréntesis sigue valiendo (`(a$^+)[1]`,
`(f())[1]`, `(m[1..2])[1]`). La otra opción era leerlo, la letra de *«directly after»*.

Rust: `reject_chained_index` mira a través del grupo (`unwrap_group`), y `index_root_name` también,
para que el mensaje nombre `m`. Medido en los tres: `(m[1])[2]`, `((m[1]))[2]`, en asignación y en
`>>`, `(f()[1])[2]`, `([[5, 6]][1])[2]` y `(m[1])[1>1]` se rechazan con el mismo texto; los
controles, iguales. `check` de los 235 ficheros con `)[`: sólo rechaza los que ya rechazaba.

---

## GLB-088 — Los errores de tipo de la aritmética son `##_` en los tres motores, no `##Type`

**Estado:** **corregido 2026-10-05 (paso P3.2)** — confirmado por el autor: `##Type`, por D1
**Encontrado por:** al medir las vecinas de [`GLB-059`](GLOBAL.md) (paso P3, 2026-10-05)

```zymbol
id(v) { <~ v }
x = id(##_)
!? {
    >> (x - 1) ¶
} :! ##Type {
    >> "Type" ¶
}
```

(`id` sólo esconde el tipo a los analizadores, para que la pregunta sea el kind y no un aviso:
con `x = ##_` escrito directamente, Rust avisa y `zyjs` no — [`GLB-089`](GLOBAL.md).)

| operación | mensaje (igual en los tres) | kind |
|---|---|---|
| `x - 1`, `x * 2` con `x = ##_` | `arithmetic requires numeric operands: Unit, Int` | `##_` |
| `#1 - 1`, `"a" - 1` | `… numeric operands: Bool, Int` / `String, Int` | `##_` |
| `x + 1`, `#1 + 1`, `[1] + 1`, `'c' + 1`, `"a" + 1` | `+ is arithmetic only — use juxtaposition…` | `##_` |

El kind se lee de las palabras del mensaje (`zymbol_common::errkind::error_kind_of_message` y su
réplica en `zyjs`): «type» da `##Type`, y ninguno de estos mensajes la contiene. D1 dice que un
tipo equivocado es `##Type`. `:! ##_` atrapa cualquier clase, así que los cuatro programas del
workspace que lo usan no cambiarían, y ningún golden graba hoy un `##_(…)` aritmético.

### Corregido el 2026-10-05 (paso P3.2)

El kind se declara donde se lanza el error, no se deduce de las palabras: TW
`RuntimeError::kinded("Type", …)` en `arithmetic_ops.rs` y en el `-`/`+` unario de
`expressions.rs`; VM `VmError::TypeMsg` en `ri2!`, `rf2!`, `ri_imm!`, `rn!`, el negativo de un Float
y `Pos`; `zyjs` `ZyRuntimeError(…, '##Type')` en `applyOp` y en los unarios. Los textos no cambian
por esto (salvo el `+` de [`GLB-059`](GLOBAL.md)). Barrido de 65 casos, idéntico en los tres, los 65
`##Type`. Lo mismo en los operadores lógicos y en las comparaciones salió al medir y es otro
hallazgo, [`GLB-091`](GLOBAL.md).

### Qué lo sujeta

`runtime-operators/arithmetic-type-error-is-a-type-error` y
`runtime-operators/plus-type-error-is-a-type-error`, que hasta la corrección llevaban
`open_finding = "GLB-088"`, y el golden de `zyquality/corpus/errors/runtime/arithmetic_type_errors.zy`.

---

## GLB-089 — Una variable que guarda `##_`, en aritmética: el analizador de Rust avisa, el de `zyjs` no

**Estado:** **corregido 2026-10-05 (paso P3.4)** — decidido por el autor: avisa, como Rust
**Encontrado por:** al construir la celda de [`GLB-088`](GLOBAL.md) (paso P3, 2026-10-05)

```zymbol
x = ##_
>> (x - 1) ¶
```

| programa | `zymbol check` (y `zytw`, `zyvm`) | `zyjs` |
|---|---|---|
| `x = ##_` · `x - 1` | `warning: arithmetic operation on non-numeric type: Unit` | nada |
| `##_ - 1` | el mismo aviso | el mismo aviso |
| `x = #1` · `x - 1`, `x = "a"` · `x - 1`, `x = [1]` · `x - 1` | avisa (`Bool`, `String`, `[Int]`) | avisa, igual |
| `x = ##_` · `x + 1`, `x = "a"` · `x + 1` | nada | nada |

La diferencia está en cómo `zyjs` recuerda el tipo de una variable que recibió `##_`: por
`GLB-043`, Unit no es un cambio de tipo, y el aviso aritmético de `zyjs` no lo lee de la variable.
El `+` no avisa en ninguno de los dos, con ningún tipo: es otra rama del análisis.

### Qué hay que decidir

Si una variable que guarda `##_` avisa en aritmética como el literal (Rust), o no (`zyjs`). En
ejecución los tres rechazan igual.

### Qué lo sujeta

`runtime-operators/arithmetic-on-a-name-holding-unit`, que hasta la decisión llevaba
`open_finding = "GLB-089"` sin `expect`; ahora `expect = "warn"`. Y el control
`arithmetic-on-a-result-returned-from-inside-a-try`.

### Decidido el 2026-10-05 (paso P3.4)

Opción 1 de dos: el aviso es cierto —la operación fallará— y un nombre que guarda `##_` es Unit
*ahora*; `GLB-043` dice que Unit no es un *cambio* de tipo, no que el nombre no tenga tipo. En
`zyjs`, `operandTypeName` lee `infType` (lo que el nombre guarda ahora) cuando es Unit;
`staticKind`, que leen otras comprobaciones, no se tocó.

Al medirlo en el workspace salió un aviso de más en `zyquality/corpus/analysis/p3h_error_flows.zy`:
`result = risky(arr, idx)` y `result * 10`, con `risky` devolviendo sólo desde dentro de
`!? … :!`. La causa era la inferencia de retorno de `zyjs` (`funcReturnType`), que no entraba en
el `!?` ni en un `??` escrito como sentencia, y daba Unit; la de Rust (`collect_return_types`) entra
en los dos. Se replicó. Barrido de **todos** los diagnósticos de `zyjs` sobre los 3165 `.zy` del
workspace, antes y después: el único que cambia es el de la celda. Queda una diferencia de
analizador, que no se copió y es otro hallazgo: [`GLB-092`](GLOBAL.md).

---

## GLB-090 — `x / 2` con `x` vacía habla de partir cadenas

**Estado:** **corregido 2026-10-05 (paso P3.6)** — decidido por el autor: la regla del `+` de [`GLB-059`](GLOBAL.md)
**Encontrado por:** al implementar `GLB-059` (paso P3.2, 2026-10-05)

```zymbol
id(v) { <~ v }
x = id(##_)
>> (x / 2) ¶
```

Los tres motores dicen `/ requires numeric operands — use $/ to split strings` con Unit, Bool, un
array, un Char o un String a cualquier lado: la guía de partir cadenas sale aunque no haya ninguna.
Es exactamente lo que `GLB-059` decidió para el `+`, en el operador vecino, y no se extendió sin
preguntar.

### Qué hay que decidir

Si el `/` sigue la regla del `+` —nombrar los tipos (`arithmetic requires numeric operands: Unit,
Int`) salvo cuando hay texto, que conserva la guía de `$/`— o se queda como está.

### Decidido el 2026-10-05 (paso P3.6)

Opción 1 de dos: el `/` nombra los tipos (`arithmetic requires numeric operands: Unit, Int`) salvo
cuando un operando es texto, que conserva la guía de `$/`. TW `eval_div`, VM `arith_type_error`, `zyjs`
`applyOp`. El barrido de 65 casos de `GLB-088` sigue idéntico en los tres.

### Qué lo sujeta

El golden de `zyquality/corpus/errors/runtime/arithmetic_type_errors.zy`: `r11` (`/` con Unit, el texto
de la familia) y `r14`, añadido (`/` con texto, la guía de `$/`).

---

## GLB-091 — Los errores de tipo de los operadores lógicos y de las comparaciones son `##_`, y las comparaciones nombran valores

**Estado:** **corregido 2026-10-05 (paso P3.7)** — decidido por el autor: `##Type`; la comparación número–texto pasó a [`GLB-094`](GLOBAL.md)
**Encontrado por:** al medir las vecinas de [`GLB-088`](GLOBAL.md) (paso P3.2, 2026-10-05)

| programa (con `n = 5`, `s = "a"`, `b = #1`, `x = ##_`, tipos escondidos tras `id`) | mensaje, igual en los tres | kind |
|---|---|---|
| `n && #1` | `logical AND requires boolean operands, got Int` | `##_` |
| `!n` | `logical NOT requires boolean operand, got Int` | `##_` |
| `n < s` | `cannot compare integer 5 with string 'a' using operator '<'` | `##_` |
| `s > n` | `cannot compare string 'a' with integer 5 using operator '>'` | `##_` |
| `b < n`, `x < n` | `cannot compare values with operator '<': Bool and Int` / `Unit and Int` | `##_` |

Dos cosas: el kind (D1 dice `##Type` para un tipo equivocado, como en `GLB-088`), y que la
comparación entre número y texto nombra los **valores** (`integer 5`, `string 'a'`), contra
`GLB-033`, mientras la de Bool o Unit ya nombra los tipos.

### Qué hay que decidir

Si estos también son `##Type`, y si la comparación número–texto pasa a nombrar los tipos, como su
vecina (`cannot compare values with operator '<': Int and String`).

### Corregido el 2026-10-05 (paso P3.7)

Al implementarlo apareció que la propuesta para la comparación número–texto se apoyaba en una lectura
incompleta: un texto **sí** se compara con un número cuando el texto es un número (`"5" < 10` da `#1`,
`"2.5" < 10` también), así que `"a" < 10` falla por el **valor** del texto, no por su tipo. Nombrar el
valor es ahí lo correcto —como en `@~ … got -5`—, y esa parte no se cambió: su kind es una pregunta
aparte, [`GLB-094`](GLOBAL.md).

Lo que sí es un tipo equivocado es ahora `##Type` en los tres, con el mismo texto que antes:
- `&&`, `||` y `!` sobre algo que no es un Bool — TW, en el camino de cortocircuito de
  `expressions.rs` (el que se ejecuta) y en los brazos de `eval_binary`; VM, `rb2!`, `RequireBool` y
  `Not`; `zyjs`, el `&&`/`||` y el `!` unario. El cortocircuito se conserva: `#0 && n` es `#0`.
- una ordenación entre dos tipos que nunca se comparan (`cannot compare values with operator '<': Bool
  and Int`, `Unit and Int`, `Array and Array`) — TW `compare_values`, VM `cmp_order_error`, que ahora
  devuelve el error con su clase, `zyjs` `applyOp`.

Medido en los tres: 14 formas, idénticas.

### Qué lo sujeta

`runtime-operators/logical-type-error-is-a-type-error` y
`runtime-operators/comparison-type-error-is-a-type-error` (ahora con `#1 < n`; antes usaba `n < "a"`, que
es la pregunta de `GLB-094`), que hasta la corrección llevaban `open_finding = "GLB-091"`, y el golden de
`zyquality/corpus/errors/runtime/logical_comparison_type_errors.zy`.

---

## GLB-092 — El analizador de Rust olvida, después de un bloque, el tipo que una asignación de dentro le dio a un nombre de fuera

**Estado:** **corregido 2026-10-05 (paso P3.8)** — decidido por el autor: el analizador de Rust ve la asignación después del bloque
**Encontrado por:** al implementar [`GLB-089`](GLOBAL.md) (paso P3.4, 2026-10-05)

```zymbol
x = ##_
? #1 {
    x = 3
}
>> (x - 1) ¶
```

| programa | `zymbol check` | `zyjs` |
|---|---|---|
| el de arriba | `warning: arithmetic operation on non-numeric type: Unit` | nada |
| `x = 1`, `? #1 { x = "a" }`, `x = 2.5` | un aviso: `'x' was Int but assigned String` | dos: ése y `'x' was String but assigned Float` |

En ejecución la `x` de fuera vale `3` (y `"a"`): una asignación dentro de un bloque escribe en el
nombre de fuera (MEM-7, un nombre es una cosa). El analizador de Rust la registra en el ámbito del
bloque (`define_var` en el ámbito actual), así que al salir del bloque vuelve a ver el tipo de
antes. `zyjs` conserva la asignación.

### Qué hay que decidir

Si el analizador de Rust tiene que ver la asignación después del bloque —lo que hace `zyjs`, y lo que
hace el programa—, o si lo que hay que mantener es lo de Rust, como lectura conservadora de un bloque
que podría no ejecutarse. Toca a las dos clases de aviso a la vez.

### Decidido el 2026-10-05 (paso P3.8)

Opción 1 de dos: la asignación escribe el nombre que alcanza (MEM-7), así que su tipo cambia **donde
el nombre nació**. En `zymbol-semantic/src/type_check.rs`, la asignación a un nombre visible —sin cruzar
la frontera de una función (`crosses_strong_boundary`, que deja pasar el estado de un módulo, MEM-4) y
sin bajar del ámbito de la lambda más interna (`lambda_floor`: lo que una lambda escribe no sale de
ella, MEM-6)— da su tipo en el ámbito del nombre (`assign_var_at`, `note_real_type_at`); un nombre que
no es visible nace en el ámbito actual, como antes.

Al medir la lambda salió que `zyjs` hacía lo contrario: su tipo **sí** salía de la lambda (`x = 1`, una
lambda con `x = "a"`, `x = 2.5` avisaba `String → Float`). MEM-6 lo decide, así que se corrigió en el
mismo paso: el marco de la lambda queda marcado y una reasignación que cruza una lambda avisa contra el
nombre de fuera —como Rust— pero se registra en una copia del marco actual, cuya lectura cuenta como uso
del nombre de fuera.

Barrido de **todos** los diagnósticos de `zymbol check` sobre los 3171 `.zy`, antes y después: sólo
cambian las dos celdas de este hallazgo (y `zyV.zy`, editado por el autor entre las dos pasadas, que con
el binario de antes da lo mismo). Ocho formas vecinas iguales en los dos analizadores: bloque, bloques
anidados, bucle, `!?`, función (no cruza), nombre nuevo en un bloque, lambda (no sale) y parámetro de
lambda. Salieron dos más, ajenos a éste: [`GLB-095`](GLOBAL.md) y [`GLB-096`](GLOBAL.md).

### Qué lo sujeta

`runtime-operators/arithmetic-after-a-block-assigned-the-name` (`expect = "ok"`),
`type-change/type-change-after-a-block-changed-it` (dos avisos) y
`type-change/type-change-inside-a-lambda-stays-in-it` (uno), que hasta la decisión llevaban
`open_finding = "GLB-092"`.

---

## GLB-093 — El aviso de cambio de tipo: `zyjs` no ve los cambios a o desde una colección ni los del estado de un módulo dentro de sus funciones, y Rust avisa de un array vacío

**Estado:** **corregido 2026-10-05 (paso P3.9)** — decidido por el autor: A y B como Rust, C como `zyjs`
**Encontrado por:** al medir el alcance de [`GLB-092`](GLOBAL.md): en tres ficheros del workspace Rust da
más avisos de cambio de tipo que `zyjs` (`interpreter/examples/phase1/reassign.zy`, 7 frente a 4;
`ZyDDT/cases/pin/module_state/lib.zy`, 1 frente a 0; `zyquality/bench/stress_v2/bench_text.zy`, 1
frente a 0), por tres causas distintas, ninguna la de `GLB-092` (paso P3, 2026-10-05)

| cara | programa | `zymbol check` | `zyjs` |
|---|---|---|---|
| A | `x = 'c'` · `x = (1, 2)` | `'x' was Char but assigned (Int, Int)` | nada |
| A | `x = [1]` · `x = #(k: 1)` / `x = 1` · `x = [1]` | avisa (`[Int]` → `#(k: Int)`, `Int` → `[Int]`) | nada |
| B | en un módulo, `estado = #0` y dentro de `leer()`, `estado = "listo"` | `'estado' was Bool but assigned String` | nada |
| C | `x = []` · `x = ["a"]` (también dentro de un bloque), y `x = [1]` · `x = []` | `was [Any] but assigned [String]`, y al revés | nada |

- **A**: `inferType` de `zyjs`, que lee el aviso, sólo conoce tipos escalares; una colección es «no se
  sabe» y no se compara.
- **B**: `zyjs` no sigue el tipo del estado del módulo dentro de sus funciones.
- **C**: Rust tipa `[]` como `[Any]` y su comparación de compatibilidad del aviso no trata ese `Any`
  como «cualquiera». Un array vacío no tiene todavía tipo de elemento: parece un falso positivo de Rust.

### Qué hay que decidir

A y B: si `zyjs` tiene que avisar como Rust (la premisa del eje, `C-TYP-3`, dice que un cambio de tipo en
un nombre es un aviso). C: si un array vacío reasignado con elementos es un cambio de tipo (Rust) o no
(`zyjs`).

### Decidido y corregido el 2026-10-05 (paso P3.9)

- **C**, en Rust: `is_compatible_with` trata como compatibles dos arrays cuando el tipo de elemento de
  uno no se sabe todavía (`Any` o `Unknown`): `x = []` y luego `x = ["a"]` es el array llenándose. Sólo
  eso: `[Int]` frente a `[Float]` sigue siendo un cambio.
- **A**, en `zyjs`: el aviso usa `argType`, que nombra las colecciones como `infer_expr` (`[Int]`,
  `(Int, Int)`, `#(k: Int)`); `typesCompatible` sabe del `[Any]` de C y de que `Number` —un parámetro
  usado en aritmética, desde `ZYJS-048`— es compatible con `Int` y `Float`, como en Rust. Al medirlo,
  `argType` tomaba por String el centinela del acumulador caliente (`°x + 1`, `°l$+ v`), lo que dio un
  rechazo falso en `ZyBank/pantalla/tui.zy` y avisos falsos en tres ficheros: se corrigió antes del
  commit.
- **B**, en `zyjs`: `onlyVisibleAcrossStrong` exceptúa el estado de un módulo, como ya hacía
  `crossesStrongBoundary` (MEM-4) —una función del módulo escribe su estado, no crea una local—, y el
  análisis de un módulo conserva el aviso de cambio de tipo. Los demás avisos de un módulo se siguen
  descartando: conservados, `zyjs` marcaría como sin usar los nombres exportados de 224 ficheros de
  módulo, que el CLI no marca.

Barridos de todos los diagnósticos: `zymbol check` sobre los 3171 `.zy` cambia sólo en la celda de C y en
`zyquality/bench/stress_v2/bench_text.zy` (el array vacío); `zyjs` sobre los 3174, sólo en
`interpreter/examples/phase1/reassign.zy` (ahora los mismos siete avisos que Rust), en
`ZyDDT/cases/pin/module_state/lib.zy` (B) y en la celda de A. Los ficheros de módulo con aviso de cambio
de tipo coinciden en los dos analizadores.

### Qué lo sujeta

- **A**: `type-change/type-change-to-a-collection` (el eje afirma `warn`), que hasta la corrección
  llevaba `open_finding = { zyjs = "GLB-093" }`.
- **C**: `runtime-collection-ops/empty-array-reassigned-with-elements` (`expect = "ok"`) y el control
  `array-of-another-element-type-warns` — desde [`GLB-104`](GLOBAL.md), con `[1]` → `["a"]`: Int y Float
  encajan dentro de un array como en el nivel de arriba.
- **B**: **nada que mire a `zyjs`**, y no por olvido. Sólo `zymbol check` del propio fichero de módulo la ve: una celda
  de ZyDDT ejecuta, un módulo no se puede ejecutar, y al ejecutar el script que lo importa ningún motor
  muestra los avisos del módulo (medido: la celda salía `ok` en los tres). Lo que la sujetaría es
  `web/tests/test_check.mjs`, que compara el checker de `zyjs` con `zymbol check` por fichero, con un
  fichero de módulo nuevo en lo que recorre; eso cambia su línea base, y una línea base no se regraba
  sin el autor.

---

## GLB-094 — El kind de comparar un número con un texto que no es un número

**Estado:** **corregido 2026-10-06 (paso P3.11)** — decidido por el autor el 2026-10-06: `##Parse`
**Encontrado por:** al implementar [`GLB-091`](GLOBAL.md) (paso P3.7, 2026-10-05)

```zymbol
id(v) { <~ v }
n = id(10)
!? {
    >> (id("a") < n) ¶
} :! {
    >> _err ¶
}
>> (id("5") < n) ¶
```

| programa | los tres motores |
|---|---|
| `"5" < 10`, `10 > "5"`, `"2.5" < 10` | `#1` — el texto es un número y se compara |
| `"a" < 10`, `10 < "a"`, `"a" < 1.5` | `##_(cannot compare string 'a' with integer 10 using operator '<')` |

El fallo depende del **valor** del texto, no de su tipo: un String se compara con un número cuando es un
número. Por eso el mensaje nombra el valor, y está bien (`GLB-033` es para los errores de tipo). Lo que no
tiene es una clase: sale `##_`.

### Qué había que decidir

- `##Index` — D1: el tipo es correcto y el **valor** no;
- `##Parse` — lo que falla es leer el texto como número, como en `cannot parse '12x'`;
- `##_` — dejarlo como está.

### Lo que salió al medir

Los tres motores sacaban la clase de las **palabras del mensaje** (`zymbol_common::errkind` en Rust,
`errorKindOfMessage` en `zyjs`), y el mensaje lleva el texto del programa. Así que la clase dependía de lo
que dijera el texto:

| programa | los tres motores, antes |
|---|---|
| `"a" < 10`, `"12x" < 10` | `##_` |
| `"index" < 10`, `"index" < 1.5` | `##Index` |
| `"type" < 10`, `10 > "type"` | `##Type` |
| `"overflow" < 10` | `##Range` |
| `"no key" < 10` | `##Key` |
| `"division" < 10`, `1.5 >= "division"` | `##Div` |
| `"parse" < 10` | `##Parse` |

La misma regla alcanza a otros errores que llevan un valor en el mensaje: es [`GLB-097`](GLOBAL.md).

### Corrección

`##Parse`, **declarado en el sitio que lanza**, en los cuatro brazos (texto e Int, Int y texto, texto y
Float, Float y texto) de los tres motores: `RuntimeError::kinded("Parse", …)` en
`crates/zymbol-interpreter/src/arithmetic_ops.rs`, una variante nueva `VmError::ParseMsg` que
`vm_error_kind` lleva a `Parse` en `crates/zymbol-vm/src/lib.rs`, y `ZyRuntimeError(…, '##Parse')` en
`web/src/zymbol/zymbol.js`. El mensaje no cambia. Ahora los once casos de la tabla dan `##Parse` en los
tres motores.

### Qué lo sujeta

- El golden de `zyquality/corpus/errors/runtime/logical_comparison_type_errors.zy`: `r7` a `r10`, un brazo
  cada uno, y `r11` con el texto `"index"`.
- `runtime-operators/text-against-an-integer-is-a-parse-error`, `integer-against-a-text-…`,
  `text-against-a-float-…` y `float-against-a-text-…` (`:! ##Parse`, `expect = "ok"`; tres de ellas con
  un texto cuyas palabras daban otra clase). Con el binario de antes, WRONG en `zytw` y `zyvm`.
- `runtime-operators/cannot-compare-*-with-*-met`, que imprimen la clase que recibe el `:!`.

---

## GLB-095 — El analizador de Rust da dos veces el aviso de una expresión escrita en un `<~`

**Estado:** **corregido 2026-10-06 (paso P3.10)**
**Encontrado por:** al medir las vecinas de [`GLB-092`](GLOBAL.md) (paso P3.8, 2026-10-05)

```zymbol
g() {
    <~ ("a" - 1)
}
>> "x" ¶
```

`zymbol check` (y `zytw`, `zyvm`) dan **dos veces** `warning: arithmetic operation on non-numeric type:
String` en la misma línea y columna; `zyjs`, una. Pasa en una función con nombre y en una lambda de
bloque, sólo con lo que está en un `<~`: `y = ("a" - 1)` y `<~ y` avisa una vez. El binario de antes de
hoy hacía lo mismo.

### Causa

La expresión de un `<~` se infiere dos veces: en la comprobación del cuerpo y otra vez para el tipo de
retorno (`infer_return_type_from_block`). La segunda pasada descarta los **errores** que añade
(`self.errors.truncate(errors_before)` en `infer_function_signature`) pero no los **avisos**, y la de
la lambda no descarta nada.

Al medir antes de corregir salió la otra mitad: en una lambda de bloque también los **errores** salían
dos veces. `_f = () -> { <~ nada }` daba `error: undefined variable 'nada'` dos veces en `zymbol
check`; en una función con nombre, una.

| programa | antes | ahora | `zyjs` |
|---|---|---|---|
| función con nombre, `<~ ("a" - 1)` | 2 avisos | 1 | 1 |
| función con nombre, `<~` dentro de un `?` | 2 avisos | 1 | 1 |
| función con nombre, `<~ nada` | 1 error | 1 | 1 |
| lambda de bloque, `<~ ("a" - 1)` | 2 avisos | 1 | 1 |
| lambda de bloque, `<~ (r && #1)` | 2 avisos | 1 | 1 |
| lambda de bloque, `<~ nada` | 2 errores | 1 | 1 |

### Corrección

Las dos segundas pasadas descartan lo que encuentran: `infer_function_signature` recorta también
`self.warnings`, y el brazo `LambdaBody::Block` de `Expr::Lambda` recorta errores y avisos después de
`infer_return_type_from_block` (`crates/zymbol-semantic/src/type_check.rs`). El cuerpo ya se comprobó
en la pasada que vale; la segunda sólo se lee para el tipo.

Barrido de `zymbol check` sobre los 3175 `.zy` del workspace, binario de antes contra el de ahora: cambia
**un** fichero, la propia celda, y lo que cambia es el aviso repetido que desaparece. Ningún diagnóstico
nuevo y ninguno perdido.

### Qué lo sujeta

`diagnostic/warning-in-a-return-given-once`, `diagnostic/warning-in-a-lambda-return-given-once`
(`expect = "warn"`) y `diagnostic/error-in-a-lambda-return-given-once` (`expect = "error"`). Con el
binario de antes las tres dan DIVERGE.

---

## GLB-096 — Para la aritmética, `zyjs` lee el tipo literal de un nombre y no el que guarda ahora

**Estado:** **corregido 2026-10-06 (paso P3.12)** — decidido por el autor el 2026-10-06: lo que el nombre
guarda ahora, para todos los tipos
**Encontrado por:** al medir las vecinas de [`GLB-092`](GLOBAL.md) (paso P3.8, 2026-10-05)

```zymbol
x = 1
x = "a"
>> (x - 1) ¶
```

| programa | `zymbol check` | `zyjs` |
|---|---|---|
| `x = 1` · `x = "a"` · `x - 1` | `type mismatch` y `arithmetic operation on non-numeric type: String` | sólo `type mismatch` |
| `x = "a"` · `x - 1` | `arithmetic operation on non-numeric type: String` | igual |

El aviso aritmético de `zyjs` lee `staticKind`, que para un nombre es el tipo literal que recibió y pasa a
«no se sabe» cuando cambia; Rust lee lo que el nombre guarda ahora. `GLB-089` decidió leer lo que el
nombre guarda ahora **para Unit**; si eso se extiende a todos los tipos es la pregunta. Dentro de una
lambda pasa lo mismo (`x = "a"` y `<~ (x - 1)`).

### Corrección

`operandTypeName` (`web/src/zymbol/zymbol.js`) lee un nombre por lo que guarda ahora, `infType` tal como
lo nombra `argType`, para todos los tipos y no sólo para Unit. `null` y `Any` son «no se sabe», que no
avisa. Un nombre sin `infType` (un parámetro) se lee como antes. Lo usan los avisos aritmético, lógico y
unario, así que los tres siguen a Rust.

Un nombre puede guardar ahora un `Number`: un parámetro inferido numérico, `x = a`. `Number` cuenta como
numérico en los avisos aritmético y unario, como `is_numeric` en Rust. Sin eso,
`g(a) { y = a * 2  x = a  <~ (x - 1) + y }` avisaba `non-numeric type: Number`.

| programa | `zymbol check` | `zyjs` antes | `zyjs` ahora |
|---|---|---|---|
| `x = 1` · `x = "a"` · `x - 1` | `String` | nada | `String` |
| `x = 1` · `x = #1` · `x * 2` | `Bool` | nada | `Bool` |
| `x = 1` · `x = 'c'` · `x - 1` | `Char` | nada | `Char` |
| `x = 1` · `x = (1, 2)` · `x / 2` | `(Int, Int)` | nada | `(Int, Int)` |
| `x = 1` · `x = []` · `x - 1` | `[Any]` | nada | `[Any]` |
| `x = 1` · `x = g()`, `g` da un String · `x - 1` | `String` | nada | `String` |
| `x = 1` · `? #1 { x = "a" }` · `x - 1` | `String` | nada | `String` |
| `x = ##_` · `x = "a"` · `x - 1` | `String` | nada | `String` |
| `x = 1` · `x = "a"` · `f = () -> { <~ (x - 1) }` | `String` | nada | `String` |
| `x = #1` · `x = 5` · `x && #1` | `Int` | nada | `Int` |
| `x = #1` · `x = "a"` · `!x` | `String` | nada | `String` |
| `x = 1` · `x = "a"` · `-x` | `String` | nada | `String` |
| `c = 'x'` · `@ c:"ab" { c - 1 }` | `Char` | nada | `Char` |
| `g(a) { y = a * 2  x = a  <~ (x - 1) + y }` | nada | nada | nada |
| `x = 1` · `x = 2.5` · `x - 1` | nada | nada | nada |

Barrido de `checkSource` sobre los 3185 `.zy` del workspace, antes y después: gana **un** aviso, el de la
celda de este hallazgo, y es el que da Rust en la misma línea; no pierde ninguno. Los avisos de operador
que dan los dos pasan de 98 a 99, y los que sólo da Rust de 2 a 1; ninguno lo da sólo `zyjs`, ni antes ni
ahora. El que queda es `zyquality/corpus/input/08_numeric_float.zy`, un aviso de más de Rust:
[`GLB-098`](GLOBAL.md).

Quedan cuatro operandos que Rust nombra y `zyjs` no — el literal `[]`, el iterador de un `@` nuevo, un
nombre que guarda una lambda y uno leído con `<<` —, todos silencio y ninguno aviso de más:
[`ZYJS-049`](zyjs.md).

### Qué lo sujeta

`runtime-operators/arithmetic-on-a-name-that-changed-type`, que pasa a `expect = "warn"` sin
`open_finding`; `logical-on-a-name-that-changed-type` y `unary-on-a-name-that-changed-type`
(`expect = "warn"`); y el control `arithmetic-on-a-name-holding-an-inferred-number` (`expect = "ok"`).

---

## GLB-097 — La clase de un error cuyo mensaje lleva un valor del programa sale de las palabras de ese valor

**Estado:** **corregido 2026-10-06 (paso P3.13)** — decidido por el autor el 2026-10-06: cada sitio declara
su clase; el redondeo y el truncado de un texto que no es un número, `##Parse`
**Encontrado por:** al medir las vecinas de [`GLB-094`](GLOBAL.md) (paso P3.11, 2026-10-06)

```zymbol
id(v) { <~ v }
u = #(nombre: "x", edad: 3)
!? {
    >> u[id("overflow")] ¶
} :! ##Key {
    >> "no está" ¶
}
```

`zyjs` imprime `no está`. `zytw` y `zyvm`, no: el error sale sin capturar, como un `##Range`.

Un error que no declara su clase al lanzarse la recibe de las palabras de su mensaje
(`zymbol_common::errkind::error_kind_of_message` en Rust, `errorKindOfMessage` en `zyjs`, en este orden):
`overflow` u `out of range` → `##Range`, `no key` → `##Key`, `index` → `##Index`, `type` → `##Type`,
`division` → `##Div`, `parse` → `##Parse`. La regla se escribió para las palabras del motor. Cuando el
mensaje lleva un valor del programa — el texto que no se pudo leer, la clave que falta, las claves que
hay — las palabras del valor cuentan igual que las del motor.

| programa | `zytw` | `zyvm` | `zyjs` |
|---|---|---|---|
| `#.2\|"abc"\|` | `##_` | `##_` | `##_` |
| `#.2\|"index"\|` | `##Index` | `##Index` | `##Index` |
| `#!2\|"overflow"\|` | `##Range` | `##Range` | `##Range` |
| `0d\|"abc"\|` | `##Parse` | `##Parse` | `##Parse` |
| `0d\|"type"\|` | `##Type` | `##Type` | `##Type` |
| `u["zz"]`, que falta | `##Key` | `##Key` | `##Key` |
| `u["overflow"]`, que falta | `##Range` | `##Range` | `##Key` |
| `#(overflow: 1)["zz"]`, que falta | `##Range` | `##Range` | `##Key` |

La clave que falta es además una divergencia que el gate no ve: los tres imprimen el mismo texto, y sólo
un `:!` que filtra por clase los separa. `zyjs` lanza ese error con su clase y Rust la lee de las palabras,
que incluyen la clave que se pidió y las que hay.

La comparación era el cuarto caso (`"index" < 10` daba `##Index` en los tres) y lo cerró `GLB-094`, que
declara `##Parse` en el sitio que lanza.

También pasa con los mensajes que llevan un **nombre** del programa (`undefined function: '…'`,
`module '…' does not export function '…'`): una función que se llame `index_of` cambia la clase del error.
No están medidos uno a uno, y casi todos los rechaza el analizador antes de ejecutar.

### Qué hay que decidir

1. **La corrección.** Que cada sitio cuyo mensaje lleva un valor declare su clase al lanzar, como ya
   hacen `##Type` (`GLB-088`, `GLB-091`) y la comparación (`GLB-094`). En la clave que falta y en
   `0d|…|` no hay nada más que decidir: la GUIDE dice que una clave que no está es `##Key`, y `0d|"abc"|`
   ya es `##Parse` para todo texto que no tenga una de esas palabras.
2. **El redondeo y el truncado de un texto que no es un número** (`#.2|"abc"|`, `#!2|"abc"|`): hoy
   `##_`. Es el mismo fallo que `GLB-094` (leer el texto como número) y `0d|"abc"|` ya da `##Parse`:
   - `##Parse`, como la comparación y como `0d|…|` (Recomendado);
   - `##_`, como hoy, sólo que sin las palabras del valor.

### Corrección

Cada sitio declara la clase al lanzar, en los tres motores, y el mensaje no cambia:

- **la clave que falta**, `##Key`: los siete sitios del tree-walker que lanzan `missing_key_msg` (lectura
  con corchete y con punto, `$-[…]`, un paso de navegación, un patrón `#(…)`) pasan a
  `RuntimeError::kinded("Key", …)`, y los tres de la VM a una variante nueva, `VmError::KeyMsg`. `zyjs`
  ya la declaraba;
- **un texto leído como número que no lo es**, `##Parse`: la conversión de base (`0d|…|`, `0x|…|`…), el
  redondeo (`#.2|…|`) y el truncado (`#!2|…|`), con `kinded("Parse", …)`, `VmError::ParseMsg` y
  `ZyRuntimeError(…, '##Parse')`. El redondeo y el truncado eran `##_`; la conversión de base ya era
  `##Parse` por sus palabras.

| programa | antes, `zytw` / `zyvm` | antes, `zyjs` | ahora, los tres |
|---|---|---|---|
| `#.2\|"abc"\|`, `#!2\|"abc"\|` | `##_` | `##_` | `##Parse` |
| `#.2\|"index"\|` | `##Index` | `##Index` | `##Parse` |
| `#!2\|"overflow"\|` | `##Range` | `##Range` | `##Parse` |
| `0d\|"type"\|` | `##Type` | `##Type` | `##Parse` |
| `u["overflow"]`, `u.overflow`, `u$-["overflow"]`, `m["a">"overflow"]`, `#(overflow: n) = u` | `##Range` | `##Key` | `##Key` |
| `#(overflow: 1)["zz"]` | `##Range` | `##Key` | `##Key` |

GUIDE: la tabla de clases y el párrafo del redondeo de un texto dicen `##Parse`.

### Lo que queda

Los mensajes que llevan un **nombre** del programa tienen el mismo defecto, y cuatro llegan a ejecución con
un programa que `check` acepta. Su clase no estaba decidida: [`GLB-099`](GLOBAL.md).

### Qué lo sujeta

`runtime-errors`: `missing-key-is-a-key-whatever-its-name`, `missing-key-through-the-dot-is-a-key`,
`missing-key-removed-is-a-key`, `missing-key-in-a-navigation-is-a-key`, `missing-key-in-a-pattern-is-a-key`,
`missing-key-is-a-key-whatever-the-other-keys-are`, `base-conversion-failure-is-a-parse-whatever-the-text`,
`rounding-a-text-is-a-parse-error`, `rounding-a-word-is-a-parse-error` y
`truncating-a-word-is-a-parse-error`. Con los binarios de antes dan WRONG diez de ellas en `zytw` y `zyvm`;
con el `zyjs` de antes, las cuatro de `##Parse`. Las celdas `runtime-format-convert/*-met` imprimen la clase
que recibe el `:!`.

---

## GLB-098 — El analizador de Rust tipa toda entrada `<<` como String, aunque lleve una marca de tipo

**Estado:** **corregido 2026-10-06 (paso P3.14)** — decidido por el autor el 2026-10-06: el tipo que lee la
marca; `#|…|`, «no se sabe»
**Encontrado por:** al medir las vecinas de [`GLB-096`](GLOBAL.md) (paso P3.12, 2026-10-06): era el único
aviso de operador que daba sólo Rust en todo el workspace (`zyquality/corpus/input/08_numeric_float.zy`)

```zymbol
!? {
    << ### n
    >> (n * 2) ¶
} :! {
    >> "sin entrada" ¶
}
```

`zymbol check` avisa `arithmetic operation on non-numeric type: String`. El programa funciona: con la
entrada `7` imprime `14`, en los tres motores.

La marca de `<<` decide qué se lee (la tabla de la GUIDE, § Input `<<`), pero el analizador define el
nombre como String en todos los casos: «Input always produces a string»
(`crates/zymbol-semantic/src/type_check.rs`, `Statement::Input`).

| entrada | lo que guarda el nombre (GUIDE) | `zymbol check` sobre `x * 2` / `x - 1` | `zyjs` |
|---|---|---|---|
| `<< f` | String | `String` (bien) | nada |
| `<< ##"(20) "T: " s` | String | `String` (bien) | nada |
| `<< ### n`, `<< ###(4) "E: " n` | Int | `String`, de más | nada |
| `<< ##. g`, `<< ##.(5,2) "D: " m` | Float | `String`, de más | nada |
| `<< ##' "C: " c` | Char | `String`: avisa bien, nombra mal el tipo | nada |
| `<< #\|f\|` | un número si la línea lo es, y si no el texto | `String`, de más si la línea es un número | nada |

`zyjs` no tipa ninguna entrada, y por eso no avisa en ninguna: eso es [`ZYJS-049`](zyjs.md).

### Qué hay que decidir

Para las marcas tipadas no hay nada que decidir: su tipo está en la tabla de la GUIDE (`###` Int, `##.`
Float, `##'` Char, `##"` String). Para `#|…|`, el valor lo decide la entrada:

- «no se sabe» (`Any`): el analizador no puede saberlo, y callar siempre está permitido (Recomendado);
- `Number`: lo que el programa espera; pero cuando la línea no es un número el nombre guarda el texto, y un
  programa que mira cuál de los dos le llegó recibiría avisos que no tocan.

### Corrección

`Statement::Input` en `crates/zymbol-semantic/src/type_check.rs` define el nombre con el tipo que lee su
marca, según `InputCast`: `<<` y `##"` String, `###` Int, `##.` Float, `##'` Char, y `#|…|` `Any`.

| entrada | `x * 2` / `x - 1`, antes | ahora |
|---|---|---|
| `<< #\|f\|` | `String`, de más | nada |
| `<< ###(4) "E: " n`, `<< ### k` (también `-k`) | `String`, de más | nada |
| `<< ##. g`, `<< ##.(5,2) "D: " m` | `String`, de más | nada |
| `<< ##' "C: " c` | `String` | `Char` |
| `<< ##"(20) "T: " s`, `<< f` | `String` | `String` |

Barrido de `zymbol check` sobre los 3213 `.zy` del workspace, binario de antes contra el de ahora:
desaparecen **cuatro** avisos y no aparece ninguno. Tres son los de las celdas de este hallazgo y el
cuarto es el de `zyquality/corpus/input/08_numeric_float.zy`, el aviso de más por el que se encontró.

Una vecina queda distinta: la **expresión** `v = #|s|` el analizador la tipa `Number`
(`Expr::NumericEval`), y la entrada `<< #|v|` ahora `Any`. Las dos callan en la aritmética, y con
`Number`, `v$#` tampoco avisa. Igualarlas es decisión del autor.

**Igualadas el 2026-10-07**, decidido por el autor: la expresión es `Any`, como la entrada. Medido en los
tres motores, `#|s|` devuelve un Int o un Float si el texto es un número y el texto si no lo es, igual que la
entrada; y con `Number` el analizador de Rust rechazaba un programa válido que `zyjs` ejecuta:

| programa | al ejecutar | Rust con `Number` | ahora, los dos analizadores |
|---|---|---|---|
| `h(s) { <~ s > "m" }` · `x = "zeta"` · `>> h(#\|x\|) ¶` | `#1` | rechaza: `argument 1 has type Number, but function 'h' expects String` | nada |
| `v = #\|s\|` · `v = "otro"`, con `s = "abc"` | `otro` | `'v' was Number but assigned String` | nada |
| `f(t) { <~ #\|t\| }` · `v = "a"` · `v = f("5")` | `5` | `'v' was String but assigned Number` | nada |
| `a[#\|"2"\|]`, `g(#\|"4"\|)` con `g(n) { <~ n + 1 }`, `[1, #\|"2"\|]` (control) | `20`, `5`, `[1, 2]` | nada | nada |

`zyjs` no tipaba la expresión, así que no cambia. Barrido de `zymbol check` sobre los 3261 `.zy` del
workspace, antes y después: ningún diagnóstico cambia. Lo sujetan
`refusal/argument-type-not-from-a-numeric-eval` y `type-change/numeric-eval-then-text-is-no-change`, que con
el binario de antes dan WRONG.

### Qué lo sujeta

`runtime-io/numeric-input-in-arithmetic`, `typed-integer-input-in-arithmetic` y
`typed-float-input-in-arithmetic` (`expect = "ok"`), sin `open_finding`: con el binario de antes dan WRONG.
`typed-char-input-in-arithmetic` (`expect = "warn"`) lleva la deuda de `zyjs` ([`ZYJS-049`](zyjs.md)).

---

## GLB-099 — La clase de un error de ejecución que lleva un **nombre** del programa sale de las palabras del nombre

**Estado:** **corregido 2026-10-07** — decidido por el autor el 2026-10-07: las tres opciones recomendadas
**Encontrado por:** al corregir [`GLB-097`](GLOBAL.md) (paso P3.13, 2026-10-06), que lo dejó sin medir

```zymbol
id(v) { <~ v }
t = id((1, 2))
!? {
    >> t.index ¶
} :! {
    >> _err ¶
}
```

Los tres motores imprimen `##Index(a positional tuple is addressed by position, not by name: 'index' …)`.
Con `t.zz`, `##_`.

Es la regla de las palabras de [`GLB-097`](GLOBAL.md), con un nombre en vez de un valor. De los mensajes
que llevan un nombre, `check` rechaza antes de ejecutar los de nombres que no existen (`undefined function:
'index_of'`); estos cuatro llegan a ejecución, con la misma respuesta en los tres motores:

| programa | con un nombre sin palabra clave | con `index` |
|---|---|---|
| `t = id((1, 2))` · `t.campo`, una tupla posicional leída por nombre | `##_` | `##Index` |
| `x = id(5)` · `x.campo`, el punto sobre algo que no es un diccionario | `##_` | `##Index`: la guía dice `use d.index` |
| `n = 5` · `\ n` · `>> n`, un nombre usado después de destruirlo | `##_` | `##Index` |
| `r = </ nada.zy />`, un subíndice que no existe | `##_` | `##Index` |

Ninguno de los cuatro tiene la clase decidida: con un nombre cualquiera sale `##_` porque la plantilla no
tiene ninguna de las palabras, no porque se haya elegido.

### Qué hay que decidir

1. **Una tupla posicional leída por nombre y el punto sobre algo que no es un diccionario:**
   - `##Type` (Recomendado): D1 — el receptor es del tipo equivocado, no tiene nombres; es la familia de
     `d[2]` sobre un diccionario, que los tres motores ya lanzan como `##Type`;
   - `##_`, como hoy, sólo que sin las palabras del nombre.
2. **Un nombre usado después de destruirlo:** `##_` (Recomendado): no es un tipo ni un valor equivocado, y
   ninguna familia lo describe; declarado, para que el nombre no la cambie.
3. **Un subíndice que no existe:**
   - `##IO` (Recomendado): es un fichero que no está, la familia del sistema de ficheros; un subíndice que
     da un estado distinto de 0 ya es un `##IO` (GUIDE, § Execute Script);
   - `##_`, como hoy.

### Corrección

Cada sitio declara su clase al lanzar, en los tres motores, y el mensaje no cambia:

- **una tupla posicional leída por nombre y el punto sobre algo que no es un diccionario**, `##Type`:
  `kinded("Type", …)` en el tree-walker, `VmError::TypeMsg` en la VM, `ZyRuntimeError(…, '##Type')` en
  `zyjs`;
- **un nombre usado después de destruirlo**, `##_` declarado: `kinded("_", …)`, una variante nueva
  `VmError::PlainMsg`, y en `zyjs` un `ZyRuntimeError(…, '##_')` que ahora se respeta — antes un `##_`
  pasado a propósito se volvía a leer por las palabras, y `ZyRuntimeError` guarda si la clase se declaró
  (`kindDeclared`). Los cuatro caminos dan lo mismo: un nombre del archivo, un parámetro, un `\` repetido
  y una lambda;
- **un subíndice que no existe**, `##IO`: `kinded("IO", …)` — el `match` de `runtime_error_to_value` no
  tenía brazo para `IO` y lo habría dado como `##_` —, una variante nueva `VmError::IoMsg`, que también
  lleva el `cannot run '…': a subscript needs the zymbol command`, y en `zyjs` el `cannot run '…'` del
  navegador.

| programa | antes, los tres | ahora, los tres |
|---|---|---|
| `t.zz` / `t.index` sobre una tupla posicional | `##_` / `##Index` | `##Type` / `##Type` |
| `x.zz` / `x.index` con `x` un Int | `##_` / `##Index` | `##Type` / `##Type` |
| `zz` / `index` leído después de `\` | `##_` / `##Index` | `##_` / `##_` |
| `</ zz_nada.zy />` / `</ index_type.zy />`, que no existen | `##_` / `##Index` | `##IO` / `##IO` |

GUIDE (§ Execute Script): un subíndice que no existe es un `##IO`.

### Qué lo sujeta

`runtime-errors`: `positional-tuple-read-by-a-name-is-a-type-error`, `dot-on-a-non-dictionary-is-a-type-error`
y `missing-subscript-is-an-io-error` (`:! ##Type`, `:! ##IO`), y `use-after-destruction-is-a-plain-error`, que
comprueba ella misma la clase — un `:! ##_` las atrapa todas — con `(_err#?)[1] <> "##_"`. Cada una nombra
su valor con una palabra clave, así que una clase leída otra vez por las palabras se vería. Con los motores
de antes, las cuatro dan WRONG.

---

## GLB-100 — Rust compara una función entera para el cambio de tipo, y parte por parte para un argumento o un elemento

**Estado:** **corregido 2026-10-07** — decidido por el autor el 2026-10-07: parte por parte también para el
cambio de tipo
**Encontrado por:** al corregir [`ZYJS-049`](zyjs.md) (paso P3.15, 2026-10-06)

```zymbol
f = (a) -> a
f = (b) -> b * 2
>> f(2) ¶
```

Los tres motores avisan `type mismatch: 'f' was (Any) -> Any but assigned (Any) -> Int`, y el programa
imprime `4`.

El analizador de Rust tiene dos relaciones entre tipos. Para un argumento y para un elemento de un array,
`types_compatible_static` compara una función parte por parte, y un `Any` encaja con todo: `[(a) -> a,
(b) -> b * 2]` no es una mezcla. Para el cambio de tipo, `is_compatible_with` acepta un `Any` sólo como
tipo entero y compara una función por igualdad, así que los mismos dos valores, asignados uno tras otro
al mismo nombre, son un cambio de tipo. Desde `ZYJS-049`, `zyjs` hace lo mismo, que es lo decidido:
nombrar como Rust.

| programa | los tres motores |
|---|---|
| `f = (a) -> a` · `f = (b) -> b * 2` | avisa: `(Any) -> Any` contra `(Any) -> Int` |
| `f = (a) -> a + 1` · `f = (b) -> b + 2` | nada: los dos son `(Any) -> Any` |
| `f = () -> 1` · `f = () -> "s"` | avisa: `() -> Int` contra `() -> String` |
| `fs = [(a) -> a, (b) -> b * 2]` | nada |
| `fs = [(a) -> a, () -> 1]` | error: dos aridades |

En el workspace no lo provoca ningún programa: el único aviso de Rust con un tipo de función era el de una
celda de ZyDDT.

### Qué hay que decidir

- que el cambio de tipo compare una función parte por parte, como el argumento y el elemento: `(Any) ->
  Any` y `(Any) -> Int` dejan de ser un cambio; `() -> Int` y `() -> String` lo siguen siendo (Recomendado);
- dejarlo: un nombre que guarda una función y luego otra de distinto retorno avisa.

### Corrección

`is_compatible_with` (`crates/zymbol-semantic/src/type_check.rs`) tiene un brazo para dos funciones: la
misma aridad, y cada parámetro y el retorno compatibles por esta misma relación. En `zyjs`, `typesCompatible`
compara dos tipos de función parte por parte con `Checker.fitChange`, que es `is_compatible_with` sobre los
nombres de tipo. Por la recursión, un retorno `[Any]` encaja con `[Int]`, como en el nivel de arriba.

| programa | antes, los dos analizadores | ahora |
|---|---|---|
| `f = (a) -> a` · `f = (b) -> b * 2` | avisa: `(Any) -> Any` contra `(Any) -> Int` | nada |
| `f = (a) -> a + 1` · `f = (b) -> "x"` | avisa | nada: el retorno era `Any` |
| `f = () -> [1]` · `f = () -> []` | avisa | nada |
| `f = () -> 1` · `f = () -> "s"` | avisa | avisa |
| `f = (a) -> a` · `f = (a, b) -> a` | avisa | avisa: dos aridades |

Barridos de `zymbol check` y de `checkSource` sobre los 3232 `.zy` del workspace: ningún diagnóstico cambia
en ninguno de los dos. Ningún programa del workspace reasigna una función así.

Las tuplas, los diccionarios y los arrays anidados se siguen comparando enteros: [`GLB-104`](GLOBAL.md).

### Qué lo sujeta

`type-change/function-of-one-shape-is-not-a-change` y `function-returning-an-empty-array-is-not-a-change`
(`expect = "ok"`), que con los analizadores de antes dan WRONG; y los controles
`function-returning-another-type-is-a-change` y `function-of-another-arity-is-a-change` (`expect = "warn"`).

---

## GLB-101 — La inferencia de un parámetro junta las restricciones de todas las ramas, como si todas se ejecutaran

**Estado:** **corregido 2026-10-06 (paso P3.16)** — decidido por el autor el 2026-10-06: la opción A, una
restricción sólo cuenta si está en todos los caminos
**Encontrado por:** el autor, 2026-10-06, sobre TYP-2: «sigue siendo un sistema de tipo variante»

```zymbol
f(v) {
    t = v#?
    ? t[1] == "###"
    {
        <~v + 1
    }
    _? t[1] == "##\""
    {
        <~v '1'
    }
}
>> "antes" ¶
>>f(1)¶
>> f("a") ¶
```

Los tres motores lo rechazan antes de ejecutar: `argument 1 has type String, but function 'f' expects
Number`. Con el tipo del argumento oculto (`f(id("a"))`) imprimen `2` y `a1`: el programa es correcto, y
la función está escrita para tratar cada tipo a su manera.

### Causa

`collect_constraints_from_statement` (`crates/zymbol-semantic/src/type_check.rs`) recoge las restricciones
de la condición, de la rama `?`, de cada `_?` y del `_`, del cuerpo de un `@` y de los casos de un `??`
escrito como sentencia, todas en el mismo conjunto. Las une `TypeConstraint::unify`, que no avisa de un
conflicto: gana una por prioridad (`Exact`, Numeric, Boolean, la primera `CompatibleWith`) y las demás se
pierden. `zyjs` hace lo mismo desde [`ZYJS-048`](zyjs.md), que portó esta inferencia.

Los retornos ya son variantes: `unify_types_static` une dos `<~` de tipos distintos en `Any`. Lo que
rechaza es sólo el lado del parámetro.

| forma | al ejecutar, con el tipo oculto | `check` hoy, en Rust y `zyjs` |
|---|---|---|
| `<~ v + 1` sin condición | falla en `+` | rechaza |
| ramas por tipo (el programa de arriba) | `2`, `a1` | rechaza, de más |
| `? c { <~ v + 1 } _ { <~ v * 2 }` | falla en `+` | rechaza |
| una guarda con `<~` temprano y después `<~ v + 1` | `2`, `a1` | rechaza, de más |
| `@ c { <~ v + 1 }` y después `<~ v`, con `c` falso | `a` | rechaza, de más |
| `!? { <~ v + 1 } :! { <~ v "1" }` | `2`, `a1` | acepta: el recolector no entra en `!?` |
| `r = ?? t[1] { "###" => v + 1  _ => (v "1") }` | `2`, `a1` | acepta: no entra en los brazos de `??` |
| `x = v + 1` al principio y después una rama | falla en `+` | rechaza |
| `? v > 0 { <~ 1 }` y después `<~ 0` | falla en `>` | rechaza |

El mismo reparto por tipo se acepta escrito con `??` y se rechaza escrito con `?`.

### Qué hay que decidir

- **A**: una restricción sólo cuenta si está en todos los caminos — `?` y `_` a la vez, lo que va antes de
  cualquier `<~` temprano, la condición del primer `?` —; no una rama sola, ni el cuerpo de un `@`, ni lo
  que está bajo `!?`, ni un brazo de `??` salvo que lo estén todos (Recomendado);
- **B**: sólo cuenta lo escrito en el nivel superior del cuerpo; la guarda con `<~` temprano seguiría
  rechazada de más;
- **C**: ninguna inferencia rechaza, y todo se decide al ejecutar: retira TYP-2.

Las siete celdas de TYP-2 no cambian con A ni con B: todas usan el parámetro sin rama.

### Corrección

En los dos analizadores — `collect_constraints_from_block` en `crates/zymbol-semantic/src/type_check.rs`
y su copia `collectConstraintsBlock` en `web/src/zymbol/zymbol.js` — cada camino guarda lo que evaluó, un
`<~` lo cierra, y un parámetro queda obligado sólo a lo que exigen todos:

- la condición del primer `?` vale en todos los caminos; la de un `_?`, sólo en los que llegan a ella; sin
  `_`, un camino no entra en ninguna rama;
- la cabecera de un `@` vale en todos; el cuerpo, sólo en los caminos que retornan dentro;
- el escrutinio de un `??` vale en todos, y cada brazo es un camino. El valor de un brazo se lee y el camino
  sigue: un `??` escrito como sentencia lo descarta. Un valor que no encaja en ningún brazo falla allí,
  así que no es un camino;
- nada bajo `!?` cuenta, y un `<~` en él cierra su camino.

Sólo cambió cómo se combinan las restricciones, no lo que se lee: lo que el recolector no leía (`!?`, el
brazo de bloque de un `??`) sigue sin aportar nada, y se recorre sólo para ver dónde acaban sus caminos.
Por eso un camino nunca exige más de lo que se recogía antes, y la corrección sólo puede quitar un rechazo,
nunca añadirlo.

| forma | antes | ahora |
|---|---|---|
| `<~ v + 1` sin rama | rechaza | rechaza |
| ramas por tipo, `?` y `_?` | rechaza | acepta |
| `? c { <~ v + 1 } _ { <~ v * 2 }` | rechaza | rechaza |
| guarda con `<~` temprano y después `<~ v + 1` | rechaza | acepta |
| `@ c { <~ v + 1 }` y después `<~ v` | rechaza | acepta |
| `? c { <~ 0 } _? v > 0 { <~ 1 }` | rechaza | acepta |
| `!? { <~ v "x" } :! { … }` y después `<~ v + 1` | rechaza | acepta |
| `?? v { 1 => v + 1  _ => (v "1") }` | rechaza | acepta |
| `?? v { 1 => v + 1  _ => v * 2 }` | rechaza | rechaza |
| una restricción de otra función, `g(v)`, dentro de una rama | rechaza | acepta |
| `x = v + 1` al principio, o `v > 0` en la condición | rechaza | rechaza |

Las 22 sondas dan lo mismo en Rust y en `zyjs`. Barridos de `zymbol check` y de `checkSource` sobre los
3219 `.zy` del workspace, antes y después: desaparecen **tres** rechazos en cada analizador, los mismos, y
no aparece ninguno. Son las dos celdas de este hallazgo y `zyV.zy`, el programa del autor.

Una consecuencia buscada: `f(v) { @ i:1..3 { <~ v + 1 } <~ 0 }` se acepta y `f("a")` falla al ejecutar,
porque el analizador no lee el rango y el cuerpo de un `@` puede no ejecutarse. Es la dirección de un
sistema variante: deja correr lo que no puede probar que falla.

### Lo que queda

- El lado derecho de `&&` y `||` sigue contando: `f(a, b) { <~ a && b }` rechaza `f(#0, 5)` con `expects
  Bool`, y al ejecutar da `#0`, porque los tres motores cortocircuitan y `b` no se evalúa. No estaba en la
  opción A; desde el texto de TYP-2 del 2026-10-06 contradice la premisa: [`GLB-103`](GLOBAL.md).
- Al medir el `??` salieron dos más: [`GLB-102`](GLOBAL.md) y [`ZYJS-051`](zyjs.md).

### Qué lo sujeta

En `refusal`, de TYP-2: `argument-type-not-from-one-branch`, `argument-type-not-from-a-loop-body`,
`argument-type-not-past-an-early-return`, `argument-type-not-from-a-later-condition`,
`argument-type-not-past-a-return-under-try` (`expect = "ok"`) y `argument-type-not-from-one-arm`
(`expect = "warn"`, por el valor descartado), que con los analizadores de antes dan WRONG; y
`argument-type-from-both-branches` y `argument-type-from-every-arm`, los rechazos que todo camino sigue
alcanzando.

---

## GLB-102 — Los analizadores toman los valores de un `??` escrito como sentencia por retornos, y los motores los descartan

**Estado:** **corregido 2026-10-07** — decidido por el autor el 2026-10-07: el valor de un brazo no es un
retorno, como lo ejecutan los motores
**Encontrado por:** al corregir [`GLB-101`](GLOBAL.md) (paso P3.16, 2026-10-06)

```zymbol
f(v) {
    ?? v {
        1 => "a"
        _ => "b"
    }
}
x = f(1)
>> (x - 1) ¶
```

`zymbol check` y `zyjs` avisan dos cosas: `match expression returns values but result is unused` y
`arithmetic operation on non-numeric type: String`. Los tres motores fallan con `arithmetic requires
numeric operands: Unit, Int`.

Las dos cosas que dice el analizador no casan entre sí. La comprobación sabe que el valor de un `??` de
sentencia se descarta, y por eso avisa. La inferencia del retorno — `collect_return_types` en Rust,
`funcReturnType` en `zyjs` — toma esos valores por retornos (*«Match case values are implicit
returns»*), así que `f` devuelve un String para el analizador y Unit al ejecutar. Medido en los tres
motores: `f(v) { ?? v { 1 => v + 1  _ => v * 2 } <~ 99 }` devuelve `99`.

La inferencia de parámetros (GLB-101) ya lee el `??` como lo ejecutan los motores.

### Qué hay que decidir

- que la inferencia del retorno lea el `??` de sentencia como lo ejecutan los motores: el valor de un
  brazo no es un retorno (Recomendado);
- que un brazo con valor de un `??` de sentencia sí retorne, y cambien los motores.

### Corrección

En los dos analizadores — `collect_return_types` en `crates/zymbol-semantic/src/type_check.rs` y
`returnTypeOfBlock` en `web/src/zymbol/zymbol.js` — un `??` escrito como sentencia aporta al tipo del
retorno sólo los `<~` del bloque de cada brazo, también el bloque de `patrón => valor { … }`, y nunca el
valor. `zyjs` no recorría ese último bloque: leía el valor y se paraba, así que no coincidía con Rust ni
siquiera en el error.

| programa | al ejecutar | antes, Rust | antes, `zyjs` | ahora, los dos |
|---|---|---|---|---|
| `?? v { 1 => "a"  _ => "b" }` | Unit | String | String | Unit |
| `?? v { 1 => 10  _ => 20 }` · `<~ "texto"` | String | Any | Any | String |
| `1 => 10 { <~ "diez" }` · `_ => 20 { <~ "veinte" }` | String | Any | Int | String |
| `1 => { <~ "a" }` · `_ => { <~ "b" }` | String | String | String | String |

Lo que cambia, medido en los tres motores:

- una llamada que pasa ese retorno donde el parámetro pide otro tipo se rechaza ahora antes de ejecutar:
  `g(f(1))` con `g(n) { <~ n + 1 }` da `argument 1 has type String, but function 'g' expects Number`;
- una reasignación avisa del cambio que de verdad ocurre: `x = "texto"` · `x = f(1)` da `type mismatch:
  'x' was String but assigned Int` cuando `f` devuelve `5` tras su `??`;
- una lambda de bloque cuyo `??` sólo da valores es `(Any) -> Unit`, como `(v) -> { >> v ¶ }`, la que no
  tiene `<~`: reasignarla a `(v) -> "s"` avisa ahora en los dos, como ya avisaba aquella.

Barridos de `zymbol check` y de `checkSource` sobre los 3232 `.zy` del workspace, antes y después: ningún
diagnóstico cambia en ninguno de los dos. Cuatro de esos ficheros tienen un `??` de sentencia con valores,
y en ninguno cambia lo que dice el analizador.

### Qué lo sujeta

`refusal/argument-type-from-a-return-past-a-match-statement`, `argument-type-from-the-block-of-a-value-arm`
y `argument-type-of-a-match-statement-is-unit`, que con los analizadores de antes dan WRONG en los tres
motores; y `argument-type-from-the-blocks-of-a-match-statement` (`expect = "ok"`), el control: los `<~` de
los brazos siguen contando. Todo `??` con valores avisa de que los descarta, sea cual sea el tipo, así que
`warn` no distingue nada: lo que distingue es un rechazo, en una rama que nunca se ejecuta.

---

## GLB-103 — El lado derecho de `&&` y `||` obliga al parámetro, aunque no esté en todos los caminos

**Estado:** **corregido 2026-10-06 (paso P3.17)** — decidido por el autor el 2026-10-06: el lado derecho no
obliga, como dice TYP-2
**Encontrado por:** al corregir [`GLB-101`](GLOBAL.md) (paso P3.16, 2026-10-06); contradice TYP-2 desde el
texto que el autor le añadió ese día

```zymbol
f(a, b) {
    <~ a && b
}
>> f(#0, 5) ¶
```

Los dos analizadores lo rechazan: `argument 2 has type Int, but function 'f' expects Bool`. Con el tipo
del argumento oculto, los tres motores imprimen `#0`: cortocircuitan, y `b` no se evalúa.

| programa | al ejecutar, con el tipo oculto | `check` |
|---|---|---|
| `<~ a && b` · `f(#0, 5)` | `#0` | rechaza |
| `<~ a \|\| b` · `f(#1, 5)` | `#1` | rechaza |
| `<~ a && #1` · `f(1)` | falla: `a` se evalúa siempre | rechaza |

TYP-2 dice desde el 2026-10-06 que un uso sólo exige algo del parámetro cuando todo camino pasa por él. El
lado derecho de `&&` sólo se evalúa cuando el izquierdo es `#1`, y el de `||` cuando es `#0`, así que no
está en todos los caminos. El recolector de restricciones aún lo cuenta: `BinaryOp::And | BinaryOp::Or`
en `collect_constraints_from_expr`, y su copia en `zyjs`.

### Qué hay que decidir

- que el lado derecho no obligue, como dice la premisa (Recomendado); el izquierdo sigue obligando, porque
  se evalúa siempre;
- que siga obligando, y la premisa diga la excepción.

### Corrección

En los dos recolectores — el brazo `BinaryOp::And | BinaryOp::Or` de `collect_constraints_from_expr` y su
copia en `collectConstraintsExpr` — sólo el lado izquierdo de `&&` y `||` obliga a un Bool, y no se lee
nada de lo que hay dentro del derecho: `a && b > 0` no le pide nada a `b`. El izquierdo se evalúa siempre,
así que `f(v) { <~ v && #1 }` sigue rechazando `f(1)`.

Barridos de `zymbol check` y de `checkSource` sobre los 3228 `.zy` del workspace, antes y después: cambian
sólo las dos celdas de este hallazgo, en los dos analizadores, y no aparece ningún rechazo.

### Qué lo sujeta

`refusal/argument-type-not-from-the-right-of-and`, `…-of-or` y `…-not-from-inside-the-right-of-and`
(`expect = "ok"`, de TYP-2), sin `open_finding`: con los analizadores de antes dan WRONG. El lado izquierdo
lo sujeta `refusal/argument-type-bool-from-a-logical-operator`.



---

## GLB-104 — El cambio de tipo compara enteros las tuplas, los diccionarios y los arrays anidados: un `Any` o un Int/Float dentro es un cambio

**Estado:** **corregido 2026-10-07** — decidido por el autor el 2026-10-07: parte por parte a cualquier
profundidad, también en el elemento de un array (la opción uniforme)
**Encontrado por:** al medir las vecinas de [`GLB-100`](GLOBAL.md) (2026-10-07)

```zymbol
t = (1, 2)
t = (1, 2.5)
>> t ¶
```

Los dos analizadores avisan `type mismatch: 't' was (Int, Int) but assigned (Int, Float)`. Con `x = 1` ·
`x = 2.5` no avisa ninguno: un Int que pasa a Float no es un cambio en el nivel de arriba.

`is_compatible_with` acepta `Any`, Int con Float y Number sólo en el nivel de arriba, y un array de `Any` sólo
como array entero; desde `GLB-100` compara las funciones parte por parte. Todo lo demás lo compara por
igualdad, mientras que el argumento y el elemento (`types_compatible_static`) lo comparan parte por parte.

| programa | `zymbol check` | `zyjs` |
|---|---|---|
| `t = (1, 2)` · `t = (1, 2.5)` | avisa `(Int, Int)` → `(Int, Float)` | igual |
| `t = (1, id(2))` · `t = (1, "a")` | avisa `(Int, Any)` → `(Int, String)` | nada: no nombra la tupla |
| `d = #(k: id(1))` · `d = #(k: "a")` | avisa `#(k: Any)` → `#(k: String)` | nada |
| `x = [[]]` · `x = [["a"]]` | avisa `[[Any]]` → `[[String]]` | igual |
| `f = () -> (1, 2)` · `f = () -> (1, 2.5)` | avisa | igual |

Las dos filas con `Any` divergen además entre motores.

### Qué hay que decidir

- comparar también parte por parte las tuplas, los diccionarios y los arrays anidados, como el argumento y el
  elemento: `(Int, Int)` → `(Int, Float)` deja de ser un cambio, igual que Int → Float, y un `Any` dentro
  encaja con todo (Recomendado);
- seguir comparándolos enteros; entonces `zyjs` tiene que nombrar `(Int, Any)` y `#(k: Any)` para coincidir.

Al corregirlo salió una tercera forma de verlo, y el autor la decidió el mismo día: si el elemento de un
array se compara igual, `x = [1]` · `x = [1.5]` deja de ser un cambio, y eso le da la vuelta al control de
[`GLB-093`](GLOBAL.md). Medido en los tres motores, un array ya mezcla Int y Float sin aviso (`[1, 2.5]`,
`a$+ 2.5` sobre un `[Int]`, `[[1], [2.5]]`), y `x = [1, 2.5]` · `x = [1.5]` avisaba de un Float que el array
ya tenía. Elegida la opción uniforme frente a «arrays estrictos», que dejaba `(1, 2)` → `(1, 2.5)` sin aviso
y `[1]` → `[1.5]` con él.

### Corrección

El cambio de tipo es ahora la relación del argumento y del elemento: `is_compatible_with` llama a
`types_compatible_static`, que pasa a ser la única relación de compatibilidad de
`crates/zymbol-semantic/src/type_check.rs`. En `zyjs`, `typesCompatible` compara los nombres ya
analizados con `Checker.fitStatic`, la copia de esa relación, y desaparece `fitChange`, el brazo de las
funciones que añadió GLB-100. Un Unit sigue sin ser un cambio en el nivel de arriba (GLB-043): eso lo
decide quien llama.

| programa | antes, los dos analizadores | ahora |
|---|---|---|
| `t = (1, 2)` · `t = (1, 2.5)` | avisa | nada |
| `t = (1, id(2))` · `t = (1, "a")` | Rust avisa, `zyjs` nada | nada |
| `d = #(k: id(1))` · `d = #(k: "a")` | Rust avisa, `zyjs` nada | nada |
| `d = #(k: 1)` · `d = #(k: 1.5)` | avisa | nada |
| `x = [[]]` · `x = [["a"]]` | avisa | nada |
| `x = [1]` · `x = [1.5]` | avisa | nada |
| `x = [1, 2.5]` · `x = [1.5]` | avisa | nada |
| `x = [[1]]` · `x = [[1.5]]` y `x = [(1, 2)]` · `x = [(1, 2.5)]` | avisa | nada |
| `f = () -> (1, 2)` · `f = () -> (1, 2.5)` y `f = () -> [1]` · `f = () -> [1.5]` | avisa | nada |
| `t = (1, 2)` · `t = (1, "a")` (control) | avisa | avisa |
| `t = (1, 2)` · `t = (1, 2, 3)` (control) | avisa | avisa |
| `d = #(k: 1)` · `d = #(j: 1)` (control) | avisa | avisa |
| `x = [1]` · `x = ["a"]` (control) | avisa | avisa |

Barridos de `zymbol check` y de `checkSource` sobre los 3232 `.zy` del workspace, antes y después: cambia un
solo fichero, en los dos, y es el control de GLB-093, `[1]` → `[1.5]`. Ese control pasa a `[1]` → `["a"]`.

### Qué lo sujeta

`type-change/tuple-with-an-unknown-part` y `dictionary-with-an-unknown-value`, ahora `expect = "ok"` y sin
deuda; `tuple-with-a-float-for-an-int-is-no-change`, `dictionary-with-a-float-for-an-int-is-no-change`,
`nested-array-being-filled-is-no-change`, `array-holding-a-float-then-floats-is-no-change`,
`function-returning-a-tuple-with-a-float-is-no-change` y `runtime-collection-ops/array-of-floats-for-ints-is-no-change`
(`expect = "ok"`), que con los analizadores de antes dan WRONG; y los controles
`tuple-with-another-part-type-is-a-change`, `tuple-of-another-length-is-a-change`,
`dictionary-with-another-key-is-a-change` y `runtime-collection-ops/array-of-another-element-type-warns`.

---

## GLB-105 — El mismo nombre en dos bloques hermanos: los motores Rust lo cuentan como una variable escrita dos veces, y pierden el segundo sitio

**Estado:** **corregido 2026-10-07** — decidido por el autor el 2026-10-07: un aviso por sitio, como decidió
GLB-003
**Encontrado por:** al medir las vecinas de [`GLB-102`](GLOBAL.md) (2026-10-07); es la única fila en
desacuerdo de la línea base de `web/tests/test_check.mjs`, `examples/tour/errors.zy`

```zymbol
!? {
    x = 1
} :! {
    >> "e" ¶
}
!? {
    x = 2
} :! {
    >> "e" ¶
}
>> "ok" ¶
```

`zymbol check` da un aviso, `variable 'x' is assigned but never read`, en la línea 2. `checkSource` da
dos, `unused variable 'x'`, en las líneas 2 y 7. Los tres motores imprimen `ok`.

Cada bloque es un ámbito para los tres: leer `x` después de uno es `undefined variable 'x'`, antes de
ejecutar, también en los motores Rust. Así que hay dos `x`, y ninguna se lee. El análisis de variables de
Rust (`variable_analysis.rs`) las junta por nombre: la segunda asignación es, para él, otra escritura de la
primera, y la línea 7 no aparece en ningún aviso.

| programa | Rust | `zyjs` |
|---|---|---|
| dos `!? { x = … }` | 1 aviso, línea 2, `assigned but never read` | 2 avisos, `unused variable` |
| dos `? c > 0 { x = … }` | 1 aviso, línea 3 | 2 avisos |
| dos `@ 2 { x = … }` | 1 aviso, línea 2 | 2 avisos |
| `!? { x = 1 } …` · `>> x ¶` (control) | `undefined variable 'x'` | `undefined variable 'x'` |

Es la forma de [`GLB-003`](GLOBAL.md), que decidió *«dos avisos, uno por sitio»* para dos bucles que
reutilizan el nombre del iterador: *«un aviso para dos sitios no es un resumen, es un informe
incompleto»*. Aquella corrección guardó la declaración desplazada (`retired`); una asignación en un bloque
hermano no se trata como declaración, así que no llega.

### Qué hay que decidir

- que los motores Rust traten cada bloque como el ámbito que ya es para los nombres, y avisen una vez por
  sitio, como `zyjs` y como decidió GLB-003 (Recomendado);
- que una sola advertencia por nombre baste, y `zyjs` junte también.

### Corrección

En `variable_analysis.rs`, una escritura declara una variable nueva salvo que alcance una que existe:
`reaches_existing` pide que el nombre esté a la vista (`current_scope_vars`) —la regla que `bind_iterator`
ya seguía para el iterador desde GLB-003— o que se haya escrito en caliente (`°s = …`, `s = °s …`), que vive
por encima de su bucle: después del bucle `s` sigue existiendo en los tres motores, y `s° = …` no. La
declaración desplazada se guarda en `retired` y se avisa en su sitio. Siguen la regla la asignación, la
desestructuración, `<<`, la captura, la tecla y el nombre de `##Kind(m) =>`. Un `_nombre` conserva la regla
de antes: su ámbito lo lleva el árbol de ámbitos.

| programa | Rust, antes | Rust, ahora y `zyjs` |
|---|---|---|
| dos `!? { x = … }`, dos `? c > 0 { x = … }`, dos `@ 2 { x = … }` | 1 aviso, en el primer sitio | 2, `unused variable` |
| `[a, b] = …` en dos bloques | 2, en el primero | 4 |
| `<< x` en dos bloques | 1 | 2 |
| `##Div(m) =>` en dos `??` | `m` assigned but never read | 2, `unused variable` |
| `? c > 0 { x = 1 }` · `x = 2` · `>> x ¶` | nada | `unused variable`, el del bloque |
| `f() { t = 1  <~ t }` · `g() { t = 2  <~ 0 }` | nada | el `t` de `g` |
| `x = 1` · `!? { x = 2 }` (control) | assigned but never read | igual |
| `@ 3 { s = °s "x" }` · `s = "y"` (control) | assigned but never read | igual |

La sexta fila es la vecina que más se nota: Rust juntaba por nombre también los locales de funciones
distintas, así que un local que una función lee tapaba el mismo nombre sin leer en otra. Barrido de
`zymbol check` sobre los 3261 `.zy` del workspace, antes y después: cambian 12 ficheros. Tres pasan a decir
lo que `zyjs` ya decía (`web/examples/tour/errors.zy`, `aprende_zymbol/intermedio/ejemplos/06_errores.zy`,
`zyquality/corpus/errors/catchable/estado_de_salida.zy`) y uno es la celda de esta ficha. Los otros ocho son
ficheros de módulo de las aplicaciones —`GO/表示/描画.zy`, `klingon_galaxy/bach.zy`, `HuD.zy` y `jagh.zy`,
`Zofia/modulos/tensor.zy` y su copia en el corpus, `ZyBank/núcleo/almacén.zy`—, cuyos avisos `zyjs`
descarta; revisados uno a uno, son nombres que de verdad no se leen en su función o en su bloque. Al
ejecutar no se ven: los avisos de un módulo importado no se muestran.

Los avisos de variable sin usar que da `zyjs` y no Rust pasan de 18 a 12 en el workspace. Nueve de los doce
son otra cosa: [`ZYJS-055`](zyjs.md).

### Qué lo sujeta

`unused/same-name-in-two-blocks-warns-at-each-site`, ya sin deuda;
`same-name-in-two-if-blocks-warns-at-each-site`, `same-name-in-two-loops-warns-at-each-site`,
`same-local-in-two-functions-warns-where-unread`, `block-variable-then-a-file-variable-of-its-name` y
`same-names-destructured-in-two-blocks-warn-at-each-site`, que con el Rust de antes dan DIVERGE o WRONG; y
los controles `outer-variable-written-in-a-block-is-one-variable` y
`hot-accumulator-is-one-variable-after-its-loop`.

---

## GLB-106 — Un error de ejecución posterior a un bloque anidado, en la misma sentencia: TW y VM dan la línea del bloque

**Estado:** **corregido 2026-10-07** — decidido por el autor el 2026-10-07: TW y VM dan la línea de la
sentencia, como `zyjs`
**Encontrado por:** al corregir [`ZYVM-011`](zyvm.md) (2026-10-07)

```zymbol
v = 1
x = 1 + (?? v {
    1 => "uno" {
        >> "a" ¶
    }
})
>> x ¶
```

Los tres motores imprimen `a` y fallan en el `+`: `+ is arithmetic only — use juxtaposition to concatenate
strings`. El TW y la VM lo sitúan en la línea 4, la del `>>` del bloque del brazo; `zyjs` en la 2, la de la
sentencia.

| programa | TW | VM | `zyjs` |
|---|---|---|---|
| el de arriba | 4 | 4 | 2 |
| lo mismo con un `_ => "otro"` | 4 | 4 | 2 |
| `g() { >> "a" ¶  <~ "b" }` · `x = 1 + g()` | 3, el `<~` de `g` | 5 | 5 |
| lo mismo con una lambda de bloque | 3 | 5 | 5 |
| `x = 1 + (?? v { 1 => { <~ 7 } })` ([`GLB-107`](GLOBAL.md)) | 4 | — | — |
| control: `? v > 0 { >> "a" ¶ }` y, en la sentencia siguiente, `x = 1 + "b"` | 5 | 5 | 5 |

La regla es la de todos los errores de ejecución: la línea es la de la sentencia (*«los errores de ejecución
dicen dónde»*), y `zyjs` la cumple en todas. El TW actualiza la línea con cada sentencia que ejecuta, también
las del bloque de un brazo y las del cuerpo de la función llamada, y el error que sale después en la misma
sentencia se lleva la última. La VM sella cada instrucción con la sentencia que se compila: le pasa con el
bloque de un brazo, no con la llamada, porque el cuerpo de `g` se compila aparte.

### Qué hay que decidir

- que TW y VM den también aquí la línea de la sentencia (Recomendado): es la regla, y `zyjs` ya la cumple;
- que la línea sea la de la última sentencia ejecutada, y cambie `zyjs`.

### Corrección

- **TW**: `execute_statement` devuelve la línea a la sentencia que contiene la que termina, si termina bien y
  sin señal pendiente, y una llamada —función o lambda— la devuelve al volver. Un error que sale de dentro
  conserva su línea, y una señal pendiente también, porque el nivel de arriba la lee para situar un `$!!`.
  El comentario que decía *«the innermost statement that ran is the one named — which is what the other
  two engines answer»* decía lo contrario de lo medido.
- **VM**: `compile_match_expr` devuelve el sello de la sentencia a todo lo que se emite después del `??`, no
  sólo al `RaiseError` de ZYVM-011.

| programa | antes, TW | antes, VM | ahora, los tres |
|---|---|---|---|
| el de arriba, y con un `_ =>` | 4 | 4 | 2 |
| `g() { >> "a" ¶  <~ "b" }` · `x = 1 + g()`, y la lambda de bloque | 3 | 5 | 5 |
| el bloque del brazo con un `@` dentro | 5 | 5 | 2 |
| control: el error dentro de un `?` | 3 | 3 | 3 |
| control: el error dentro de la función llamada | 3 | 3 | 3 |

Al medirlo apareció lo que queda fuera: dentro de una lambda cuyo cuerpo es una expresión, la VM no da
ninguna línea — [`ZYVM-012`](zyvm.md).

### Qué lo sujeta

`runtime-errors/error-after-a-block-arm-is-at-the-statement` y `error-after-a-call-is-at-the-statement`, ya
sin deuda; `error-after-a-lambda-call-is-at-the-statement`,
`error-after-a-block-arm-with-a-wildcard-is-at-the-statement` y
`error-after-a-loop-in-a-block-arm-is-at-the-statement`, DIVERGE con los motores de antes; y los controles
`error-inside-a-block-is-at-its-own-line` y `error-inside-a-function-is-at-its-own-line`.

---

## GLB-107 — Un `<~` en el nivel de arriba dentro de un `??` usado como valor: la VM termina el programa, el TW sigue y `zyjs` falla con `[object Object]`

**Estado:** **corregido 2026-10-07** — decidido por el autor el 2026-10-07: termina el programa también ahí, en
los tres, y su tipo se comprueba antes de ejecutar
**Encontrado por:** al corregir [`ZYVM-011`](zyvm.md) (2026-10-07)

```zymbol
v = 1
x = 1 + (?? v {
    1 => {
        <~ 7
    }
})
>> x ¶
```

Un `<~` en el nivel de arriba termina el programa, y su valor es el estado de salida — *«a top-level `<~`
ends the program, so its value is the exit status and must be a whole number»*, GAP-ZYB-006. La VM sale
con `7`. El TW sigue con el `??` valiendo Unit y falla en el `+` (`arithmetic requires numeric operands:
Int, Unit`, en la línea 4: [`GLB-106`](GLOBAL.md)). `zyjs` falla con `Runtime error: [object Object]`: la
señal del `<~` sale como un error sin mensaje.

| programa | TW | VM | `zyjs` |
|---|---|---|---|
| `<~ 5` suelto | sale con 5 | sale con 5 | sale con 5 |
| `?? v { 1 => { <~ 5 } }`, como sentencia | sale con 5 | sale con 5 | sale con 5 |
| `x = ?? v { 1 => { <~ 5 } }` | sale con 5 | sale con 5 | `[object Object]`, sale con 1 |
| el de arriba, `x = 1 + (?? …)` | sigue y falla en el `+` | sale con 7 | `[object Object]` |
| `x = 1 + (?? v { 1 => { >> "a" ¶  <~ "b" } })` | sigue y falla en el `+` | sale con 1, sin mensaje | `[object Object]` |
| control: `<~ "b"` suelto | rechazado antes de ejecutar: *«must be a whole number — this one is String»* | igual | igual |

La quinta fila es la otra mitad: `zymbol check` no dice nada de un `<~ "b"` dentro del bloque de un brazo
de un `??` usado como valor, que suelto se rechaza antes de ejecutar. La comprobación no entra en ese
bloque.

### Qué hay que decidir

- que un `<~` del nivel de arriba termine el programa también dentro de un `??` usado como valor, en los
  tres, y que su tipo se compruebe ahí antes de ejecutar como en cualquier otro sitio (Recomendado): es la
  regla que dicen el mensaje y la VM;
- que un `<~` en el nivel de arriba dentro de un `??` usado como valor se rechace antes de ejecutar: no
  tiene a dónde volver más que al programa.

### Corrección

Al medirlo salieron las vecinas: la misma señal dentro de una función y un `@!` dentro de un bucle tenían la
misma causa.

- **TW**: el brazo de un `??`, si su bloque deja pendiente un `<~`, un `@!` o un `@>`, devuelve
  `RuntimeError::Unwind`, que no es un error: abandona la expresión de alrededor, y `execute_statement` lo
  vuelve `Ok` en la sentencia que la contiene, así que la señal la toman el bucle, la función o el programa
  como la de un `??` de sentencia. Una lambda cuyo cuerpo es esa expresión devuelve el valor del `<~`.
- **`zyjs`**: `exec` devuelve la señal que una sentencia lanzó desde una expresión, en lugar de dejarla
  seguir: los bucles y el nivel de arriba sólo leían señales devueltas.
- **Los dos analizadores**: un `??` usado como valor fuera de toda función y lambda comprueba los `<~` de
  sus brazos como cualquier `<~` del nivel de arriba. En `zyjs`, `checkTopLevelExit` busca además el `??`
  dentro de las expresiones de cada sentencia: su `case 'Match'` leía `stmt.cases`, una forma que el parser
  no construye, así que tampoco rechazaba `?? v { 1 => { <~ "b" } }` escrito como sentencia, que Rust sí
  rechazaba. Y lleva ahora la ayuda de Rust, palabra por palabra.

| programa | antes, TW | VM | antes, `zyjs` | ahora, los tres |
|---|---|---|---|---|
| `x = ?? v { 1 => { <~ 5 } }` | sale con 5 | sale con 5 | `[object Object]` | sale con 5 |
| `x = 1 + (?? v { 1 => { <~ 7 } })` | sigue y falla en el `+` | sale con 7 | `[object Object]` | sale con 7 |
| en una función, `x = 1 + (?? v { 1 => { <~ 5 } … })` | falla en el `+` | devuelve 5 | devuelve 5 | devuelve 5 |
| en una función, `@!` en el brazo, dentro de un `@` | falla en el `+` | sale del bucle: `1`, `9` | `[object Object]` | `1`, `9` |
| en una función, `>> [1, (?? v { 1 => { <~ 5 } … })] ¶` | imprime `[1, ()]` y devuelve 5 | devuelve 5 | devuelve 5 | devuelve 5 |
| `x = ?? v { 1 => { <~ "b" } … }` (`check`) | nada | nada | nada | rechazado antes de ejecutar |
| `?? v { 1 => { <~ "b" } … }`, sentencia (`check`) | rechazado | rechazado | nada | rechazado |
| la lambda `(w) -> ?? w { 1 => { <~ "b" } … }` (control) | nada | nada | nada | nada |

Barridos de `zymbol check` y de `checkSource` sobre los 3261 `.zy` del workspace, antes y después: ningún
diagnóstico cambia. Ningún programa del workspace escribe esa forma.

### Qué lo sujeta

`runtime-match-patterns/top-level-return-inside-a-match-value-exits` y
`top-level-return-inside-a-match-operand-exits`, ya sin deuda;
`return-inside-a-match-operand-returns-from-the-function`, `break-inside-a-match-operand-leaves-the-loop` y
`return-inside-a-match-element-skips-the-output`; y `refusal/top-level-exit-of-a-string-in-a-match-statement`
y `top-level-exit-of-a-string-in-a-match-value`. Con los motores de antes, las siete están en rojo.

---

## GLB-108 — `$^` con comparador propio es cuadrático en los tres motores: una burbuja sin salida anticipada

**Estado:** **corregido 2026-10-09** — decidido por el autor el 2026-10-09 (D3): una mezcla ascendente estable
con la regla B, la misma en los tres motores llamada por llamada
**Encontrado por:** ZyBench, `BUG-BEN-001`, una medición de la VM contra Python hecha en otra sesión sobre
`7af111b` (2026-10-04); validado aquí contra la rama `v0.0.10` el 2026-10-08

```zymbol
x = 7
a = []
@ 1000 {
    x = (x * 75 + 74) % 65537
    a$+ x
}
b = a$^ (p, q -> p < q)
>> b[1] " " b[b$#] ¶
```

Los tres motores dan el resultado correcto. Lo que crece mal es el coste: medido el 2026-10-08 con el binario
release, enteros al azar y comparador `a < b`, tiempo de reloj con el arranque incluido.

| n | VM | TW | `zyjs` | `$^+`, el orden natural (VM) |
|---|---:|---:|---:|---:|
| 1 000 | 79 ms | 294 ms | 1 705 ms | 13 ms |
| 2 000 | 281 ms | 1 102 ms | 5 955 ms | 14 ms |
| 4 000 | 1 102 ms | 4 486 ms | — | 21 ms |

Cada vez que `n` se duplica, el tiempo se multiplica por 3,5–4: cuadrático. El orden natural usa `sort_by` y
no se ve afectado.

### Causa

Los tres motores corren la misma burbuja, con un `for i` / `for j` fijo y sin la bandera de «no hubo
intercambios»: `eval_collection_sort` en `zymbol-interpreter/src/collection_ops.rs`, `Instruction::ArraySort`
en `zymbol-vm/src/lib.rs` y `case '$^'` en `web/src/zymbol/zymbol.js`. Visitan siempre las n(n−1)/2 parejas,
también con la entrada ya ordenada. Desde [`GLB-073`](GLOBAL.md) (2026-10-03) cada pareja pregunta al
comparador una segunda vez cuando la primera responde `#0` —la regla B, que hace la ordenación estable—, así
que hoy son entre n(n−1)/2 y n(n−1) llamadas. ZyBench midió antes de GLB-073, con una por pareja.

Que los tres corran el **mismo** algoritmo es a propósito: GLB-073 lo decidió llamada por llamada, porque el
orden de las llamadas es observable (un comparador que imprime imprime lo mismo en los tres), y lo sujeta
`runtime-collection-ops/sort-comparator-calls-in-the-same-order`.

### Lo que propuso ZyBench, y por qué no vale tal cual

Una ordenación por mezcla en un módulo común, `zymbol-common/src/sort.rs`, con **una** llamada por
comparación, para el TW y la VM. Con un comparador estricto (`p < q`) deja los empates en otro orden: es
deshacer GLB-073, que decidió que `$^` es estable también con `<`. Y no toca `zyjs`, así que el orden de las
llamadas dejaría de ser el mismo en los tres. Su «opción 2» —cuando `keep(l, r)` es falso, preguntar también
`keep(r, l)` y, si también es falso, tomar el de la izquierda— es la regla B aplicada a la mezcla, y sí es
compatible: sigue siendo O(n log n), con hasta ~1,5 llamadas por comparación.

El parche (`ordenar_comparador.patch`) no está en este workspace.

### Qué hay que decidir

- una ordenación por mezcla estable con la regla B, la misma en los tres motores y con el mismo orden de
  llamadas en los tres (Recomendado);
- dejarlo como está, y que la GUIDE diga que `$^` con comparador es cuadrático.

### Qué lo sujeta

`zyquality/cost` `growth/sort-with-comparator` (`growth-ratio`, ×4, límite 6,0), KNOWN en los tres motores con
esta ficha: una ordenación O(n log n) daría ~5, la burbuja da ~14 en los motores Rust y ~11 en `zyjs`.

### Corrección

Una sola especificación, portada a `eval_collection_sort` (TW), `Instruction::ArraySort` (VM) y `case '$^'`
(`zyjs`): mezcla ascendente por índices —tramos de anchura 1, 2, 4, …, mezclados de izquierda a derecha— y, en
cada comparación, la regla B de GLB-073: sale el de la izquierda salvo que el comparador diga que el de la
izquierda **no** va antes **y** que el de la derecha **sí**. Con `<` los empates quedan en su orden de entrada;
con `<=` nunca se pregunta dos veces. Un comparador que no responde un `Bool` y el primer error del comparador
cortan la ordenación como antes.

Lo que la comprueba:

- **El orden de las llamadas.** La especificación escrita en Python (que además coincide con `sorted`, estable)
  generó 40 programas al azar, de 0 a 13 elementos con claves de 1 a 4 y comparadores `<` y `<=`, cuyo comparador
  imprime cada pareja que le preguntan: los tres motores imprimen exactamente lo que la especificación predice,
  120 de 120.
- **El coste.** `zyquality/cost` `growth/sort-with-comparator`, ya sin deuda: 3,75 en el TW, 3,55 en la VM y 2,07
  en `zyjs` (antes 14,9, 13,6 y 10,6). El caso creció para los motores Rust —8000 elementos en el TW, 32 000 en la
  VM— porque con la mezcla los tamaños de antes corrían por debajo del suelo de 40 ms del arnés y habrían medido
  el arranque; `zyjs` se queda en 500, porque más grande mediría su `$+` cuadrático (ZYJS-014).

| n | VM antes → ahora | TW antes → ahora | `zyjs` antes → ahora |
|---|---:|---:|---:|
| 1 000 | 79 → 7 ms | 294 → 11 ms | 1 705 → 170 ms |
| 2 000 | 281 → 13 ms | 1 102 → 25 ms | 5 955 → 226 ms |
| 4 000 | 1 102 → 21 ms | 4 486 → 33 ms | — → 367 ms |

- **La estabilidad.** Las celdas de GLB-073 siguen verdes, y `runtime-collection-ops/sort-ties-across-every-merge-width`
  —60 registros sobre 4 claves, descendente con `>`, tramos de anchura 1 a 32— coincide con `sorted` de Python.
- La GUIDE § Sort dice el coste.

---

## GLB-109 — Un valor calculado no se puede convertir en `Char`: hay literal por código, pero ningún paso de entero a carácter

**Estado:** **corregido 2026-10-09** — decidido por el autor el 2026-10-09 (D1): `##'expr` convierte un `Int` en
su carácter, con la forma de sus hermanas. **Revisado el 2026-11-24 (D-24, v0.0.12):** el autor retiró `##'` de las
expresiones, y `##!` sobre un `Char`: un carácter y su código pasan sólo por `0d|…|` (`0d|n|` y `0d|c|`). El hallazgo
sigue corregido —el paso de entero a carácter existe—, con otra forma; lo sujetan `casts/07_int_to_char.zy` y las
celdas `decimal-door-*` de `runtime-format-convert`. **Revisado otra vez el mismo día (D-25):** `0d` volvió a dar texto como sus tres hermanas, y quedaron tres
puertas: la base da el texto (`0d|'A'|` es `"0d65"`), las barras solas el carácter (`|65|`, `|"0x41"|`) y `#|…|` el
número (`#|'A'|` es 65). Las celdas conservan el nombre `decimal-door-*`.
**Encontrado por:** ZyBF, `GAP-BF-001`: un intérprete de Brainf\*\*\* escrito en Zymbol (`ZyBrainfuck/`,
2026-10-01), cuya instrucción `.` imprime «el carácter cuyo código es el valor de la celda»; validado contra la
rama `v0.0.10` el 2026-10-09

```zymbol
n = 65
c = ##'n
>> c ¶
```

Los tres motores lo rechazan al parsear: `expected expression, found '##''`.

| intento, con `n = 65` | los tres motores |
|---|---|
| `##'n`, `##'65`, `##'(n)` | `expected expression, found '##''` |
| `"{n}"`, `"" n` | el texto `65`, de dos caracteres |
| control: `0d65`, el literal por código | `A`, un `Char` (`##'`) |
| control: `##!'A'`, el sentido contrario | `65` |

`##!` es *«the only direct Char→Int route»* (`GUIDE.md` § Type Conversion Casts), y del sentido contrario no
hay ninguno: ni en la GUIDE ni en los 678 ficheros del corpus. `##'` existe sólo como marca de **entrada**
(`<< ##' "msg" c`, que pide un texto de un carácter), mientras que `###` y `##.` son a la vez marca de entrada
y conversión en una expresión (`###x`, `##.x`).

El rodeo es una tabla de 256 literales indexada al ejecutar —`tabla = [0d0, 0d1, …, 0d255]` y
`tabla[v + 1]`—, que es lo que hace `ZyBrainfuck/bf.zy`: sus 13 pruebas dan, en los tres motores, lo mismo que
el oráculo en Python. Hay que escribirla en cada programa, y no llega más allá del 255.

### Qué hay que decidir

- que `##'expr` convierta un entero en el carácter de ese punto de código, y que uno fuera de Unicode sea
  un `##Range` (Recomendado): la marca ya existe y ya significa «un Char» —derivar, no inventar (SYM-1)—, y
  completa la pareja con `##!`;
- dejarlo como está, y que la GUIDE documente la tabla.

### Qué lo sujeta

Nada todavía: los tres motores rechazan la forma igual, así que una celda no vería nada. La celda se escribe
con la decisión.

### Corrección

Antes de implementar se midieron las tres hermanas sobre Int, Float, Char, `"7"`, `""`, Bool, Unit, `[1]`, `[]`
y una tupla, con el operando escrito y leído de una lista `#[…]`: **ninguna cast se rechaza antes de ejecutar**;
un tipo equivocado es `##Type` y un valor que no cabe es `##Range`, los dos al ejecutar. `##'` sigue esa forma:

| operando | los tres motores |
|---|---|
| `Int` de 0 a `0x10FFFF`, salvo `0xD800`–`0xDFFF` | su carácter: `##'65` es `A`, `##'1114111` existe |
| `Int` fuera de eso (`1114112`, `55296`, `57343`, `-1`, 2⁵³−1) | `##Range`: `character out of range: ##' cannot represent this Int` |
| `Char` | él mismo |
| `Float` (también `65.0`), `String`, `""`, `Bool`, `Unit`, array, tupla | `##Type`: `##' requires an Int or Char, got Float` |

- **Rust:** `CastKind::ToChar` en el AST; el parser lee `##'` como prefijo con un operando postfijo, como sus
  hermanas (`##'n#?` es `##'(n#?)`); el TW evalúa; la VM tiene `Instruction::IntToChar` y
  `VmError::CharOutOfRange`, de la familia `##Range`; el formateador reimprime `##'` (idempotente, misma salida).
- **`zyjs`:** el parser, las dos listas de operandos yuxtapuestos (como sus hermanas) y la evaluación.
- **Los dos analizadores tipan el resultado.** Rust lo tipa `Char`. `zyjs` no tipaba ninguna cast (`inferType`
  no tenía `CastOp`), así que no avisaba del cambio de tipo en `x = "s"` + `x = ###3.7` donde Rust sí; ahora tipa
  las cuatro como Rust. Barrido de `checkSource` sobre los 3258 `.zy` del workspace, antes y después: ningún
  diagnóstico cambia.
- **La ayuda del playground** (`typed_chr`, en inglés y en español) describe los dos usos de `##'`, y su ejemplo
  los enseña.
- **Documentos:** `GUIDE.md` § Type Conversion Casts (fila, párrafo y ejemplo, que `guide_verify` comprueba: 123
  de 123), la fila `##Range` de la tabla de kinds, `REFERENCE.md` (tabla de símbolos y de `##Range`), `LLM.md` y la
  gramática de `IMPLEMENTATION.md`.

Barridos de parseo de `zyjs` sobre los 3258 ficheros: ningún estado ni árbol cambia — nadie escribía `##'` en una
expresión. Las superficies de resaltado (`zyddt surfaces`) no dejan nada sin marcar.

Al medir aparecieron dos cosas que **no** se tocaron: una ruta indirecta de `Int` a `Char` que esta ficha no vio
—`0d|"{n}"|`, el texto de las cifras leído en esa base— cuyos bordes dan `##_` nombrando el valor
([`GLB-113`](GLOBAL.md)), y que en una asignación los motores Rust no aceptan una cast como operando yuxtapuesto
y `zyjs` sí ([`GLB-114`](GLOBAL.md)); `##'` se comporta en eso como sus hermanas. `zymbol-design/SYMBOLS.md` y
`SIMBOLOS_ES.md` decían que `##'` es *«input typespec position only»*; corregidos con permiso del autor el
2026-10-09 (`a0924b5`), con la fila de v0.0.10 en § 19: ninguna marca nueva. GLB-114 se corrigió el mismo día.
Y el escáner de ZyFmtCheck tomaba el `'` de `##'` por una comilla de apertura: ZyBF, con `##'cinta[p]`, lo puso en
rojo en cuanto entró en la puerta; ya lee `##'` y `##"` como marcas.

Lo sujetan, en `runtime-format-convert`: `char-cast-from-an-int` (con oráculo), `char-cast-code-with-no-character-is-range`,
`char-cast-of-a-non-int-is-type`, y las dos sin capturar que provocan sus mensajes (`reach`); y
`zyquality/corpus/casts/07_int_to_char.zy`, el sentido contrario de `06_char_to_int`.

---

## GLB-110 — Tres textos dicen que un literal con prefijo de base es `Int`; los motores y el diseño dicen `Char`

**Estado:** **corregido 2026-10-09** (fase 0.1 del plan de ZyBench y ZyBF) — sin decisión: la descripción
era lo que estaba mal
**Encontrado por:** ZyBF, `ERROR-BF-002` (2026-10-01), leyendo `corpus/arithmetic/07_base_literals.zy`
contra su golden; validado contra la rama `v0.0.10` el 2026-10-09

```zymbol
a = 0xFF
b = 0x3042
c = 0d65
>> a " " b " " c ¶
>> (a#?)[1] " " (b#?)[1] " " (c#?)[1] ¶
>> (##!a + 1) ¶
```

Los tres motores imprimen `ÿ あ A`, `##' ##' ##'` y `256`: un literal con prefijo de base es siempre un
`Char`, también fuera de ASCII. Es lo que dice el diseño —`zymbol-design/SYMBOLS.md`, *«base prefixes for
character codes: `0x41` → `'A'`»*— y lo que dicen `REFERENCE.md` (`0xFF // → 'ÿ'`) y `GUIDE.md` cuando habla
de *«numeric character codes»*. Tres textos dicen otra cosa:

| dónde | dice |
|---|---|
| `interpreter/LLM.md`, línea 48, la tabla de tipos | `0x41`, `0b1010`, `0o17` y `0d99` en la fila de **`Int`** |
| `interpreter/GUIDE.md` § Base Literals and Conversions | *«result: Char if ASCII range, Int otherwise»* |
| `zyquality/corpus/arithmetic/07_base_literals.zy`, línea 11 | *«Higher hex values (Int result)»* — y su `.expected` registra `ÿ` |

La consecuencia práctica: no hay literal entero en hexadecimal. `0xFF + 1` falla con `arithmetic requires
numeric operands: Char, Int`, y hay que escribir `##!0xFF + 1`. Tener uno sería otra decisión, aparte de ésta.

### Qué hay que hacer

Corregir los tres textos para que digan lo que el diseño. No necesita decisión: cuando una descripción y el
diseño no coinciden, lo que está mal es la descripción (`CLAUDE.md`).

### Qué lo sujeta

`runtime-format-convert/base-literal-is-a-char` (`expect = "ok"`) sujeta a los motores, que ya están bien.
Los textos no los vigila nada: `zyquality/docs/guide_verify.py` comprueba lo que imprimen los ejemplos de la
GUIDE, no el comentario de cabecera de ese ejemplo, y `LLM.md` no lo comprueba nada.

### Corrección

Los tres textos dicen ahora `Char`, y ningún motor cambia:

- `interpreter/LLM.md`: los literales con prefijo pasan de la fila `Int` a la de `Char`, con la nota *«a
  base-prefixed literal is a character code, in any range: `0x41` is `'A'`, `0xFF` is `'ÿ'`; its Int is
  `##!0x41`»*.
- `interpreter/GUIDE.md` § Base Literals and Conversions: la cabecera dice *«result: a Char, the character with
  that code»*, y el ejemplo gana `e = 0xFF` con dos líneas que `guide_verify.py` sí comprueba,
  `>> e ¶ // → ÿ` y `>> ##!e ¶ // → 255` (el bloque #206 pasa; la GUIDE, 122 de 122).
- `zyquality/corpus/arithmetic/07_base_literals.zy`: el comentario dice *«still a Char»*; su golden no cambia.

Quedan cuatro frases ciertas pero estrechas, que dicen «en el rango ASCII es un carácter» sin decir qué es
fuera de él: `interpreter/IMPLEMENTATION.md` (líneas 1164 y 1608) y los manuales `v009` (`manual_en.md`,
`manual_tl.md`). No afirman `Int`, así que no entran en esta ficha.

---

## GLB-111 — Tras `x = e`, una segunda sentencia en la misma línea falla con un error que no dice que la primera se la comió

**Estado:** **corregido 2026-10-09** — decidido por el autor el 2026-10-09 (D2): el texto dice lo que pasó,
igual en los dos analizadores; la yuxtaposición silenciosa no avisa
**Encontrado por:** ZyBF, `IDEA-BF-003` (2026-10-01, al escribir `pruebas.zy`); validado contra la rama
`v0.0.10` el 2026-10-09

```zymbol
s = 0
i = 1
@ i <= 2 {
    s = s + 1  i = i + 1
}
>> s " " i ¶
```

Los motores Rust: `unexpected token: '='` en la columna del segundo `=`, con la ayuda *«expected statement
(>>, <<, ?, ??, @, @!, @>, !?, <~, ¶, \\, or identifier)»*. `zyjs`: `expected expression, found '='`, sin
ayuda. Ninguno dice lo que pasó.

| escrito en una línea | los tres motores |
|---|---|
| `s += 1  i += 1` y `s += 1  i = i + 1` | corre: `2 3` |
| `s = s + 1  i += 1` | rechazado en el `+=` (`zyjs`, con otras palabras) |
| `s = s + 1  i = i + 1` | rechazado en el `=` (`zyjs`, con otras palabras) |
| `s = s + 1; i = i + 1` | corre |
| `>> ¶ ok " de " (ok + mal) ¶` | `unexpected token: " de "`, igual en los tres |

La causa, medida: el lado derecho de `=` acepta yuxtaposición y el de `+=` no. `t = "a" b "c"` da `axc`;
`t += "a" b "c"` se rechaza en el `"c"`. Así que en `s = s + 1  i = i + 1` la `i` se lee como un operando
más de `s + 1`, y el error llega en el `=`. La misma regla deja pasar en silencio lo que no se quería
escribir: `s = 1  i`, con `i = 1`, da el texto `11`.

### Qué hay que decidir

- que el diagnóstico diga lo que pasó —que la `i` se leyó como parte de la expresión anterior, y que una
  sentencia nueva va en otra línea o tras `;`—, con las mismas palabras en los dos analizadores
  (Recomendado);
- además, avisar de una yuxtaposición de un número con un nombre en una asignación (`s = 1  i`): es otra
  decisión, porque la yuxtaposición es la concatenación del lenguaje;
- dejarlo como está.

### Qué lo sujeta

`refusal/second-statement-after-an-assignment-on-one-line` (`expect = "error"`), con `open_finding =
"GLB-111"`: los tres rechazan, y lo que difiere es la redacción.

### Corrección

En los dos parsers, cuando una sentencia empieza por `=`, una asignación compuesta (`+=`, `-=`, `*=`, `/=`,
`%=`, `^=`), `++` o `--`, y el token anterior es un nombre, ese nombre lo consumió por fuerza la sentencia
anterior. El error lo dice:

```text
error: unexpected '=': 'i' was read as part of the expression before it
  = help: a new statement starts on a new line, or after ';'
```

Rust: un brazo con guarda en `Parser::parse_statement`, delante del genérico, y `name_before_current`, que salta
los comentarios. `zyjs`: la misma comprobación al principio de `_parseStmt`, con las mismas palabras. Antes de
cambiar, el genérico de Rust ofrecía *«or identifier»* en su lista, y `i` es un identificador.

| segunda sentencia, tras `s = s + 1` | antes, Rust | antes, `zyjs` | ahora, los tres |
|---|---|---|---|
| `i = i + 1` | `unexpected token: '='` | `expected expression, found '='` | `unexpected '=': 'i' was read as part of the expression before it` |
| `i += 1` | `unexpected token: '+='` | `expected expression, found '+='` | lo mismo, con `'+='` |
| `i++` | `unexpected token: '++'` | `expected expression, found '++'` | lo mismo, con `'++'` |
| `f(i)`, `arr$+ 3`, `i`, `(i)` | corre y concatena; aviso de cambio de tipo si `s` era `Int` | igual | igual |
| `>> "x" ¶`, `? i > 0 { … }`, `s = s + 1; i = i + 1` | corre | corre | corre |

Barridos sobre los 3258 `.zy` del workspace, antes y después: en `zyjs` ningún fichero cambia de estado (OK o
ERR); el texto nuevo sale en dos, la celda de esta ficha y `vida_min.zy`, un programa de una línea del autor
que tiene exactamente este error (`cc = c + dc` tras `ff = f + df`). `zymbol check` da el texto nuevo en los
mismos dos.

Lo sujetan la celda de arriba, ya sin `open_finding`, dos vecinas nuevas para `+=` y `++`, y el control
`runtime-operators/juxtaposition-with-a-name-is-concatenation`, con oráculo: `t = 1  i` corre, da `11` y no
avisa.

---

## GLB-112 — Dentro de `###`, `##.` y `##!` el analizador no mira nada: sexta aparición de la zona ciega de `infer_expr`

**Estado:** **corregido 2026-10-09** — con el paso de GLB-109, como decidió el autor (D1-bis)
**Encontrado por:** al medir las casts hermanas para la decisión de [`GLB-109`](GLOBAL.md) (`##'expr`), el
2026-10-09

```zymbol
g(a) {
    <~ a
}
>> "antes" ¶
x = ###g(1, 2)
>> x ¶
```

| programa | `zymbol check` | `zytw` | `zyvm` | `zyjs` |
|---|---|---|---|---|
| `x = ###g(1, 2)` (aridad) | nada | `antes`, y falla **al ejecutar** | `antes`, y falla al ejecutar | rechazado **antes** de ejecutar |
| `x = ##.(noexiste + 1)` | nada | `antes`, y falla al ejecutar | rechazado antes (sin ayuda) | rechazado antes |
| `x = ###f(2, y)`, con `b<~` sin marcar | nada | — | — | — |
| control: `x = g(1, 2)` | rechazado | rechazado | rechazado | rechazado |
| control: `x = (1 + "a" * 2)` | aviso de aritmética | — | — | — |
| control: `n = 3.7` y `x = ###n` | sin aviso de `n` sin usar | — | — | — |

`##!` y `##.` dan lo mismo que `###`. El análisis de variables sin usar sí entra en la cast (la última fila); lo
que se pierde es todo lo que hace `infer_expr`: la aridad, el nombre inexistente, la marca `<~`, los avisos de
tipo.

### Causa

`zymbol-semantic/src/type_check.rs:3725`: `Expr::NumericCast(op) => match op.kind { … }` responde `Float` o
`Int` sin inferir `op.expr`. Es la misma forma que los operandos de `$#`/`$?`/`$??`, el cuerpo de bloque de una
lambda (ZYTW-001), `#|…|` ([`GLB-071`](GLOBAL.md)) y los argumentos de `<\ … \>` ([`GLB-075`](GLOBAL.md)). La VM
ve el nombre inexistente porque su compilador resuelve los nombres al compilar; `zyjs` lo ve todo porque su
`checkSource` desciende.

### Qué hay que decidir

Nada del lenguaje: una llamada mal escrita es un error estático en cualquier otra posición. Lo que se pregunta
es el **cuándo**, porque corregirlo rechaza antes de ejecutar los programas que hoy pasan `check` con un error
dentro de una cast. Recomendado: con el paso de [`GLB-109`](GLOBAL.md), si se decide, porque el brazo nuevo de
`##'` va en el mismo `match` y copiar el de al lado sería la séptima aparición.

### Qué lo sujeta

`refusal/arity-inside-a-numeric-cast` y `refusal/undefined-inside-a-numeric-cast`, con `open_finding =
"GLB-112"`: los tres rechazan, y difieren en si `antes` llega a imprimirse.

Las dos celdas son lo único que provoca dos diagnósticos de ejecución del TW —*«'{}' is undefined — did you mean
'{}°' (hot definition)?»* y *«function expects {} arguments, got {}»*—, así que `reach` los quitó de su lista de
«sin provocar» (`--prune`, 2026-10-09). Al corregir esta ficha dejarán de provocarse: vuelven a esa lista a mano,
en el mismo commit, porque `--prune` sólo quita.

### Corrección

`type_check.rs`: el brazo de `Expr::NumericCast` infiere su operando antes de responder el tipo de la cast. Los
tres motores rechazan ahora antes de ejecutar: `antes` ya no se imprime.

Alcance, medido con `zymbol check` de antes y de después sobre los 3258 `.zy` del workspace: sólo cambian las dos
celdas de esta ficha. Ningún programa tenía un error escondido dentro de una cast.

Las celdas pierden la deuda, y se añaden `refusal/arity-inside-a-char-cast` y
`refusal/output-mark-inside-a-numeric-cast` (la marca `<~` ausente, la forma que encontró Chaturanga dentro de
`$#`). Las dos entradas de `reach` volvieron a su línea base a mano, en el mismo commit.

---

## GLB-113 — La ruta por texto de un código a un carácter: sus bordes dan `##_` y nombran el valor

**Estado:** **corregido 2026-10-09** — decidido por el autor el 2026-10-09: los dos bordes son `##Range`, con el
texto de `##'` y sin el valor
**Encontrado por:** al implementar [`GLB-109`](GLOBAL.md), buscando si ya había alguna ruta de `Int` a `Char`

```zymbol
n = 1114112
!? {
    c = 0d|"{n}"|
    >> c ¶
} :! ##Range {
    >> "range" ¶
} :! {
    >> "otro: " _err ¶
}
```

Un literal con prefijo de base lee también un **texto** de cifras en esa base: `0d|"65"|` es `A`, así que
`0d|"{n}"|` lleva un `Int` calculado a su carácter pasando por texto. Los tres motores coinciden; lo que no
coincide es con `##'`:

| programa | los tres motores | `##'` con el mismo código |
|---|---|---|
| `0d\|"{n}"\|`, `n = 1114112` | `##_`: `character code must be in range 0..0x10FFFF, got 1114112` | `##Range`, sin el valor |
| `0d\|"{n}"\|`, `n = 55296` (sustituto) | `##_`: `invalid Unicode character code: 55296` | `##Range`, sin el valor |
| `0d\|"{n}"\|`, `n = -1` | `##Parse`: `failed to parse '-1' as decimal number` | `##Range` |
| control: `0d\|"{n}"\|`, `n = 65` | `A` | `A` |

Dos cosas chocan con lo decidido: el kind (`##_` donde un código sin carácter es ahora `##Range`) y el valor en el
mensaje (los diagnósticos nombran tipos, no valores, GLB-033).

### Qué hay que decidir

- que los dos bordes sean `##Range` con el texto de `##'` (Recomendado): un código sin carácter es el mismo fallo
  por cualquier camino;
- dejarlo: la ruta por texto es la del literal, y su error habla del texto leído.

### Qué lo sujeta

Nada todavía, como GLB-109 antes de decidirse: los tres motores coinciden, así que una celda que sólo pregunte no
vería nada, y una que afirme un kind estaría eligiendo la respuesta. La celda se escribe con la decisión.

### Corrección

En los tres motores, un código leído por `0x|…|`, `0b|…|`, `0o|…|` o `0d|…|` que no es ningún carácter —más allá
de `0x10FFFF` o un sustituto— lanza un solo error, de la familia `##Range`:

```text
character out of range: 0x|…| cannot represent this code
```

Es la frase de `##'` con el operador que la lanza, y sin el código. En Rust, `char::from_u32` decide los dos bordes
de una vez (TW: `RuntimeError::kinded("Range", …)`; VM: `VmError::CodeOutOfRange`); en `zyjs`, un
`ZyRuntimeError` con `##Range` en lugar de dos `ZyError`. El negativo (`0d|"-1"|`) sigue siendo `##Parse`: `-1` no
es un número en esa base, y eso no cambia.

Lo sujeta `runtime-format-convert/code-with-no-character-through-text-is-range` (`expect = "ok"`, tres bordes
capturados por `:! ##Range`); las dos celdas que provocaban los textos viejos sin capturar
(`runtime-loops-ranges/character-code-must-be-in-range-0`, `runtime-format-convert/invalid-unicode-character-code`)
provocan ahora el nuevo, y su `what` lo dice. La GUIDE (tabla de kinds) y la REFERENCE (fuentes de `##Range`)
nombran esta ruta.

---

## GLB-114 — En una asignación, un operando yuxtapuesto que empieza por un operador prefijo: Rust lo rechaza, `zyjs` lo concatena

**Estado:** **corregido 2026-10-09** — decidido por el autor el 2026-10-09: los motores Rust aceptan los operadores
prefijos como operando yuxtapuesto, como `>>` y como `zyjs`
**Encontrado por:** al implementar [`GLB-109`](GLOBAL.md): el caso de corpus de `##'` escribía
`shifted = shifted ##'(##!ch + 3)`

```zymbol
n = 3.7
x = "a" ###n
>> x ¶
>> "a" ###n ¶
```

| operando tras `"a"` | `x = "a" …`, Rust | `x = "a" …`, `zyjs` | `>> "a" … ¶`, los tres |
|---|---|---|---|
| `###3.7`, `##.2`, `##!'A'`, `##'n` | `unexpected token: '###'` | `a4`, `a2`, `a65`, `aB` | igual que `zyjs` |
| `#\|"3"\|`, `0x\|255\|`, `#.1\|2.25\|` | `unexpected token: '#\|'` … | `a3`, `a0x00FF`, `a2.3` | igual que `zyjs` |
| `!#1` | `unexpected token: '!'` | `a#0` | `a#0` |
| control: `(1)`, `[1]` | `a1`, `a` | igual | igual |

La causa: el lado derecho de una asignación decide si sigue otro operando con `Parser::can_juxtapose`
(`zymbol-parser/src/variables.rs`), que sólo lista literales y nombres; `>>` usa otra regla, y `zyjs` una lista
(`implicitExprStart`) que incluye los operadores prefijos. El `(` queda fuera a propósito —es ambiguo con el
comparador de `$^`—; los prefijos no tienen esa ambigüedad. `##'` se comporta como sus hermanas.

### Qué hay que decidir

- que los motores Rust acepten los operadores prefijos como operando yuxtapuesto también en una asignación
  (Recomendado): `>>` ya lo hace en los tres, y `zyjs` ya lo hace en los dos sitios;
- que `zyjs` los rechace en una asignación, como Rust.

### Qué lo sujeta

`syntax-expressions/juxtaposed-cast-in-an-assignment`, con `open_finding = "GLB-114"`, y el control
`syntax-expressions/juxtaposed-cast-in-output`, en el que los tres coinciden.

### Corrección

Al medir antes de cambiar apareció que no era sólo la asignación: `Parser::can_juxtapose` decide también el
operando siguiente tras `<~` y entre los elementos de `$++`, y en las tres posiciones `zyjs` aceptaba los ocho
prefijos medidos (`###`, `##'`, `#|…|`, `0x|…|`, `0b|…|`, `#.N|…|`, `#!N|…|`, `#,|…|`, `#^|…|`, `!`) y Rust
ninguno. `can_juxtapose` lista ahora, además de literales y nombres, las cuatro casts, los formatos `#|`, `#.`,
`#!`, `#,`, `#^`, las conversiones de base `0x|`, `0b|`, `0o|`, `0d|` y `!`. Ninguno de ellos puede leerse de
otra manera tras una expresión completa en la misma línea. El `(` sigue fuera, por la ambigüedad con el
comparador de `$^`, y el `-` también: tras una expresión es una resta.

| forma | antes, Rust | ahora, los tres |
|---|---|---|
| `x = "a" ###3.7`, `<~ "a" ###3.7`, `s = "a"$++ "b" ###3.7` | `unexpected token: '###'` | `a4`, `a4`, `ab4` |
| lo mismo con `#\|"3"\|`, `0x\|255\|`, `0b\|5\|`, `#.1\|2.25\|`, `#!1\|2.25\|`, `#,\|1234\|`, `#^\|12345.0\|`, `!#1` | rechazado | concatena |
| control: `>> "a" ###3.7 ¶` | `a4` | `a4` |

`zymbol check` sobre los 3258 `.zy` del workspace, antes y después: ningún fichero cambia por esto — todo lo que
cambia se rechazaba antes. El formateador reimprime las formas nuevas igual (idempotente, misma salida). La GUIDE §
Concatenation lo dice, con un ejemplo que `guide_verify` comprueba.

Las celdas: `juxtaposed-cast-in-an-assignment` deja la deuda y afirma `a4` contra un oráculo, y dos vecinas
nuevas, `juxtaposed-prefix-operators-in-a-return` y `juxtaposed-prefix-operators-after-a-concatenation`.

---

## GLB-115 — Una edición cuyo operando escribe el mismo estado de módulo: el TW conserva esa escritura, la VM y `zyjs` la pierden

**Estado:** **corregido 2026-10-10** — decidido por el autor el 2026-10-10: de izquierda a derecha también en una
edición
**Encontrado por:** al medir [`ZYVM-003`](zyvm.md) (el coste de editar el estado de un módulo en la VM), cuyo
arreglo tiene que implementar una de las dos respuestas

```zymbol
// mod/orden.zy
# orden {
    #> { anexar, ver }
    datos = [1, 2, 3]

    meter() {
        datos$+ 99
        <~ 1
    }
    anexar() { datos$+ meter() }
    ver() { <~ datos }
}
```

```zymbol
<# ./mod/orden => O
O::anexar()
>> O::ver() ¶
```

| edición, con `meter()` que añade `99` a `datos` y devuelve `1` | `zytw` | `zyvm` | `zyjs` |
|---|---|---|---|
| `datos$+ meter()` | `[1, 2, 3, 99, 1]` | `[1, 2, 3, 1]` | `[1, 2, 3, 1]` |
| `datos[1]$~ meter()` | `[1, 2, 3, 99]` | `[1, 2, 3]` | `[1, 2, 3]` |
| `datos$-[meter()]` | `[2, 3, 99]` | `[2, 3]` | `[2, 3]` |

En la VM y en `zyjs` la escritura que hace el operando **se pierde en silencio**: la edición lee el receptor
antes de evaluar el operando, edita esa copia y la guarda encima del estado.

### Causa

- **TW:** el camino rápido de `execute_assignment` (`variables.rs`, «B3») evalúa primero el operando y después
  modifica la variable en su ranura (`get_variable_mut`), así que edita el estado tal como está en ese momento.
- **VM:** una edición es azúcar de `datos = datos$+ meter()`: `LoadGlobal` (el receptor, antes), el operando, la
  edición sobre esa copia, `StoreGlobal`. Es también por lo que copia la colección entera (ZYVM-003).
- **`zyjs`:** lo mismo; evalúa el receptor, luego el operando, y asigna el resultado.

Sólo puede pasar con el estado de un módulo: una función no escribe las variables de quien la llama (MEM-2) y
una lambda captura por valor, así que en una variable local el operando no tiene cómo tocar al receptor.

### Medido de nuevo, 2026-10-10 — el cuadro entero

La primera medición miró tres operadores y sacó una conclusión que no se sostiene: que el TW conserva la escritura
del operando. La conserva **sólo en los tres que tienen camino rápido** (`B3`):

| edición, sobre estado de módulo | `zytw` | `zyvm` | `zyjs` |
|---|---|---|---|
| `datos$+ meter()`, `datos[1]$~ meter()`, `datos$-[meter()]` | conserva el `99` | lo pierde | lo pierde |
| `datos$+[meter()] 7`, `datos$- meter()`, `datos$-- meter()`, `datos$-[meter()..2]`, `datos$++ meter()` | lo pierde | lo pierde | lo pierde |

Y sobre una variable local, donde el operando la escribe a través de `<~` (`d$+ meter(d<~)`):

| edición, sobre una variable local | `zytw` | `zyvm` | `zyjs` |
|---|---|---|---|
| `d$+ meter(d<~)`, `d[1]$~ meter(d<~)`, `d$-[meter(d<~)]` | conserva el `99` | conserva el `99` | lo pierde |
| `d$+[meter(d<~)] 7`, `d$- meter(d<~)` | lo pierde | conserva el `99` | lo pierde |
| escrito entero: `d = d$+ meter(d<~)` | conserva el `99` | conserva el `99` | lo pierde |

Tres motores, tres respuestas, y sólo `zyjs` es coherente consigo mismo. La regla que ya tiene el lenguaje para una
expresión cualquiera es la de izquierda a derecha —`x + inc(x<~)` es `6` en el TW y en `zyjs`; la VM da `16` y eso
es [`ZYVM-015`](zyvm.md)—, y bajo esa regla `d = d$+ meter(d<~)` lee `d` primero: el `99` lo pisa la asignación,
como el `+10` en `x = x + inc(x<~)`. Lo del TW es su optimización asomando, no un diseño: en él `e = d$+ meter(d<~)`
da `[1, 2, 3, 1]` y `d = d$+ meter(d<~)` da `[1, 2, 3, 99, 1]`, la misma expresión con dos valores según a quién se
asigne.

### Qué hay que decidir

El autor aprobó el 2026-10-10 la primera opción de abajo, recomendada entonces con el cuadro incompleto. Con el
cuadro entero la recomendación cambia, y se vuelve a preguntar:

- **de izquierda a derecha también aquí (Recomendado ahora):** `x <edición> args` es azúcar de `x = x <edición>
  args`, como dice `COLLECTIONS.md`, y el receptor se lee primero. Es lo que hacen 21 de las 24 combinaciones de
  motor y operador sobre estado de módulo, lo que hace `zyjs` siempre, y una sola regla para toda expresión. Cambian
  los tres caminos rápidos del TW y la lectura tardía de la VM (ZYVM-015). No impide editar en el sitio: el motor
  sólo necesita la copia cuando un operando puede escribir al receptor, y eso se ve en el programa.
- **la sentencia de edición es una excepción:** evalúa sus operandos y después modifica al receptor tal como esté.
  Entonces `d$+ f(d<~)` y `d = d$+ f(d<~)` dejan de ser lo mismo, y cambian los tres motores: el TW en cinco
  operadores, la VM sobre estado de módulo, `zyjs` en todos.

Ninguna premisa lo decide: `PREMISES.md` no habla del orden entre el receptor y el operando de una edición.

### Decisión y corrección (2026-10-10)

El autor aprobó la recomendada: **de izquierda a derecha**. El receptor se lee antes que sus operandos, y lo que
un operando le escriba lo pisa la asignación. `d$+ f(d<~)` y `d = d$+ f(d<~)` son lo mismo.

- **VM** — ya lo hacía sobre el estado de un módulo. Sobre una variable local leía tarde, y eso era
  [`ZYVM-015`](zyvm.md). Quedaba la raíz de `m[i>j]$~ v`, que se leía después de los pasos (*«same evaluation order
  as the tree-walker»*, decía el comentario): ahora, antes.
- **TW** — sus atajos de asignación evaluaban el operando y después trabajaban sobre la variable en su sitio.
  Ahora, cuando un operando **puede** escribir al receptor, el receptor se lee antes (una referencia, no una
  copia); si al volver del operando la variable ya no es lo que se leyó, la operación se aplica a lo leído y el
  resultado se asigna. Si nada lo tocó —casi siempre— se edita en el sitio, como antes. Un operando puede escribir
  al receptor de dos maneras y sólo de dos: una llamada que lo recibe como `<~`, que está escrita; o, si el
  receptor es estado de un módulo, cualquier cosa que ejecute código del programa.
- **`zyjs`** — no cambia: era el único coherente.

No eran sólo las tres ediciones. El mismo atajo existe para la aritmética y para la lectura por índice, y tenían
el mismo orden:

| programa, con una llamada que escribe lo que tiene a su izquierda | `zytw`, antes | los tres, ahora |
|---|---|---|
| `datos$+ meter()` · `datos[1]$~ meter()` · `datos$-[meter()]` | `[1, 2, 3, 99, 1]` · `[1, 2, 3, 99]` · `[2, 3, 99]` | `[1, 2, 3, 1]` · `[1, 2, 3]` · `[2, 3]` |
| `d$+ meter(d<~)` · `d[1]$~ meter(d<~)` · `d$-[meter(d<~)]` | lo mismo | lo mismo |
| `n = n + tocar()`, con `n = 5` y `tocar` que le suma 10 | `16` | `6` |
| `n = n * tocar()` | `15` | `5` |
| `x = x + inc(x<~)` | `16` | `6` |
| `datos[meter()]`, con `meter` que reemplaza `datos` | el primero de la **nueva** ([`ZYTW-014`](zytw.md)) | el primero de la leída |
| `m[(cambia())>1]$~ 5` — también la VM | edita lo que `cambia` escribió | `[[5, 2], [3, 4]]` |

Editar en el sitio no se pierde: el coste de las ediciones queda como estaba (matriz de [`ZYVM-013`](zyvm.md)).

### Qué lo sujeta

`runtime-modules-scripts/edit-whose-operand-writes-the-same-state`, ya sin deuda y con oráculo;
`module-state-read-before-a-later-operand-writes-it` (aritmética, lectura por índice, edición honda) y
`runtime-functions-hof/self-assignment-whose-operand-writes-the-receiver` (las mismas sobre una variable local,
por `<~`), las dos con oráculo. Con los motores de antes, las tres dan DIVERGE. Y
`runtime-modules-scripts/module-state-after-a-failed-edit`: una edición que falla deja el estado como estaba.

---

## GLB-116 — `a$-[i - 1]`: el parser de Rust no acepta aritmética en el índice de `$-[…]`, y `zyjs` sí

**Estado:** **corregido 2026-10-10** — decidido por el autor el 2026-10-10 (R2): el parser de Rust lee ahí una
expresión, como en los demás corchetes
**Encontrado por:** una sonda escrita al medir [`GLB-115`](GLOBAL.md)

```zymbol
a = [10, 20, 30, 40]
i = 3
b = a$-[i - 1]
>> b ¶
```

Los motores Rust: `expected ']', '..', or ':' after index`, con la ayuda *«remove syntax: $-[index],
$-[start..end], or $-[start:count]»*. `zyjs`: `[10, 30, 40]`.

| forma | Rust | `zyjs` |
|---|---|---|
| `a$-[i - 1]` | rechazado al parsear | `[10, 30, 40]` |
| `a$-[(i - 1)]` | `[10, 30, 40]` | igual |
| `a$-[i]` | `[10, 20, 40]` | igual |
| `a$+[i - 1] 5`, `a[i - 1]`, `a[i - 1]$~ 5`, `a$[i - 1..i]` | corren | igual |

Sólo el índice de `$-[…]` es más estrecho: el de `$+[…]`, el de lectura, el de `$~` y los límites de un corte
aceptan la misma expresión en los tres.

### Qué hay que decidir

- que el parser de Rust lea ahí una expresión, como en los demás corchetes (Recomendado): es el único que no lo
  hace, y con paréntesis ya lo acepta;
- que `zyjs` lo rechace.

### Qué lo sujeta

`runtime-collection-ops/remove-by-an-arithmetic-index`, con `open_finding = "GLB-116"`, y el control
`runtime-collection-ops/arithmetic-index-in-the-other-brackets` (`expect = "ok"`).

### Corrección

`$-[…]` leía su índice, sus dos extremos y su cuenta con una expresión postfija, sin aritmética. El corte
`$[…]` tenía su propio lector, `parse_slice_bound`, que sólo sabía sumar y restar — así que al medir salió la otra
mitad: `a$[i * 2..n]` también se rechazaba en Rust y corría en `zyjs`. Ahora hay **un** lector para los límites de
un corchete con rango, con `+ - * / % ^` y su precedencia sobre operandos postfijos, que se detiene ante `..` y
`:`; lo usan el corte y la eliminación. La gramática general no sirve ahí: en ella `..` liga más fuerte que la
aritmética, y `i - 1..i` sería `i - (1..i)`.

| forma | antes, Rust | `zyjs` | ahora, los tres |
|---|---|---|---|
| `a$-[i - 1]`, `a$-[i - 1:2]`, `a$-[..i - 1]` | rechazado | corre | corre |
| `a$-[i * 1]`, `a$-[2 ^ 1]`, `a$-[i / 3..i % 2 + 1]` | rechazado | corre | corre |
| `a$[i * 1..i + 1]`, `a$[2 ^ 2 - 2..2 ^ 2]`, `a$[i % 2:i - 1]` | rechazado | corre | corre |
| control: `a$[i - 1..i]`, `a$-[2..3]`, `a$[-2..-1]` | corre | corre | igual |

`zymbol check` sobre los 3281 `.zy` del workspace, antes y después: sólo cambia la celda de esta ficha. El
formateador reimprime las formas nuevas igual. La GUIDE lo dice, con un ejemplo comprobado.

Las celdas afirman ahora el resultado contra el corte de Python: `remove-by-an-arithmetic-index`, ya sin deuda, y
`slice-bounds-take-arithmetic`.

---

## GLB-117 — Un parámetro `<~` copia la colección en cada llamada: se copia a la entrada y se escribe de vuelta

**Estado:** **corregido 2026-10-10** — decidido por el autor el 2026-10-10: prestar, con S1, S2 y S3 como se
recomendaron
**Encontrado por:** la petición del autor, medida el 2026-10-10

```zymbol
poner(t<~, i, v) { t[i]$~ v }
t = []
@ i:1..16000 { t$+ 0 }
@ k:1..2000 { poner(t<~, (k % 16000) + 1, k) }
>> t[1] + t$# ¶
```

Instrucciones, 2000 llamadas sobre 16 000 elementos: **2 808 M en `zytw`** y 1 204 M en `zyvm`. Las mismas
escrituras en línea son 33 M en el TW. Los tres motores copian a la entrada y escriben de vuelta a la salida:
mientras dura la llamada, la variable del llamante y el parámetro son dos dueños del mismo dato, y la primera
edición dentro de la función copia la colección.

Si las ediciones ocurren todas dentro de **una** llamada, se paga una copia y nada más (33 M en el TW).

### Lo que cambiaría al prestar

Mover el valor al parámetro al llamar y devolverlo al volver quita la copia. Tres respuestas dependen de que hoy se
copie:

| programa | hoy, los tres | prestando |
|---|---|---|
| la función escribe en `a<~` y después falla; el llamante lo captura | el original, intacto: `[1, 2, 3]` | lo escrito antes del fallo queda: `[1, 2, 3, 99]` |
| `h(e<~, e<~)` con `a$+ 1` y `b$+ 2` | `[0, 2]` — lo de `a` se pierde en silencio | una variable no se puede prestar dos veces |
| el estado de un módulo pasado como `<~` a una función de ese módulo, que además lo lee | dentro, `datos` y el parámetro son dos copias (3 y 4 elementos) | o se copia en ese caso, o los dos son lo mismo |

### Qué hay que decidir

Las tres, en `scratchpad/decisiones/salida/LEEME.md` (S1, S2, S3), con sus programas.

### Decisión y corrección (2026-10-10)

El autor aprobó las tres recomendadas. La variable de quien llama **se presta** al parámetro: su valor pasa a él
al empezar la llamada y vuelve al terminar, salga como salga.

| | antes, los tres | ahora, los tres |
|---|---|---|
| **S1** — la función escribe en `a<~` y después falla; quien llama lo captura | `[1, 2, 3]` | `[1, 2, 3, 99]`: lo escrito está escrito |
| lo mismo a través de dos niveles, `externo(a<~) { interno(a<~) }` | `[1]` | `[1, 4, 5]` |
| **S2** — `h(e<~, e<~)` | `[0, 2]`, lo de `a` perdido en silencio | error antes de ejecutar: `'e' is given to 'h' as an output argument twice` |
| control de S2: `g(d<~, d)`, una vez de salida y otra por valor | `3 [1, 2, 3, 7]` | igual |
| **S3** — el estado de un módulo pasado como `<~` a una función de ese módulo | dentro, dos copias: `3 4` | igual: **se copia**, no se presta |
| S3, y la función falla | el estado, intacto | igual: la copia se suelta |

- **TW** — `lendable_arguments`: un argumento de salida que es una variable del marco que llama se saca de ella
  después de leer los demás argumentos, y vuelve tanto al retornar como al fallar. No se presta el estado de un
  módulo (S3), ni una constante, ni un nombre que el marco no tiene.
- **VM** — `Call` suelta el registro de quien llama después de copiar los argumentos; al deshacer marcos por un
  error, `raise_kind!` devuelve a cada marco lo que prestó antes de descartarlo. El estado de un módulo llega en
  un temporal y la ranura conserva el original, así que se copia solo.
- **`zyjs`** — devuelve el parámetro en **todas** las salidas (`giveBack`): antes sólo cuando el cuerpo llegaba al
  final, y por eso también se lo saltaba con un `$!!` y con un `<~` lanzado desde un `??` usado como valor. Presta
  en el mismo sentido y sigue copiando la colección en cada edición: eso es [`ZYJS-014`](zyjs.md).
- **Los dos analizadores** — el rechazo de S2, con las mismas palabras, en `check_out_marks` y `checkOutMarks`.

**El espejo.** Los dos motores de Rust guardaban una segunda copia de cada variable del script, para que una
función con nombre pudiera leerla. Era un segundo dueño de todo lo que el cuerpo del programa tenía, así que nada
prestado desde ahí podía ser nunca el único dueño. Desde MEM-2 una función alcanza una variable del fichero de una
sola manera que el analizador permite —llamando a una lambda que vive en ella—, así que el TW refleja sólo los
valores que se pueden llamar y la VM da ranura sólo a los nombres que el cuerpo de alguna función menciona.

Instrucciones, 2000 llamadas que escriben un elemento sobre 16 000:

| | antes | ahora |
|---|---:|---:|
| `zytw` | 2 808 M | 55 M |
| `zyvm` | 1 204 M | 19 M |

Y, por el espejo, una asignación en el nivel de arriba del programa (`z = i`, instrucciones por vuelta):
`zytw` 1 827 → 1 307; `zyvm` 641 → 569.

### Qué lo sujeta

`zyquality/cost` `growth/write-through-an-output-parameter`, ya sin deuda para `zytw` y `zyvm` (la de `zyjs` es
[`ZYJS-014`](zyjs.md)). `runtime-functions-hof/output-parameter-after-a-failed-call` (S1, con oráculo),
`output-parameter-same-variable-twice` (S2, `expect = "error"`), `output-parameter-also-passed-by-value` y
`output-parameter-handed-on` (los controles); `runtime-modules-scripts/module-state-read-while-passed-as-output`
y `module-state-passed-as-output-to-a-call-that-fails` (S3).

---

## GLB-118 — `a$++ x y` como sentencia copia la colección entera, en el TW y en la VM

**Estado:** **corregido 2026-10-10** — no cambia ninguna salida
**Encontrado por:** al cerrar [`ZYVM-003`](zyvm.md), midiendo qué ediciones seguían copiando
**Familia:** [`ZYVM-013`](zyvm.md), [`ZYVM-003`](zyvm.md), [`ZYJS-014`](zyjs.md) — una edición que construye una
colección nueva aunque su resultado vuelva a su receptor

```zymbol
correr(n) {
    t = []
    @ i:1..n { t$++ i i }
    <~ t$#
}
>> correr(16000) ¶
```

Instrucciones (`perf stat -e instructions:u`), N = 4000 → 16 000:

| añadir dos elementos, N veces | `zytw` | `zyvm` | crece ×4 |
|---|---:|---:|---:|
| `t$++ i i`, variable local | 1 468 M → **23 338 M** | 594 M → **9 382 M** | ×15,9 |
| `t$++ i i`, estado de un módulo | 1 468 M → **23 334 M** | 594 M → **9 386 M** | ×15,9 |
| control: `t$+ i`, dos veces | 31 M a 16 000 | 14 M a 16 000 | ×2,6 |

`$++` es la edición que añade varios elementos de una vez, y `COLLECTIONS.md` la cuenta en la familia: usada como
sentencia, modifica. En los dos motores de Rust construye una colección nueva cada vez.

### Causa

- **VM:** `ConcatBuild(dst, base, items)` hace `arr.as_ref().clone()` siempre.
- **TW:** `eval_concat_build` evalúa la base —un segundo dueño del `Rc`— y hace `Rc::make_mut(&mut arr).push(v)`,
  que copia en el primer elemento. No tiene camino rápido, como sí lo tienen `$+ v`, `[i]$~ v` y `$-[i]`.

Sobre una cadena (`s$++ "a" i`) el coste es otro asunto: una cadena se copia al crecer en los tres motores, con
cualquier operador.

### Alcance

Pequeño hoy: ninguna de las aplicaciones LDV usa `$++` como sentencia, y el corpus una vez. Es la forma natural de
acumular varios valores por vuelta, y cuesta el cuadrado.

### Arreglo propuesto

Lo mismo que para las otras tres ediciones: cuando el resultado vuelve a su propio receptor, añadir sobre él.

### Corrección (2026-10-10)

- **VM:** `ConcatBuild` cuyo destino es su propia base —lo que el compilador emite para la sentencia— añade sobre
  el array donde está. Sobre el estado de un módulo, con el mismo `DetachGlobal` de las otras ediciones.
- **TW:** un camino propio en la asignación, como el de `$+`: los elementos se evalúan una vez y se añaden a la
  variable en su sitio.

| añadir dos elementos, 16 000 veces | antes | ahora |
|---|---:|---:|
| `zytw`, variable local | 23 338 M | 56 M |
| `zytw`, estado de un módulo | 23 334 M | 61 M |
| `zyvm`, variable local | 9 382 M | 16 M |
| `zyvm`, estado de un módulo | 9 386 M | 23 M |

### Qué lo sujeta

`zyquality/cost` `growth/append-several-local`, ya sin deuda para `zytw` y `zyvm` y medido donde antes tardaba
minutos (200 000 y 600 000); la de `zyjs` sigue: [`ZYJS-014`](zyjs.md).

---

## GLB-119 — La variable de un bucle o un nombre desestructurado que se llama como el estado del módulo: el TW y `zyjs` escriben el estado, la VM usa un local

**Estado:** **corregido 2026-10-10** — decidido por el autor el 2026-10-10: escriben el estado, como una asignación
**Encontrado por:** la sonda de [`ZYVM-018`](zyvm.md)
**Familia:** [`ZYVM-018`](zyvm.md) — el parámetro, que no necesitaba decisión

```zymbol
// mod/vuelta.zy
# vuelta {
    #> { bucle, destr, ver, reiniciar }
    n = 100

    bucle() {
        s = 0
        @ n:1..3 {
            s = s + n
        }
        <~ s
    }
    destr() {
        [n, m] = [7, 8]
        n = n + 1
        <~ n + m
    }
    ver() { <~ n }
    reiniciar() { n = 100 }
}
```

| | `zytw`, `zyjs` | `zyvm` |
|---|---|---|
| `bucle()`, y después `ver()` | `6`, y el `n` del módulo queda en **`3`** | `6`, y el `n` del módulo sigue en `100` |
| `destr()`, y después `ver()` | **`16`**, `n` del módulo `8` | **`15`**, `n` del módulo `8` |
| `@ n:1..3 { n = n * 10 }`, y después `ver()` | `n` del módulo `30` | `n` del módulo `30` |

Dentro de una función de un módulo, `n = …` escribe el estado del módulo: es lo que significa el estado. La
pregunta es si las otras maneras de dar valor a un nombre hacen lo mismo:

- en el **TW** y en **`zyjs`** sí: la variable del bucle y el patrón de una desestructuración escriben el `n` del
  módulo, igual que una asignación;
- en la **VM** no: le dan a `n` un registro propio. Las lecturas posteriores salen de ese registro y las
  asignaciones posteriores van al estado, así que `destr()` suma un `n` que ya no es el que acaba de escribir
  (`15`).

La respuesta de la VM en `destr()` es un error se decida lo que se decida: lee de un sitio y escribe en otro.

### Qué hay que decidir

- que escriban el estado del módulo, como una asignación (lo que hacen el TW y `zyjs`): una sola regla —«dar
  valor a un nombre del módulo es escribir su estado»— y la VM se corrige;
- que la variable de un bucle sea siempre local a su bucle, y entonces tapa al estado del módulo mientras dura:
  cambian el TW y `zyjs`, y hace falta decir qué pasa con la desestructuración.

### Decisión y corrección (2026-10-10)

El autor aprobó la recomendada: **dar valor a un nombre del módulo es escribir su estado**, sea con `=`, con un
bucle o con una desestructuración. Una sola regla.

La recomendación decía que sólo cambiaba la VM. Al barrer todas las formas —once, no las dos de arriba— resultó
que `zyjs` también difería en una, y se corrigió con ella:

| dentro de una función del módulo, con `n`, `m` y `k` en su estado | `zytw` | `zyvm`, antes | `zyjs`, antes |
|---|---|---|---|
| `@ n:1..3 { s = s + n }` | `n` queda en 3 | `n` sigue en 100 | 3 |
| `@ n:1..3 { s = s + lee() }`, con `lee()` que devuelve `n` | `6` | **`300`** | **`300`** |
| `@ n:[10, 20] { … }` | `n` queda en 20 | sigue en 100 | 20 |
| `@ (k, n):d { … }` | `k` y `n` del módulo | no los toca | sí |
| `[n, m] = [7, 8]` · `n = n + 1` · `<~ n + m` | `16` | **`15`** | `16` |
| `(n, m) = (5, 6)` · `#(n: n, m: m) = …` · `[n, *m] = …` | escriben el estado | no lo tocan | sí |
| dos bucles anidados sobre `n` y `m` | los dos | ninguno | los dos |
| control: `n = 55` en un `:!` · `@ n:1..3 { n = n * 10 }` | igual en los tres | igual | igual |

- **VM** — un bucle o una desestructuración daban al nombre un registro propio, y desde ahí las lecturas salían
  del registro y las asignaciones iban a la ranura. Ahora un nombre que es estado del módulo **no recibe
  registro**: el valor pasa por un temporal a la ranura (`binding_target`), y toda lectura posterior lo carga de
  ahí. Un parámetro del mismo nombre sigue siendo de su función ([`ZYVM-018`](zyvm.md)).
- **`zyjs`** — la variable del bucle se ligaba en el ámbito de cada vuelta y se publicaba al terminar el bucle, así
  que una función del módulo llamada desde el cuerpo leía el valor de antes. Cuando el nombre es estado del
  módulo se escribe en él en cada vuelta.
- **TW** — no cambia.

### Qué lo sujeta

`runtime-modules-scripts/loop-variable-or-destructured-name-that-is-module-state`, ya sin deuda: las diez formas,
contra un oráculo en Python donde `global n` hace lo mismo. Con la VM y el `zyjs` de antes da DIVERGE.

---

## GLB-120 — `\ nombre` sobre el estado de un módulo: tres motores, tres respuestas, y ninguna la de MEM-8

**Estado:** **corregido 2026-10-11** — decidido por el autor ese día: termina para el **módulo**, leerlo es un error
de ejecución, y asignarlo lo devuelve al módulo
**Encontrado por:** la sonda que comparó el TW antes y después de [`ZYTW-010`](zytw.md), 2026-10-10. Archivado
primero como [`ZYJS-060`](zyjs.md)
**Familia:** MEM-8 (la destrucción explícita), [`GLB-008`](GLOBAL.md) (un `\` que no hacía nada en la VM),
[`GLB-119`](GLOBAL.md) (un nombre que es estado del módulo lo es de todas las formas)

```zymbol
# fin {
    #> { anida, destruye }
    nota = "inicio"

    _escribe() { nota = "interno" }
    anida() {
        nota = "externo"
        _escribe()
        <~ nota
    }
    destruye() {
        \ nota
        <~ 1
    }
}
```

```zymbol
<# ./mod/fin => F
>> F::anida() ¶
>> F::destruye() ¶
>> F::anida() ¶
```

| | salida |
|---|---|
| `zytw`, `zyvm` | `interno`, `1`, `interno` |
| `zyjs` | `interno`, `1`, **`externo`** |

### Qué pasa

En los dos Rust el módulo conserva su variable: la siguiente llamada la encuentra (lo que cada uno hace dentro
de la función que ejecuta el `\` no es lo mismo — ver la tabla de abajo). En `zyjs`, después de
`destruye()`, `anida` devuelve lo que ella misma escribió y no lo que escribió `_escribe`: las funciones del
módulo han dejado de compartir `nota`, sin que nada lo diga. Lo que se observa es compatible con que la variable
salga de la tabla del módulo y cada asignación posterior cree un local; el código de `zymbol.js` no se ha leído.

### Medido después, el mismo día: son tres respuestas, no dos

Cinco programas sobre el mismo módulo, que además de lo de arriba tiene `lee() { <~ nota }`,
`escribe(v) { nota = v  <~ nota }`, `destruye_y_lee() { \ nota  <~ nota }` y
`destruye_y_escribe() { \ nota  nota = "renacida"  <~ nota }`:

| después de… | se pide | `zytw` | `zyvm` | `zyjs` |
|---|---|---|---|---|
| `destruye()` | `lee()` | `inicio` | `inicio` | error: `use after destruction` |
| `destruye()` | `escribe("nueva")`, `lee()` | `nueva`, `nueva` | `nueva`, `nueva` | `nueva`, error: `'nota' is undefined` |
| `destruye()` | `comparten()` | `de la hermana` | `de la hermana` | `propia` |
| — | `destruye_y_lee()`, `lee()` | error, `inicio` | **`inicio`**, `inicio` | error, error |
| — | `destruye_y_escribe()`, `lee()` | `renacida`, `renacida` | `renacida`, `renacida` | `renacida`, error: `'nota' is undefined` |

- **`zytw`**: el nombre termina para la función que ejecuta el `\`; el módulo conserva la variable.
- **`zyvm`**: el `\` sobre el estado de un módulo **no hace nada**. Leer el nombre en la línea siguiente da el
  valor. Eso contradice a MEM-8 en cualquiera de las lecturas de abajo —*«using the name afterwards is an
  error»*— y es la forma que `GLB-008` ya encontró una vez para las variables del fichero.
- **`zyjs`**: la variable muere para el módulo entero, y una asignación posterior no la devuelve al módulo: crea
  un local en la función que asigna. El módulo ha perdido la variable para siempre.

Con una variable del fichero (`x = …  \ x  >> x`) los tres dan el mismo error. Ninguna de las nueve aplicaciones
escribe `\ nombre` en ninguna parte.

Por eso esta ficha, que nació como `ZYJS-060`, está aquí: es de los tres.

### Qué había que decidir

- **termina para el marco**, lo que hace el TW. El estado de un módulo no lo puede acortar una de sus
  funciones; `\` sobre él es, entonces, casi una orden vacía, y quizá debería avisarse.
- **termina para el módulo**, lo que hace `zyjs` a medias: la variable muere de verdad, y una lectura posterior
  desde cualquier función es `use after destruction` hasta que alguien la asigne — y esa asignación la devuelve
  al módulo, no crea un local. Hoy ningún motor hace esto entero.
- **no se puede**: `\\` sobre un nombre que es estado del módulo, dentro de una función, se rechaza al
  analizar. El estado de un módulo no es de ninguna de sus funciones, y la orden deja de tener dos lecturas.

### La lectura del autor, y lo que costaría (medido el 2026-10-11, sin implementar)

El autor, el 2026-10-11: una variable destruida se puede volver a construir con ese nombre —no es muy distinto de
asignarle `##_`—, y quien lee algo que una función puede destruir está obligado a manejar el error:
`mostrar() { !? { <~ c } :! { <~ "no hay c" } }`. Es la segunda opción de arriba, entera: **termina para el
módulo, y una asignación la devuelve al módulo.**

**No cambia la premisa.** MEM-8 dice *«`\ x` ends a name's life where it is written, and using the name
afterwards is an error»*, y `lifetime/destroy-then-reassign` ya sujeta que el nombre vuelve al asignarlo
(`GUIDE.md`: *«reassignment resurrects the name»*). Con una variable del fichero los tres motores ya hacen
exactamente eso. Lo que falta es que valga también cuando el nombre es estado de un módulo.

Un programa de 15 líneas contra esa lectura (destruir, leer con y sin `!?`, asignar, leer, que una hermana
escriba, destruir y leer en la misma función, destruir y asignar, destruir dos veces):

| | líneas que hoy contestan otra cosa | qué le falta |
|---|---:|---|
| `zytw` | 4 de 15 | el `\` sólo vale para el marco: otra función lee el valor viejo, y un segundo `\` no falla |
| `zyvm` | 5 de 15 | el `\` no hace nada: ni la propia función falla al leer |
| `zyjs` | se detiene en la 6.ª | destruye y falla al leer, pero la asignación siguiente crea un local y el módulo no recupera la variable |

Lo que **no** se rompe: de los 679 ficheros del corpus, 3 usan `\` y ninguno sobre el estado de un módulo; de
las celdas de ZyDDT, 7 lo usan y ninguna sobre el estado de un módulo salvo la de esta ficha; las nueve
aplicaciones y los ejemplos del playground no lo escriben; el curso lo usa una vez, sobre locales. Ningún golden
cambia.

Lo que cuesta al ejecutar: nada para un programa que no escribe `\`. La VM ya sólo comprueba al leer los nombres
que algún `\` del cuerpo nombra (`destroyable`, ZYVM-005), y el TW ya salta la comprobación cuando no hay nada
destruido.

Lo que cambia para quien programa: una función de un módulo puede dejar a sus hermanas sin una variable, y eso
se ve como un error de ejecución en la hermana que la lea — capturable con `!?`, de clase `##_`.

### Decisión (2026-10-11)

El autor: la **segunda**, entera. Y con la razón funcional: en un sistema dinámico, quien lee algo que una
función puede destruir maneja el error — `mostrar() { !? { <~ c } :! { <~ "no hay c" } }`.

La regla, en las frases que afirma el arnés:

1. `\ c`, con `c` estado del módulo, termina la variable para el **módulo**.
2. Leerla después, desde cualquier función del módulo y de cualquier forma, es `use after destruction`, de
   clase `##_`, capturable con `!?`.
3. Asignarla después, desde cualquier función del módulo, la devuelve al módulo.
4. Un segundo `\ c` sin asignación en medio es el mismo error.
5. Un `\` en una rama que no corre no destruye nada.
6. Un parámetro o un local del mismo nombre es de la función: su `\` no toca el módulo.
7. Una lambda destruye su copia, nunca el estado del módulo ([`ZYVM-021`](zyvm.md)).

### Corrección

Una sonda sobre un módulo con tres variables, contra esa regla. Con 30 pasos, antes de tocar nada, diferían 9 en
`zytw`, 11 en `zyvm` y 8 en `zyjs`; ampliada a 39 con los dos Rust ya corregidos, `zyjs` difería en 11.

- **`zytw`** (`crates/zymbol-interpreter`). La marca de destruido era del marco. Ahora es del módulo
  (`LoadedModule::dead_variables`) y viaja con su tabla: `\` quita el valor de la tabla y marca; leer consulta la
  marca, también dentro de una cadena interpolada; `set_variable`, cuando el nombre no está a la vista y lleva la
  marca, lo escribe en la tabla del módulo y no en un local.
- **`zyvm`** (`crates/zymbol-compiler`). La máquina ya lo sabía hacer con una variable del fichero
  (`DestroyGlobal`, la comprobación en `LoadGlobal`, el renacer en `StoreGlobal`); el compilador sólo emitía
  `DestroyGlobal` desde `<main>`. Ahora también cuando el nombre es estado del módulo y no tiene registro. Una
  línea de emisión: toda lectura y toda escritura del estado de un módulo pasaban ya por esas dos instrucciones.
- **`zyjs`** (`web/src/zymbol/zymbol.js`). `Env.set` no encontraba la variable destruida y la asignación acababa
  en un `def` local. Ahora, al llegar al ámbito del módulo, si el nombre lleva la marca lo escribe ahí y la
  quita. `isModuleState` cuenta también el nombre destruido, para que un bucle o una desestructuración lo
  devuelvan al módulo como lo hace una asignación ([`GLB-119`](GLOBAL.md)).

Después: 0 pasos distintos en los tres.

### Lo que no se hizo

Un aviso del analizador para quien lee sin `!?` un nombre que otra función del módulo destruye. Es un diagnóstico
nuevo, en dos analizadores, y con falsos avisos posibles; el autor lo dejó para decidir con la regla funcionando.

### Qué lo sujeta

`lifetime/destroy-module-state`: los 39 pasos, contra un oráculo en Python que modela el módulo con un diccionario
y un conjunto de nombres muertos. `lifetime/read-module-state-another-function-destroyed` y
`lifetime/destroy-module-state-twice-across-calls`, que afirman el error sin `!?`. En el corpus,
`modules_scope/destruir_estado.zy` con su módulo, para el consenso y el playground. MEM-8 no cambia de texto: su
«Held by» ya nombra `lifetime/*`.

---

## GLB-121 — `?` con una condición que no es Bool: tres motores, tres tablas de verdad, y un solo aviso

**Estado:** **corregido 2026-10-11** — decidido por el autor ese día: una condición es un Bool y nada más. Donde
el analizador conoce el tipo, el programa se rechaza antes de ejecutar; donde no, es un `##Type` en ejecución
**Encontrado por:** `interpreter/AGENTIC.md` § G10 (2026-09-11), que lo tenía medido con siete valores y marcado
`open`. Llegó hasta aquí sin ficha ni celda: `zyddt findings` decía «0 abiertos» con esto vivo
**Familia:** `DM-05` (cerrada el 2026-09-04 comprobando el aviso y no la rama), [`ZYVM-001`](zyvm.md),
[`GLB-091`](GLOBAL.md), [`GLB-080`](GLOBAL.md), [`GLB-024`](GLOBAL.md) — la regla «no hay truthiness», cerrada
ya cuatro veces en otras tantas superficies

```zymbol
x = [1, 2]
? x { >> "SI" ¶ } _ { >> "NO" ¶ }
```

### Qué se observaba

Medido el 2026-10-11 sobre `0a8d29e`, los tres con `rc 0` y los tres con el mismo aviso
(`if condition should be Bool, got …`):

| `x` | `zytw` | `zyvm` | `zyjs` |
|---|---|---|---|
| `5` | SI | SI | SI |
| `0` | NO | NO | NO |
| `[1,2]` | NO | **SI** | **SI** |
| `[]` | NO | **SI** | **SI** |
| `1.5` | NO | **SI** | **SI** |
| `0.0` | NO | **SI** | NO |
| `""` | NO | **SI** | NO |
| `"a"` | SI | SI | SI |
| `'c'` | NO | **SI** | **SI** |
| `(1,2)` | NO | **SI** | **SI** |
| `#()` | NO | **SI** | **SI** |
| `#(a: 1)` | NO | **SI** | **SI** |
| `##_` | NO | NO | NO |

Nueve de trece divergen. Cada motor tenía una tabla propia:

- **`zytw`** (`is_truthy`): verdadero un Int distinto de 0 y una String no vacía; falso todo lo demás.
- **`zyvm`** (`JumpIfNot` leyendo `is_truthy()`): verdadero todo menos 0 y Unit.
- **`zyjs`** (`truthy`): las reglas del anfitrión, con `[]` verdadero.

### Por qué no lo veía nada

- El **corpus** no escribe la forma: 0 de 1 292 programas del workspace (corpus, ejemplos, las nueve
  aplicaciones, el curso) provocaban el aviso el día de la decisión.
- La **matriz** no tenía eje: nadie había declarado «la condición de `?`» como dimensión.
- `DM-05` cubría *un Int como condición* y se cerró con «los tres avisan». Avisan, igual — y con un Int además
  coinciden en la rama. Es el movimiento 3 de `HOW_TO_CHANGE_ZYMBOL.md`, y el plan de la v0.0.10
  (`interpreter/IMPL_V0010.md` § E.4, primera redacción) **lo repitió el mismo día**: sondeó `x = 5`, vio a los
  tres de acuerdo y escribió que la divergencia ya no existía. El barrido de tipos lo deshizo una hora después.

### Qué se decidió

Tres opciones, con la tabla delante: error `##Type`; deuda declarada; definir una tabla de verdad. El autor
eligió la primera. No se definió ninguna veracidad, ni la de un motor ni una cuarta.

### Qué cambió

- **Analizador** (`type_check.rs`): el aviso pasa a error — `a condition must be a Bool, got <tipo>`, la misma
  frase para `?` y para `_?` (antes eran dos).
- **`zytw`** (`if_stmt.rs`): `is_truthy` desaparece; `Interpreter::condition` devuelve el Bool o un `##Type`.
- **`zyvm`**: instrucción nueva `JumpIfNotCond`, el salto de `?` y `_?`. `JumpIfNot` sigue siendo el de los bucles
  y `??`, cuyos registros ya son Bool. Sin despacho de más: sustituye al salto, no se le antepone.
- **`zyjs`**: `E_COND_TYPE` (antes el aviso `W_COND_TYPE`) en el analizador y `Interpreter.condition` en
  ejecución. El error se sitúa en la línea de la **sentencia**: en un `_?` es la de su `?`, y la primera
  corrida del eje encontró a zyjs dando la de la condición.

### Qué lo sujeta

`axes/condition.toml`: 13 tipos × 5 sitios (la condición de `?` y de `_?`, con el valor en una variable del
fichero y a través de un parámetro, y en el bloque de una lambda) = 65 celdas `expect = "error"`, más ocho a
mano: que un Bool sigue sirviendo, que el rechazo en ejecución es un `##Type` que un `!?` recoge, que ningún
bloque corre antes del rechazo y que un `_?` que no se alcanza no se pregunta. 73 de 73.

---

## GLB-122 — El patrón de diccionario sin marca, `(name: n) = d`, siguió corriendo cuando el literal se rechazó

**Estado:** **corregido 2026-10-11** — decidido por el autor ese día: se rechaza, como el literal
**Encontrado por:** la pasada de documentación de la v0.0.9 (`interpreter/IMPL_V009.md` § E.2, 2026-09-07).
Estuvo un mes escrito en un plan y sin ficha
**Familia:** [`GAP-ZYB-003`](../../ZyBank/HALLAZGOS.md) y `GAP-ZYB-004` (la marca `#(…)`),
`zyquality/reject/collections/06_dict_sin_marca.zy`

```zymbol
person = #(name: "A", age: 3)
(name: n, age: y) = person
>> n y ¶
```

Los tres motores imprimían `A3`, sin aviso. El literal `d = (a: 1)` se rechaza desde la v0.0.9 con la razón
escrita en su caso de `reject/`: *dos grafías de una cosa es lo que la marca vino a terminar*. El patrón, al
otro lado del `=`, era esa segunda grafía.

Medido antes de decidir: 0 usos en el corpus, los ejemplos, las nueve aplicaciones, el curso y los documentos.

### Qué cambió

- **Parser compartido** (`parse_tuple_destructure_pattern`): `a dictionary pattern is written` `#(…)`, con la
  ayuda que nombra la forma. Cubre la asignación y la cabecera de un bucle, que comparten el patrón.
- **`zyjs`**: el mismo rechazo en `parseTupleDestruct` y en `parseTupleDestructPattern`. En la cabecera de un
  bucle decía `Expected IDENT, got ':'`.

### Qué lo sujeta

`refusal/dictionary-pattern-without-the-mark`, `…-in-a-loop-head` y el control `…-with-the-mark`;
`zyquality/reject/patterns/05_dict_pattern_sin_marca.zy` lleva la forma con su razón.

### La cabecera del bucle: la regla reubica la forma, no la quita

`@ (k: a, v: b):filas` era, en los dos Rust, la única grafía del patrón de diccionario en la cabecera de un
bucle; `@ #(k: a, v: b):filas` no la aceptaba ningún motor, y zyjs no aceptaba ninguna de las dos. Rechazar la
primera sin admitir la segunda habría dejado la forma sin grafía. La gramática normativa
(`zymbol-lang.ebnf`, `loop_pattern`) ya listaba `dictionary_destructure`, que se escribe `#(`: describía un
parser que no existía. Se admite en los tres (`refusal/dictionary-pattern-with-the-mark-in-a-loop-head`).

### La forma vecina

La inversa —un patrón posicional con la marca del diccionario, `#(a, b) = (1, 2)`— salió al medir esta y es
[`GLB-123`](GLOBAL.md).

---

## GLB-123 — `#(a, b) = (1, 2)`: un patrón posicional bajo la marca del diccionario corre en Rust y zyjs lo rechaza

**Estado:** **corregido 2026-10-11** — decidido por el autor ese día: se rechaza
**Encontrado por:** la medición de [`GLB-122`](GLOBAL.md), al probar su control
**Familia:** [`GLB-122`](GLOBAL.md) — es la otra mitad de la misma regla: la marca y la forma coinciden

```zymbol
#(a, b) = (1, 2)
>> a b ¶
```

| | antes |
|---|---|
| `zytw`, `zyvm` | `12` |
| `zyjs` | `error: expected ':' after field name in named tuple destructure` |

Con un diccionario a la derecha —`#(a, b) = #(x: 1, y: 2)`— los dos Rust avisaban `tuple '( … )' pattern
requires a tuple, got ##(` y seguían. `#(` abría el patrón y el `:` que faltaba decidía que era posicional: una
segunda grafía de `(a, b)`. 0 usos en el corpus, los ejemplos, las aplicaciones y el curso.

### Qué cambió

Los tres dicen lo mismo, en la asignación y en la cabecera de un bucle: `a dictionary pattern takes` `key: name`
`pairs`, con la ayuda que nombra las dos formas. `#() = d`, que no nombra nada, cae en el mismo rechazo.

### Qué lo sujeta

`refusal/positional-pattern-under-the-dictionary-mark`, `…-in-a-loop-head` y `refusal/empty-dictionary-pattern`.

---

## GLB-124 — Un identificador como patrón de `??` no se comprobaba como lectura: `check` calla y cada motor responde lo suyo

**Estado:** **corregido 2026-10-11**, el día en que se encontró — sin decisión nueva: es MEM-2, y la regla de
que un nombre tiene que existir
**Encontrado por:** `zyquality/docs/llm_verify.py` en su primera corrida — por una sonda de `LLM.md` § 5 que
estaba **mal escrita** (leía una variable del fichero desde una función)
**Familia:** MEM-2; las «zonas ciegas» del analizador ([`ZYTW-001`](zytw.md), [`GLB-075`](GLOBAL.md),
[`GLB-112`](GLOBAL.md)) — séptima aparición de la misma forma: un brazo de la inferencia que no mira su operando

```zymbol
dias = [1, 2, 3]
nota(s) {
    <~ ?? s {
        dias => "wk"
        _ => "F"
    }
}
>> "antes" ¶
>> nota(2) ¶
```

| | antes |
|---|---|
| `zymbol check` | *No errors or warnings* |
| `zytw` | `antes`, y `Runtime error: undefined variable 'dias' in match pattern` |
| `zyvm` | `error: undefined variable 'dias'` — al compilar, sin imprimir nada |
| `zyjs` | `antes`, `wk` — **lee la variable del fichero**, que MEM-2 dice que no ve |

Con un nombre que no existe en ninguna parte (`nadie => …` en el fichero) pasaba lo mismo: `check` callaba, el TW
fallaba al ejecutar el `??`, la VM al compilar, y zyjs decía `'nadie' is undefined — did you mean 'nadie°'`.

### Por qué

`check_pattern_type` (`type_check.rs`) tenía para `Pattern::Ident` un brazo vacío, con el comentario
*«Identifier patterns are resolved at runtime — accept any scrutinee type»*. Aceptar cualquier tipo de sujeto es
correcto; no mirar el nombre no lo era. La pasada de variables sin usar sí lo marcaba usado
(`variable_analysis.rs`), así que tampoco avisaba de nada. En zyjs, `checkMatchPattern` hacía `lookup` —marcar
usado— y no la comprobación de alcance.

### Qué cambió

- **Analizador**: el brazo infiere el identificador como cualquier lectura. Sale `'dias' is read from outside
  this function` o `undefined variable 'nadie'`, antes de ejecutar, igual en `check` y en los dos motores.
- **`zyjs`**: `checkMatchPattern` pasa cada nombre por `checkExpr`, en el patrón, dentro de un patrón de lista y
  en las alternativas de `||`; el de lista no llevaba línea y ahora lleva la del brazo.

Ningún programa del corpus, de las aplicaciones ni de los ejemplos lo escribía: los 332 de `test_check` siguen
de acuerdo.

### Qué lo sujeta

Cuatro celdas en `axes/refusal.toml`: `match-identifier-pattern-reads-the-file-from-a-function`,
`match-list-pattern-reads-the-file-from-a-function`, `match-identifier-pattern-that-is-nothing` y el control
`match-identifier-pattern-through-a-parameter`. Las tres primeras declaran `premise = "MEM-2"`; la sección
*Held by* de MEM-2 en `PREMISES.md` no las nombra, y añadirlas es del autor.

---

## GLB-125 — Un identificador de patrón que nombra una función o un módulo: `check` calla y los tres motores difieren

**Estado:** **corregido 2026-10-11** — decidido por el autor ese día, un caso cada vez: una función es un valor
y el patrón la compara por identidad; un módulo no es un valor y se rechaza antes de ejecutar. Estuvo abierta
unas horas, como deuda declarada con dos celdas `open_finding`
**Encontrado por:** `zyq suite` (suite `reach`), al corregir [`GLB-124`](GLOBAL.md): el mensaje del tree-walker
`undefined variable '{}' in match pattern` dejó de provocarlo nada, y al buscar qué lo provoca todavía salió esto
**Familia:** [`GLB-124`](GLOBAL.md); la identidad de funciones bajo `==` (v0.0.9)

```zymbol
f(x) { <~ x }
r = ?? 5 {
    f => "fn"
    _ => "otro"
}
>> r ¶
```

| | |
|---|---|
| `zymbol check` | *No errors or warnings* |
| `zytw` | `Runtime error: undefined variable 'f' in match pattern` |
| `zyvm` | `error: undefined variable 'f'` — al compilar |
| `zyjs` | `otro` — compara el 5 con la función, y no son iguales |

Con un alias de módulo (`<# std/math => M` y `M => …`) pasa lo mismo, más el aviso `import 'M' is never used`.

### Por qué no se corrigió con GLB-124

Porque no es el mismo caso. Allí el nombre era una variable que la función no puede ver, y MEM-2 ya lo decide.
Aquí el nombre **existe y está a la vista**: lo que falta decidir es qué significa. Hay dos lecturas, y las dos
tienen dónde apoyarse:

- **Es una comparación válida.** `==` sobre funciones es identidad desde la v0.0.9, así que `?? g { f => … }`
  pregunta «¿es `g` la función `f`?». Es lo que hace `zyjs`. Cambiarían los dos Rust.
- **No es un valor que un patrón compare.** Un patrón de identificador lee una *variable*; una función o un
  módulo no lo son. Sería un error estático en los tres. Cambiarían el analizador y `zyjs`.

Para un alias de módulo sólo cabe la segunda: un módulo no es un valor (GUIDE § 2, *Non-value types*).

### Lo que se midió antes de decidir, y cambió la pregunta

El mismo patrón, con el nombre en una **variable**, ya funcionaba en los tres y comparaba por identidad:

```zymbol
lam = x -> x
k = lam
>> (?? k { lam => "es lam" _ => "otro" }) ¶     // es lam, en los tres
es(v, w) { <~ ?? v { w => "igual" _ => "distinta" } }
>> es(f, f) " " es(f, g) ¶                      // igual distinta, en los tres
```

Así que la primera lectura no era una regla nueva sino un hueco de búsqueda: los dos Rust buscaban el nombre
entre las variables y no entre las funciones. Rechazar `f =>` habría prohibido una comparación que `h = f`
seguido de `h =>` hace legal.

### Qué se decidió y qué cambió

**La función: es una comparación.** `zytw` (`match_stmt.rs`) busca el nombre entre las funciones cuando no es una
variable; `zyvm` (`compile_ident_pattern_test`) lo compila como compila el identificador en una expresión. `zyjs`
ya lo hacía.

**El módulo: no es un valor, en ningún sitio.** Al medir el patrón salió que el hueco era más ancho: `x = M`,
`M == M` y `f(M)` pasaban `check` igual, y cada motor respondía lo suyo (el TW `'M' is undefined — did you mean
'M°'`, la VM `undefined variable 'M'`, zyjs seguía). El brazo de `infer_expr` para un alias devolvía `Any` «porque
es válido como objeto de un acceso a miembro». Ahora un alias suelto es `'M' is a module, not a value`, con la
ayuda que nombra `M::name(…)` y `M.NAME`; el objeto de un acceso a miembro no pasa por ahí. En `zyjs`,
`E_MODULE_VALUE`, y `FieldAccess` y la llamada cualificada marcan el alias usado sin leerlo como valor.

Barrido antes de dar el cambio por bueno: 0 de 1 292 programas del workspace reciben el error nuevo, y los 332
ejemplos del playground siguen de acuerdo con Rust.

### Qué lo sujeta

`refusal/match-identifier-pattern-names-a-function` (ahora `expect = "ok"`),
`…-holds-a-function`, `…-names-a-module`, `refusal/module-alias-assigned`, `…-compared`, `…-as-an-argument` y el
control `refusal/module-alias-reached-through-its-members`.

## GLB-126 — `zyq` no compila con el OCaml del runner de CI: `In_channel` es de 4.14, y el Gate de GitHub lleva 100 ejecuciones en rojo

**Estado:** **corregido 2026-10-11** — `Toml.read_channel` sustituye a `In_channel.input_all`, y `zyq` compila y
pasa `selftest` con OCaml 4.13.1, el del runner (`zyquality` `a5bac7e`). Lo que **no** se ha visto todavía es un
Gate verde en GitHub: eso sólo lo dice el primer push, y lo que aparezca detrás es otro hallazgo
**Encontrado por:** el plan de lanzamiento de la v0.0.10 (paso 2.4), al comprobar qué dispararía el push:
`gh run list` dio 100 ejecuciones del Gate en `v0.0.10`, ninguna verde, y el log del job fallido el error
**Familia:** ninguna — no es de un motor sino de la herramienta que los pregunta

| | |
|---|---|
| último Gate verde, en cualquier rama | 2026-09-10 (`main` y `v0.0.9`, el día de la release anterior) |
| ejecuciones en `v0.0.10` | 100 miradas, 100 rojas |
| la más antigua de esas 100 (22 sep.) | `zyq` se construía y falló el paso `zyq suite`: ZyDDT `RED — a regression`, con `DIVERGE` en `runtime-modules-scripts/subscript-with-warnings-that-fails`. No se investigó más allá del log; esa celda está hoy de acuerdo |
| desde `6b878cd` (2 oct., `zyquality`) | `make` no termina, y sin `zyq` el paso siguiente sale con 127 |

```text
File "src/main.ml", line 747, characters 19-39:
747 |      let listing = In_channel.input_all ic in
                         ^^^^^^^^^^^^^^^^^^^^
Error: Unbound module In_channel
make: *** [Makefile:21: src/main.cmx] Error 2
…
./zyq: No such file or directory
```

El otro job del workflow, «Rust — tests, formatting, build», está en verde en las dos ejecuciones que se
abrieron: la más reciente y la más antigua de las cien.

### Por qué la puerta local no lo dice

Porque no puede: el workspace compila con OCaml 5.3.0. `In_channel` entró en la biblioteca estándar en 4.14, y el
runner (`ubuntu-22.04`) instala `ocaml-nox` 4.13.1 con `apt` (`interpreter/.github/workflows/gate.yml`, paso
«OCaml for zyq»). El uso llegó con la comprobación de higiene de `audit` — leer `git ls-files -z` de un proceso —
y es el único de todo `zyq`.

La consecuencia es la que importa: **la puerta de GitHub no ejecutó la capa de calidad desde el 2 de octubre**. Un
rojo que cambia de causa sigue siendo un rojo, y el segundo no se distingue del primero sin abrir el log.

### Qué se hizo

`Toml.read_channel`, hermano de `Toml.read_file` para un canal que no es un fichero: un `Buffer` y `input`,
porque `in_channel_length` no significa nada sobre un pipe.

Reproducido antes y después con el compilador del runner — `debian:12` bajo `podman`, `ocamlopt` 4.13.1, la misma
versión que instala `ubuntu-22.04`:

| | `make` | `zyq selftest` |
|---|---|---|
| antes | `Unbound module In_channel`, rc 2 | — |
| después | rc 0 | 56 comprobaciones, todas pasan |

Los otros nueve módulos compilaban ya en 4.13.1, y `main.ml` no escondía un segundo uso detrás del primero. Local,
con 5.3.0, la puerta entera después del cambio: `all gates pass`, con las mismas cifras que antes de él.

Decidido el mismo día por el autor, y aparte: OCaml no es ya un motor válido en Zymbol. El oráculo `ml` de
`zyquality/engines.toml` se retiró (`72f0ca0`) — no lo usaba nada: ningún programa `.ml` de oráculo en el
workspace, ninguna celda ni caso que nombrara el id. `zyq` sigue escrito en OCaml: es una herramienta, no un motor.

### Qué lo sujeta

El paso `Build zyq` del Gate, en `ubuntu-22.04`: falló con el fuente anterior —cien veces— y es lo que fallará con
el próximo uso de una biblioteca posterior a 4.13. No hay celda, porque no es una pregunta que se le haga a un
motor. Sin CI se reproduce así:

```bash
podman run --rm -v "$PWD/zyquality:/src:ro" debian:12 bash -c '
  apt-get update -qq && apt-get install -y -qq --no-install-recommends ocaml-nox make
  mkdir -p /tmp/zq/src && cp /src/Makefile /tmp/zq && cp /src/src/*.ml /tmp/zq/src
  cd /tmp/zq && make && ./zyq selftest'
```

Sólo las fuentes: los `.cmi` que deja el compilador del host son de otra versión y hacen fallar `make` antes, por
una causa que no es ésta.

### Lo que no se cierra aquí

- Que el Gate de GitHub **pase entero**. `zyq` no corría allí desde el 2 de octubre; lo que haya detrás de
  `Build zyq` no se conoce hasta que corra.
- La precondición de `agents/release_merge.md`, *CI green on the branch*, que no se ha cumplido en `v0.0.10`
  ninguna vez.
- `engine.ml` conserva el campo `build` y la sustitución `{exe}`, que sólo usaba el oráculo `ml`. Se dejan: un
  motor que necesite compilarse sigue siendo una entrada legítima, y quitarlos es otra decisión.

## GLB-127 — `>> +a`: el `+` unario al principio de un elemento de `>>` lo rechazan `zytw` y `zyvm`, y `zyjs` lo acepta

**Estado:** **corregido 2026-10-21** — sin decisión que tomar: la forma la decidió GLB-019 (2026-09-15, *el `+` unario es
forma del lenguaje*). `parse_output_item_term` acepta `Plus` junto a `Not | Minus`; zyjs no cambia. Verificado en los tres
motores con el valor y el código de salida: `>> +a`, `>> 0 + +a`, `>> 2 * +a`, `>> +a ^ 2`, `>> ++a` (rechazo igual en los
tres), `>> +-a`, y `+` sobre String, `""`, array, `[]` y Bool (mismo aviso, mismo error de ejecución, salida 1 en los
tres). El barrido destapó [`GLB-144`](GLOBAL.md), que este arreglo agravaba, y [`GLB-145`](GLOBAL.md)
**Encontrado por:** el plan de lanzamiento de la v0.0.10, paso 3.5: al ejecutar todos los bloques de `GUIDE.md`, no sólo
los anotados, `>> +a ¶ // 10` no pasaba `zymbol check`
**Familia:** [`GLB-019`](GLOBAL.md) — la celda que lo decidió usa `(+v)` y `x = (+v)`, que sí pasan, y no cubría esta posición

```zymbol
a = 10
>> +a ¶
```

| | `b = +a` | `>> +a ¶` | `>> 0 + +a ¶` |
|---|---|---|---|
| `zytw` | `10` | `expected expression, found '+'` | `expected expression, found '+'` |
| `zyvm` | `10` | `expected expression, found '+'` | `expected expression, found '+'` |
| `zyjs` | `10` | `10` | `10` |

### Por qué

`parse_output_item_term` (`zymbol-parser/src/expressions.rs`) trata como unario inicial sólo `Not` y `Minus`
(`>> -a` y `>> !f` funcionan); el resto cae en `parse_primary_expr`, que no acepta `+`. El comentario de DI-03, que
puso ahí el `-`, lista exactamente esas dos. El `+` unario llegó a `parse_unary` el 2026-09-15 y no a este camino.

### Qué lo sujeta

`runtime-operators/unary-plus-starts-an-output-item` (sin `open_finding` desde el 2026-10-21, con oráculo) y
`runtime-operators/unary-plus-after-an-operator-in-output`, para la otra posición donde el término empieza: tras `+`,
`*` y antes de `^`. `+"a"` da ya el error de tipo documentado en vez de uno de sintaxis.

## GLB-128 — El Gate de GitHub da dos «sin veredicto» que son del entorno: un repositorio privado y un runner más rápido que la máquina donde se calibró

**Estado:** **corregido 2026-10-12** — el Gate de GitHub sobre `main` (`22bc0f2`, intento 3, 18:49Z) da `all gates pass`
con `zyquality` y `ZyDDT` en su `main` arreglado. **Lo que esa ejecución probó y lo que no:** `pins` se vio allí
(`SKIPPED DM-02_array_equality.zy`, salida 0). El camino de `cost` no se ejerció en ella — ese runner dio todas las bases
sobre el suelo — y sí en la siguiente, doce minutos después (`2a69199`, 19:01Z), que tocó un runner rápido: cinco filas
con bases de 28–39 ms salieron `SKIPPED` (`zyvm` ×4, `zytw` ×1), sus razones contadas pasaron, y el veredicto fue
`GREEN — … 5 timed ratio(s) under the floor, answered by the counted ones` y `all gates pass`. Las dos mitades están
vistas en CI. Eran dos «sin veredicto» (salida 2) en la ejecución real de CI del 2026-10-12, sobre `v0.0.10`
(`349c0db`), sin regresión detrás: todo lo que corrió allí da las cifras de la puerta local. **Decidido el 2026-10-12 por
el autor** (ver la tabla): `pins` da por «saltado» un `DM-` cuyo repo no está clonado, y en `cost` el contado exacto basta
cuando el cronometrado no llega al suelo. Arreglo en `main` de `zyquality` y `ZyDDT` — el autor lo pidió allí ese mismo
día: son pruebas y no lenguaje, y `main` no debía quedarse con la marca roja de la v0.0.10; el intérprete no cambia —,
probado en local con el suelo forzado
**Encontrado por:** el plan de lanzamiento de la v0.0.10, paso 2.4, al ver el Gate de GitHub por primera vez corriendo la
capa de calidad entera (GLB-126 la había desbloqueado)
**Familia:** [`GLB-126`](GLOBAL.md) — el Gate que no corría — y [`ZYVM-022`](zyvm.md) en lo que toca a `cost`

| | qué dice CI | por qué | qué se decidió (2026-10-12) |
|---|---|---|---|
| `zyddt` · `pins` | `UNVERIFIED DM-02_array_equality.zy — DM-02 is a Divergente_ES id, and that repository is not cloned beside this one` → exit 2 | `Divergente_ES` es `zymbol-lang/divergente`, **privado**: un workflow público no lo clona sin un secreto | **«saltado»**: `pins` nombra el pin como `SKIPPED` con su razón, lo cuenta en el resumen y no empeora la salida; se verifica de verdad en la corrida local, donde `Divergente_ES` está clonado. Descartados: hacerlo público, darle a CI un token de sólo lectura |
| `cost` · 6 casos cronometrados | `NO VERDICT zyvm base run 39ms < 40ms floor — this ratio would measure process startup` → exit 2 | el runner es 2,1–2,4× más rápido que la máquina donde se calibró: bases de 29–41 ms allí, de 54–120 aquí | **el contado exacto basta** donde el motor cuenta (`zytw`, `zyvm`): la fila cronometrada bajo el suelo sale `SKIPPED`, con su razón, y el veredicto es el de las razones contadas (que, si fallan, ponen la puerta en rojo). `zyjs`, `count_off` y `time-ratio` siguen en «sin veredicto». Descartados: subir `n` (queda calibrado a un runner), bajar `min_base_ms` (movimiento 6 de `HOW_TO_CHANGE_ZYMBOL.md`) |

Los seis casos: `growth/append-local` y `growth/append-several-local` (`zyvm`), `growth/module-call-that-reads-one-cell`
(`zytw`, `zyvm`), `growth/sort-with-comparator` (`zytw`, `zyvm`). Las aserciones **contadas** de esos mismos casos pasan en
CI con las razones exactas (pasos ×4,00, `copied` 0); sólo `zyjs`, que no cuenta, depende del reloj, y pasa.

### Qué NO es

Ninguna de las dos es una regresión del lenguaje ni de un motor, y por eso no hay celda que las sujete: son preguntas que
el gate hace sobre su propio entorno. La señal es el propio Gate de GitHub, en rojo por «sin veredicto» y no por «falla».
Es el comportamiento correcto de un gate que no debe leer «nada corrió» como «nada falló», y por eso mismo bloquea la
precondición *CI green* de `agents/release_merge.md`, que no se cumple en `v0.0.10`.

### Qué se midió en la ejecución que lo reveló

`consensus` 677 de acuerdo, 0 divergen; `expect` 647 + 30; `reject` 55; `guide` 130; `llm` 88; `lsp` 14, 0 fuera de la
línea base; `project` las 9 aplicaciones; `fmtcheck` 9 cuerpos; `bench` 16; `web` 15 suites; 29 premisas.

### Qué se hizo, y lo que CI deja de mirar

- `zyquality/cost/run.py`: una fila cronometrada que el suelo rechaza, en un caso de crecimiento donde el motor también se
  cuenta, se difiere a las razones contadas. Sale `SKIPPED` con su razón y con la frase de si esas razones la responden o
  fallan; el `GREEN` final dice cuántas lecturas se apartaron. Sin contador (`zyjs`), con `count_off` o en un `time-ratio`
  nada cambia. Probado aparte con el suelo a 100 s: contado que pasa → verde con la nota; contado que falla → rojo, y la
  línea dice que ellas son el veredicto; contado que no se puede tomar → «sin veredicto» por duplicado. Con el
  `cost.toml` real, en la máquina donde se calibró, no aparece ningún `SKIPPED`: nada cambia donde el reloj llega.
- `ZyDDT/bin/zyddt`: `cmd_pins` imprime `SKIPPED` en vez de `UNVERIFIED` y no empeora la salida. Un pin sin fichar que no
  es `DM-`, o un `DM-` sin fichar con `Divergente_ES` presente, sigue en rojo (`UNFILED`).

**Lo que CI deja de mirar, dicho aquí y no en un resumen:** (1) que el id `DM-02` exista en `Divergente_ES` — sólo lo
verifica la corrida local antes de un merge, donde ese repo está clonado; (2) la lectura del reloj de esas seis filas en
`zytw`/`zyvm` — en CI manda el contado, que es exacto pero no ve lo que sólo el reloj vería (un coste por paso que no
cambie el recuento). `zyjs` sigue en el reloj y pasa.

### Y el Gate de `main` de la v0.0.10: otra causa, y no es de esta ficha

El Gate que corrió sobre `main` (`22bc0f2`, 11:51Z) dio además `expect` y `consensus` en rojo. No son estas dos: clonó los
hermanos de `main`, que seguían en v0.0.9 — se fusionaron entre las 14:30 y las 14:37Z —, y vio 666 `.zy`, 41 rechazos y
selftest de 51 donde la rama veía 683, 55 y 56. El árbol del intérprete en `main` es idéntico al de la rama, cuyo Gate
(hermanos en `v0.0.10`) pasó todo salvo estas dos preguntas. El Gate clona los hermanos **al correr**, así que evalúa
`main` contra el `main` de cada uno en ese instante: fusionar los hermanos primero y el intérprete el último evita ese
rojo; si no, hay que relanzar el Gate de `main` al terminar.

**Medido al relanzarlo** (16:07Z, `22bc0f2`, hermanos ya fusionados): 56 / 683 / 55 como en la rama; `selftest`, `audit`,
`reject`, `expect` y `consensus` pasan y sólo `suites` falla — por `pins`. El «sin veredicto» de `cost` **no apareció**: ese
runner dio bases de 59–225 ms en las mismas seis filas donde el de las 11:51Z dio 28–40 ms. El suelo de `cost` no depende
sólo de la máquina de calibración: **varía entre ejecuciones del mismo workflow** en el mismo tipo de runner, así que subir
`n` habría seguido a merced de cuál tocara.

---

## GLB-129 — `$[i:n]`, el corte por cuenta: los tres motores no coincidían en ninguno de sus errores

**Estado:** **corregido 2026-10-16** — decidido por el autor ese día: la referencia es la VM, que escribe la forma como
la escribió el lector y nombra la cuenta, como [`GLB-047`](GLOBAL.md) ya había hecho con `$-[i:n]`
**Encontrado por:** una matriz de la forma de cuenta en los tres motores, al preparar PERF-05 a
(`interpreter/ROADMAP_V0011_ES.md`); empezó por [`ZYVM-026`](zyvm.md), en la misma instrucción
**Familia:** [`GLB-046`](GLOBAL.md) y [`GLB-047`](GLOBAL.md), que dejaron estricta y bien escrita la forma que
**quita**, `$-[i:n]`, y no alcanzaron la que **corta**. Clase 2 de este fichero: no hay un motor que se salga

```zymbol
t = "ñandú"
!? { >> t$[4:9] ¶ } :! ##Index { >> "Index: " _err ¶ } :! { >> "otro: " _err ¶ }
!? { >> t$[2:-1] ¶ } :! ##Index { >> "Index: " _err ¶ } :! { >> "otro: " _err ¶ }
!? { >> t$[2:2.0] ¶ } :! ##Type { >> "Type: " _err ¶ }
```

| | `t$[4:9]` | `t$[2:-1]` | `t$[2:2.0]` |
|---|---|---|---|
| `zytw` | `##Index`, «`[4..9]`» | **`##_`**, «slice start (2) cannot be greater than end (-1)» | «slice **end** must be an integer» |
| `zyvm` | `##Index`, «`[4:9]`» | `##Index`, «slice count must be non-negative, got -1» | «slice **count** must be an integer» |
| `zyjs` | `dú`, recortado | vacío | `an`: leyó el `2.0` como 2 |

Lo mismo sobre un arreglo, y con el corte escrito a través de un parámetro. La familia no es un detalle del texto:
`:! ##Index` capturaba la cuenta negativa en la VM y la dejaba pasar en el tree-walker.

### Por qué no se veía

Ningún fichero del corpus probaba un error de la forma de cuenta. Los que la usan la usan bien.

### Corrección (2026-10-16)

- **`zytw`** (`collection_ops.rs`, `eval_collection_slice`): una cuenta negativa se rechaza antes de los límites, como
  `count_span` de la VM, con `##Index`; el mensaje de fuera de rango escribe `[i:n]`, y el de tipo dice `count`.
- **`zyjs`** (`zymbol.js`, `$[i:n]`): estricto, como `$-[i:n]` desde GLB-046 — comprueba que los dos sean enteros,
  rechaza la cuenta negativa y lo que se sale del texto, y deja de recortar.
- **`zyvm`**: sin cambios. Era la referencia.

### Qué lo sujeta

`zyquality/corpus/errors/runtime/slice_count_errors.zy`: lo que la forma acepta, lo que se sale por cada lado, la
cuenta negativa y los tipos, sobre texto y arreglo, directo y a través de un parámetro, con la familia capturada por
`:!`. Y `slice_count_not_integer.zy`, al lado, sin capturar: la suite `reach` sólo cuenta un diagnóstico como
provocado cuando sale como `Runtime error:`.

Al hacerlo salió un resto de la etapa 1 de la v0.0.11 en `reach.py`: ejecutaba cada programa con `run` y con
`run --vm`, y desde que la VM es el motor por defecto los dos eran la VM. Ningún diagnóstico de ejecución del
tree-walker podía verse provocado allí desde el 2026-10-13. Ahora nombra los dos motores.

---

## GLB-130 — `s$[a..b]` copia el texto entero para cortar un trozo: en la VM y en el tree-walker

**Estado:** **corregido 2026-10-16** — no cambia ninguna salida. Reproducido ese día sobre `v0.0.11` y archivado
con `growth/slice-a-text` de `zyquality/cost` como deuda antes del arreglo. Es PERF-05 a de la etapa 2 (`interpreter/ROADMAP_V0011_ES.md`), con la
recomendación «implementar» que el autor incorporó al plan el 2026-10-14
**Encontrado por:** ZyBigBench (PERF-05), y `--count` en `zyquality/bench/big/` el 2026-10-14: un corte de 10
caracteres sobre 73 728 pedía 516 KB al asignador en la VM y 590 KB en el tree-walker
**Familia:** [`ZYVM-025`](zyvm.md) — buscar por posición en un texto; aquí, además, copiándolo. La otra mitad de
PERF-05 —contar los caracteres de un texto en cada `s$#`, `s[i]` o corte— es PERF-05 b, aplazada por D8, y no se archiva
aquí

```zymbol
s = ""
@ _i:1..8000 { s = s "ñ" }
corta(x, i) { <~ x$[i..i] }
k = 0
@ i:1..8000 { k = k + (s$[i..i])$# + (s$[i:1])$# + corta(s, i)$# }
>> k ¶
```

`zymbol run --count`, `bytes`, de 2 000 a 8 000:

| | 2 000 | 8 000 | razón |
|---|---:|---:|---:|
| `zyvm` | 74 MB | 1 155 MB | 15,5 |
| `zytw` | 105 MB | 1 666 MB | 15,9 |

### Causa

Las tres instrucciones que cortan un texto en la VM (`StrSlice`, `StrSliceCount`, y `ArraySlice` cuando el tipo no
se conoce) y el corte del tree-walker (`eval_collection_slice`) hacen `s.chars().collect::<Vec<char>>()` —4 bytes
por carácter— y cortan el vector.

### Qué lo sujeta

`growth/slice-a-text` en `zyquality/cost/cost.toml`, sólo por `--count` (`clock_off`): el reloj sigue cuadrático por
PERF-05 b aunque el corte deje de copiar. Para eso se añadió `clock_off` al corredor de `cost/`, con su razón impresa
en cada corrida. En el tree-walker el caso sigue `KNOWN` por [`ZYTW-016`](zytw.md): leer `s` lo copia, haya corte o no.

### Corrección (2026-10-16)

`zymbol_common::text`: `char_len` y `char_range`, que localizan un trozo por posición de carácter y lo **prestan**
—sin copiar el texto, y por bytes directamente si es ASCII—. Los usan las tres instrucciones de corte de la VM (por
`str_slice` y `str_slice_count`) y el corte del tree-walker, y también los dos `s[i]` del tree-walker, que copiaban el
texto para leer un carácter. `bytes` de 2 000 a 8 000:

| | antes | ahora |
|---|---:|---:|
| `zyvm` | 74 MB → 1 155 MB | 2,33 MB → 2,66 MB |
| `zytw` | 105 MB → 1 666 MB | 32 MB → 514 MB (ZYTW-016) |

Los demás `chars().collect()` de los dos motores se revisaron: son ediciones que construyen un texto del mismo tamaño
(quitar, insertar, escribir en una posición), búsquedas que recorren el texto de todos modos, y la interpolación. Ahí
copiar a `Vec<char>` cuesta una constante, no una curva, y se quedan.

---

## GLB-131 — `#(a: 1, a: 2)`: un literal de diccionario con una clave repetida se aceptaba, y guardaba las dos

**Estado:** **corregido 2026-10-16** — decidido por el autor ese día: una clave repetida en un literal se rechaza
**Encontrado por:** el diseño de PERF-03 (`interpreter/ROADMAP_V0011_ES.md`, etapa 2): un diccionario indexado por
clave no puede guardar dos veces la misma, y había que saber qué hacía el lenguaje con ella
**Familia:** la revocación de D2 (2026-09-20): las colecciones son estrictas. Clase 1 de este fichero —los tres
motores coincidían—: ningún diferencial podía verlo

```zymbol
x = #(a: 1, a: 2)
>> x["a"] " " x$# ¶
x["a"]$~ 5
>> x ¶
@ k:x { >> k " " }
```

Los tres motores daban `1 2`, `#(a: 5, a: 2)` y `a a`: la lectura y la escritura iban a la primera, `$#` contaba dos y
el recorrido pasaba dos veces por la clave. `check` no avisaba. Y el diseño ya lo prohibía: `zymbol-design/COLLECTIONS.md`
§ 5 dice *«Keys are unique»*. Los tres motores incumplían el documento, no un hueco de él.

Control: escribir con `$~` una clave que el diccionario ya tiene la modifica y no la repite. La repetición sólo podía
entrar por un literal.

### La decisión

Que las claves sean únicas lo decía el diseño; qué hacer con un literal que repite una, no. Tres salidas:
rechazarla, que gane la última (Python, JavaScript), o que gane la primera (lo que ya devolvía una lectura). El autor
eligió **rechazarla**: una clave escrita dos veces en un literal es casi siempre un error de
escritura, y las dos otras la harían desaparecer en silencio.

### Corrección (2026-10-16)

Las claves de un literal son estáticas —un nombre o un texto sin interpolar—, así que se rechaza al **analizar** el
programa, en los dos parsers (`zymbol-parser`, que comparten `zytw` y `zyvm`, y el de `zymbol.js`), con el mismo
texto: «key 'a' appears twice in the dictionary». `check` lo dice y ningún motor ejecuta nada. Ninguno de los 3 580
ficheros `.zy` del espacio de trabajo —corpus, ejemplos, aplicaciones, curso, celdas de ZyDDT— escribía una clave dos
veces.

### Qué lo sujeta

`zyquality/reject/collections/18_clave_repetida.zy`: los tres motores lo rechazan.

---

## GLB-132 — El diccionario busca una clave recorriendo sus pares: insertar n claves cuesta n² en los tres motores

**Estado:** **corregido 2026-10-16** — no cambia ninguna salida. Reproducido ese día sobre `v0.0.11` y archivado
con `growth/dictionary-by-key` de `zyquality/cost` como deuda de los tres motores antes del arreglo. Es PERF-03 de la etapa 2 (`interpreter/ROADMAP_V0011_ES.md`),
con la recomendación «implementar, como pieza propia» que el autor incorporó al plan el 2026-10-14
**Encontrado por:** ZyBigBench (PERF-03), con la fila `dict_lookup_last` que se le añadió al traerlo: leer la
**primera** clave parecía plano porque una búsqueda lineal la encuentra en seguida
**Familia:** [`GLB-131`](GLOBAL.md), que tuvo que decidirse antes: un diccionario indexado por clave no puede guardar
dos veces la misma

```zymbol
d = #(k0: 0)
@ i:1..16000 {
    k = "k" i
    d[k]$~ i
}
s = 0
@ i:1..16000 {
    k = "k" i
    s = s + d[k]
}
>> s ¶
```

Reloj, una corrida, de 4 000 a 16 000 claves:

| | 4 000 | 16 000 | razón |
|---|---:|---:|---:|
| `zyvm` | 57 ms | 438 ms | 7,7 |
| `zytw` | 66 ms | 651 ms | 9,9 |
| `zyjs` | 302 ms | 2 685 ms | 8,9 |

`--count` no lo ve: cada búsqueda es un paso.

### Causa

Los tres guardan el diccionario como una lista de pares y buscan recorriéndola: `Rc<Vec<(String, Value)>>` en los dos
motores de Rust, y en `zymbol.js` los arreglos paralelos `v` y `keys`, con `keys.indexOf`.

### Qué lo sujeta

`growth/dictionary-by-key` en `zyquality/cost/cost.toml`, por reloj, en los tres motores, ya sin deuda. Y
`zyquality/corpus/collections/diccionario_por_clave.zy`, que sujeta lo que escribir en el sitio podía romper: otro
nombre, un argumento o un valor tomado en un bucle que comparten el diccionario conservan lo que tenían.

### Corrección (2026-10-16)

- **`zytw` y `zyvm`:** `NamedTuple(Rc<zymbol_common::Dict<Value>>)`, con `Dict<V> = IndexMap<String, V>`. Cada lectura,
  escritura, consulta `$?`, desestructuración e igualdad busca por hash; borrar es `shift_remove`, que conserva el
  orden que imprime `#(…)`. `count::make_mut_dict` cuenta la copia como `make_mut` la de un arreglo.
- **`zyjs`:** un índice clave → posición por arreglo de claves (`dictIndex`, en un `WeakMap`), y la escritura de una
  clave en el sitio cuando la variable es la única dueña del diccionario, con la marca `own` que ZYJS-014 dio a los
  arreglos. Sin ella el índice no bastaba: cada escritura copiaba las dos listas. Un diccionario que una edición crea
  como propio lleva sus propias claves, porque compartirlas con el original lo habría corrompido al escribir después.

De paso salieron tres copias enteras del diccionario que no eran búsquedas: `d$-["k"]` en la VM clonaba el
diccionario para quitar una clave, la escritura por ruta del tree-walker (`set_at_step`) clonaba el contenedor antes de
`make_mut`, y `$-[a..b]` sobre un diccionario en la VM lo clonaba para rechazarlo. Las tres trabajan en el sitio.

Reloj, 16 000 claves: `zyvm` 438 → 14 ms, `zytw` 651 → 28 ms, `zyjs` 2 685 → 399 ms.

**Dos bordes cambian**, porque un `IndexMap` no guarda dos veces una clave: una consulta de `std/db` que nombra dos
veces la misma columna, y un `json::decode_map` que renombra dos claves al mismo nombre, daban dos entradas y ahora una
—en el sitio de la primera, con el valor de la última—. No se buscó en todo el espacio de trabajo; el corpus y las
nueve aplicaciones de la puerta dan la misma salida que antes.

---

## GLB-133 — Una recursión profunda aborta el proceso sin un error de Zymbol, y cada motor a una profundidad distinta

**Estado:** **corregido 2026-10-16** — reproducido, decidido (D7) y corregido ese día. Es PERF-07 de la etapa 2
(`interpreter/ROADMAP_V0011_ES.md`), y D7 la decidió el autor ese día: el error se captura con `!?`, su familia es
una nueva, `##Depth`, y el límite es de 10 000 llamadas activas, el mismo número en los tres motores
**Encontrado por:** ZyBigBench (PERF-07)
**Familia:** ninguna abierta. El hilo de 64 MiB que `zymbol-cli` creó para el programa (antes eran los 8 MiB del hilo
principal: 1 099 niveles en el tree-walker, 593 por `$>` en la VM) subió el techo, pero no lo convirtió en un error

```zymbol
f(n) {
    ? n == 0 { <~ 0 }
    <~ 1 + f(n - 1)
}
!? { >> f(50000) ¶ } :! { >> "capturado: " _err ¶ }
>> "sigue" ¶
```

Dónde muere cada motor, con la pila de 64 MiB:

| | recursión directa | a través de `$>` |
|---|---|---|
| `zytw` | entre 8 000 y 10 000 | entre 5 000 y 8 000 |
| `zyvm` | llega a 1 000 000 | entre 2 000 y 3 000 (unos 23 KB de pila de Rust por reentrada del bucle) |
| `zyjs` | llega a 100 000; a 1 000 000, sin memoria | igual |

Los dos de Rust terminan con código 134 y «fatal runtime error: stack overflow»; `!?` no lo ve y «sigue» no se
imprime. La salida ya escrita sí sale. Los tres optimizan la llamada en cola: `<~ f(n - 1)` llega a 200 000.

### Qué lo sujeta

`zyquality/corpus/errors/runtime/depth_limit.zy` —la frontera exacta, `$>`, la llamada en cola y la captura—,
`depth_uncaught.zy`, sin capturar, y `depth_tail_calls.zy` (con su módulo), que fija qué llamada cuenta. Y la sonda
`zyquality/docs/llm/126b_depth_limit.zy`, por la frase de `LLM.md` § 12 que cambió.

### La decisión (D7, 2026-10-16)

El autor eligió las tres recomendaciones: el error **se captura** con `!?`, como el `RecursionError` de Python; su
familia es una **nueva, `##Depth`** —no `##Range`, que en Zymbol es un valor fuera de rango, ni `##_`, que `:!` no
puede elegir—; y el límite es de **10 000 llamadas activas, el mismo número en los tres motores**, para que un programa
a una profundidad dada conteste igual en todos. El coste, dicho al decidir: en la VM, la recursión directa que llegaba
a 1 000 000 se corta en 10 000.

### Corrección (2026-10-16)

- **`zymbol_common::depth`**: el límite, el mensaje («call depth exceeded: more than 10000 calls active at once»), la
  pila del programa —de 64 a **512 MiB**, reservada y no ocupada— y un seguro que mira cuánta pila queda y lanza el
  mismo error antes de que se agote por un camino que no pase por una llamada. `errkind` lo clasifica como `Depth`.
- **`zytw`**: un contador `active_calls` en sus dos entradas de llamada (`eval_lambda_call`,
  `eval_traditional_function_call`). `call_depth` no servía: no cuenta la lambda que no toma el estado de llamada.
- **`zyvm`**: la profundidad es `frame_stack.len() - 1`, comprobada en los tres sitios que apilan un marco: `Call`,
  `CallDynamic` y `call_callable`, el de `$>`, `$|`, `$<` y `$^`. El seguro de pila sólo en `call_callable`, la única
  que recurre en Rust: en las otras dos leía la pila del hilo en cada llamada y encarecía un ~8 % un bucle de llamadas
  pequeñas (medido el 2026-10-17; se quitó ese día).
- **`zyjs`**: un contador en `callFunc` y una pila de marcos `{función, !? abiertos}` que decide la llamada en cola con la
  regla de los dos de Rust. Sus llamadas viven en el montón y no necesitan optimizarse; necesitan contar lo mismo.
- **El hilo del programa** marca su base. `zymbol build` (`zymbol-standalone`) y el REPL, que corrían en el hilo
  principal de 8 MiB, corren ahora en uno de `PROGRAM_STACK`.

### La llamada en cola tuvo que alinearse antes

Con un número, «qué llamada cuenta» pasó a ser una pregunta con respuesta visible, y los tres motores contestaban
distinto. La regla que quedó es la de la VM: `<~ f(…)` a la propia función, en cualquier punto del cuerpo, sin un
`!?` de esa función abierto —cuerpo, `:!` o `:>`—. Dos hallazgos salieron de ahí y se corrigieron con este:
[`ZYTW-017`](zytw.md) y [`ZYVM-027`](zyvm.md).

---

## GLB-134 — El binario estático de Linux (musl) es hasta 17 veces más lento que el de glibc en lo que reserva bloques grandes

**Estado:** **corregido 2026-10-19** — reproducido el 2026-10-16 con los binarios oficiales de la v0.0.10, y medido y
corregido el 2026-10-19 en el `HEAD` por decisión del autor (grupo 4 del plan de cierre,
`interpreter/ROADMAP_V0011_ES.md`: medir el estático y, si algo quedaba por encima de ×1,5, `mimalloc` sólo para ese
target, debajo del asignador que cuenta). Sin celda: la puerta no construye el estático; lo sujeta la medición de abajo,
que se repite en cada release — en la v0.0.11, con sus dos ficheros publicados el 2026-11-01, **se sostiene** (§ «En la
release v0.0.11»)
**Encontrado por:** ZyBigBench (PERF-08), que lo midió en otra máquina; aquí no se había reproducido
**Familia:** [`ZYVM-023`](zyvm.md) y [`GLB-130`](GLOBAL.md): lo que más se dispara es lo que copiaba un texto entero

Los dos binarios de la release v0.0.10 para x86-64, del mismo commit, con su SHA-256 verificado contra
`SHA256SUMS_x86_64_linux.txt`: `zymbol_lang_v0.0.10_x86_64_linux` (`static-pie linked`, la descarga para «cualquier
Linux») y el `zymbol` del `.deb` (enlazado con glibc). `zyquality/bench/big/`, VM, tiempo de CPU (sin `perf`):

| operación (`gap.py`) | n | estático | glibc | estático/glibc |
|---|---:|---:|---:|---:|
| `str_concat` | 128 000 | 4 578 ms | 263 ms | **17,4** |
| `str_concat` | 64 000 | 1 207 ms | 40 ms | **30** |
| `str_slice_small` | 147 456 | 659 ms | 144 ms | **4,6** |
| `str_interp` | 1 000 000 | 244 ms | 183 ms | 1,33 |
| `closure_create_call` | 1 000 000 | 255 ms | 200 ms | 1,28 |
| los 16 programas de `run.py` | — | — | — | 1,005 (media geométrica) |

Pasos y bytes de `--count` son idénticos en los dos: el programa hace lo mismo y cada petición al asignador cuesta
más. Lo que se dispara es lo que pide y suelta bloques grandes una y otra vez; donde no, no hay diferencia.

### Lo que ya cambió

Las dos operaciones peores eran justo copias de un texto entero, y esta rama ya no las hace: `s = s "x"` amplía su
búfer (ZYVM-023) y un corte copia sólo el trozo (GLB-130). Cuánto queda de la diferencia en el `HEAD` no se ha
medido: hace falta construir el estático.

### Medido en el `HEAD` (2026-10-19)

Esta máquina no tenía el target: se instaló con `rustup target add x86_64-unknown-linux-musl`, y el C de `ring` y de
`mimalloc` se compiló con el `gcc` del sistema (la CI usa `musl-gcc`, de `musl-tools`). Los dos binarios sin `std/db`,
del mismo commit; tiempo de CPU, mediana de 5; pico de memoria (`ru_maxrss`):

| programa | glibc | musl | musl + `mimalloc` |
|---|---:|---:|---:|
| «hola» | 10,9 MiB | 10,8 MiB | 10,8 MiB |
| `s = s "x"`, 2 000 000 | 113 ms / 10,6 MiB | 233 ms / 10,8 MiB | 123 ms / 13,4 MiB |
| interpolación, 2 000 000 | 436 ms | 652 ms | 454 ms |
| 200 000 claves de diccionario | 67 ms / 24,5 MiB | 98 ms / 21,8 MiB | 60 ms / 23,4 MiB |
| recorrer 2 000 000 «ñ» | 196 ms / 12,6 MiB | 301 ms / 10,9 MiB | 191 ms / 13,0 MiB |
| 1 000 000 de cierres | 137 ms | 161 ms | 109 ms |
| `hof_chain` | 342 ms / 16,0 MiB | 397 ms / 11,5 MiB | 348 ms / 19,3 MiB |
| los 16 programas de `bench/big`, frente a glibc | — | ×1,052 | ×0,983 |

Lo peor ya no era ×17 sino ×2,1 —`s = s "x"`—: esta rama dejó de copiar textos enteros (`ZYVM-023`, `GLB-130`). Seguía
por encima de ×1,5.

### Corrección (2026-10-19)

`mimalloc` (0.1.52, con `libmimalloc-sys` 0.1.49) como asignador de debajo del `CountingAllocator`, sólo con
`target_env = "musl"`: los binarios de glibc, macOS y Windows siguen con el del sistema. `--count` da exactamente las
mismas cifras con los dos. Tal como viene, `mimalloc` retenía memoria: compromete un arena entero al empezar y devuelve
las páginas libres al cabo de un segundo, y un programa que hace crecer un texto llegaba al doble de pico (21,2 MiB contra
10,6). `tune_allocator` (`zymbol-cli/src/main.rs`) fija al arrancar tres opciones: compromiso bajo demanda, un primer
arena de 4 MiB y purgar a los 20 ms. Purgar en el acto dejaba la memoria como glibc pero devolvía el tiempo perdido en
`hof_chain` (×1,22, crea y suelta arrays de 100 000 en un bucle); a 20 ms, ×1,04. Lo que queda es un pico de 1 a 6 MiB
más en los programas que hacen crecer colecciones o textos, y 160 KB más de binario.

Comprobado con el estático: 672 de 672 goldens y 0 divergencias en 709 ficheros con los dos motores
(`zyq … --without STD_DB`, porque el estático no lleva `std/db`).

### Comprobación intermedia (2026-10-21)

La medición de la release sigue pendiente; ésta es del `HEAD` de `v0.0.11` (`55665b8`), después de todo lo que cambió desde
el 2026-10-19 —las etapas 3.1, 3.2 y 3.4, y el texto compartido del tree-walker (`GLB-139`)—. Los dos binarios del mismo
commit, con las características por defecto (sin `std/db`, como los de la release): el estático con
`RUSTFLAGS="-C target-feature=+crt-static" cargo build --release --target x86_64-unknown-linux-musl` y el C de `ring` y
`mimalloc` con el `gcc` del sistema (`CC_x86_64_unknown_linux_musl=gcc`: esta máquina no tiene `musl-gcc`, sin lo cual
la compilación falla), y el de glibc con `cargo build --release`.

- **Los 16 programas** (`bench/big/ab.py`, VM, 5 rondas alternadas): media geométrica musl/glibc **×0,995**, entre ×0,860
  y ×1,382, con los mismos pasos de `--count` en los 16. El ×1,382 era `strings_scan_long`, y era ruido: con 15 rondas,
  ×1,039 (29,8 ms de glibc en la primera, 39,6 en la segunda).
- **Las cuatro operaciones de la tabla de arriba** (`gap.py --no-tw --clock --runs 5`, la n mayor): `str_concat`
  20 → 7 ms (el estático, más rápido), `str_interp` 137 → 147 ms (×1,07), `closure_create_call` 122 → 116 ms, y
  `str_slice_small` por debajo de la resolución del reloj en los dos.
- **Pico de memoria** (`ru_maxrss`): «hola» 10,9 → 11,0 MiB; `s = s "x"` con 2 000 000, 10,9 → 13,6; `hof_chain`
  16,2 → 20,0 — el «de 1 a 6 MiB más» de la corrección.

La corrección se sostiene. Para que la medición de la release no dependa de que alguien se acuerde, la fase 5 de
`agents/release_installers.md` la pide ahora con los dos ficheros publicados, y dice qué cuenta como «se sostiene».

### Segunda comprobación intermedia (2026-10-23)

Sobre `30195b2`, después de cambiar justo lo que este binario ejecuta: las migas de la VM pasaron a las funciones
compartidas con el tree-walker (`GLB-139`), `<\ \>` construye de otra forma su orden (G2), las órdenes se lanzan por
`zymbol_common::shell::run_command` con un hilo vigilante posible (G3), y la CLI enlaza `crossterm`. Mismos dos
binarios, mismo procedimiento.

- **Los 16 programas** (`ab.py`, 5 rondas): media geométrica **×1,050**, con los mismos pasos de `--count`. Por encima
  de ×1,2 salieron tres, y ninguno lo sostuvo: con 15 rondas, `strings_scan_short` ×0,96 y `array_update` ×1,10 (dura
  5 ms); `strings_scan_long` siguió en ×1,30, y con 21 ejecuciones alternadas de cada binario resultó ser el ruido de
  glibc: entre 26,5 y 43,5 ms el mismo binario, mediana ×1,085 y mínimos ×1,02.
- **`s = s "x"` con 2 000 000** (la operación que era ×17 en la v0.0.10), 21 ejecuciones alternadas: mediana 130,7 ms
  glibc frente a 133,9 el estático, **×1,025**. `gap.py` la mide con n = 128 000, unos 10 ms, donde cada lado ha salido
  más rápido un día distinto: no sirve para esta pregunta a ese tamaño.
- **Pico de memoria**: «hola» 10,9 → 10,8 MiB; `s = s "x"` 10,9 → 14,1; `hof_chain` 16,4 → 20,0 — lo mismo que el
  2026-10-21.

Se sostiene. Lo que esto deja para la medición de la release: un programa de decenas de milisegundos necesita la
distribución y no la mediana de cinco, y `str_concat` de `gap.py` se lee a un tamaño mayor o no se lee.

### En la release v0.0.11 (2026-11-01)

Los dos ficheros que se descargan, de la release `v0.0.11` (tag en `02acac3`), con su SHA-256 verificado contra
`SHA256SUMS_x86_64_linux.txt`: `zymbol_lang_v0.0.11_x86_64_linux` (`static-pie linked`, `12e44302…1930`) y el `zymbol`
de `zymbol_lang_v0.0.11_x86_64.deb` (glibc, `eebe494d…d630`). Los dos dicen `zymbol 0.0.11` y traen `repl` y `lsp`:
son las características por defecto, no la compilación compacta. Misma máquina y mismo procedimiento que el
2026-10-21 y el 2026-10-23; VM, tiempo de CPU (sin `perf`).

- **Los 16 programas** (`ab.py`, 5 rondas alternadas): media geométrica estático/glibc **×1,040**, entre ×0,856
  (`array_update`) y ×1,424, con los mismos pasos de `--count` y la misma salida en los 16. Por encima de ×1,2
  salieron `strings_scan_long` (×1,424) y `strings_scan_short` (×1,222), los mismos de las dos comprobaciones
  anteriores; con 21 rondas alternadas, **×0,793** y **×0,872**: ruido otra vez, y esta vez a favor del estático.
- **`s = s "x"` con 2 000 000** (la operación que era ×17 en la v0.0.10), 21 ejecuciones alternadas con el reloj del
  propio programa: mediana 117,0 ms glibc frente a 123,0 el estático, **×1,051** (mínimos 98 y 110 ms).
- **`gap.py`** (`--no-tw --clock --runs 5`, la n mayor): `str_interp` 134 → 154 ms (×1,15), `closure_create_call`
  120 → 116 ms, `str_concat` 7,0 → 7,0 ms, y `str_slice_small` por debajo de la resolución del reloj en los dos. A
  n = 64 000, `str_concat` dio 3,0 → 11 ms: el tamaño que la comprobación anterior dejó dicho que no se lee.
- **Pico de memoria** (`ru_maxrss`, por `wait4`): «hola» 12,1 → 12,1 MiB; `s = s "x"` con 2 000 000, 12,0 → 12,0;
  `hof_chain` 16,3 → 19,9.

Se sostiene en lo que se publicó. La medición no deja de pedirse: la fase 5 de `agents/release_installers.md` la
repite en cada release, porque la puerta sigue sin construir el estático.

---

## GLB-135 — `@ s() { … }`: la condición de un bucle se evaluaba una vez de más en los dos motores de Rust

**Estado:** **corregido 2026-10-16** — encontrado por el sondeo de la zona 1 de la etapa 1 de la v0.0.11 (bucles y
variables calientes) y corregido el mismo día
**Encontrado por:** una condición con efecto (`eco(x)` imprime y devuelve), el método de la sonda de operando con
efecto
**Familia:** la regla de `@ <expr>` (un `Int` es una cuenta, un `Bool` una condición), que obliga a leer el valor
antes de saber qué bucle es

```zymbol
s() {
    >> "?"
    <~ #1
}
c = 0
@ s() && c < 2 { c = c + 1 }
```

| condición | comprobaciones | `zytw` | `zyvm` | `zyjs` |
|---|---:|---:|---:|---:|
| `eco(k) < 2` | 3 | 4 | 3 | 3 |
| `s() && c < 2` | 3 | 4 | 4 | 3 |
| `c < 2 && s()` | 2 | 3 | 3 | 2 |
| `s()` con `@!` en la segunda vuelta | 2 | 3 | 3 | 2 |

### Causa

Para saber si `@ <expr>` es una cuenta o una condición hay que leer el valor. El tree-walker
(`loops.rs`, `run_loop`) lo leía para decidir y, si era `Bool`, entraba en un bucle que volvía a evaluar la condición
antes de la primera vuelta; lo hacía con cualquier condición, también con una comparación. La VM sólo pasa por ahí
cuando el tipo no se conoce al compilar (`compile_adaptive_loop`): con una comparación lo sabe, con una llamada no.

### Corrección (2026-10-16)

En los dos, el valor leído para decidir es la primera comprobación, y la condición se vuelve a evaluar después de
cada vuelta. En la VM, `r_i` —que ya contaba las vueltas— dice cuál es la primera.

### Qué lo sujeta

`zyquality/corpus/loops/15_while_condition_once.zy`: las cuatro formas de arriba, `@>`, una condición falsa desde el
principio y una cuenta.

---

## GLB-136 — Un entero negativo en base: complemento a dos de 64 bits en Rust, el signo dentro del relleno en zyjs

**Estado:** **corregido 2026-10-16** — encontrado por el sondeo de la zona 4 de la etapa 1 de la v0.0.11 (cadenas y
formato), y decidido por el autor ese día: el signo delante
**Encontrado por:** `0x|(0 - 1)|` en la sonda de cadenas
**Familia:** el modelo de enteros (`zymbol_common::num`): ±(2⁵³ − 1), no un `i64`

```zymbol
>> 0x|255| " " 0x|(0 - 255)| " " 0d|(0 - 1)| " " 0b|(0 - 5)| ¶
```

| | antes | ahora |
|---|---|---|
| `zytw`, `zyvm` | `0x00FF 0xFFFFFFFFFFFFFF01 0d-001 0b111…1011` | `0x00FF -0x00FF -0d0001 -0b101` |
| `zyjs` | `0x00FF 0x0-FF 0d00-1 0b-101` | igual que los de Rust |

Los de Rust formateaban el `i64` de la implementación: un ancho que el modelo no tiene, y un valor que no se puede
leer sin conocerlo. `zyjs` ponía el signo dentro del relleno. Con positivos los tres coincidían: `0x` y `0d` rellenan a
cuatro dígitos y `0b` y `0o` no.

### La decisión

Tres salidas: el signo delante y los dígitos del valor absoluto (lo que hace Python: `hex(-255)` es `'-0xff'`),
rechazarlo con `##Range`, o el complemento a dos. El autor eligió **el signo delante**. Ningún programa del espacio
de trabajo formateaba un negativo en base: los cinco ficheros que usan el formato le pasan caracteres o enteros
positivos.

### Corrección (2026-10-16)

`zymbol_common::num::base_string`, que usan el tree-walker y la VM, y la misma regla en `zymbol.js`. `GUIDE.md`
§ 18 lo dice con un ejemplo.

### Qué lo sujeta

`zyquality/corpus/arithmetic/09_base_negative.zy`.

---

## GLB-137 — Tras un `>>` sin `¶`, una línea que empieza por una edición se imprime y no se hace, y `check` callaba

**Estado:** **corregido 2026-10-16** — encontrado por el sondeo de la zona 1 de la etapa 1 de la v0.0.11, y decidido
por el autor ese día: un aviso en `check`, en los tres motores
**Encontrado por:** la propia sonda: `>> c` y en la línea siguiente `d["z"]$~ 2`, que nunca editó `d`
**Familia:** la regla del resultado (`zymbol-design/COLLECTIONS.md` § 1): un `$` cuyo resultado se usa construye. Los
tres motores coincidían; es la clase 1 de este fichero

```zymbol
d = #(x: 1)
>> "a"
d["z"]$~ 2
>> ¶
>> d ¶
```

Los tres: `a#(x: 1, z: 2)` y después `#(x: 1)`. Un salto de línea no termina `>>` —termina en `¶`, `\\`, `}`, `;`,
otro `>>`, una palabra de sentencia o una asignación—, así que la edición era un elemento más de la salida: imprimió
lo que construiría y `d` no cambió. Una asignación en esa línea (`n = 7`) sí empieza una sentencia.

### La decisión

Repartir una salida en varias líneas es una forma usada: 181 veces en 1 261 ficheros del espacio de trabajo. Una línea
que empieza por una edición sólo aparecía en la sonda. Tres salidas: un aviso en `check`, que una edición al principio
de línea empiece siempre una sentencia, o dejarlo y documentarlo. El autor eligió **el aviso**, que no cambia ningún
programa.

### Corrección (2026-10-16)

`zymbol-semantic` (`type_check.rs`, `Statement::Output`) y el comprobador de `zymbol.js` avisan con el mismo texto
cuando un elemento de `>>` que empieza en una línea posterior a la del anterior es una edición (`$~`, `$+`, `$+[i]`,
`$-`, `$--`, `$-[…]`, `$++`, `$^`, `$^+`, `$^-`): *this line continues the `>>` above: an edit here is printed, not
made — end the output with ¶ to make it a statement*. `GUIDE.md` lo cuenta como trampa, junto a la del signo.

### Qué lo sujeta

`zyquality/corpus/errors/semantic/salida_continua_con_edicion.zy`, un golden de `check`.

---

## GLB-138 — El formateador no era idempotente con un `??` dentro de una expresión, y P3 no normalizaba la línea de un error de ejecución

**Estado:** **corregido 2026-10-16** — encontrado por la puerta al meter en el corpus los ficheros del sondeo de cinco
zonas
**Encontrado por:** la suite `fmt` (`zyquality/fmt/fmt_property.sh`), con P2 sobre `match/patrones_anidados_y_comparacion.zy`
y `sondeo_v0011/zona2_patrones.zy`, y P3 sobre tres ficheros más
**Familia:** `zymbol-design/FORMATTER_RULES.md`; [`GLB-137`](GLOBAL.md), que explica una de las tres P3

```zymbol
r = (?? 1 { 1 => "a" _ => "b" })
```

La primera pasada pone los brazos en líneas propias; la segunda metía una línea en blanco después de `{`.
`fmt(fmt(x)) ≠ fmt(x)`.

### Causa

`zymbol-formatter`, `format_match`: la línea en blanco entre brazos se decide comparando con `last_src_line`, y un `??`
no la ponía en la línea de su `{` —un bloque sí (`format_block`)—. Dentro de una expresión seguía valiendo el final de
la sentencia anterior, y el primer brazo, una línea por debajo de su sentencia, parecía precedido de un hueco.

Las P3 eran del arnés: `normalize_spans` sólo normalizaba `:línea:columna`, y un error de ejecución dice
`--> fichero:línea`; y P3 comparaba los avisos del análisis, que hablan de la disposición del texto, que es justo lo
que el formateador cambia —al unir una salida continuada en una línea, el aviso de GLB-137 desaparece y el programa
hace lo mismo—.

### Corrección (2026-10-16)

`format_match` mide los brazos desde la línea del `{`, como un bloque. El arnés normaliza también `--> fichero:línea`
y deja fuera de P3 los bloques `warning:`. Ningún fichero más pasó a saltarse: 48 antes y después.

### Qué lo sujeta

La propia suite `fmt`, sobre los dos ficheros que lo encontraron.

---

## GLB-139 — `s[i]` y un corte buscan su posición recorriendo el texto: cuadráticos dentro de un bucle — en la VM y el tree-walker con un texto no ASCII, en zyjs con cualquiera

**Estado:** **corregido 2026-10-21 en `zytw` y `zyjs`** — decidido ese día por el autor, **B** entre tres salidas (A,
sólo zyjs; C, mantener la deuda): deroga la deuda declarada del 2026-10-19 para estos dos motores, porque la etapa 4, que
iba a sustituir zyjs, está en pausa, y zyjs tardaba 9,4 s con 32 000 caracteres. Cierra también [`ZYTW-016`](zytw.md).
Lo que se hizo y lo que lo sujeta, en «Corrección en `zytw` y `zyjs`» abajo. Antes: **abierto** en `zytw` y `zyjs`, como
deuda declarada de la v0.0.11 por decisión del autor;
**corregido en `zyvm`** el mismo día que se encontró, el 2026-10-19, al revisar `zyquality/bench/big/HALLAZGOS.md`
contra la rama `v0.0.11`. Es lo que [`ZYVM-028`](zyvm.md) dejó dicho en una frase («un texto no ASCII sigue
recorriéndose hasta la posición») sin ficha ni caso. Sujeto por `growth/index-a-text` de `zyquality/cost`
(`open_finding` en `zytw` y `zyjs`; la VM pasa)
**Encontrado por:** la revisión de PERF-05 b, con una sonda de `s[i]` sobre un texto de «ñ» y su control en ASCII
**Familia:** [`ZYVM-028`](zyvm.md), que dio a la VM el recuento de caracteres; [`GLB-130`](GLOBAL.md), que quitó la copia
del corte; [`ZYTW-016`](zytw.md), la copia del texto en el tree-walker, que aquí no interviene

```zymbol
s = ""
@ _i:1..32000 { s = s "ñ" }
k = 0
@ i:1..32000 { ? s[i] == 'ñ' { k = k + 1 } }
>> k ¶
```

Tiempo de pared, n → 4n, el texto y el bucle a la vez (`--count` no lo ve: cada `s[i]` es un paso, y los bytes crecen
lineales en los dos motores de Rust):

| motor | texto | n → 4n | ms | razón |
|---|---|---|---|---:|
| `zyvm` | «ñ» | 32 000 → 128 000 | 71 → 941 | ×13 |
| `zyvm` | ASCII | 32 000 → 128 000 | 19 → 19 | plano |
| `zytw` | «ñ» | 16 000 → 64 000 | 140 → 1 820 | ×13 |
| `zytw` | ASCII | 32 000 → 64 000 (×2) | 56 → 129 | ×2,3 |
| `zyjs` | «ñ» | 6 000 → 24 000 | 378 → 5 609 | ×15 |
| `zyjs` | ASCII | 8 000 → 32 000, menos el control | 377 → 9 168 | ×24 |

Python indexa un texto en O(1) a cualquier tamaño: guarda los caracteres de ancho fijo.

### Causa

Una posición de Zymbol cuenta caracteres y el texto se guarda en UTF-8.

- **`zyvm`**: desde `ZYVM-028` el texto sabe cuántos caracteres tiene, y si son tantos como bytes es ASCII y una
  posición es un byte. Si no, `index_value` llega al carácter con `s.chars().nth(i)`
  (`zymbol-vm/src/lib.rs`, ~1314), y un corte con `zymbol_common::text::char_range`, que recorre con `char_indices`.
- **`zytw`**: `zymbol_common::text::char_len` y `char_range` en cada `s[i]` (`expr_eval.rs` ~443, `index_nav.rs` ~286).
  Sin un recuento guardado, `char_len` cuenta el texto entero aunque se pida `s[1]`.
- **`zyjs`**: `[...obj.v]` construye un array con todos los caracteres en cada `s[i]` (`zymbol.js` ~10692), y lo mismo
  `s$#` (~10967). Por eso no depende de que el texto sea ASCII.

### Decisión (el autor, 2026-10-19)

Grupo 1 del plan de cierre de la v0.0.11 (`interpreter/ROADMAP_V0011_ES.md`): **migas en la VM**; el tree-walker y
zyjs se quedan como deuda declarada en esta versión. Las otras dos salidas para la VM —recordar la última posición, que
deja cuadrático el acceso hacia atrás o al azar, y un texto de ancho fijo como el de Python, que rehace `ZyStr`— se
descartaron. En el tree-walker, arreglarlo pide que su texto deje de ser un `String` copiado en cada lectura
(`ZYTW-016`); en zyjs, el motor se sustituye en la etapa 4.

### Corrección en `zyvm` (2026-10-19)

Un texto del montón que no es ASCII guarda, la primera vez que se le pide una posición, el byte donde empieza cada
carácter 64 (`ZyStr::char_byte`, `zymbol-vm/src/zy_str.rs`). `s[i]` y un corte saltan a la miga anterior y caminan
menos de 64 caracteres. La celda vacía ocupa una palabra (`OnceCell<Box<Vec<usize>>>`): el `Heap` de un texto pasa de
32 a 40 bytes. Como el recuento de `ZYVM-028`, no puede quedarse viejo: el texto detrás de un `Rc` compartido no
cambia, y uno que crece en el sitio es un `Heap` nuevo.

| `zyvm`, «ñ» | antes | ahora |
|---|---:|---:|
| `s[i]`, 128 000 | 941 ms | 39 ms |
| `s[i]`, 512 000 | — | 93 ms |
| `growth/index-a-text`, n → 4n | ×12,1 | ×2,6 |
| `growth/slice-a-text` por reloj, 200 000 → 800 000 | apagado | ×3,4 |

### Qué lo sujeta

`growth/index-a-text` y `growth/slice-a-text` en `zyquality/cost/cost.toml`, por reloj: los contadores no ven un
recorrido dentro de una instrucción. La corrección, `zyquality/corpus/strings/34_position_crumbs.zy` —posiciones antes,
en y después de cada miga con caracteres de uno a cuatro bytes, cortes que la cruzan, y un texto que crece después de
indexarse— y las pruebas `char_byte_agrees_with_a_walk_from_the_start` y
`the_crumbs_of_a_text_nobody_indexes_cost_one_word` de `zy_str.rs`.

### Corrección en `zytw` y `zyjs` (2026-10-21)

- **`zytw`**: `Value::String` guarda un `Text` (`zymbol_common::text`) en vez de un `String`: un `Rc` con su número de
  caracteres y sus migas, el mismo modelo que `ZyStr` sin la forma en línea ni el código `unsafe`. Leer una variable ya
  no copia el texto ([`ZYTW-016`](zytw.md)), y `s[i]`, un corte, `s$#` y la cuenta de `#?` usan el recuento guardado y
  la miga más cercana. Una escritura en el sitio (`s = s x`, `$+`, `$++`) pasa por `Text::edit`, que copia antes si el
  texto está compartido y olvida el recuento y las migas. Las migas se construyen y se recorren con las mismas funciones
  que la VM (`crumbs_of`, `byte_from_crumb`), que dejó de tener su copia. Un `Value` pasa de 24 a 16 bytes, como el de la
  VM.
- **`zyjs`**: un texto guarda sus caracteres la primera vez que se le piden (`strChars`, en el valor). Es seguro porque
  zyjs nunca cambia un texto en el sitio: cada edición hace uno nuevo con `mkStr`. Lo usan el índice, los tres cortes
  (`$[a..b]`, hacia atrás y `$[a:n]`), `s$#`, `$??`, la cuenta de `#?` y las longitudes de los límites.

| programa de arriba, «ñ» | antes | después |
|---|---:|---:|
| `zytw`, 8 000 → 32 000 | 55 → 718 ms (×13) | 14 → 36 ms (×2,6) |
| `zyjs`, 8 000 → 32 000 | 536 → 9 438 ms (×17,6) | 190 → 537 ms (×2,8) |
| `zyjs`, cortes (`growth/slice-a-text`), 6 000 → 24 000 | 677 → 11 534 ms | 318 → 714 ms |

Verificado contra el alias, que es el riesgo de compartir: una escritura en el sitio por cada camino (`s = s x`, `$+`,
`$++`, un parámetro, un texto dentro de un array) no llega a la variable que compartía el texto, y después de cada
escritura el índice y el corte ven el texto nuevo, también más allá de la miga 64; los tres motores dan lo mismo. Lo
sujetan los mismos casos de `cost`, ahora **por reloj en los tres motores** (el tree-walker a 200 000, zyjs a 6 000):
`growth/index-a-text`, `growth/slice-a-text` y `growth/read-a-text`, estos dos con zyjs añadido; y en Rust,
`text_positions_agree_with_a_walk_from_the_start` y `an_edit_forgets_what_the_text_knew_and_never_reaches_a_sharer`
(`zymbol-common/src/text.rs`).

---

## GLB-140 — `m[i>j]$~ v`: una edición de dos niveles copia el array exterior entero en el tree-walker y en zyjs

**Estado:** **corregido 2026-10-19** — encontrado ese día al probar lo que `zyquality/bench/big/HALLAZGOS.md` dejó en
«Falta probar» (el coste de `$~` profundo), y corregido el mismo día en `zytw` y `zyjs` por decisión del autor (grupo 2
del plan de cierre, `interpreter/ROADMAP_V0011_ES.md`). Sujeto por `growth/update-nested` de `zyquality/cost`, que pasa
en los tres motores
**Encontrado por:** una sonda que fija las ediciones y dobla las filas
**Familia:** `HLZ-012` y `HLZ-014`, que dieron a las colecciones del tree-walker un `Rc` y la copia al escribir;
[`ZYVM-013`](zyvm.md), el mismo defecto en la VM con un nivel; [`ZYJS-014`](zyjs.md), la escritura en el sitio de zyjs
con un nivel

```zymbol
fila = [0, 0, 0]
m = []
@ _i:1..400 { m$+ fila }
@ k:1..4000 {
    r = (k % 400) + 1
    m[r>2]$~ k
}
>> m[1>2] ¶
```

4 000 ediciones, `--count`:

| filas | `zytw` copied | `zytw` bytes | `zyvm` copied |
|---:|---:|---:|---:|
| 100 | 412 000 | 51 MB | 3 |
| 200 | 812 000 | 99 MB | 3 |
| 400 | 1 612 000 | 195 MB | 3 |
| 800 | 3 212 000 | 388 MB | 3 |

Son unas filas + 3 copias por edición, mientras que `m[r]$~ v`, de un nivel, copia 0 en los dos motores. A través de un
parámetro `<~` pasa lo mismo: la VM copia 0 y el tree-walker, 1 612 000. En zyjs, 4 000 ediciones cuestan 61 ms con
2 000 filas y 651 ms con 32 000, y la de un nivel no depende de las filas.

### Causa

- **`zytw`**: `eval_collection_update` lee la raíz con `self.eval_expr(&di.array)`, que clona el `Rc` de la variable,
  y `deep_update_value` escribe sobre ese clon (`zymbol-interpreter/src/collection_ops.rs`, ~375). Con dos dueños,
  `make_mut` copia el array exterior. La edición de un nivel pasa por `assign_update` y `edit_receiver_done`
  (`variables.rs`), que escriben en la variable misma; la de varios niveles, dice su comentario, «takes the general
  path».
- **`zyjs`**: la edición por ruta reconstruye cada nivel con `[...col.v]` (`zymbol.js`, ~7754), sin el atajo de
  «este valor es sólo mío» que `ZYJS-014` dio a la escritura de un nivel.

### Corrección (2026-10-19)

- **`zytw`**: `assign_update` lleva también la forma profunda (y lo que el parser reescribe en ella, `d.x["y"]$~ v` y
  `d.x$+ 3`) por `edit_receiver_done`, con los operandos en el mismo orden. `deep_update_in` comprueba primero la ruta
  sin leer ni copiar nada; si es de arrays, tuplas y diccionarios y cada paso está, la escribe nivel a nivel con
  `make_mut`, y cada nivel se copia sólo si alguien más lo tiene. Cualquier otra forma —un texto en el camino, un paso
  que no está, una posición en un diccionario— va por el `deep_update_value` de siempre, sobre una copia: falla con las
  mismas palabras y deja la variable como estaba.
- **`zyjs`**: `DeepUpdate` usa la marca `own` de `ZYJS-014`, y `deepUpdateValue` escribe en el sitio **el nivel de
  fuera**. Los de dentro se siguen copiando: nada los marca, y una fila que otro nombre leyó de la matriz (`r = m[2]`)
  no puede ver la escritura. Así deja de copiar las filas y copia sólo la que escribe.

| | antes | ahora |
|---|---:|---:|
| `zytw`, 400 filas, 4 000 ediciones, `copied` | 1 612 000 | 0 |
| `zytw`, lo mismo a través de `<~` | 1 612 000 | 0 |
| `zytw`, `growth/update-nested` por reloj | ×15 (133 → 2 006 ms) | ×3,0 |
| `zyjs`, `growth/update-nested`, 8 000 → 32 000 | 384 → 5 916 ms | 275 → 474 ms |

Comparar el tree-walker de antes con el de ahora sacó dos divergencias que la puerta no veía, archivadas aparte y
corregidas el mismo día: [`ZYTW-018`](zytw.md) (el tree-walker no añadía la clave en el último paso de una ruta) y
[`GLB-141`](GLOBAL.md) (la VM y zyjs leían una clave ausente a medio camino como `Unit`).

### Qué lo sujeta

`growth/update-nested` en `zyquality/cost/cost.toml`, por `--count` (`copied` y `bytes`) en los motores de Rust y por
reloj en los tres. La corrección, `zyquality/corpus/collections/edicion_profunda_en_el_sitio.zy`: un alias que no ve la
edición, una fila leída antes, una fila compartida, tres niveles con tuplas y posiciones negativas, un diccionario con una
clave que se añade, un texto en el último paso, seis rechazos con la variable intacta y un operando que escribe el
receptor (`GLB-115`).

---

## GLB-141 — `d[k>j]$~ v` con `k` ausente: la VM y zyjs leían la clave como `Unit` y decían «cannot index into Unit»

**Estado:** **corregido 2026-10-19** — encontrado y corregido el mismo día, al comparar el tree-walker de antes y el de
después de [`GLB-140`](GLOBAL.md)
**Encontrado por:** la sección de rechazos de `zyquality/corpus/collections/edicion_profunda_en_el_sitio.zy`
**Familia:** [`ZYTW-018`](zytw.md), la otra cara de la misma regla: la clave se añade sólo en el último paso

```zymbol
d = #(a: #(b: 1), lista: [10, 20])
k = "zz"
!? { d[k>1]$~ 0 } :! { >> _err ¶ }
!? { >> d[k>1] ¶ } :! { >> _err ¶ }
```

| | la edición | la lectura (el control) |
|---|---|---|
| `zytw` | `##Key(no key 'zz' in dictionary — available: a, lista)` | `##Key(…)` |
| `zyvm` | `##Type(cannot index into Unit — expected array, tuple, or string)` | `##Key(…)` |
| `zyjs` | `##Type(cannot index into Unit — expected array, tuple, or string)` | `##Key(…)` |

### Causa

Una clave ausente se **añade** cuando es el último paso, como en `d["k"]$~ v`. La VM (`vm_deep_set_in`) y zyjs
(`deepUpdateValue`) la añadían en cualquier paso: creaban un `Unit` y seguían bajando por él, y el paso siguiente fallaba
por no poder entrar en un `Unit`. Es el `undefined` de JavaScript que `zymbol-design/COLLECTIONS.md` descarta en «An
absent key is `##Key`», y la lectura de la misma ruta ya daba `##Key` en los tres.

### Corrección (2026-10-19)

En los dos: una clave ausente con más pasos detrás es `##Key`, con el mensaje de la lectura (`missing_key_msg`,
`Interpreter.missingKeyMsg`). No hacía falta decisión: el diseño ya lo decía.

### Qué lo sujeta

`E4` en `zyquality/corpus/collections/edicion_profunda_en_el_sitio.zy`.

## GLB-142 — Una capa que reexporta N funciones de un módulo hacía parsear ese módulo N veces antes de ejecutar nada

**Estado:** **corregido 2026-10-20** (`interpreter` `b6a9b64`) — encontrado el mismo día al medir 3.3 de la v0.0.11 (`.zyb`: cuánto del arranque es el
front-end); está en la v0.0.10 publicada
**Encontrado por:** `GO/試験/api試験.zy`, 899 líneas en 6 ficheros: `zymbol run` gasta 51 ms de CPU y el ejecutable que
`zymbol build --release` hace del mismo programa —el mismo bytecode, sin front-end— 4,7. `zymbol check` sola, 56
**Motores:** los dos de Rust, que comparten el análisis semántico; también `zymbol check` y el LSP, que usan las mismas
tablas. `zyjs` tiene su propio comprobador y no se midió

### Medición

Cada fase del front-end de `zymbol run`, repetida 30 veces en un mismo proceso (un programa aparte que llama a las mismas
funciones de `zymbol-semantic` y `zymbol-compiler`), en ms por pasada:

| fase | `api試験` (importa `api/english`, `api/espanol`) | `盤試験` | `नियमपरीक्षा` (Chaturanga) |
|---|---|---|---|
| lexer + parser del fichero | 0,17 | 0,70 | 1,04 |
| `module_arities` | **16,2** | 0,48 | 1,50 |
| `module_out_slots` | 0,70 | 0,47 | 1,51 |
| `module_exports` | **16,4** | 0,47 | 1,52 |
| compilar el programa entero, módulos incluidos | 2,0 | 1,45 | 3,42 |

`module_out_slots` recorre los mismos imports que las otras dos y tarda 23 veces menos. Lo que tiene `api試験` y no los
otros son las dos capas de idioma de `api/`, que sólo reexportan: `english.zy` tiene 32 reexportaciones (25 funciones y 7 constantes) de `核/盤`,
`核/規則` y `核/計算`.

### Causa

`zymbol-semantic/src/call_arity.rs`: `arities_of_file` y `exports_of_file` siguen cada `ExportItem::ReExport` llamando a
`arities_of_import` / `exports_of_import`, que **lee y parsea de nuevo el módulo de origen** —para cada elemento, no para
cada módulo—. Una capa que reexporta N nombres de un módulo de M líneas cuesta N × M, y `zymbol run` lo paga dos veces
(`module_arities` y `module_exports`) antes de compilar. Es el patrón de i18n que recomienda `zymbol-design/I18N.md`: una
capa por idioma sobre el núcleo.

### Corrección (2026-10-20)

Cada fichero se parsea una vez por consulta: `arities_of_file` y `exports_of_file` guardan lo que ya resolvieron, por
ruta y profundidad, durante una misma llamada a `module_arities` / `module_exports`. La profundidad entra en la clave para
que el resultado sea el de antes también en una cadena de más de `MAX_REEXPORT_DEPTH` saltos. Las dos tablas bajan de
16,2 y 16,4 ms a 1,4 cada una en `api試験`, y `zymbol run 試験/api試験.zy` de 51 a 18 ms de CPU.

### Qué lo sujeta

`a_reexport_layer_parses_its_source_module_once`, en `zymbol-semantic/src/call_arity.rs`: una capa que reexporta diez
funciones de un módulo, y un contador de parseos por fichero que sólo existe en las pruebas. Falla sin la corrección
(«module_arities parsed core.zy 10 times for a layer re-exporting 10 of its functions»).

### Lo que no corrige

`zymbol check` construye esas tablas para los imports de **cada** fichero que comprueba, así que un módulo con k
importadores se parsea k veces. `zymbol run` no: sólo las construye para el fichero principal. Va en su propia ficha.

## GLB-143 — `zymbol check` parsea un módulo una vez por cada fichero que lo importa

**Estado:** **corregido 2026-10-20** (`interpreter` `a4a59e1`, decisión del autor el mismo día) — encontrado al cerrar
[`GLB-142`](GLOBAL.md); está en la v0.0.10 publicada
**Encontrado por:** el mismo programa de `GLB-142`: corregido aquél, `zymbol check 試験/api試験.zy` seguía en 25 ms de CPU
donde `zymbol run` gasta 18
**Motores:** ninguno; es `zymbol check` (y por la misma vía el LSP, que comprueba fichero a fichero)

### Medición

Un módulo `m` de 803 líneas (200 funciones exportadas), k módulos `l0 … lk-1` que lo importan y exportan una función cada
uno, y un principal que importa los k. CPU, mediana de 25:

| k | `zymbol check` | `zymbol run` |
|---|---|---|
| 1 | 14,2 ms | 13,3 ms |
| 2 | 11,5 | 14,3 |
| 4 | 24,0 | 15,1 |
| 8 | 29,9 | 9,4 |
| 16 | 45,9 | 16,6 |
| 32 | 76,8 | 12,6 |

Unos 2 ms por importador, y lineal: no es cuadrático, es lo que cuesta parsear `m` otra vez cada vez.

### Causa

`check_file` (`zymbol-cli`) visita cada fichero una sola vez, pero `check_source` construye para cada uno las tablas de
sus imports —`module_arities`, `module_out_slots`, `module_exports`—, y cada tabla lee y parsea el módulo importado. Un
módulo con k importadores se parsea 3 k veces. `zymbol run` construye esas tablas sólo para el fichero principal.

### Corrección (2026-10-20)

`zymbol_semantic::ModuleTables` guarda los ficheros ya parseados y lo ya resuelto —la memoria de `GLB-142` es parte de él—;
`check_file` mantiene uno para toda la comprobación, y `run` y `build` uno para sus tres tablas. Las funciones libres
`module_arities`, `module_out_slots` y `module_exports` no cambian de firma: cada una usa uno nuevo, así que el LSP, que
comprueba un búfer contra ficheros que cambian, ve lo que veía. Después, con el mismo programa de arriba:

| k | `zymbol check` |
|---|---|
| 1 | 12,5 ms |
| 4 | 13,2 |
| 16 | 14,9 |
| 32 | 18,0 |

`zymbol check GO/試験/api試験.zy`: 5,9 ms (56 antes de `GLB-142`, 25 entre los dos).

### Qué lo sujeta

`one_module_tables_parses_a_shared_module_once`, en `zymbol-semantic/src/call_arity.rs`: dos ficheros que importan el
mismo módulo y las tres tablas de cada uno con un solo `ModuleTables`; el contador de parseos exige uno. No pudo verse en
rojo antes: el objeto es la corrección. Lo que estaba en rojo era la medición de arriba, que se archivó antes del arreglo.

## GLB-144 — En `>>`, un texto interpolado no tomaba operadores ni postfijo en `zytw` y `zyvm`: `>> "a{x}" -1` imprimía `a3-1`

**Estado:** **corregido 2026-10-21** — sin decisión que tomar: la regla está escrita (`REFERENCE.md` § `>>`, `GUIDE.md`
§ salida: *`+` y `-` unen dos argumentos, no los separan*) y un texto interpolado es un literal de texto. `parse_output`
(`zymbol-parser/src/io.rs`) ya no lo toma aparte: pasa por `parse_output_item` como cualquier otro elemento, y
`parse_primary_expr` construye el mismo `InterpolatedString`, así que `zymbol fmt` reimprime lo mismo. zyjs no cambia
**Encontrado por:** el barrido de tipos y posiciones de [`GLB-127`](GLOBAL.md): con `+` aceptado al empezar un elemento,
`>> "a{x}" +a` pasaba de error de sintaxis a imprimir `a=1010` sin aviso; con `-` ya lo hacía antes
**Familia:** [`GLB-127`](GLOBAL.md); `>>~` no lo tenía: `parse_output_items_same_line` siempre llamó a `parse_output_item`

```zymbol
x = 3
>> "a{x}" -1 ¶
```

Antes del arreglo, cada forma con el texto interpolado y con su control en texto plano (`"a3"`):

| forma | `zytw` = `zyvm`, interpolado | `zytw` = `zyvm`, plano | `zyjs`, los dos |
|---|---|---|---|
| `"a{x}" -1` | `a3-1` | error de aritmética | error de aritmética |
| `"a{x}" +1` | `a31` | `+ is arithmetic only` | `+ is arithmetic only` |
| `"a{x}" * 2` | `expected expression, found '*'` | error de aritmética | error de aritmética |
| `"a{x}"$#` | `expected expression, found '$#'` | `2` | `2` |
| `"a{x}"[1]` | `a3[1]` | `a` | `a` |
| `"a{x}" [1, 2]` | `a3[1, 2]` | `expected ']' after index` | `expected ']' after index` |
| `"a{x}" .x` | `expected expression, found '.'` | `the dot reaches a dictionary key` | ídem |

Después, las 16 formas (las siete, sus controles y `"a{x}" (1)`, `"a{x}" !#1`) dan lo mismo en los tres motores, y el
interpolado lo mismo que el plano.

### Por qué

El cierre de `parse_output` tenía una rama propia para `StringInterpolated`, de cuando el texto se expandía en piezas; al
pasar a un solo literal (para que el formateador reimprimiera lo escrito) la rama se quedó, y con ella el atajo que saltaba
los operadores y el postfijo. El comentario de al lado decía además que un literal no toma postfijo (`"text" [1,2,3]` como
dos elementos), lo que ya era falso para el texto plano; se corrigió.

### Qué lo sujeta

Cuatro celdas de `runtime-operators`, la primera con oráculo: `interpolated-string-takes-postfix-in-output`,
`interpolated-string-minus-joins-in-output`, `interpolated-string-plus-joins-in-output` y el control
`interpolated-string-juxtaposes-in-output` (con oráculo: lo que va entre paréntesis o es un nombre sigue siendo un segundo
elemento). Con el parser de antes, las tres primeras dan rojo; está en la tabla de arriba.

## GLB-145 — `-v[1]`, `!b[1]`, `-v$#`: los motores Rust aplican el unario antes que el postfijo y zyjs después

**Estado:** **corregido 2026-10-21** — decidido ese día por el autor: **A, el postfijo une más fuerte** (`-v[1]` es
`-(v[1])`), entre tres salidas y con los programas de abajo delante. Los tres caminos del parser Rust donde empieza un
unario —la expresión (`parse_unary`), el argumento de `$+` (`parse_postfix_structural`) y el elemento de `>>`
(`parse_output_item_term`)— pasan por un solo `parse_prefixed`, al que cada uno da su postfijo. En zyjs, que ya leía
A, el operando del unario conserva el «sin encadenar» del argumento de `$+`: `[1] $+ -4 $+ 5` fallaba con `cannot
append to Int`, porque se leía `[1] $+ -(4 $+ 5)`; y su analizador nombra ya el tipo de `x#?`, `(String, Int, Any)`,
así que `-x#?` avisa como en Rust. `IMPLEMENTATION.md` § 10 cambia el orden de sus dos niveles. La única
forma que deja de dar un valor es `-x#?`, que antes era el tipo de `-x` y ahora niega la tupla de `#?` (error en los
tres); `(-x)#?` es la forma que lo pregunta. En el código de las aplicaciones no aparece ninguna vez. Antes de decidirse,
la celda no tenía `expect` y llevaba `open_finding = "GLB-145"`; la sustituyen las de abajo
**Encontrado por:** el barrido de [`GLB-127`](GLOBAL.md): `>> +v[1]`, y después lo mismo fuera de `>>`
**Motores:** divergen `zytw` = `zyvm` contra `zyjs`

```zymbol
v = [4, 5]
r = -v[1]
>> r ¶
```

| forma | `zytw` = `zyvm` | `zyjs` | `check` |
|---|---|---|---|
| `r = -v[1]` | `negation requires numeric operand, got Array` | `-4` | aviso `unary - on non-numeric type: [Int]` |
| `r = +v[1]` | `unary plus requires numeric operand, got Array` | `4` | aviso |
| `r = !b[1]` | error en ejecución | `#0` | aviso `logical not on non-boolean type: [Bool]` |
| `r = -v$#` | error en ejecución | `-2` | aviso |
| `>> -v$#` | `expected expression, found '$#'` | `-2` | — |
| `r = -f()` | `-6` | `-6` | — |
| `>> -(v[1])` | `-4` | `-4` | — |

### Lo que hay escrito

- `interpreter/IMPLEMENTATION.md` § 10 (la jerarquía de la EBNF) pone el unario **por encima** del postfijo, que es lo
  que hacen los motores Rust. Pero ese documento es derivado: describe el parser, no lo decide (`HOW_TO_CHANGE_ZYMBOL.md`,
  salida 1).
- Los propios motores Rust no lo cumplen con las llamadas: `-f()` es `-(f())`, porque la llamada se reconoce dentro del
  primario.
- El comentario de DI-03 en `parse_output_item_term` lo dejó fuera a sabiendas: *«`>> -(arr$#)` is the form that works,
  and changing that is a precedence question of its own»*.

### Las dos salidas

- **A — el postfijo une más fuerte** (zyjs, y Python, C y JavaScript): `-v[1]` es `-(v[1])`. Cambian los motores Rust en
  `parse_unary` (que hoy termina en `parse_primary_expr`) y `IMPLEMENTATION.md` § 10.
- **B — el unario une más fuerte** (lo escrito en `IMPLEMENTATION.md`): cambia zyjs, y las llamadas de los motores Rust
  pasan a ser `(-f)()`.

Recomendación: **A**. Con B, `-v[1]`, `!b[1]` y `-v$#` no tienen ningún programa correcto: negar una colección es siempre
un error, y el analizador ya avisa de ello. A da a cada una de esas formas el único significado que puede funcionar, y es
el que ya tienen las llamadas en los tres motores.

Una consecuencia que no es del lenguaje: mientras la celda estuvo sin decidir, era lo único que provocaba el aviso
`logical not on non-boolean type` (`!b[1]`), y se quitó de `zyquality/messages/reach.baseline`. Con A, `!b[1]` ya no
avisa, y `reach` lo dio por no provocado. No volvió a la línea base: tiene una celda propia,
`runtime-operators/logical-not-on-a-non-boolean` (`!n` con `n = 7`), como la tenía ya su hermano `unary -`.

### Qué lo sujeta

Seis celdas de `runtime-operators`, cinco con oráculo: `unary-binds-around-a-postfix` (índice, `$#`, clave y `!` sobre
un elemento), `negated-membership-needs-no-parentheses` (`? !vistos$? 5`, la forma que diecisiete sitios escribían
entre paréntesis), `unary-binds-around-a-postfix-in-output`, `unary-in-an-append-argument-does-not-chain`, el control
`unary-and-a-call-unchanged` (`!es_par(3)` y `-2 ^ 2` = 4, como antes) y `unary-over-a-type-query-is-refused`. Con los
motores de antes (el binario anterior y el `zymbol.js` anterior) las cinco que no son el control dan `WRONG`, y
`unary-in-an-append-argument-does-not-chain` también en `zyjs`.

El barrido destapó dos más que no son de precedencia: [`GLB-146`](GLOBAL.md) (la cuenta de `#?` sobre un número
negativo) y [`ZYJS-069`](zyjs.md) (zyjs no comprobaba la colección estricta con un unario como operando).

## GLB-146 — La cuenta de `#?` sobre un número: los motores Rust cuentan el signo y zyjs no

**Estado:** **corregido 2026-10-21** — decidido ese día por el autor: **A, los caracteres de lo que se muestra**, signo
y punto incluidos (`-3` → 2, `2.5` → 3, `-2.5` → 4), entre tres salidas: B, sólo las cifras (cambiaba los tres motores,
6 ficheros del corpus y el ejemplo de `GUIDE.md`), y C, un número cuenta 1 como un Bool (además, 88 manuales). Era lo que
ya contaban los motores Rust, lo que decía el ejemplo `(##., 4, 3.14)` de `GUIDE.md` y lo que fijaban los 20 goldens
del corpus. Cambia zyjs, que cuenta ahora sobre la misma escritura que `>>` (`floatText`): dejaba fuera el signo, y
contaba un Float con la escritura de JavaScript, así que `10000000000000000000000.0` daba 5 y `0.00000015` daba 6,
contra 23 y 10. Cambia la tabla de `GUIDE.md` § 2, que decía «digit count». Verificado en los tres motores con 17 Float
y 7 Int, los extremos incluidos (`1.5e300` → 301, `-9007199254740991` → 17), y bajo `#०९#` y `#٠٩#`: lo mismo en los
tres. Sujeto por `type-symbol/negative-number-count` (con oráculo) y `type-symbol/float-count-is-its-display-length`;
con el `zymbol.js` anterior las dos divergen
**Encontrado por:** el barrido de [`GLB-145`](GLOBAL.md): `(-x)#?`
**Motores:** divergen `zytw` = `zyvm` contra `zyjs`

```zymbol
a = -3
b = 0
c = -2.5
d = 2.5
e = -10
f = "-3"
>> a#? b#? c#? d#? e#? f#? ¶
```

| | `-3` | `0` | `-2.5` | `2.5` | `-10` | `"-3"` |
|---|---|---|---|---|---|---|
| `zytw` = `zyvm` | 2 | 1 | 4 | 3 | 3 | 2 |
| `zyjs` | 1 | 1 | 3 | 3 | 2 | 2 |

`GUIDE.md` § 2 llama a la cuenta de un Int *digit count*, y a la de un Float *digit count of display*. Ninguno de los tres
lo cumple al pie de la letra: los motores Rust cuentan los caracteres del texto (signo y punto incluidos), y zyjs quita el
signo pero cuenta el punto (`2.5` da 3 en los tres, con dos cifras). Hay que decidir qué es la cuenta de un número —las
cifras, los caracteres del texto o las cifras más el punto— y corregir después `GUIDE.md` o los motores. La memoria del
proyecto dice ya que no se pregunte nada por la cuenta de `#?` (*«nunca preguntar por la cuenta de `#?`»*), y esto es una
razón más.

## GLB-147 — Tras `\ x`, volver a asignar `x` dentro de un bloque: la VM recupera la `x` de fuera y el tree-walker y zyjs crean una del bloque

**Estado:** **corregido 2026-10-23** — decidido por el autor ese día, opción B de 4: `\` deja el sitio del nombre, y
una asignación desde cualquier bloque de su entorno fuerte lo devuelve allí (la regla de `GLB-120`, la del estado de un
módulo, para todo nombre). Sujeto por cuatro celdas de `lifetime/`, tres con oráculo
**Encontrado por:** las sondas de G4 (`interpreter/AGENTIC.md`), el 2026-10-23, al comprobar que una asignación vuelve a dar
vida a un nombre destruido
**Motores:** divergen `zyvm` contra `zytw` = `zyjs`

```zymbol
x = 5
\x
n = 0
@ n < 2 {
    n = n + 1
    x = n
}
>> x ¶
```

| programa | `zytw` | `zyvm` | `zyjs` |
|---|---|---|---|
| el de arriba (asignación dentro del cuerpo de un bucle) | `'x' is undefined — did you mean 'x°'` | `2` | `'x' is undefined …` |
| lo mismo dentro de un `!?` (`x = 1` y luego un fallo; `:!` lee `x`) | `'x' is undefined …` | `1` | `'x' is undefined …` |
| `\x`, luego `@ x:1..3 { }`, luego `>> x` (nivel de fichero) | `'x' is undefined …` | `use after destruction …` | `'x' is undefined …` |
| lo mismo con `x` estado de un módulo, en una función suya (`corpus/modules_scope/destruir_estado.zy`, 37) | `3` | `3` | `3` |
| control: `\x`, luego `x = 3` en el mismo bloque, luego `>> x` | `3` | `3` | `3` |

### La pregunta

Tras `\ x`, el nombre no existe. Una asignación en el mismo bloque lo crea de nuevo (el control). Dentro de un bloque
anidado, la regla de siempre es que una asignación a un nombre que no existe fuera crea uno del bloque (`MEM-6`), y eso
hacen el tree-walker y zyjs; la VM, en cambio, reutiliza la `x` de fuera, como si `\` no la hubiera quitado del ámbito.
Hay que decidir cuál de las dos es la del lenguaje:

- **A — un nombre destruido no existe** (el tree-walker y zyjs): una asignación dentro de un bloque crea uno del bloque,
  y leerlo después del bloque es «undefined». Cambia la VM. Es lo que `MEM-6` dice para cualquier otro nombre que no
  existe.
- **B — `\` deja el sitio del nombre** (la VM): una asignación en un bloque anidado lo devuelve a la vida en el ámbito de
  fuera. Cambian el tree-walker y zyjs, y `MEM-6` necesitaría una excepción.

En los dos casos queda la tercera fila: el mismo programa da dos mensajes distintos (`undefined` frente a `use after
destruction`), y eso habría que igualarlo.

El aviso de G4 no depende de la respuesta: en ninguno de estos casos avisa, porque la destrucción no es segura a la
salida del bloque, y no avisar es lo prudente.

### Medido otra vez el 2026-10-23, antes de decidir

Con `zymbol 0.0.11` (`interpreter` en `0d09818`) y `zymbol.js` en `b38bb0f`, sobre lugares y clases de valor, cada lectura
dentro de un `!?` para que un fallo no corte las demás:

| lugar de la asignación tras `\` | `zytw` | `zyvm` | `zyjs` |
|---|---|---|---|
| cuerpo de un `@` mientras, Int | error | `2` | error |
| `?`, String | error | `t` | error |
| cuerpo de un `@` sobre un rango, Array | error | `[3]` | error |
| la variable del propio `@` | error | **error** | error |
| brazo de `??`, Bool | error | `#0` | error |
| `?` dentro de `?` | error | `9` | error |
| `\` en un bloque, `=` en otro hermano | error | `8` | error |
| local de una función, `=` en un `?` | `-1` (el `:!`) | `4` | `-1` |

La VM tampoco era coherente consigo misma: devolvía el nombre con `=` y no con la variable de un bucle ni con una
desestructuración (`#(a: x, …) = d`). Y el estado de un módulo ya hacía B en los tres (`destruir_estado` 37 da `3`): era
lo que el autor decidió en `GLB-120`, *«una variable destruida se puede volver a construir con ese nombre — no es muy
distinto de asignarle `##_`»*. El analizador también suponía B: tras `\ x`, `? #1 { x° = 7 }` avisa *«`°` initializer
is redundant; remove it»*, un consejo que con A habría roto el programa.

Uso real: ninguno. Ni las doce aplicaciones, ni `web/examples`, ni el curso reasignan un nombre dentro de un bloque
después de `\`; en el corpus sólo lo hace `destruir_estado` 37, que no cambiaba con ninguna opción.

### Decisión (2026-10-23)

El autor: **B**, de cuatro (A: un nombre destruido no existe y cambia la VM; C: rechazarlo al analizar, eximiendo el
estado de un módulo; D: aplazarlo a v0.0.12). La regla: **`\` deja el sitio del nombre; una asignación desde
cualquier bloque de su entorno fuerte lo devuelve allí.** Un bloque que no corre y un bucle que da cero vueltas no
devuelven nada: leer el nombre sigue siendo `use after destruction`. Una lambda y una función tampoco: escriben sólo lo
que declaran (`MEM-6`), y el nombre del fichero sigue destruido después de llamarlas.

### Implementado el mismo día

- **tree-walker** (`zymbol-interpreter/src/lib.rs`): `dead_variables` recuerda, de cada nombre, el ámbito del que lo
  quitó el `\`, y `set_variable` lo devuelve a ese ámbito cuando no está a la vista. Cubre `=`, la variable de un bucle,
  las desestructuraciones y el `:!`, porque todos pasan por ahí. Al cerrar un ámbito se olvida lo que murió en él.
- **zyjs** (`Env.set`): la regla que ya valía para `isModuleScope` vale para cualquier entorno que tenga la marca. Y
  `def` borra sólo la marca de su propio entorno: borrarla en todos los padres hacía que la variable de un bucle,
  definida en el ámbito de cada vuelta, se llevara el `\` de fuera, y el bucle ya no tenía qué devolver.
- **VM** (`zymbol-compiler`): `finish_binding` emite `Revive` tras escribir la variable de un bucle (rango, array,
  texto) y cada nombre de una desestructuración, como `compile_assignment` ya hacía con `=`. No cuesta nada a un
  programa que no escribe `\`: sólo se emite para los nombres que algún `\` del cuerpo nombra (`destroyable`).
- **G4** (`zymbol-semantic/src/destroyed.rs` y `destroyedReads`): con B, el aviso de G4 *sí* dependía de la respuesta,
  al revés de lo que decía esta ficha. Tras `\ x`, `@ i:1..3 { ? i > 1 { >> x ¶ }  x = i }` lee desde la segunda vuelta
  lo que dejó la anterior, y G4 lo daba por destrucción segura. Ahora un nombre que el cuerpo asigna en algún punto no
  se considera destruido con seguridad dentro del cuerpo.

**Comprobado:** los 8 lugares de arriba y otros 24 programas (`_`, parámetros, lambdas, funciones, desestructuración por
posición y por clave, `for` sobre array y texto, cero vueltas, `\` dos veces, `\` dentro de un bucle, el `:!`, un local
de módulo) dan lo mismo en los tres motores, y el programa de control (mismo nivel, `\` en un bloque y `=` fuera, lectura
dentro del bloque, lectura tras `\`, `##_`, un bloque que no corre) no cambia. `cargo test`: 1102 pasan, 0 fallan.
Sujeto por `lifetime/assigning-a-destroyed-name-inside-a-block` y `lifetime/a-destroyed-name-keeps-its-place`, las dos
con oráculo; por `lifetime/a-loop-turn-sees-the-earlier-assignment-is-not-warned` (G4), y por
`lifetime/a-lambda-or-a-function-gives-nothing-back`, el control, también con oráculo. Las tres primeras salen en rojo contra el binario y el
`zymbol.js` de antes. Además, la VM de antes falla 5 de las 14 líneas de la segunda contra el oráculo (las tres
variables de bucle y las dos desestructuraciones).

**Lo que queda, y no es esto** (la premisa ya no):

- La premisa lo dice desde el 2026-10-24: el autor añadió al `Normative` de `MEM-8`, en un commit de
  `zymbol-design` que no cambia nada más (`9414170`), *«A destroyed name keeps its place in its strong environment:
  assigning it again, from any block of that environment, gives it back there.»* `MEM-6` hablaba de *«a name its
  strong environment already holds»*, y `GLB-147` existía porque no estaba claro si un nombre destruido sigue «held».
- El precio del arreglo de G4: tras `\ x`, `@ i:1..3 { >> x ¶  x = i }` falla seguro en la primera vuelta, y ya no se
  avisa. Va en la dirección prudente, la de no dar avisos falsos.
- El aviso *«`°` initializer is redundant»* sólo lo dan los dos motores Rust; zyjs no lo daba antes y sigue sin darlo.
  Es anterior a esta ficha.
- *«was destroyed after its last use»* es la redacción de los tres motores para un `\` explícito, aunque suena a la
  liberación automática. No se ha tocado.

## GLB-148 — Un rango dentro de un patrón de lista: `[1..5] =>` tiene tres respuestas

**Estado:** **corregido 2026-10-24** — decidido por el autor ese día, opción A de 4: un elemento de un patrón de lista
puede ser un rango o una comparación, y significa lo que el mismo patrón en un brazo. Sujeto por
`runtime-match-patterns/range-inside-a-list-pattern`, con oráculo
**Encontrado por:** las sondas de G5 (`interpreter/AGENTIC.md`), el 2026-10-24, al probar un rango de Char dentro de una lista
**Motores:** los tres contestan distinto

```zymbol
>> ?? [3] { [1..5] => "lista"  _ => "no" } ¶
>> ?? 3 { [1..5] => "contiene"  _ => "no" } ¶
```

| | `zytw` | `zyvm` | `zyjs` |
|---|---|---|---|
| `[3]` contra `[1..5]` (estructural) | `lista` | `lista` | `ranges can only be used in for-each loops` (al analizar) |
| `3` contra `[1..5]` (pertenencia) | `contiene` | `no` | — |

La gramática de Rust admite un rango como elemento de un patrón de lista (`parse_pattern_primary` dentro de `[ … ]`).
`GUIDE.md` § 7 no lo menciona: un elemento es *«`_`, a nested list pattern, a name whose value is compared, or a
value»*. El tree-walker trata el rango como en cualquier otro sitio; la VM lo ignora al probar la pertenencia, y zyjs no
lo admite. Nada del corpus, de las aplicaciones ni de los ejemplos lo escribe (medido el 2026-10-24).

### La pregunta

- **A** — un elemento puede ser un rango, y significa lo que en un brazo: `[1..5]` contra un escalar es «está en 1..5», y
  contra un array de un elemento, que ese elemento lo está. Cambian la VM (pertenencia) y zyjs.
- **B** — un elemento no puede ser un rango: se rechaza al analizar, como ya hace zyjs. Cambian los dos Rust.

### Medido otra vez el 2026-10-24, antes de decidir

Con `interpreter` en `68da8d5` y `web` en `aa1112a`, sobre rangos de Int (con signo) y de Char, comparaciones, varios
elementos, pertenencia y estructura:

| | qué pregunta | `zytw` | `zyvm` | `zyjs` |
|---|---|---|---|---|
| `?? 3 { [1..5] => … }` | ¿3 está en 1..5? | sí | **no** | rechaza el programa |
| `?? 4 { [1..2, 4..6] => … }` | ¿en alguno de los dos? | sí | **no** | rechaza |
| `?? 'c' { ['a'..'e'] => … }` | un rango de Char | sí | **no** | rechaza |
| `?? [9] { [1..5] => … }` | estructura | no | **sí** | rechaza |
| `?? [3, 7] { [1..5, _] => … }` | estructura con `_` | sí | sí | rechaza |
| `?? 2 { [< 3] => … }` | una comparación | sí | **no** | rechaza |
| `?? [5] { [< 3] => … }` | comparación, estructura | no | **sí** | rechaza |

El analizador que comparten los dos Rust ya trataba el elemento como un rango: `?? "x" { [1..5] => … }` es `range
pattern type Int does not match scrutinee type String`. Nada del corpus, de `reject/`, de las doce aplicaciones, del curso
ni de `web/examples` escribe un rango o una comparación dentro de un patrón de lista.

### Decisión (2026-10-24)

El autor: **A**, de cuatro (B: no se admite, rechazo al analizar en los tres; C: el rango sí y la comparación no; D:
aplazar a v0.0.12). Un elemento de un patrón de lista **significa lo que el mismo patrón en un brazo**: contra un escalar,
la lista es «uno de estos»; contra un array, elemento a elemento. Es la equivalencia que `GUIDE.md` § 7 ya enseñaba
(`['p', 'P']` es `'p' || 'P'`), ahora para todos los patrones que la gramática admite dentro de `[ … ]`: `[1..5, 7]` es
`1..5 || 7`.

### Implementado el mismo día

- **VM** (`emit_pattern_test`, `zymbol-compiler`): los dos caminos de un patrón de lista mandan a `emit_pattern_test`
  cada elemento que trataban con un brazo vacío. En la estructura, un rango, una comparación o una lista anidada se
  probaba como `_`, y por eso `[9]` encajaba con `[1..5]` y `[[9, 2]]` con `[[1, _]]`. En la pertenencia no encajaba
  nunca, tampoco un nombre: `?? 3 { [a] => … }` con `a = 3` iba al `_`.
- **zyjs**: el parser lee un rango o una comparación dentro de `[ … ]` con `parseMatchPatternPrimary`, igual que en un
  brazo y con las mismas comprobaciones, y lo guarda como un elemento `nested`. La pertenencia prueba ahora un `nested` y
  un nombre como `match_stmt.rs`; el `?? 3 { [a] => … }` de arriba también iba al `_` aquí.
- De paso, en zyjs: `checkMatchPattern` no leía el valor de una comparación, y `tope = 3` y luego `?? 2 { < tope => … }`
  avisaba *«unused variable 'tope'»*, un aviso que los dos Rust no dan; tampoco bajaba a un elemento `nested`.

**Comprobado:** las 17 líneas de la celda, los rechazos de tipo (`[1..5]` contra un String, `['a'..'e']` contra un Int)
con su línea y su columna, y el programa de control (pertenencia con valores, estructura con `_`, rangos como
alternativas, comparación en un brazo, lista dentro de lista), igual en los tres motores. Sujeto por
`runtime-match-patterns/range-inside-a-list-pattern`, con oráculo; en rojo contra el binario y el `zymbol.js` de antes,
y la VM de antes falla 9 de sus 17 líneas contra el oráculo.

**Lo que queda, y no es esto:** `||` sigue sin admitirse dentro de una lista (`[1 || 3]` es `expected ']' to close
list pattern` en los tres motores, como dice `GUIDE.md`), y un error (`##Kind`) tampoco.

## GLB-149 — Los analizadores Rust rechazaban una comparación en `??` sobre un parámetro que infieren numérico

**Estado:** **corregido 2026-10-24** — sin decisión que tomar: `Number` es Int o Float todavía sin decidir, un escalar
**Encontrado por:** al dar a zyjs el chequeo de tipo de patrones (`ZYJS-071`), el 2026-10-24
**Motores:** `zytw` y `zyvm`, por el analizador que comparten. `zyjs` lo ejecutaba

```zymbol
signo(x) {
    y = x * 2
    <~ ?? x {
        < 0 => y - 1
        _ => y + 1
    }
}
>> signo(-3) " " signo(4) ¶
```

| | `zytw` = `zyvm` antes | después, y `zyjs` |
|---|---|---|
| el de arriba | `error: comparison pattern requires scalar scrutinee, got Number` | `-7 9` |

`check_pattern_type` admitía en una comparación Int, Float, Char, String, `Any` y `Unknown`, y no `Number`, el tipo que
el analizador da a un parámetro usado en aritmética. Así que `?? x { < 0 => … }` no corría en ninguno de los dos motores
Rust en cuanto la función hacía una cuenta con `x`. Ahora `Number` es uno más.

### Qué lo sujeta

`runtime-match-patterns/comparison-on-a-number-parameter`, con oráculo.

## GLB-150 — `zymbol run --timeout` mataba todos los procesos del usuario en Ubuntu 22.04

**Estado:** **corregido 2026-10-25** — sin decisión que tomar: G3 ya decía qué termina (los comandos de `<\ \>` y lo
que ellos lanzaron), y esto terminaba también todo lo demás
**Encontrado por:** la puerta de GitHub, roja en las siete subidas de `interpreter` desde `662a963` (G3, 2026-10-23),
siempre en «Unit and integration tests», siempre a los 51–54 minutos y siempre con *The hosted runner lost communication
with the server*, sin log. Visto al auditar los documentos el 2026-10-25
**Motores:** `zytw` y `zyvm`, por el CLI que comparten. `zyjs` no tiene `--timeout`

```zymbol
r = <\ "sleep 5" \>
>> r ¶
```

`zymbol run --timeout 0.5` sobre ese programa, en `ubuntu:22.04` (procps 3.3.17), con un `sleep 60` testigo en otro grupo
de procesos y pids de dos cifras que empiezan por 1, binarios estáticos de los dos commits:

| | `11d121d` | después |
|---|---|---|
| código de salida de `zymbol` | 137 — se mató a sí mismo | 124, con su aviso |
| el testigo | muerto | vivo |
| el `sleep 5` | — | terminado con el programa |

`stop_running_commands` terminaba cada comando lanzando `kill -KILL -<pgid>`. procps-ng 3.3 lee `-17` como una opción y
se queda con su primera cifra: hace `kill(-1, SIGKILL)`, que alcanza **todos los procesos del usuario**. En el runner de
GitHub eso es su propio agente, y el job moría sin dejar log. procps 4 (Debian 13, donde se escribió G3) lo lee bien, por
eso pasaba aquí. `--` no lo arregla: procps 3.3 lo rechaza. Ahora es la llamada al sistema, `libc::kill(-pgid, SIGKILL)`,
y nunca con un pgid de 0 o 1.

No era sólo de la integración continua: cualquiera que corriera `--timeout` con un comando en marcha en Ubuntu 22.04 o
Debian 11 y 12 perdía todas sus sesiones.

### Qué lo sujeta

`interpreter/crates/zymbol-cli/tests/cli_timeout.rs`, `ending_a_command_spares_every_other_process`: un proceso fuera del
grupo del comando sigue vivo después de `--timeout`, en los dos motores. Lo corre `cargo test` en la puerta de GitHub,
que es Ubuntu 22.04: el sitio donde falla. Una celda de ZyDDT no puede: pregunta qué imprime un programa, no qué
procesos quedan vivos.

## GLB-151 — Dos workflows publicaban el mismo binario estático aarch64, y una de sus dos sumas no casaba con él

**Estado:** **corregido 2026-10-31** — decisión del autor (la opción recomendada de tres): se retira
`release-aarch64-static.yml`; `release-linux.yml` ya construía ese binario y publica su suma en
`SHA256SUMS_aarch64_linux.txt`
**Encontrado por:** el ensayo de los cuatro workflows de release desde la rama `v0.0.11`, contra un release en borrador
(`v0.0.11-rc1`, nunca publicado), el 2026-10-31, al pasar `sha256sum -c` por **todos** los ficheros de suma
**Motores:** ninguno: es la publicación. Afecta a la descarga `zymbol_lang_vX.Y.Z_aarch64_linux`

Los dos construían `zymbol_lang_v0.0.11_aarch64_linux` con `cross` y lo subían con `--clobber`:

| workflow | subió | su fichero de suma |
|---|---|---|
| `release-aarch64-static.yml` | 18:32Z | `SHA256_aarch64_linux.txt`: `6010008f…` |
| `release-linux.yml` (publica después de verificar el `.deb`) | 18:39Z | `SHA256SUMS_aarch64_linux.txt`: `2706bef7…` |

En la release queda el último que sube, y el orden es fijo: `publish-linux` espera al verify del `.deb`. El binario
publicado era el de `release-linux.yml`, y `SHA256_aarch64_linux.txt` no casaba con él. Hasta la v0.0.10 los dos builds
salían idénticos byte a byte y las dos sumas coincidían; `agents/release_installers.md` ya avisaba de que nada lo
obligaba. En la v0.0.11 dejaron de serlo. Publicada así, la release habría llevado un fichero de suma falso, y quien
verificara la descarga con él la habría visto alterada.

`sha256sum -c SHA256SUMS_*.txt`, la orden que el agente daba para la fase 5, no lo habría visto: no lee `SHA256_*.txt`.

### Qué se cambió

- `interpreter/.github/workflows/release-aarch64-static.yml`, borrado. La release pasa de 17 ficheros a 16: el binario
  sigue, con su suma en `SHA256SUMS_aarch64_linux.txt`.
- `interpreter/packaging/build-release.sh`: los dos comentarios que lo nombraban.
- `agents/release_installers.md` (tres workflows, 16 ficheros, `sha256sum -c SHA256*.txt`) y `agents/web_release.md`
  (cinco ficheros de suma).

### Qué lo sujeta

Ninguna prueba: no hay nada que ejecutar antes de que exista una release. Lo sujeta la fase 5 de
`agents/release_installers.md`, que ahora comprueba cada fichero `SHA256*` de la release contra el fichero que nombra.

---

## GLB-152 — `$^+` y `$^-` no ordenaban los `Char`, y devolvían intacto, sin error, lo que no tiene orden natural

**Estado:** **corregido 2026-11-22** (v0.0.12) — decisiones del autor D-05, D-07 y D-08 de ese día, las tres con la opción
recomendada. Sujeto por `zyquality/corpus/collections/sort_orden_natural.zy`, que pasa igual en los cuatro motores
**Encontrado por:** la sonda de la decisión D-05 (orden del texto, BUG-TET-001 · GAP-TET-002), al barrer el rango de tipos
que pide `zymbol-design/HOW_TO_CHANGE_ZYMBOL.md` § 5 y no sólo el texto, el 2026-11-22
**Motores:** los cuatro (`zytw`, `zyvm`, `zyjs`, `zymbol_vm.js`), que coincidían. Clase 1: los cuatro coinciden y los cuatro
están mal, y ningún diferencial podía verlo

| programa | los cuatro, antes |
|---|---|
| `>> ['b', 'A', 'a'] $^+ ¶` | `[b, A, a]` — intacto |
| `>> ['b', 'A', 'a'] $^- ¶` | `[a, A, b]` — el de entrada, al revés (`zyjs`: `[b, A, a]`) |
| `>> [[2], [1]] $^+ ¶` | `[[2], [1]]` |
| `>> [(2, 1), (1, 2)] $^+ ¶` | `[(2, 1), (1, 2)]` |
| `>> #[3, "a", 1] $^+ ¶` | `[3, a, 1]` — ni siquiera los dos enteros |

`GUIDE.md` decía *«Chars compare by code point»*, y `('b' < 'A')` daba `#0` en los cuatro. Lo que faltaba era el brazo de
`Char` en la comparación natural: `natural_cmp` del tree-walker devolvía `None` y la llamada lo leía como `Equal`;
`vm_natural_cmp` y `naturalCmp` de `zymbol_vm.js` respondían `Equal`/`0` a todo lo que no conocían, y `zyjs` restaba
`a.v - b.v`, `NaN` con dos textos. Un orden en que todo es igual deja el arreglo como estaba, y `$^-`, que ordena y luego
invierte, lo daba al revés. Con arreglos, tuplas, diccionarios o un `#[…]` mezclado pasaba lo mismo, y `<` entre esos
mismos valores ya era un `##Type` (*cannot compare values with operator '<': Array and Array*).

### Qué se decidió

- **D-05:** el texto se ordena por punto de código en los cuatro motores (lo que ya hacían tres; `zyjs` es BUG-TET-001).
- **D-07:** `$^+` **no** usa la lectura numérica de `<` (`"10" > "9"`). Mezclada con textos que no son números no es un
  orden total —`"2" < "10"`, `"10" < "1a"` y `"1a" < "2"` forman un ciclo— y el comparador `$^ (x, y -> x < y)` da
  `[1a, 2, 10]` o `[2, 10, 1a]` según el orden en que entren los mismos tres textos. Python, el oráculo, ordena
  `["10", "9", "100"]` como `['10', '100', '9']`, que es lo que da `$^+`.
- **D-08:** dos elementos sin orden natural entre ellos son un `##Type`, levantado antes de mover nada, como `<`.

### Corrección (2026-11-22)

El orden natural existe entre números (Int y Float juntos), entre textos, entre caracteres y entre Bools. Los cuatro motores
comprueban primero el arreglo —el primer elemento y el primero que no es de su clase, o los dos primeros si su clase no
tiene orden— y nombran esa pareja, que no depende del algoritmo de ordenación y es por eso la misma en los cuatro:

| motor | dónde |
|---|---|
| `zytw` | `natural_kind`, `natural_unordered` y el brazo `Char` de `natural_cmp`, en `crates/zymbol-interpreter/src/collection_ops.rs` |
| `zyvm` | `vm_natural_kind`, `vm_natural_unordered` y el brazo `Char` de `vm_natural_cmp`, en `crates/zymbol-vm/src/lib.rs` |
| `zyjs` | `naturalKind`, `naturalUnordered`, `naturalCmp` y `cmpCodePoint`, en `web/src/zymbol/zymbol.js`; `$^-` ordena y luego invierte, como los demás |
| `zymbol_vm.js` | `naturalUnordered` y el brazo `T_CHAR` de `naturalCmp`, en `web/src/zymbol/vm/values.js`; la comprobación, en `ArraySort` de `vm/machine.js` |

| programa | los cuatro, ahora |
|---|---|
| `>> ['b', 'A', 'a'] $^+ ¶` | `[A, a, b]` |
| `>> ['b', 'A', 'a'] $^- ¶` | `[b, a, A]` |
| `>> [[2], [1]] $^+ ¶` | `##Type($^+ cannot order Array and Array` + `help: give the order with a comparator: $^ (a, b -> …))` |
| `>> #[3, "a", 1] $^+ ¶` | `##Type($^+ cannot order Int and String …)` |
| `>> [[1]] $^+ ¶`, `>> [] $^+ ¶` | `[[1]]`, `[]`: sin dos elementos no hay nada que comparar ni que rechazar |

### Qué no cubre

`NaN`: sigue ordenándose como igual a todo, como antes, en los cuatro. No se decidió nada sobre él.

### Qué lo sujeta

`zyquality/corpus/collections/sort_orden_natural.zy` y su golden: textos con mayúsculas, acentos, cirílico y un carácter
fuera del plano básico, textos numéricos frente a `<`, caracteres, los casos de menos de dos elementos y los cinco
rechazos, uno de ellos capturado por su familia (`:! ##Type`). Y
`zyquality/corpus/errors/runtime/sort_sin_orden_natural.zy`, el mismo rechazo sin capturar, que es lo que
`zyquality/messages/reach.py` lee.

### Lo que salió al sujetarlo

`reach.py` emparejaba los diagnósticos línea por línea, y un mensaje que lleva su ayuda dentro (`"…\nhelp: …"`) sale en
dos líneas: ninguno podía verse provocado. Los siete que había estaban en `messages/reach.baseline` como «nada lo
provoca», con ficheros del corpus que los provocaban. Ahora une la línea del diagnóstico con la línea `help:` que la sigue;
los siete salieron de la línea base con `--prune`.

---

## GLB-153 — `zymbol fmt` escribía `>>|  {`, con dos espacios, en todo programa con un bloque TUI

**Estado:** **corregido 2026-11-22** (v0.0.12) — sin decisión que tomar. Sujeto por
`test_format_tui_block_and_key_input` en `crates/zymbol-formatter/src/lib.rs`
**Encontrado por:** el formateo de `zyquality/tui/keys_mods.zy` al construir D-14, el 2026-11-22
**Motores:** ninguno: es el formateador, que comparten la CLI y el LSP

| programa | `zymbol fmt` daba | da |
|---|---|---|
| `>>| {` ⏎ `    >> "a" ¶` ⏎ `}` | `>>|  {` | `>>| {` |

El brazo de `Statement::TuiBlock` escribía `">>| "` y luego llamaba a `format_block`, que ya pone el
espacio delante de `{` (`open_brace`). Todos los demás bloques escriben su operador sin espacio y
dejan el espacio a `format_block`.

**Por qué nada lo veía.** El resultado es idempotente: formatear `>>|  {` vuelve a dar `>>|  {`, y
eso es lo que miran las propiedades de `zyquality/fmt/`. ZyFmtCheck sólo compara sus propias
reglas, y ningún golden guarda un programa formateado con `>>|`. Una salida mal formada y estable
pasa todas esas comprobaciones.

### Corrección (2026-11-22)

`self.output.write(">>|")`, sin el espacio, en `crates/zymbol-formatter/src/visitor.rs`.

---

## GLB-154 — Liberar un valor anidado millones de niveles desbordaba la pila

**Estado:** **corregido 2026-12-16** (v0.0.12) — sin decisión que tomar. Sujeto por
`a_deep_array_is_released_without_recursion` y `a_deep_dictionary_is_released_without_recursion`
en `crates/zymbol-common/src/nest.rs`, y por `tests/deep_release.rs` de `zymbol-vm` y de
`zymbol-interpreter`, que construyen y liberan un millón de niveles en un hilo con 256 KiB de pila
**Encontrado por:** las sondas de memoria de D-35 en la Raspberry Pi, el 2026-12-15
(`a = [a, a, a, a]` en `@ { }`, capturado como `##Memory`, abortaba después al liberar)
**Motores:** zyvm y zytw; zyjs y zymbol_vm.js no, porque su recolector no recurre

```zymbol
a = [1]
n = 0
@ 10000000 { a = [a]
              n = n + 1 }
>> "built " n ¶
```

| motor | daba | da |
|---|---|---|
| zyvm | `built 10000000` y, al terminar, `fatal runtime error: stack overflow, aborting`, estado 134 | `built 10000000`, estado 0 |
| zytw | lo mismo a los 40 000 000 niveles | `built 40000000`, estado 0 |

Con `d = #(k: d)` o `t = (t, 1)` pasaba igual en la VM. No hace falta presión de memoria: diez
millones de niveles caben en unos cientos de MiB. La liberación derivada de Rust baja un marco de
pila por nivel —`Rc` → `Vec<Value>` → `Value` → `Rc`…—, y la pila del programa (64 MiB) se acaba
mucho antes que la memoria.

**Por qué nada lo veía.** Ningún programa del corpus anida más de unas decenas de niveles, y el
aborto llega después de la última salida: el texto impreso coincide y sólo cambia el estado.

### Corrección (2026-12-16)

El contenido de las colecciones es ahora `zymbol_common::Items` (arreglos, tuplas, capturas) y
`zymbol_common::Dict` (diccionarios), envoltorios de `Vec` e `IndexMap` con un `Drop` propio.
Cuentan por hilo cuántas liberaciones de colecciones hay en curso; hasta 256 la liberación es la
derivada, y más allá los elementos que son el último dueño de una colección se sacan a una lista y
se vacían uno a uno, de modo que ninguna liberación desciende. Poner el `Drop` sobre `Value`
habría roto 109 sitios que mueven campos fuera de un valor (38 en la VM, 71 en el TW); el
envoltorio sólo tocó los constructores. Una primera versión miraba cada elemento al liberar y
costaba un 2 % de instrucciones a la VM en `zyquality/bench/`; con el contador por colección, el
coste quedó entre 0 y +0,3 % (callgrind, mediana de tres por la semilla aleatoria del hash).

## GLB-155 — `zymbol-lsp` no terminaba con `exit`: cada `zyq suite` dejaba dos servidores vivos

**Estado:** **corregido 2026-12-16** (v0.0.12) — sin decisión que tomar. Sujeto por
`crates/zymbol-lsp/tests/initialize_smoke.rs`: `exit_ends_the_server_with_the_pipe_still_open`
(un cliente que no ofrece nada, `shutdown` y `exit` sin cerrar stdin: el servidor termina con 0),
`exit_without_shutdown_is_code_1` e `initialize_handshake_over_stdio` (un cliente como VS Code
sigue recibiendo el registro del vigilante de ficheros)
**Encontrado por:** el conteo de procesos tras `zyq suite`, el 2026-12-15: 58 `zymbol-lsp`
huérfanos en la x86, colgados de `systemd --user`; el 2026-12-16 eran 64, el más viejo de 23 días
**Motores:** el servidor de lenguaje (`zymbol-lsp` y `zymbol lsp --stdio`); ningún motor de ejecución

Un cliente que anuncia `capabilities: {}`, manda `initialize`, `initialized`, `shutdown` y `exit`,
y deja su extremo de la tubería abierto —lo que el protocolo permite—:

| servidor | daba | da |
|---|---|---|
| `zymbol-lsp` | seguía vivo, para siempre | termina, estado 0 |
| ídem, `exit` sin `shutdown` | seguía vivo | termina, estado 1 |
| ídem, sin `initialized` | seguía vivo hasta que el cliente cerraba stdin | termina con `exit` |

Eran dos defectos que se sumaban:

1. **`initialized` esperaba una respuesta que nunca llega.** Registraba el vigilante de ficheros
   (`client/registerCapability`) y esperaba la respuesta del cliente sin mirar si el cliente
   ofrecía registro dinámico (`workspace.didChangeWatchedFiles.dynamicRegistration`). Un cliente
   que no lo ofrece no responde; el manejador quedaba colgado y, detrás de él, el `exit`.
2. **tower-lsp 0.20 sólo ve el `exit` al leer el mensaje siguiente.** Marca el servicio como
   terminado, pero su bucle de lectura está parado en stdin hasta que llega otro mensaje o el
   cliente cierra la tubería; y al soltar el runtime, tokio espera al hilo bloqueado en esa lectura.

**Por qué nada lo veía.** Los dos arneses que lanzan el servidor (`zyquality/lsp/lsp_parity.py` y
`web/tests/test_lookalike.mjs`) pasaban: comparaban diagnósticos, y lo que dejaban detrás no era
asunto de nadie. La prueba de humo de Rust respondía al registro y cerraba stdin antes de esperar,
es decir, codificaba el rodeo: su comentario decía que había que cerrar la tubería «para que el
`exit` surta efecto». Y VS Code, que sí ofrece registro dinámico y cierra la tubería, nunca lo
sufría. Un huérfano además retenía el binario: `scp` no podía sobrescribirlo en la Raspberry Pi.

### Corrección (2026-12-16)

El vigilante se registra sólo si el cliente dice aceptarlo. Un envoltorio de `tower::Service`
(`ExitWatch`) avisa a `run()` cuando pasa un `exit`, y `run()` —que ya no vuelve— termina el
proceso: 0 tras `shutdown`, 1 sin él, como pide el protocolo. Los dos arneses cierran como manda el
protocolo (`shutdown`, su respuesta, `exit`, cerrar la tubería) y matan al servidor si a los 5 s
sigue ahí. Tras una `zyq suite` completa quedan 0 procesos; antes, 2 por corrida.

## GLB-156 — Leer entero un archivo mayor que el límite terminaba el proceso dentro de `!?`

**Estado:** **corregido 2026-12-17** (v0.0.12) — sin decisión que tomar: D-35 ya prometía un
`##Memory` que `!?` captura. Sujeto por `a_file_larger_than_the_limit_is_caught_before_it_is_read`
en `crates/zymbol-cli/tests/cli_memory.rs` (un archivo disperso de 1 GiB bajo `--max-memory 256MiB`,
los dos motores) y por la sonda `p9_read_huge.zy` de `zyquality/stress/` (grupos `files` y `cgroup`)
**Encontrado por:** las sondas de lectura de archivos grandes del 2026-12-17, pedidas por el autor
para GAP-ZET-002 (ZyETL: no hay lectura incremental)
**Motores:** zyvm y zytw; los del navegador leen de un sistema de archivos virtual en memoria

```zymbol
<# std/io => io
>< args
!? { t = io::read(args[1])
     >> "read " t$# ¶ } :! { >> "caught: " _err ¶ }
>> "after" ¶
```

Con un archivo de 1 GiB o de 4 GiB, dentro de un cgroup de 1 GiB:

| motor | daba | da |
|---|---|---|
| zyvm, zytw | `error: out of memory: 3.9 GiB more would pass the program's limit of 1 GiB — stopped`, estado 1; ni `caught:` ni `after` | `caught: ##Memory(out of memory: 3.9 GiB more would leave 0 B of the program's limit of 1 GiB)` y `after`, estado 0 |

`io::read_bytes` igual, y además pedía el doble del archivo: el `Vec<u8>` leído y el texto de un
`Char` por byte, construido sin conocer su tamaño. Uno de 256 MiB no cabía en 1 GiB.

**Por qué.** `std::fs::read_to_string` pide de una vez todo el tamaño del archivo. Una petición que
por sí sola pasa la pared sólo se puede rechazar desde el asignador, y desde ahí lo único posible es
terminar el proceso. `$*` ya preguntaba el tamaño antes de pedir la memoria (`memory::admit`) y por
eso daba un `##Memory` capturable; la lectura de un archivo, cuyo tamaño también se conoce antes, no.

### Corrección (2026-12-17)

`zymbol_common::filepart::admit_whole` pregunta el tamaño del archivo antes de leerlo, en los dos
motores. `text_of_bytes` dimensiona el texto antes de construirlo y, si el archivo es ASCII, se
queda con el búfer leído sin copiarlo: `read_bytes` de un CSV ASCII de 256 MiB ocupa ×1,03 del
archivo, y uno con `ñ` sigue en ×2,1 (el búfer y el texto a la vez), pero ya cabe en 1 GiB. Un
archivo mayor que la memoria no se lee entero sino por partes (D-36).

## GLB-157 — Dentro de un cgroup, el kernel mataba el programa antes que el vigilante

**Estado:** **corregido 2026-12-17** (v0.0.12) — sin decisión que tomar. Sujeto por
`a_small_own_wall_keeps_a_band_two_readings_wide` y `max_itself_is_never_crossed` en
`crates/zymbol-common/src/memory.rs`, y por la sonda `p11_file_lines.zy` del grupo `cgroup` de
`zyquality/stress/` (un archivo de 256 MiB escrito, leído y cortado en líneas dentro de un cgroup de
1 GiB: el binario anterior muere por SIGKILL, el actual lo captura; `oom_kills` tiene que ser 0)
**Encontrado por:** las mismas sondas del 2026-12-17; el escritorio del autor mostró «Aplicación
detenida: la memoria del dispositivo está casi llena» por cada una
**Motores:** zyvm y zytw

```zymbol
<# std/io => io
>< args
!? { t = io::read(args[1])
     ls = t $/ "\n"
     >> "lines " ls$# ¶ } :! { >> "caught: " _err ¶ }
>> "after" ¶
```

Con un CSV de 256 MiB y `systemd-run --user --scope -p MemoryMax=1G -p MemorySwapMax=0`:

| motor | daba | da |
|---|---|---|
| zyvm, zytw | nada en la salida; SIGKILL del kernel (`oom-kill` en el registro de systemd), estado −9 | `caught: ##Memory(out of memory: 125 MiB of the program's limit of 1 GiB is left)`, `after` |

**Por qué.** La pared propia del programa (un cgroup, `--max-memory`, `ulimit`) tenía margen duro
0: sólo rechazaba la petición que por sí sola no cabía. El vigilante lee el sistema cada 16 MiB
pedidos, y entre dos lecturas las peticiones pequeñas llegaban a `memory.max`: el kernel no espera
a la lectura siguiente. Hace falta que al cgroup se le cobre algo además del programa —el archivo
recién leído o escrito—: un texto del mismo tamaño construido en memoria no lo reproduce, y se
detenía limpio. Lo que ocupa un programa crece además más deprisa que lo
que pide cuando los bloques son pequeños, porque el asignador redondea cada uno. Con `--max-memory`
el vigilante es la pared y no hay kernel que llegue antes, así que ahí paraba limpio, con estado 1.

**Comprobado, no supuesto.** Se compiló el código anterior con **sólo** el margen y se repitió el
caso dos veces en cada motor: el binario anterior murió las cuatro veces por SIGKILL (estado −9);
con el margen, las cuatro terminaron en una parada limpia, estado 1 y el mensaje de Zymbol. Lo que
la vuelve capturable es GLB-158.

### Corrección (2026-12-17)

La pared propia tiene un margen duro de dos lecturas (32 MiB, nunca más de un cuarto del límite), y
la banda blanda empieza encima de él y mide al menos cuatro lecturas: para 1 GiB, duro a 32 MiB y
blando a 160; para 256 MiB, a 32 y 96. Las cuatro lecturas salieron de la prueba de GLB-158 bajo
`--max-memory 256MiB`: con dos, el TW cortando líneas pidió de una vez los 32 MiB del arreglo de
partes, saltó la banda entera y se detuvo en la línea dura. La parada dentro del margen dice ahora
lo que queda y cuál es el margen (`… would leave 20 MiB of the program's limit of 1 GiB, under its
margin of 32 MiB — stopped`); la de una petición que de verdad pasa el límite sigue diciendo
`would pass`. `zymbol-design/MEMORY_LIMITS.md` M-3 lo recoge.

## GLB-158 — Una sola operación que construye millones de valores no dejaba lanzar el `##Memory`

**Estado:** **corregido 2026-12-17** (v0.0.12) para `$/`, sus formas fusionadas de la VM e
`io::read_lines`; el resto de operaciones nativas no se ha auditado (`MEMORY_LIMITS.md` § 4).
Sujeto por `cutting_a_text_into_lines_is_caught_inside_the_cut` en
`crates/zymbol-cli/tests/cli_memory.rs` y por la sonda `p10_split_lines.zy` de `zyquality/stress/`
**Encontrado por:** las mismas sondas del 2026-12-17
**Motores:** zyvm y zytw

El programa de GLB-157 con `--max-memory 1GiB` en lugar del cgroup:

| motor | daba | da |
|---|---|---|
| zyvm | `error: out of memory: 36 B more would pass the program's limit of 1 GiB — stopped`, estado 1 | `caught: ##Memory(out of memory: 120 MiB of the program's limit of 1 GiB is left)`, `after` |
| zytw | lo mismo con `64 B` | `caught: ##Memory(… 55 MiB …)`, `after` |

Y contra la pared del sistema (una reserva que deja 1 GiB por encima), el corte cruzaba la línea
blanda sin que nadie lo dijera: el programa imprimía `lines 7080001` y `after`. Ahora da su
`##Memory`.

**Por qué.** Los motores lanzan el `##Memory` pendiente en cada llamada y en cada vuelta de bucle.
`$/` es una sola operación nativa que hace siete millones de peticiones sin llamada ni vuelta de
bucle en medio: cruzaba la línea blanda y seguía hasta la dura, donde ya no se captura nada.

### Corrección (2026-12-17)

`zymbol_common::memory::within(n)` mira cada 1024 valores si hay un `##Memory` pendiente y, si lo
hay, la operación lo devuelve y suelta lo que había construido. Lo usan `$/` en los dos motores,
`StrSplitMap`, `StrSplitFilter` y `StrSplitReduce` en la VM (también en los resultados que
acumulan), e `io::read_lines`.

## GLB-159 — Dentro de un cgroup, el vigilante contaba como espacio la caché sucia de un archivo recién escrito

**Estado:** **corregido 2026-12-18** (v0.0.12) — sin decisión que tomar: la regla de M-1 (la caché
inactiva se recupera antes de matar) no cambia; se acredita sólo la parte que de verdad se puede
recuperar. Sujeto por `only_clean_cache_the_group_holds_is_room` en
`crates/zymbol-host/src/memory.rs` y por el grupo `cgroup` de `zyquality/stress/` en los runners de
GitHub (trabajo `trace` de `interpreter/.github/workflows/stress.yml`)
**Encontrado por:** la batería de D-35 en los runners de GitHub, la noche del 2026-12-17 al 18, a
pedido del autor
**Motores:** zyvm y zytw

La sonda `p11_file_lines.zy` de GLB-157 —un archivo de 256 MiB escrito, leído enseguida y cortado
en líneas dentro de un cgroup de 1 GiB (`MemoryMax=1G`, `MemorySwapMax=0`)—, que en la estación de
trabajo se capturaba:

| dónde | daba | da |
|---|---|---|
| runners Linux x86_64 y aarch64, glibc y musl, la batería completa | SIGKILL del kernel (`oom_kills=1`) en 8 muestras de 8 (la VM en 7, el TW en 1) | |
| el grupo `cgroup` solo, cinco rondas en cada arquitectura | SIGKILL de la VM 10 de 10 | `caught: ##Memory(…)` en 6 rondas de 6, ambos motores, `oom_kills=0` |
| p11 sin leer `memory.stat` desde fuera | SIGKILL 10 de 10 | `caught: ##Memory(out of memory: the next step, 512 MiB more, would leave 0 B of the program's limit of 1 GiB)` 8 de 8 |

**Por qué.** La pared de un cgroup se calculaba como `memory.max − (memory.current −
inactive_file)`: la caché inactiva se recupera antes de matar. Pero una página escrita y todavía
no bajada a disco (`file_dirty`, `file_writeback`) también es caché inactiva, y no se puede
recuperar hasta que el disco la tiene. p11 lee el archivo justo después de escribirlo: sus 256 MiB
de caché siguen sucios, el vigilante los cuenta como espacio, el corte en líneas crece hasta
ocuparlos, y el kernel, que no puede soltarlos a tiempo, mata.

**Comprobado, no supuesto** (`zyquality/stress/trace.py`, que corre la sonda en un scope propio y
lee el cgroup cada 20 ms; `p11c`, que deja una marca tras cada etapa):

- La muerte llega después de `stage_3_read`: en el corte, no al escribir.
- Leyendo `memory.stat` cada 20 ms desde fuera, p11 se capturó 28 veces de 28; leyendo sólo
  `memory.current`, murió 10 de 10. Lo que cambia no es lo que ve el vigilante sino el ritmo: con
  esas lecturas el programa tarda el doble (1,3–2,0 s frente a 0,5–0,7 s), lo bastante para que el
  kernel baje el archivo a disco. Con `sync` entre escribir y leer (`p11b`) se capturó siempre.
- **Una primera corrección no bastó** (`7c39d00`): suponía que `memory.stat` llegaba desactualizado
  y acotaba la caché acreditada por `memory.current` menos la memoria residente del programa. En
  los runners, el grupo `cgroup` siguió matando p11 en las seis rondas. La cota se queda, porque es
  cierta; no era la causa.

### Corrección (2026-12-18, `2e8eea4`)

Se acredita sólo la caché inactiva **limpia** —`inactive_file − file_dirty − file_writeback`—, y
nunca más de lo que `memory.current` tiene además de la memoria residente del propio programa
(`/proc/self/statm`). Un programa que lee muchos archivos sigue teniendo su caché como espacio; uno
que acaba de escribir uno grande no cuenta como espacio lo que todavía no está en disco.
`zymbol-design/MEMORY_LIMITS.md` M-1 lo recoge.

## GLB-160 — En macOS, la pared del sistema no detiene a un programa que crece

**Estado:** **corregido 2026-12-19** (v0.0.12) — la opción C (D-38 en
`interpreter/ROADMAP_V0012_ES.md`), decidida el 2026-12-18 y completada el mismo día con la
capacidad del compresor; confirmada en los runners de macOS (corrida 50481947979)
**Encontrado por:** la batería de D-35 en los runners macOS arm64 de GitHub (`macos-15`, 7 GiB de
RAM), la noche del 2026-12-17 al 18, a pedido del autor
**Motores:** zyvm y zytw (el lector de macOS de `zymbol-host`)

Un grupo de `zyquality/stress/` por runner (`stress.yml`, trabajo `macos`):

| grupo | resultado |
|---|---|
| `defaults` | p1, p2, p3, p6 capturados; **p5 matado por el sistema** a los 67 s con la swap crecida 5,3 GB; **p7 sin detener** hasta el tope de 300 s, con la swap crecida **21,8 GB**; **p8 matado por el sistema** a los 27 s con 5,7 GiB «disponibles» |
| `engines` | p3 capturado; p5 del TW matado (swap +6,2 GB); p7 del TW sin detener |
| `swap`, `reserve0`, `max` | p7 sin detener (swap hasta +21,7 GB); p8 matado por el sistema |
| `concurrent` | 8, 16 y 8 sin reserva: **ninguna de 32 copias capturada**, todas al tope, swap +21,8 GB |
| `doubling` | **el runner perdió la comunicación** («The hosted runner lost communication with the server»): ocho programas duplicándose a la vez lo tumbaron. La corrida completa de la batería en un solo runner también lo perdió, tras 2 h 07 min |
| `files`, `deep`, `admin` | todo capturado o terminado: una petición grande sola se prevé, y **la pared propia** (`max`, `--max-memory`) funciona |

**Por qué.** El lector de macOS lee lo disponible como `kern.memorystatus_level × hw.memsize`
(M-1). En los runners ese nivel no bajó nunca de un tercio de la memoria (2,2–2,4 GiB «disponibles»
como mínimo, contra una reserva de 716 MiB): macOS mantiene el nivel comprimiendo páginas y
haciendo crecer la swap en disco, que no tiene tope. Es el mismo mecanismo que en Linux llevó a
descontar la swap que paga el sistema (M-1, 2026-12-16), regla que `MEMORY_LIMITS.md` § 4 ya
decía no aplicada en macOS ni Windows. Y el sistema mata (p8: bloques de texto muy comprimibles)
cuando el compresor se llena, con el nivel todavía alto.

| Opción | Qué es | Contra |
|---|---|---|
| A | Aplicar en macOS la regla que ya rige en Linux: descontar lo que la swap del sistema creció en la racha en curso (`vm.swapusage`, por `sysctlbyname` sin asignar) | no ve al compresor: p8 y p5 seguirían muriendo |
| B | Leer la presión que el propio macOS usa para matar: `kern.memorystatus_vm_pressure_level` (normal, aviso, crítico): `##Memory` en aviso, parada en crítico | una señal de tres valores, no una cantidad: el mensaje no puede decir cuánto queda |
| **C** (recomendada) | A y B juntas: la swap pagada se descuenta y la presión de aviso dispara el `##Memory` aunque la cantidad parezca alta | dos lecturas más en el vigilante; hay que medirla en el runner antes de darla por buena |
| D | Para la v0.0.12 alpha, documentarlo como límite conocido de macOS (sólo la pared propia y las peticiones grandes protegen) y construir C en la v0.0.13 | una alpha pública que en macOS no protege la máquina |

Programa de control: `zyquality/stress/probes/p7_random_blocks.zy` con los valores por omisión en
una Mac de 7 GiB; hoy crece hasta el tope con la swap en +21 GB; con A o C terminaría en `##Memory`.

**Tras la opción C (2026-12-18, corrida 50285283216).** En macOS todos los grupos en verde salvo
p8 en `defaults`, `swap` y `reserve0`, todavía matado por el sistema: p5 y p7 ya se capturan por
el aviso de presión, `doubling` 16/16 y `concurrent` 32/32.

**El trazador** (`zyquality/stress/trace_mac.py`, trabajo `trace-macos`, corrida 50297419236)
dijo por qué. El kernel lo escribe en el registro unificado las tres veces (VM dos, TW una):

```
memorystatus: {"compressor_exhausted": 1, "zone_map_is_exhausted": 0, "swap_low": 0, "swap_exhausted": 0}
memorystatus: killing due to "vm-compressor-space-shortage" - compression_ratio=51
memorystatus: killing largest compressed process zymbol [8195] 42471 MB
```

p8 escribe bloques de una sola letra, que se comprimen ×51: la RAM no se acaba nunca
(`memorystatus_level` en 76–81 %, presión 1, «normal», hasta el final). Lo que se llena es el
compresor, que tiene un tope en **páginas**: `vm.compressor_segment_pages_compressed_limit` =
2 931 596 páginas de 16 KiB, 45 806 MiB. Las últimas lecturas antes de las dos muertes de la VM
fueron 44 855 y 44 703 MiB: el **98 %**, el `c_segment_pages_compressed_nearing_limit` de XNU.

**Lo completado (el autor, 2026-12-18: «continuemos con el proceso recomendado»).** El lector de
macOS lee también lo que le cabe al compresor, `(98 % de vm.compressor_segment_pages_compressed_limit
− vm.compressor_segment_pages_compressed) × hw.pagesize`, en `Reading.compressor`, y el vigilante
lo trata como una pared con la banda del sistema (`Cause::Compressor`): `##Memory` bajo la reserva,
parada bajo la mitad, con mensaje propio («the memory compressor has room for X left, under the
reserve of Y»). `mem::available()` nunca da más que ese hueco. No es un caso de laboratorio: un
búfer de bytes en cero (`0x00 $* n`, D-27) se comprime igual de bien.

Programa de control: `zyquality/stress/probes/p8_text_blocks.zy` con los valores por omisión en
`macos-15`; hoy lo mata jetsam a ~44,9 GB comprimidos; con el hueco del compresor terminaría en
`##Memory`.

**CORREGIDO (2026-12-19).** Primero el trazador (corrida 50478422279, intérprete `1a35fce`): p8
capturado las tres veces, VM dos y TW una, con 676–709 MiB de hueco en el compresor; p7 por el
aviso de presión; ninguna muerte de jetsam en el registro del kernel. Después la batería completa de
macOS (corrida 50481947979, los diez grupos):

| grupo | resultado |
|---|---|
| `defaults` | 7 de 7 capturados, p5, p7 y p8 incluidos; p8 por el compresor («has room for 695 MiB left, under the reserve of 716 MiB») |
| `engines` | 3 de 3 capturados en el TW, p5 y p7 incluidos |
| `swap` | swap_p7 y swap_p8 capturados |
| `reserve0` | r0_p7, r0_tw_p7, r0_swap_p7 capturados; r0_p8 **detenido por el vigilante** en la pared del compresor (estado 1, «— stopped»): sin reserva no hay franja para el `##Memory`, y es lo diseñado |
| `concurrent` | 32 de 32 capturados |
| `doubling` | 16 de 16 capturados; el runner ya no se pierde |
| `files`, `deep`, `max`, `admin` | sin cambios: todo capturado o terminado |

En ningún grupo mató el sistema un proceso (`system_kills=0` en todas las filas), y el veredicto de
cada grupo es 0 fallidas, 0 conocidas. La puerta de GitHub del mismo commit, en verde.

Queda, fuera de este hallazgo: con la reserva en 0, la parada dice «under half the reserve of 0 B»,
redacción que comparte con la pared del sistema; el tamaño pedido no cabe y el mensaje debería
decirlo así, como ya lo dice la pared propia («would pass the program's limit»). **Corregido el
2026-12-21**: cuando lo pedido es más de lo que hay, la parada dice «15 MiB more does not fit in
what the system has left — stopped» (o «what the memory compressor has left»), sin nombrar la
reserva.

## GLB-161 — Un `>>` sin `¶` no terminaba ante `!?`, `\`, `:=`, `@!`, `@>`, `><` ni `#०९#`

**Estado:** **CORREGIDO 2026-12-25** — sin decisión que tomar: ninguno de esos signos puede empezar una expresión, así
que todo programa que cambia era antes un error de sintaxis
**Encontrado por:** los oráculos de ZEBOL, con `!?` (2026-12-24); los otros seis, al recorrer la lista
**Motores:** los cuatro

```zymbol
>> "a"
!? { >> "b" ¶ } :! { }
```

Un salto de línea no termina un `>>` (2026-09-25): lo termina `¶`, `\\`, `}`, `;`, otro `>>` o lo que empieza una
sentencia. Esa última lista estaba escrita a mano en los dos analizadores y le faltaban siete entradas; cada una se leía
como otro elemento de la salida: `expected expression, found '!?'`.

Lo sujeta `zyquality/corpus/output/12_statement_after_output.zy`.

## GLB-162 — `#.N` redondeaba el valor binario y no lo que se ve escrito

**Estado:** **CORREGIDO 2026-12-25** — decisión D-06 de la v0.0.13
**Encontrado por:** los oráculos de ZEBOL (2026-12-24)
**Motores:** los cuatro, y `zymbol.js` además divergía

| | v0.0.12 | ahora |
|---|---|---|
| `#.2\|1.005\|` | `1` | `1.01` |
| `#.2\|0.285\|` | `0.28` | `0.29` |
| `#.2\|2.675\|` | `2.68`, y `2.67` en `zymbol.js` | `2.68` |
| `#.400\|1.5\|` | infinito entre infinito | `1.5` |

La regla vive en `zymbol_common::num::round_written` y en `roundWritten` (`web/src/zymbol/vm/format.js`): redondea las
cifras más cortas que vuelven a leerse como el mismo número, que son las que escribe `>>`, con la mitad alejándose del
cero. `#,.N` la sigue, porque es el mismo redondeo con separadores.

**Lo mismo en `#!N` y `#^.N`** (D-08 y D-09, el mismo día): `#!2|0.29|` era `0.28` en los cuatro, porque `0.29 × 100` es
`28.999…`, y ahora es `0.29`; `#^.1|1.25|` era `1.2e0`, la mitad al par, y ahora es `1.3e0`.

Lo sujetan `zyquality/corpus/casts/round_reads_what_is_written.zy` y las pruebas de `num.rs`.

## GLB-163 — Un error en `:>` tapaba el que ya estaba saliendo

**Estado:** **CORREGIDO 2026-12-25** — decisión D-07 de la v0.0.13, que cambia la regla anterior
**Encontrado por:** los oráculos de ZEBOL (2026-12-24)
**Motores:** los cuatro

```zymbol
!? {
    !? { >> 10 / 0 ¶ } :> { a = [1]  >> a[9] ¶ }
} :! { >> _err ¶ }
```

Salía `##Index`, el fallo de la limpieza; ahora sale `##Div`, la causa, con la línea donde ocurrió. Si no salía ningún
error, sale el de la limpieza, como antes. En las VM es una instrucción nueva, `TryCause`.

Lo sujetan tres celdas `error-in-finally-…` de `error-flow` y
`zyquality/corpus/errors/catchable/finally_no_tapa_la_causa.zy`.

## GLB-164 — `@!` dentro de un `:>` sin error pendiente: la VM sale del bucle y el tree-walker no

**Estado:** **CORREGIDO 2026-12-25** — decisión D-10 de la v0.0.13: con nada saliendo, el salto cuenta
**Encontrado por:** la sonda de D-07, el 2026-12-25; ya estaba en la v0.0.12
**Motores:** divergen: `zyvm` y `zyjsvm` salen; `zytw` y `zyjs` descartan el `@!`

```zymbol
@ i:1..3 {
    !? { >> i ¶ } :> { ? i == 2 { @! } }
}
```

| Motor | Escribe |
|---|---|
| `zyvm`, `zyjsvm` | `1 2` |
| `zytw`, `zyjs` | `1 2 3` |

La regla escrita cubría dos casos vecinos y no éste: un `<~` dentro de `:>` se descarta (BUG-ZYB-011), y un `@!` con un
error pendiente no se lo traga.

Al construirlo salió la otra mitad, y ahí la equivocada era la VM: con un `<~ 5` saliendo, un `@!` en el `:>` se lo
tragaba y la función devolvía otra cosa. Queda una sola regla, la de D-07: **un `:>` nunca sustituye lo que ya estaba
saliendo** —un error, un retorno o un salto—; si no salía nada, su `@!` o su `@>` cuentan.

Lo sujetan `zyquality/corpus/errors/catchable/finally_salto.zy` y tres celdas `break-in-finally-…` de `error-flow`.

## GLB-165 — `1250000000000003.25` se escribía de dos formas

**Estado:** **CORREGIDO 2026-12-25** — decisión D-19 de la v0.0.13: el dígito par, como Python y JavaScript
**Encontrado por:** operaciones al azar por los cuatro motores contra Python, al construir D-03
**Motores:** divergen: `zytw` y `zyvm` escribían `1250000000000003.3`; `zyjs` y `zyjsvm`, `…3.2`; estaba en la v0.0.12

Un Float se escribe con el menor número de cifras que vuelve a leerse como el mismo valor. A veces hay dos igual de
cortos y a la misma distancia: `…3.2` y `…3.3` leen los dos `…3.25`. El formateador de Rust toma el mayor; Python y
JavaScript, el par. Sólo pasa desde quince cifras, y por eso el corpus no lo tenía.

`zymbol_common::num::float_text` corrige ese caso y es ahora el único camino por el que los motores Rust escriben un
Float; `#^` y `#,` lo siguen. Tras el cambio, 16 500 operaciones al azar salen iguales en los cuatro motores y en Python.

Lo sujetan `zyquality/corpus/arithmetic/20_float_shortest_text.zy` y la celda `arithmetic/int64-true-division`.


## GLB-166 — `net::get` contestaba tres cosas distintas según el motor

**Estado:** **CORREGIDO 2026-12-25** — al compartir el código de `std/net`, con D-24 de la v0.0.13
**Encontrado por:** pedir a los cuatro motores un cuerpo grande, uno que no es UTF-8 y un 404, antes de escribir `net::request`
**Motores:** divergen: `zytw` y `zyvm` de un lado, `zyjs` y `zyjsvm` del otro; estaba en la v0.0.12

| Lo que contesta el servidor | Rust | Navegador |
|---|---|---|
| 12 MB de texto | `##Network(the response body is larger than request limit: 10485760)` | los 12 MB |
| bytes que no son UTF-8 | `##Network(io: stream did not contain valid UTF-8)` | un texto con `�` en su lugar |
| 404 | `##Network(http status: 404)` | `##Network(<url>: status code 404)` |

El límite de 10 MiB es el que trae `ureq`, y nadie lo eligió: el de Zymbol es la memoria (D-35 de la v0.0.12). Ahora los
cuatro dan los 12 MB, `##Network(net::get: the body is not UTF-8 after N valid bytes)` y `##Network(http status: 404)`.

Lo sujetan `zymbol-cli/tests/cli_net_request.rs` y `web/tests/test_net.mjs`, con los mismos textos.


## GLB-167 — tras una redirección, `net::get` fallaba a veces

**Estado:** **CORREGIDO 2026-12-25**
**Encontrado por:** la misma comparación, al repetirla: una de cada pocas veces salía distinta
**Motores:** `zytw` y `zyvm`; estaba en la v0.0.12

`net::get` de una dirección que redirige, contra un servidor que cierra la conexión tras contestar, daba
`##Network(io: Peer disconnected)`: 69 veces de 300 con el binario de la v0.0.12. `ureq` guarda la conexión de la primera
respuesta y hace por ella la segunda petición; si el servidor ya la ha cerrado, falla.

Cada petición de Zymbol lleva su propio agente, así que guardar conexiones sólo servía para esto. Ahora no guarda ninguna:
300 de 300.

Lo sujeta `a_redirection_does_not_use_a_connection_that_is_closing`, en `zymbol-cli/tests/cli_net_request.rs`.


## GLB-168 — Los motores Rust confundían los nombres de una función con los del archivo al avisar de lo que nadie lee

**Estado:** **CORREGIDO 2026-12-26** — sin decisión que tomar: una función es un entorno propio (MEM-2)
**Encontrado por:** ZEBOL, al escribir un servicio en Zymbol (2026-12-24, `motor/ESTADO.md`); la otra mitad, al probar variantes
**Motores:** `zytw`, `zyvm` y `zymbol check`; `zyjs` y `zyjsvm` acertaban. Estaba en la v0.0.12

```zymbol
url = "a"
f(url) { <~ url }
>> f(url) ¶              // imprime a: la `url` de la línea 1 se lee
```

Avisaba `unused variable 'url'` en la línea 1. Y al revés, callaba cuando la que nadie lee es la de la función:

```zymbol
x = 5
f(a) {
    x = a                // otra `x`, y nadie la lee
    <~ 1
}
>> f(2) x ¶
```

Sólo fallaba el aviso; los programas daban lo mismo en los cuatro motores.

### Causa

`variable_analysis.rs` guarda las declaraciones por nombre, en una sola tabla. El parámetro ocupaba el sitio de la
variable de fuera y se quedaba con sus lecturas; una escritura dentro se apuntaba a la de fuera. Es
[`GLB-074`](GLOBAL.md), que se corrigió el 2026-10-02 sólo para los parámetros de una lambda. En un módulo pasaba además
con una constante exportada y con el estado que lee otra función.

### Arreglo

Al entrar en una función se apartan los nombres del archivo, y al salir se reponen. Desde dentro se llega a las
constantes (MEM-1) y, en un módulo, a su estado (MEM-4). `check` sobre los 4 000 `.zy` del proyecto, antes y después:
cambian tres archivos, dos módulos que pierden avisos falsos y uno del corpus que gana uno cierto.

### Qué lo sujeta

Ocho celdas del eje `unused`, cinco del fallo y tres de control, y las cuatro pruebas `function_names_…` de
`zymbol-semantic/tests/underscore_semantics.rs`, dos de ellas sobre módulos.


## GLB-169 — Rust no miraba dentro de una lambda llamada donde se escribe, y la VM leía desde una función la variable del archivo

**Estado:** **CORREGIDO 2026-12-26** — sin decisión que tomar: lo prohíbe MEM-2, y la lambda guardada en un nombre ya se rechazaba
**Encontrado por:** las variantes probadas para GLB-168
**Motores:** divergían tres respuestas; estaba en la v0.0.12

```zymbol
x = 5
f(a) { <~ (b -> x + b)(a) }
>> f(1) ¶
```

| motor | antes |
|---|---|
| `zymbol check` | nada |
| `zyvm` | `6` |
| `zytw` | `Runtime error: 'x' is undefined` |
| `zyjs`, `zyjsvm` | `error: 'x' is read from outside this function` — lo que ahora dicen todos |

### Causa

En `type_check.rs`, el brazo de la llamada sólo miraba lo llamado si era un nombre o la función de un módulo. Todo lo demás
quedaba sin comprobar: `(…)(a)`, `f(1)(2)`, `ops[i](a)`. Es otra vez la zona ciega de `infer_expr`: un nombre sin definir
ahí dentro tampoco se veía hasta ejecutar.

`check` sobre los 4 000 `.zy` del proyecto, antes y después: no cambia ninguno.

### Qué lo sujeta

Las celdas `called-…` y `undefined-name-inside-a-called-lambda` del eje `isolation`.


## GLB-170 — En los motores Rust, `std/net` mandaba la dirección tal como estaba escrita

**Estado:** **CORREGIDO 2026-12-26** — sin decisión que tomar: lo dice el estándar de URL, y el navegador ya lo hacía
**Encontrado por:** la puerta G de los manuales de la v0.0.13, que arranca el servicio de cada idioma y le pregunta por una
ruta en su escritura
**Motores:** divergían `zytw` y `zyvm` de `zyjs` y `zyjsvm`; estaba en la v0.0.12

```zymbol
<# std/net => net
>> net::get("http://127.0.0.1:8080/नमस्ते") ¶
```

| En la dirección | Rust, antes | Navegador, antes | Ahora, los cuatro |
|---|---|---|---|
| `/café` | los bytes de `é`, sin codificar: un servidor puede contestar 400, y el de `std/web` lo hace | `/caf%C3%A9` | `/caf%C3%A9` |
| `/a b` | `##Network(http: invalid uri character)` | `/a%20b` | `/a%20b` |
| un salto de línea | `##Network(http: invalid uri character)` | desaparecía sin decirlo | `##Network(http: invalid uri character)` |
| un espacio al final | `##Network(http: invalid uri character)` | desaparecía sin decirlo | `%20` |

### Arreglo

`zymbol_common::net::address` escribe la dirección en ASCII antes de pedirla, con la biblioteca `url`. Lo que ya viene como `%C3%A9` se queda igual.

### Qué lo sujeta

`an_address_travels_in_ascii`, con quince direcciones comparadas con lo que da `new URL`;
`an_address_in_any_script_arrives`, en `zymbol-cli/tests/cli_net_request.rs`; y la misma pregunta en `web/tests/test_net.mjs`.

### Lo que queda

Nada. El nombre de la máquina era [GLB-171](GLOBAL.md), corregido el mismo día.


## GLB-171 — Los motores Rust no pedían nada a una máquina con el nombre en otra escritura

**Estado:** **CORREGIDO 2026-12-26** — el autor decidió hacerlo en la v0.0.13
**Encontrado por:** al corregir GLB-170
**Motores:** `zytw` y `zyvm`; `zyjs` y `zyjsvm` ya lo hacían, porque lo hace `fetch`

`net::get("http://españa.example/")` era `##Network(http: invalid uri character)`. El navegador escribe el nombre como
`xn--espaa-rta.example` y lo busca. Ahora los cuatro.

### Arreglo

`zymbol_common::net::address` lee la dirección con la biblioteca `url`, que aplica el estándar e IDNA. No es una
dependencia nueva del binario: ya la traía el servidor de lenguaje. Sólo entra con `http`. Un nombre que el estándar rechaza
(`a／b.example`) se deja como está y la petición falla con `##Network`.

### Medido

2 423 866 nombres (cada carácter de Unicode en medio de un nombre y solo, y 200 000 combinaciones), contra dos referencias:

| Referencia | Distintos | Cuáles |
|---|---:|---|
| Chrome 159 | 4 | `﹡` y `＊`, que se leen `*`: Chrome los rechaza y aquí se busca un nombre que no existe |
| Node | 4 141 | nombres de derecha a izquierda, como los que empiezan por una cifra árabe: Node los admite y Chrome no |

### Qué lo sujeta

`a_machine_has_its_name_in_ascii`, con quince nombres; `a_machine_named_in_any_script_is_reached`, en
`zymbol-cli/tests/cli_net_request.rs`, que pide a `http://１２７。０。０。１` y no necesita DNS; y la misma pregunta en
`web/tests/test_net.mjs`.

### Lo que no hace

Avisar de un nombre que se parece a otro (`а` cirílica por `a` latina). `fetch` tampoco; lo dice la GUIDE.


## GLB-172 — En los motores Rust, un `DELETE` redirigido se hacía como `GET`

**Estado:** **CORREGIDO 2026-12-26** — sin decisión que tomar: lo dice el estándar de Fetch, y el navegador ya lo hacía
**Encontrado por:** al corregir GLB-171, con 46 peticiones a un servidor de pruebas en los cuatro motores: 37 no daban lo mismo
**Motores:** `zytw` y `zyvm`; estaba en la v0.0.12

| El servidor contesta | Rust, antes | Navegador, y ahora los cuatro |
|---|---|---|
| 301 o 302 a un `PUT` o un `DELETE` | **un `GET` sin cuerpo, y su respuesta como si fuera la pedida** | el mismo método, con su cuerpo |
| 307 o 308 a un `POST`, un `PUT` o un `DELETE` | `##Network(redirect failed)` | el mismo método, con su cuerpo |
| `Location: //otra/z` | `//otra/z` pedido a la misma máquina | `/z` pedido a la otra |
| `Location` con `é` o un espacio | `##Network(… malformed …)` | se sigue |
| 302 sin `Location` | `##Network(… missing …)` | la respuesta 302 |
| 300 con `Location` | se seguía | la respuesta 300 |
| de 11 a 20 redirecciones | `##Network(too many redirects)` | se siguen |
| a la misma máquina, con `Authorization` | la cabecera se perdía | se mantiene; a otra máquina no va |

Y sin redirección: `/a/../b` se pedía tal cual, y es `/b`.

La columna del navegador se midió con Node 24 y se comprobó en Chrome 159: 192 peticiones, las mismas respuestas.
Node 22.24, el de GitHub, falla al enviar otra vez un cuerpo de bytes; por eso `zymbol.js` lo da como `Blob`.

### Arreglo

`zymbol_common::net::redirected` decide la petición siguiente y `fetch` la hace; `ureq` ya no sigue ninguna. El límite de
tiempo es de todas juntas.

### Lo que sigue siendo distinto

Las palabras de algunos fallos, que las pone cada navegador; la familia es la misma. Y `http://usuario:clave@…`, que una página
tiene prohibido pedir.

### Qué lo sujeta

`a_redirection_asks_for_what_a_browser_would`; `a_redirection_is_followed_as_a_browser_does`, en
`zymbol-cli/tests/cli_net_request.rs`; y la misma pregunta en `web/tests/test_net.mjs`.


## GLB-173 — En Windows no se hacía nada de lo que tocaba al salir

**Estado:** **CORREGIDO 2026-12-26** — sin decisión que tomar: P-7 de `PROCESSES.md` y D-13 de `WEB_SERVICES.md` ya lo decían
**Encontrado por:** la primera ejecución de `std/proc` y `std/web` en Windows, con `platforms.yml`
**Motores:** `zytw` y `zyvm`, sólo en Windows; no ha estado en ninguna versión publicada

`process::exit` de Rust es `exit(3)` en Unix, que ejecuta lo dado a `atexit`. En Windows es `ExitProcess`, del sistema, que no
sabe nada del `atexit` de C. El código compilaba y no avisaba.

| Programa | En Windows, antes | Ahora, y en Unix |
|---|---|---|
| acaba con un proceso de `std/proc` en marcha | el proceso seguía, y quien leía la salida del programa esperaba hasta que acabara (60 s en la prueba) | acaban los dos |
| contesta a una petición de `std/web` y acaba | **la respuesta se perdía** | sale entera, 3 MB en la prueba |

### Arreglo

`zymbol_common::native::exit` ejecuta lo pendiente y después sale. Todo lo que ejecuta un programa acaba con ella.

### Qué lo sujeta

`cli_proc.rs` y `the_last_answer_goes_out_though_the_program_ended` (`cli_web.rs`), en Windows, en cada subida.


## GLB-174 — En Windows, `std/proc` dejaba vivos a los nietos y no veía el estado 259

**Estado:** **CORREGIDO 2026-12-26** — sin decisión que tomar: es P-7
**Encontrado por:** lo mismo que GLB-173
**Motores:** `zytw` y `zyvm`, sólo en Windows; no ha estado en ninguna versión publicada

- Un proceso que ya había acabado dejaba vivo lo que él había iniciado: `taskkill /T` busca a los hijos de un proceso que vive.
- Un proceso que acababa con 259 parecía seguir en marcha para siempre: es el número con el que Windows dice «no ha acabado».

### Arreglo

Cada proceso va en un *job object* suyo, y entra parado: nada de lo que inicie queda fuera. El sistema lo termina cuando el
programa acaba, sea como sea, también con «Finalizar tarea». El final se espera con el sistema y no preguntando el estado.

### Qué lo sujeta

`though_the_process_itself_has_ended`, `at_ctrl_break_and_at_the_task_manager` y `every_status_is_told`, en `cli_proc.rs`.


## GLB-175 — En Windows, `--timeout` escribía «SUCCESS: …» en la salida del programa

**Estado:** **CORREGIDO 2026-12-26** — sin decisión que tomar
**Encontrado por:** `cli_timeout.rs`, la primera vez que se ejecutó en Windows
**Motores:** `zytw` y `zyvm`, sólo en Windows; el código está desde la v0.0.11

Con un `<\ \>` en marcha al vencer el plazo, `taskkill` contaba lo que hacía en la salida del programa:
`SUCCESS: The process with PID 6176 (child process of PID 9360) has been terminated.`

### Arreglo

Sus dos salidas se descartan.

### Qué lo sujeta

`a_running_shell_command_ends_with_the_program`, en Windows, en cada subida.


## GLB-176 — `zymbol fmt` cambiaba un comentario de sitio

**Estado:** **CORREGIDO 2026-12-26** — decidido por el autor: el formateador sólo pone y quita espacios y saltos de línea; un
comentario no se mueve
**Encontrado por:** ZEBOL, en `revision/FALLOS-DE-ZYMBOL.md`, FZ-2 y FZ-3
**Dónde:** `zymbol fmt` y el «ordenar» del editor, que usa el mismo código. Ningún programa hacía otra cosa por esto

| Escrito | Antes | Ahora |
|---|---|---|
| `a = 1; b = 2 // c` | `a = 1 // c`, y `b = 2` debajo | `a = 1`, y `b = 2 // c` debajo |
| `f(a) { <~ a } // d` | el comentario, dentro del bloque | como estaba |
| `/* c */ a = 1` | `a = 1 /* c */` | como estaba |
| `@ i:1..2 { // d` | `// d`, en la línea siguiente | como estaba |
| `>> x ¶ // c` | `>> x // c`, y `¶` solo debajo | como estaba |
| un comentario entre los nombres de `#> { … }` | debajo del bloque | entre los mismos nombres |
| un comentario entre los elementos de una tabla | detrás de la tabla | junto al mismo elemento |

Dos de ellos estaban escritos en `FORMATTER_RULES.md` (§ 4.10 y § 9.4) como lo normal, y `normalizations.toml` de ZyFmtCheck
permitía el del `¶`.

### Causa

Los comentarios se escribían a la vez que el código, cada uno en el límite de sentencia más cercano de su línea. La puerta de
seguridad sólo los contaba.

### Arreglo

Primero se escribe el código, y después cada comentario se pone entre los dos tokens entre los que estaba (`comments.rs`). La
puerta compara código y comentarios como una sola secuencia: si uno cambiara de sitio, el archivo se queda como estaba.

Con lo mismo se corrigen cuatro cosas que nadie había apuntado: `#.२|x|` salía `#.2|x|`; un salto de línea escrito en el texto de
un `<<` salía `\n`; la marca de orden de bytes del principio del archivo se perdía; y `</ a.zy   b />`, con más de un espacio
seguido, no se podía ordenar.

### Qué lo sujeta

Las pruebas de `comments.rs`, el pin `FMT-007` y la comprobación «a COMMENT moved» de ZyFmtCheck, que con el `fmt` anterior da
rojo en 6 de las 10 aplicaciones. Con comentarios puestos al azar en 18 000 programas, ninguno se movió. En los 3 676 archivos `.zy` que se ordenan, lo escrito es igual letra a letra sin contar
espacios, saltos de línea y `;`; antes no lo era en 131.


## GLB-177 — `zymbol fmt` separaba una función del comentario que la explica

**Estado:** **CORREGIDO 2026-12-26** — con la regla de GLB-176: la línea en blanco va encima del comentario
**Encontrado por:** ZEBOL, FZ-1: 746 funciones, en 292 archivos
**Dónde:** lo mismo que GLB-176

```zymbol
x = 1
// Suma uno
f(a) { <~ a + 1 }
```

La línea en blanco que se pone delante de una función (§ 5.3) salía entre `// Suma uno` y `f`. Ahora sale entre `x = 1` y el
comentario. Si estaban separados por una línea en blanco, lo siguen estando.

### Qué lo sujeta

`next_to_a_function_it_goes_with_it`, en `comments.rs`, y el pin `FMT-007`.


## GLB-178 — `zymbol fmt` se negaba a ordenar tres formas válidas

**Estado:** **CORREGIDO 2026-12-26** — sin decisión que tomar: § 2.1 ya lo decía, «no pone paréntesis»
**Encontrado por:** ZEBOL, FZ-4
**Dónde:** lo mismo que GLB-176. La puerta lo impedía, así que ningún archivo cambió

| Forma | Qué hacía |
|---|---|
| `x#?[1]` | le ponía paréntesis: `(x#?)[1]` |
| `m[[1, 2]]` | la escribía `m[1 ; 2]` |
| `s = 1 + 2 3 * 4` | le ponía paréntesis: creía que poner dos valores seguidos une más que `+`, y une menos |

### Arreglo

El formateador ya no pone paréntesis entre operadores: los escritos están en el árbol, y lo que no los lleva no los necesita.

### Qué lo sujeta

`it_adds_no_parentheses`, en `comments.rs`.


## GLB-179 — `FORMATTER_RULES.md` no decía todo lo que hace `fmt`

**Estado:** **CORREGIDO 2026-12-26**
**Encontrado por:** ZEBOL, FZ-5

Citaba dos secciones que no existen (§ 12 y § 13; el código, además, § 11), no decía que las líneas largas se parten ni que lo que
cabe en una se junta, y § 4.4 no acertaba con los espacios de `$+`, `$++`, `$*` ni `$?`. Está en § 4.4, § 4.9, § 5.5 y § 10.


## GLB-180 — La marca `<~` de una función que llega por una capa se rechazaba, y sin ella no se pedía

**Estado:** **CORREGIDO 2026-12-27** — sin decisión que tomar: `REFERENCE.md` L36 ya decía que la marca es obligatoria, y una capa
que reexporta no cambia la función
**Encontrado por:** un servidor de GO de prueba, escrito con `std/web` sobre `GO/api/espanol.zy`
**Motores:** los cuatro, y cada pareja con su fallo; está desde la v0.0.9

```zymbol
<# ./capa => c          // la capa exporta b::sube => increase, y sube(n<~)
x = 1
c::increase(x<~)
```

| | `zytw`, `zyvm`, `check` y el editor | `zyjs`, `zyjsvm` |
|---|---|---|
| `c::increase(x<~)` | **la rechazaba**: «the function does not declare it as an output parameter» | pasaba |
| `c::increase(x)` | pasaba, y `x` cambiaba sin que se viera | pasaba |
| `c::increase(x<~, 2)`, un argumento de más | lo decía | **no decía nada** |

Las capas de idioma son eso mismo: `GO/api/`, `Chaturanga` y las de cualquier programa en varios idiomas. Las dos suites de
juegos que las usan llamaban sin la marca, y ahora la llevan.

### Causa

La tabla de parámetros de salida de los motores Rust no seguía `ExportItem::ReExport`; la de argumentos, al lado, sí. La web leía
las declaraciones del módulo y no lo que exporta, así que no sabía nada de una función reexportada o con otro nombre.

### Arreglo

Las dos tablas siguen la reexportación hasta el módulo que declara la función, hasta 8 saltos, en los cuatro motores.

### Qué lo sujeta

`corpus/modules_scope/marca_salida_por_capa.zy`, `reject/modules/06` y `07`, y `output_parameters_go_through_a_re_export`, en
`call_arity.rs`.

## GLB-181 — `s = "{s}x"` copiaba el texto entero en cada vuelta

**Estado:** **corregido 2026-12-29** — sin decisión que tomar: es `s = s "x"` escrito de otra manera
**Encontrado por:** `zyquality/cost/sweep.py`, la revisión de costes cuadráticos que pidió el autor
**Motores:** los cuatro

16 000 vueltas pedían 515 MB en `zyvm` y 771 MB en `zytw`; ahora 2,2 MB y 3,0 MB. Se escribe sobre el texto cuando la
interpolación empieza por la misma variable.

## GLB-182 — `a = a$+ x$+ y` copiaba la lista una vez por elemento

**Estado:** **corregido 2026-12-29** — sin decisión que tomar
**Encontrado por:** el mismo barrido
**Motores:** los cuatro

Es la forma que enseña `GUIDE.md` para añadir varios. 16 000 vueltas pedían 24 579 MB en `zyvm` y 12 288 MB en
`zytw`; ahora 3,2 MB y 4,2 MB. Los elementos se evalúan en orden y cada uno se comprueba donde lo comprobaría su `$+`,
así que un rechazo llega en el mismo punto que antes; después se añaden todos a la lista donde está.

## GLB-183 — Quitar una clave de un diccionario mueve todas las que van detrás

**Estado:** **corregido 2026-12-29** — aprobado por el autor el mismo día: «Continuemos con las recomendaciones»
**Encontrado por:** `zyquality/cost/sweep.py`, la revisión de costes cuadráticos que pidió el autor
**Motores:** `zyvm` y `zytw`. `zyjsvm` guarda un `Map` de JavaScript y es lineal; `zyjs` es lineal en los extremos

```zymbol
@ i:1..n { d$-["k{i}"] }     // de la más vieja a la más nueva, como un servicio que olvida sesiones
```

| claves | `zyvm` | `zyjsvm` | Python |
|---:|---:|---:|---:|
| 1 000 | 13 ms | | |
| 8 000 | 114 ms | | |
| 64 000 | 10,9 s | 0,23 s | 0,013 s |

Los tiempos de los motores son los del programa entero, que también añade las claves; el de Python es sólo el borrado.
Quitar la última clave ya es inmediato. El orden de las claves es el de llegada (GLB-132), y por eso se usa
`shift_remove`: cierra el hueco moviendo las de detrás y corrige la posición de cada una.

**Propuesta:** lo que hace Python: dejar el hueco, y compactar cuando los huecos sean la mitad. Quitar cuesta entonces lo
mismo que añadir. `Dict` (`zymbol_common::nest`) deja de ser un `IndexMap`, y hay que volver a medir la lectura
`d["k"]`, que es el camino que GLB-132 y foldhash optimizaron.

### Cómo quedó

`Dict` es de Zymbol (`zymbol_common::dict`): una lista de huecos en orden de llegada y una tabla de `hashbrown` que dice
en cuál está cada clave. Quitar deja el hueco vacío; cuando más de la mitad lo están, se cierran todos a la vez.

| 64 000 claves | antes | ahora |
|---|---:|---:|
| `zyvm` | 10,9 s | 0,04 s |
| `zytw` | | 0,11 s |

Leer `d["k"]` cuesta entre un 1 % y un 7 % más de instrucciones que en la v0.0.12 en la VM, y entre un 3 % y un 5 % en
el árbol (valgrind; en esa cuenta entran también los demás cambios de la v0.0.13). `zyjs` sigue abierto en su propia
ficha, [`ZYJS-087`](zyjs.md).

Lo sujetan `growth/forget-the-oldest-key`, `mix.py` y `corpus/named_tuples/dict_forgets_and_walks.zy`.

## GLB-184 — `y = v#?[1]`: los motores Rust lo rechazan y el navegador lo ejecuta

**Estado:** **corregido 2026-12-29** — aprobado por el autor el mismo día
**Encontrado por:** las sondas de ZYJS-085
**Motores:** los cuatro: `zytw` y `zyvm` de un lado, `zyjs` y `zyjsvm` del otro

| | Rust | navegador |
|---|---|---|
| `>> v#?[1] ¶` | `###` | `###` |
| `y = v#?[1]` | `unexpected '[' at statement level` | `###` |
| `y = (v#?[1])` | `expected ')' to close grouped expression` | `###` |

`GUIDE.md` y `LLM.md` enseñan la forma sólo dentro de `>>`. Hoy se escribe `m = v#?` y después `m[1]`.

**Propuesta:** aceptarla en Rust: la forma ya existe, y que valga según dónde se escriba es lo que sorprende.

Hecho: después de una operación `$` o `#?`, un `[` o un `.` en la misma línea sigue la expresión, como ya seguía un `(`.
Con ello valen también `v$[1..2][1]` y `v$-[1][1]`, que `>>` y el navegador ya aceptaban. `v$#[1]` se sigue rechazando.

Lo sujeta `corpus/collections/result_is_indexed.zy`.

## GLB-185 — El mensaje de una clave que no está las nombraba todas

**Estado:** **corregido 2026-12-29** — sin decisión que tomar; el texto del mensaje cambia a partir de 21 claves
**Encontrado por:** `zyquality/cost/mix.py`, `dict caught`
**Motores:** los cuatro

Un programa que pregunta con `!? { d[k] } :! ##Key` escribía en cada fallo la lista entera. Ahora nombra las veinte
primeras y dice cuántas más hay: `available: k1, k2, …, k20 and 10 more`.

Lo sujetan `mix.py` y `corpus/named_tuples/dict_forgets_and_walks.zy`.

## GLB-186 — Un bucle que mira el primer elemento y se va los preparaba todos

**Estado:** **corregido 2026-12-29** — sin decisión que tomar
**Encontrado por:** `zyquality/cost/mix.py`, `walk one` y `forget oldest`
**Motores:** los cuatro, cada uno en unas formas: el árbol en todas; `zyvm` y `zyjsvm` con diccionarios y con textos de
tipo no conocido; `zyjs` con diccionarios y textos

```zymbol
@ k:d { oldest = k
    @! }          // la única manera de pedir la clave más vieja
```

El bucle hacía antes una lista con todas las claves o todos los caracteres. Ahora pide uno en cada vuelta: en la VM,
`IterOver`, `IterNext` e `IterNextPair` ocupan el sitio de `StrChars`, `StrCharNext` e `IterPairs`. Y al terminar, el
bucle suelta la colección, que se quedaba en su registro.

## GLB-187 — `x$++ 7 8` hacía creer al analizador que `x` es un texto

**Estado:** **corregido 2026-12-29** — sin decisión que tomar: rechazaba un programa correcto
**Encontrado por:** `zyquality/cost/mix.py --answers`: los motores Rust rechazaban lo que el navegador ejecuta
**Motores:** `zytw` y `zyvm`, por su analizador

Si no se sabe el tipo de `x` (`x = mk(3)`), `$++` daba `String`, y el `?? x[1] { 1 => … }` siguiente era un error de
tipos. Ahora el tipo sigue sin saberse. Lo sujeta `corpus/collections/append_two_then_match.zy`.

## GLB-188 — `v |> f(_)#?`: los motores Rust lo rechazaban y el navegador lo aceptaba

**Estado:** **corregido 2026-12-29** — según la gramática escrita: una tubería acaba en sus argumentos
**Encontrado por:** las sondas de GLB-184
**Motores:** los cuatro: `zytw` y `zyvm` de un lado, `zyjs` y `zyjsvm` del otro

Ahora lo rechazan los cuatro. Sin paréntesis no se ve si `#?` pregunta por `f(_)` o por todo; `(v |> f(_))#?` lo dice.
Al otro lado del `|>`, sin argumentos, los dos analizadores leen las mismas operaciones: al de Rust le faltaban `$+[`,
`$-[`, `$^+`, `$^-` y `$^`.

De aquí salió la pregunta de cuántas formas más acepta uno solo de los dos analizadores, y la carpeta
`zyquality/grammar/`, que encontró todo lo que sigue. Lo sujeta `reject/pipes/01_operation_after_the_arguments.zy`.

## GLB-189 — `°`: seis maneras de no ponerse de acuerdo

**Estado:** **corregido 2026-12-29** — sin decisión que tomar
**Encontrado por:** `zyquality/grammar/mutate.py` y un generador de bucles con `°`
**Motores:** los cuatro

Con qué valor nace `x°` lo decidía cada motor por su cuenta (`x° = (x + 1)`, `x$++`), y un bucle que se deja con
`@:fuera>` no olvidaba el `x°` de la vuelta anterior: `@:a k:1..3 { @ i:1..3 { x° += i  >> x  @:a> } }` escribía 1 2 3
en la VM. Ahora el valor inicial sale de una sola función (`HotAssign::neutral`), y un nombre caliente nace cada vez que
empieza su bucle. La cabecera del bucle se lee antes que lo que su cuerpo marca. `°_° = 5` hacía caer el lexer de Rust.

Lo sujetan `probes/hot_names.txt` y `probes/words.txt`.

## GLB-190 — El analizador olvidaba el tipo, o recordaba uno viejo, y rechazaba programas correctos

**Estado:** **corregido 2026-12-29** — sin decisión que tomar
**Encontrado por:** `zyquality/grammar/answers.py`
**Motores:** `zytw` y `zyvm`, por su analizador; algunos casos también en el navegador

```zymbol
x = 1
@ x:["a"] { }
>> ["s", x] ¶        // rechazado: «Int» — el bucle ya había dejado un texto
```

Una asignación dentro de un bloque cambia el tipo donde el nombre nació; un `<~` se mira en su sitio, y no al final del
archivo; y un tipo que no se sabe no cede ante el que sí. Lo sujeta `probes/types.txt`.

## GLB-191 — Dentro de algunas operaciones el analizador no miraba nada

**Estado:** **corregido 2026-12-29** — sin decisión que tomar
**Encontrado por:** `zyquality/grammar/mutate.py`
**Motores:** `zytw` y `zyvm`, por su analizador

`f(s) { <~ s $/ nadie }` pasaba `zymbol check` y fallaba al ejecutarse: el nombre no existe. Lo mismo en los argumentos
de una tubería y en otras operaciones cuyo tipo no dependía de sus partes. La v0.0.12 lo tiene.

Lo sujeta `probes/types.txt`.

## GLB-192 — Un nombre de la función no tapaba a la función del archivo que se llama igual

**Estado:** **corregido 2026-12-29** — sin decisión que tomar
**Encontrado por:** `zyquality/grammar/answers.py`
**Motores:** `zytw` y `zyvm`, que rechazaban el programa, y `zyjsvm`, que llamaba a la otra

Con una `f(a, b)` en el archivo, `g() { f = x -> x + 1  <~ f(2) }` se comprobaba contra ella: `expects 2 argument(s)`.
MEM-2: el nombre es el de la función que corre, tenga lo que tenga; si no se puede llamar, `'f' is not a function`.

Lo sujetan `probes/types.txt` y `probes/functions.txt`.

## GLB-193 — Comas sin elemento, y símbolos de otra cosa, en patrones y grupos

**Estado:** **corregido 2026-12-29** — sin decisión que tomar
**Encontrado por:** `zyquality/grammar/mutate.py`
**Motores:** `zytw` y `zyvm`; el navegador ya lo rechazaba en los patrones

`[, b] = [1, 2]` se leía como `[b] = [1, 2]`, y `b` era la lista entera: una respuesta equivocada sin aviso, también en la
v0.0.12. Saltar una posición se escribe `_`. En `m[[1>1] ; (2>3]]` cualquier signo valía por el `[`.

Lo sujetan `reject/patterns/08_comma_with_no_item.zy` y `probes/patterns_and_loops.txt`.

## GLB-194 — La VM calculaba con el tipo que la variable tuvo antes

**Estado:** **corregido 2026-12-29** — sin decisión que tomar
**Encontrado por:** `zyquality/grammar/answers.py`
**Motores:** `zyvm` y `zyjsvm`

```zymbol
f(x) { <~ x }
m = 1.5
m = f(9007199254740993)
>> m * 1 ¶           // …992: calculado como decimal
m = "ab"
m = f([1, 2, 3])
>> m$[1..2] ¶        // «cannot slice [Int]»
```

El compilador elegía la instrucción por el último tipo visto, y un bucle, una rama o una llamada lo cambian. Ahora sólo
se fía de lo que un valor intermedio es con seguridad. No cuesta velocidad: medido con callgrind sobre `fib_rec`,
`mandelbrot` y `nqueens`. La v0.0.12 lo tiene.

Lo sujeta `corpus/bugs/variable_takes_another_type.zy`.

## GLB-195 — En la VM una función no veía una constante calculada

**Estado:** **corregido 2026-12-29** — sin decisión que tomar
**Encontrado por:** `zyquality/grammar/answers.py`
**Motores:** `zyvm` y `zyjsvm`

`K := 5 + 5` dentro de una función era `'K' is undefined`; `K := 10`, no. Una constante es global (MEM-1) se escriba como
se escriba. La v0.0.12 lo tiene. Lo sujeta `corpus/functions/constant_that_is_computed.zy`.

## GLB-196 — `_err` después de un `!?` anidado que no falló valía `##_`

**Estado:** **corregido 2026-12-29** — sin decisión que tomar
**Encontrado por:** `zyquality/grammar/answers.py`
**Motores:** `zyvm` y `zyjsvm`; `zyjs` con varias cláusulas en medio

Cada `!?` guardaba su error en un sitio propio y el `:!` de fuera pasaba a leer el de dentro. `_err` se asigna como
cualquier nombre (MEM-7). La v0.0.12 lo tiene. Lo sujeta `corpus/errors/catchable/err_after_a_nested_handler.zy`.

## GLB-197 — Un `<~` dentro de un `:>` no lo terminaba

**Estado:** **corregido 2026-12-29** — sin decisión que tomar
**Encontrado por:** `zyquality/grammar/answers.py`
**Motores:** `zyvm` y `zyjsvm`

`:> { <~ 2  >> "no" }` escribía `no`, con `zymbol check` avisando de que esa línea no se alcanza. El `<~` acaba el `:>`,
y nada más: lo que la función devuelve no lo decide él (BUG-ZYB-011). Un `$!!` sobre un error, igual.

Lo sujeta `corpus/errors/catchable/return_ends_the_cleanup.zy`.

## GLB-198 — Una función desaparecía después de un bloque con una variable de su nombre

**Estado:** **corregido 2026-12-29** — sin decisión que tomar
**Encontrado por:** `zyquality/grammar/mutate.py` y `zyquality/grammar/answers.py`
**Motores:** `zyjs`

`r(a) { … }  @ 2 { r = 7 }  >> r(3)` daba `'r' is not a function`. La variable es del bloque y muere con él. Las dos
VM lo hicieron mal también, unas horas, por la corrección de GLB-192: esa versión no se publicó. Lo sujetan `corpus/functions/name_of_a_block_variable.zy` y `probes/names.txt`.

## GLB-199 — `:! ## Index` valía

**Estado:** **corregido 2026-12-29** — sin decisión que tomar
**Encontrado por:** `zyquality/grammar/mutate.py`
**Motores:** `zytw` y `zyvm`

Un tipo de error se escribe junto, como ya se exigía al construirlo y en un `??`. Los motores Rust lo aceptaban partido en
un `:!`, incluso en dos líneas. Lo sujeta `reject/errors/06_kind_of_a_clause_written_apart.zy`.

## GLB-200 — Una función leída como valor capturaba los nombres de quien la lee

**Estado:** **corregido 2026-12-29** — sin decisión que tomar
**Encontrado por:** `zyquality/grammar/answers.py`
**Motores:** los cuatro

```zymbol
f(x) { <~ twice(x) + K }
via(twice) { g = f  <~ g(twice) }     // «'twice' is not a function»
```

El `twice` que `f` llama pasaba a ser el parámetro de `via`, y MEM-2 dice que no: una función ve sus parámetros, sus
nombres y las constantes. En `zyjs` se veía; en los otros tres la captura estaba también, tapada por otro error
(GLB-192). Y en las dos VM una función que nombra una constante se compilaba otra vez como lambda: `h = f` y después
`h == f` daba `#0`, y `>> f` escribía `<lambd/1>`. Eso está en la v0.0.12.

Ahora no captura nada, y llamarla por un valor recorre el mismo camino que por su nombre. Lo sujeta
`corpus/functions/a_function_value_captures_nothing.zy`.

## GLB-201 — Una función de módulo llamada por un valor escribía en una copia del estado del módulo

**Estado:** **corregido 2026-12-29** — sin decisión que tomar
**Encontrado por:** las sondas de las anteriores
**Motores:** `zytw` y `zyjs`

`h = m::hand()  h(1)  h(1)` no movía el contador del módulo. El estado es del módulo y sus funciones lo comparten (MEM-4);
la VM lo hacía bien. Lo sujeta `corpus/modules_scope/function_values_and_their_file.zy`.

## GLB-202 — `v$+[1] 5$+[1] 6` insertaba el 6 en el 5

**Estado:** **corregido 2026-12-29** — sin decisión que tomar
**Encontrado por:** `zyquality/grammar/operands.py`
**Motores:** `zytw` y `zyvm`

`$+[i] requires an array, tuple, or string, got Int`: el elemento se leía hasta el final de la línea, cuando `v$+ 5$+ 6` son dos añadidos a `v`. Los
dos `$+` se encadenan igual. Lo sujeta `probes/collections.txt`.

## GLB-203 — Qué se calcula antes de decir que no

**Estado:** **corregido 2026-12-29** — sin decisión que tomar
**Encontrado por:** `zyquality/grammar/operands.py`, al preguntar por el orden (`say`, `boom`)
**Motores:** los cuatro, cada uno en unas operaciones

`5$/ f()` ¿llama a `f`? Según el motor. Ahora, en todas las operaciones: primero se calculan todas las partes, de
izquierda a derecha, y después se mira si valen. En `$[a..b]` y `$-[a..b]` se mira antes la colección. Eran `$/`, `$~~` y
`$+[i]` en `zyjs`, `$~~` y `$++` en el árbol, y los cortes en la VM.

Lo sujeta la matriz entera: 179 formas, 27 126 respuestas iguales en los cuatro.

## GLB-204 — La regla de `_x` se apagaba si otro bloque anterior ya usaba el nombre

**Estado:** **corregido 2026-12-29** — según GUIDE § 4 y MEM-6
**Encontrado por:** `zyquality/grammar/mutate.py --seed 43`, una sola vez en 23 359 programas
**Motores:** `zytw` y `zyvm`, por su analizador

```zymbol
? #1 { _t = 1  >> _t }
? #1 {
    _t = 2
    ? #1 { >> _t }       // tenía que rechazarse; sin la primera línea, se rechazaba
}
```

El analizador buscaba el primer `_t` del archivo, y no el del bloque más cercano. La v0.0.12 lo tiene, y **un programa que
corría puede rechazarse ahora**: en las aplicaciones había uno, `ZyEdit/src/history.zy`, que se arregló escribiendo `_` en
las posiciones que no usa. El navegador ya lo rechazaba, y rechazaba de más: `@ _i:1..2` con otra `_i` fuera. Un iterador
es de su bucle, y ahora vale en los cuatro.

**Lo que quedaba, igual en los cuatro:** una función tampoco podía tener su propia `_x` si el archivo tenía otra, y con `x`
sí podía. Es GLB-208.

Lo sujetan `isolation/underscore-in-an-earlier-block-changes-nothing` y `probes/names.txt`.

## GLB-205 — `0x||65| |`: el navegador partía la marca `||` en dos

**Estado:** **corregido 2026-12-29** — sin decisión que tomar
**Encontrado por:** `zyquality/grammar/mutate.py --words`
**Motores:** `zyjs` y `zyjsvm`

Escribía `0x41` donde los motores Rust rechazan. `||` y `|>` son una marca cada una, también detrás de `0x`, `#.2`, `#,` y
las demás. De la misma lectura salieron la línea y la columna de `m[1][1]`, y mensajes que enseñaban nombres internos
(`Expected RPAREN`, `BASHCLOSE`): de 146 rechazos con otras palabras en 8 946 quedan 77
(`mutate.py --words`).

Lo sujeta `probes/words.txt`.

## GLB-206 — `x = (m[1])$~ 9` sólo valía en los motores Rust

**Estado:** **corregido 2026-12-29** — sin decisión que tomar
**Encontrado por:** las sondas de la edición con un rango, que ZyDDT dio en rojo
**Motores:** `zyjs` y `zyjsvm`

El sitio de una edición puede ir entre paréntesis. En el navegador lo lee ahora una sola función, `parseUpdate`. Lo sujeta
`probes/collections.txt`.

## GLB-207 — `a$- 1$- 2` se leía `a$- (1$- 2)`

**Estado:** **corregido 2026-12-29**, y el 2026-12-30 en `$?`, `$??`, `$/` y `$*` — decidido por el autor
**Encontrado por:** `zyquality/grammar/`, al comparar lo que dice la GUIDE con lo que hacen los motores
**Motores:** los cuatro

`a$+ 5$+ 6` son dos añadidos, y `a$- 1$- 2` era un error al ejecutarse (`$- requires an array, tuple, or string, got Int`),
porque el valor de `$-` y de `$--` se llevaba el `$` siguiente. Donde ese `$` valía sobre un número no había ni error:
`a$- 1#?` devolvía `a` entera. Ahora el valor termina en el siguiente `$`, como el de `$+`, y uno que necesite un `$` propio
va entre paréntesis: `a$- (b$#)`. Como sentencia, `v$- 1$- 2` se rechaza igual que `v$+ 5$+ 6`: encadenar usa el resultado.

Ningún programa de los 4 057 del espacio de trabajo lo usaba.

**Lo que quedaba, hecho el 2026-12-30:** `$?`, `$??`, `$/` y `$*` también se llevaban el `$` siguiente. `s$/ ","$#` se leía
`s$/ (","$#)` y fallaba; `a$?? 1#?` buscaba el tipo de `1` y devolvía `[]`. Comparado el árbol de los 4 068 programas del
espacio de trabajo antes y después, cambia uno: la celda `filter-after-split-predicate-not-a-bool-is-a-type-error`, que
estaba verde sin probar lo que dice. Escrita `"a,b,c"$/ ","$| (x -> x)`, filtraba el separador; ahora filtra los trozos.

**Queda como estaba** `$++`: cada valor de su lista sigue llevándose su `$`, `s$++ a$# b$#`, y ahí el siguiente `$` no es
del resultado.

Lo sujetan `probes/collections.txt` y las celdas `split-search-and-repeat-chain` y `operand-with-its-own-operator`.

## GLB-208 — Una función no podía tener su propia `_x`

**Estado:** **corregido 2026-12-29** — decidido por el autor, según MEM-2 y MEM-6
**Encontrado por:** el resto de GLB-204
**Motores:** los cuatro; el parámetro, sólo `zytw` y `zyvm`

```zymbol
_x = 1
f(a) {
    _x = a + 1       // se rechazaba; con `x`, no
    <~ _x
}
```

Una función es un entorno fuerte, y lo que escribe es suyo. Leer en ella la `_x` del archivo se sigue rechazando, y una
constante `_K` también. Al mirarlo apareció otra cosa: en los motores Rust, `f(_x) { <~ _x }` se rechazaba **en cualquier
programa**, y `(_x -> { <~ _x })` igual, porque el cuerpo se analizaba como un bloque dentro del de los parámetros.

En un módulo no cambia: su `_x` no se lee ni se escribe desde sus funciones. Ahí `x = 5` escribe el estado (MEM-4), y una
`_x = 5` que fuera local sería una escritura perdida sin aviso.

Lo sujetan `isolation/private-name-of-a-function-is-its-own`, `isolation/private-parameter-is-the-function-s` y
`probes/names.txt`.

## GLB-209 — Una función llamaba a la lambda de una variable del archivo

**Estado:** **corregido 2026-12-29** — decidido por el autor, según MEM-2
**Encontrado por:** `zyquality/grammar/`
**Motores:** los cuatro

```zymbol
dbl = (n -> n * 2)
f(v) { <~ dbl(v) }          // corría
g(xs) { <~ xs$> dbl }       // se rechazaba, y `v |> dbl` también
```

Llamar es leer la variable. Ahora se rechaza con las palabras de las demás lecturas, y la lambda entra como parámetro. Una
constante (`F := …`) se sigue llamando, porque es global (MEM-1), y las funciones de un módulo llaman a las lambdas de su
estado (MEM-4). **Un programa que corría puede rechazarse ahora**: de 4 057 cambiaron dos, los dos pruebas nuestras, y
ninguna aplicación.

Lo sujetan `isolation/file-lambda-is-not-called-from-a-function`, `isolation/file-lambda-crosses-as-a-parameter` y
`corpus/errors/semantic/function_calls_a_file_lambda.zy`.

## GLB-210 — La GUIDE decía que `>>~ (1,, 1)` escribe en la fila 1

**Estado:** **corregido 2026-12-29** — en la GUIDE, decidido por el autor
**Encontrado por:** la revisión de los ejemplos de la GUIDE
**Motores:** ninguno lo hacía

El cursor se mueve sólo con la fila y la columna. Con una de las dos se queda donde estaba.
