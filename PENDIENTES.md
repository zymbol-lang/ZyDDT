# Pendientes

> **Qué es.** La lista de todo lo que está abierto en el espacio de trabajo, en un solo sitio,
> con dónde vive cada cosa. No es un registro: cada fila apunta a la entrada que **sí** es el
> registro (un `HALLAZGOS`, una ficha, una brecha de `AGENTIC.md`), y lo que dice esa entrada
> manda sobre lo que diga esta fila.
>
> **No guarda historia.** Cuando algo se cierra, se hacen dos cosas en el mismo commit:
> 1. se cambia el **origen** (su línea de estado y su fila de resumen), diciendo cómo se cerró
>    y con qué se verificó;
> 2. se **borra** su fila de aquí.
>
> Nada se tacha ni se marca como cerrado en este documento. Si se cierra solo en parte, el origen
> dice qué queda, y la fila de aquí se reescribe para nombrar únicamente ese resto.
>
> **Para añadir algo** hay que registrarlo antes en su origen. Una fila sin origen no es un
> pendiente, es una nota.
>
> **Comprobado el 2026-12-23**, la víspera de la v0.0.12. Las filas de abajo se volvieron a mirar
> ese día con `interpreter` en `8c893ee` (rama `v0.0.12`): IDEA-TET-007 se ejecutó en los cuatro
> motores, GAP-VMJS-001 se comprobó en el código de `zymbol_vm.js`, y las comprobaciones de
> `ZyEdit/hypotheses/` dan todas por corregido lo suyo. `zyddt findings` no tiene ninguna ficha
> abierta y `AGENTIC.md` ninguna brecha.
>
> **Qué no está aquí.** Los planes de versión (`interpreter/ROADMAP_V0011_ES.md` y
> `ROADMAP_V0012_ES.md`), que son trabajos y no hallazgos. Tampoco las exclusiones de
> entorno de `zyquality/corpus.toml`, que son decisiones tomadas con su razón.
>
> **Rutas.** Relativas a la raíz del espacio de trabajo (`zymbol-lang/`), porque los orígenes
> están en repositorios distintos.

---

## 1. Del lenguaje: decidido, sin corregir

Lo que el lenguaje ya dice y algún motor todavía no hace, o una
decisión del autor que espera su implementación.

| ID | Qué | Origen | Comprobado |
|---|---|---|---|
| DIS-ZYE-005 | Ningún programa Zymbol puede arrancar otro en un terminal, escribirle y leer lo que dibuja. **Decidido** el 2026-12-08 (D-32): un módulo `std/proc`, según `zymbol-design/PROCESSES.md` (P-1 a P-8), primero con tuberías y después con terminal. **Fase 1 hecha** el 2026-12-25 (v0.0.13); falta la fase 2, el terminal | `ZyEdit/HALLAZGOS.md` § DIS-ZYE-005 | las comprobaciones de `ZyEdit/hypotheses/` siguen escritas en Python |

## 2. Decisiones de diseño sin tomar

Son del autor: implementar, aplazar con una razón, o rechazar con una razón.

**Aplazado a v0.0.13** por el autor el 2026-12-21: las cuatro filas que quedan abajo (IDEA-001,
IDEA-Z004, GAP-VMJS-001, IDEA-TET-007), sin decidir ninguna. La razón: la v0.0.12 se prepara para
salir y ninguna la bloquea.

### Entrada y terminal

| ID | Qué | Origen | Comprobado |
|---|---|---|---|
| Serpiente IDEA-001 | Un módulo `std/ansi` con nombres para los colores de `>>~`, en vez de números sueltos | `serpiente/HALLAZGOS_ES.md` § IDEA-001 | «propuesto», sin decisión |
| Zofía IDEA-Z004 | Lectura con tipo y longitud en el propio operador: `<< :###2 "…"` | `Zofia/HALLAZGOS.md` § IDEA-Z004 | «propuesto», sin decisión |
| GAP-VMJS-001 | En el navegador, un `<<` (o un `@~`) dentro del comparador de `$^` no puede esperar: el comparador corre en una llamada anidada. Lo cerraría ordenar con la máquina en marcha, que la VM de Rust descartó para sí por coste (`SortNext`) | `web/zymbol_vm/HALLAZGOS.md` § GAP-VMJS-001 | por lectura del código: zymbol_vm.js responde *«not yet: a `<<` that has to wait, inside a sort comparator»* |

### Texto

| ID | Qué | Origen | Comprobado |
|---|---|---|---|

### Forma y diagnóstico

| ID | Qué | Origen | Comprobado |
|---|---|---|---|
| IDEA-TET-007 | Los símbolos de tipo de `#?` (salvo `##_`) no se pueden escribir en una expresión ni en un patrón: `t == ##]` no se parsea | `ZyTetris/HALLAZGOS.md` § IDEA-TET-007 | error de análisis en los cuatro motores |

## 3. Verificaciones pendientes

Corregidas en su origen, a falta de una medición que la puerta no puede hacer.

Nada, a 2026-12-23.

## 4. Documentación

Nada, a 2026-11-22. La frase sobre el orden del texto (BUG-TET-001 · GAP-TET-002) entró en `GUIDE.md`
ese día, con la decisión D-05.

## 5. Restos en las aplicaciones

El lenguaje ya lo permite; la aplicación todavía no se ha migrado.

Nada, a 2026-12-17. GoL leía sus argumentos con un analizador escrito a mano (`αριθμός`) y pasó a
`#|texto|` ese día (`ZyTetris/HALLAZGOS.md` § GAP-TET-006).
