# UTP Trail: AST y recorrido

Material para la sección del AST del informe técnico (6.4.7). Responsable: P3.
Fuentes: `codigo/ast_nodos.py`, las acciones `p_` de `codigo/parser.py` y `codigo/main.py`.

Basado en la entrega de P3 (`UTP-Trail-Parte-3.zip`, `Parte-3.txt`), adaptada a los nombres de
tokens y nodos acordados en el README. Los cambios están en la sección 5.

## 1. Cómo se construye el árbol

El parser construye el árbol de sintaxis abstracta durante las reducciones de PLY. Las acciones `p_` que representan construcciones del lenguaje
devuelven en `p[0]` el nodo que usa la regla superior. Otras reglas devuelven listas, nombres u otros valores auxiliares.
`Programa` contiene las sentencias del archivo. `SET` se representa con un nodo `Asignar`, que guarda
el nombre y la expresión. `Si` guarda la condición y una lista de sentencias por rama, y `Repetir`
guarda la expresión de cantidad y la lista de sentencias que se repite. Los paréntesis solo deciden el
orden de agrupación: la regla devuelve la expresión de adentro, sin crear un nodo.

Cada nodo guarda línea y columna, numeradas desde 1. Los comandos toman la posición de su palabra
reservada, y las operaciones la de su operador. Así, las fases siguientes pueden señalar el lugar exacto
del problema: en `"hola" + 5`, el error de tipos apunta al `+`. Si un comando omite su argumento
(`AVANZAR;`), el parser deja `argumento = None` para que la semántica lo diagnostique.

## 2. Tipos de nodo

| Grupo | Nodo | Campos (además de `linea` y `columna`) |
| --- | --- | --- |
| Raíz | `Programa` | `sentencias` |
| Bloque | `Bloque` | `sentencias` (`BEGIN … END`) |
| Comandos | `Asignar` | `nombre`, `expr` |
| | `Avanzar`, `Comer`, `Comprar`, `Trabajar`, `Mostrar` | `argumento` (expresión o `None`) |
| | `Evento` | `nombre` (texto o `None`) |
| | `Descansar`, `Estado` | (ninguno) |
| Control de flujo | `Si` | `condicion`, `entonces` (lista), `si_no` (lista, vacía si no hay `ELSE`) |
| | `Repetir` | `veces`, `cuerpo` (lista) |
| Expresiones | `BinOp` | `op` (texto: `'+'`, `'<'`, `'AND'`…), `izq`, `der` |
| | `UnOp` | `op` (`'-'` o `'NOT'`), `expr` |
| | `Numero`, `Cadena`, `Booleano` | `valor` |
| | `Variable` | `nombre` |

Todos son `dataclass` que heredan de `Nodo`. En `Nodo`, `linea` y `columna` se declaran con
`kw_only=True`, como recomienda el enunciado, para que no choquen con los campos de las subclases.

## 3. Las dos pasadas

`main.py` entrega el árbol a la semántica solo si el lexer y el parser no reportaron errores. Si la
semántica devuelve una lista vacía, `main.py` entrega **el mismo árbol** al intérprete. La primera pasada
diagnostica el programa sin ejecutarlo; la segunda ejecuta sus instrucciones con el estado de la partida.
Los nodos no guardan resultados de ejecución, así que el árbol queda igual después de cada recorrido.

```
texto ──► lexer + parser ──► Programa ──► semantica.analizar(arbol) ──► interprete.ejecutar(arbol)
               │                                   │
         errores léxicos o                  lista de errores
         sintácticos: se detiene            no vacía: se detiene
```

Separar las pasadas permite encontrar todos los errores semánticos **antes** de ejecutar nada: un
programa con un error en la última línea no llega a simular la mitad de la partida.

**Interfaz integrada con P4 y P5**

- `semantica.analizar(arbol)` devuelve una lista de mensajes ya formateados
  (`[Error semántico] línea L, col C: …`), vacía cuando el programa pasa. No imprime nada.
- `interprete.ejecutar(arbol)` imprime la simulación y devuelve `0` al terminar o `1` si hay un error de simulación. `main.py` propaga ese código.

## 4. Modo `--debug`

```
cd codigo
python3 main.py ../pruebas/ast/01_ejemplo_readme.dsl --debug
```

Muestra, en orden: la tabla de tokens, el resultado del análisis sintáctico, el árbol indentado
(`formatear_ast`), el resultado de la semántica y la simulación. `formatear_ast` recorre el árbol con una
pila (sin recursión) y muestra cada nodo con su posición y sus campos con nombre. La salida completa
del ejemplo del README está en [`salida_ast_ejemplo.txt`](salida_ast_ejemplo.txt). Un fragmento:

```
Si (línea 8, col 1)
  condicion: BinOp (línea 8, col 12)
    op: '<'
    izq: Variable (línea 8, col 4)
      nombre: 'energia'
    der: Numero (línea 8, col 14)
      valor: 50
  entonces:
    Descansar (línea 9, col 3)
  si_no:
    Bloque (línea 11, col 3)
      sentencias:
        Trabajar (línea 12, col 5)
          argumento: Numero (línea 12, col 14)
            valor: 2
        Evento (línea 13, col 5)
          nombre: 'TRANQUE'
```

## 5. Cambios respecto a la entrega original de P3

La entrega inicial se probó con módulos de prueba y propuso nombres de tokens e interfaces.
Al conectar los módulos del equipo, esas diferencias impedían importar el constructor del
lexer y construir las reglas de PLY. La integración usa el contrato de P1 y P2.

| Entrega de P3 | Versión integrada | Motivo |
| --- | --- | --- |
| Tokens `ASSIGN`, `SEMI`, `PLUS`, `INTEGER`, `STRING`… | `ASIGNAR`, `PUNTOYCOMA`, `MAS`, `NUMERO`, `CADENA`… | Nombres acordados en el README y usados por el lexer |
| `crear_lexer()` → `(lexer, errores)` | `construir_lexer()` con `lexer.errores`, dentro de `parser.analizar()` | Interfaz real de `lexer.py` |
| Su propio `parser.py` (clase `Parser`) | Se mantiene el `parser.py` de P2 | P2 ya usa los tokens reales y cuenta con pruebas de gramática, precedencia y recuperación |
| Nodos `Set`, `Binaria`, `Unaria`, `Entero` | `Asignar`, `BinOp`, `UnOp`, `Numero` | Nombres acordados en el README |
| Campos `cantidad`, `valor`, `operador`, `izquierda`, `derecha` | `argumento`, `expr`, `op`, `izq`, `der` | Los comandos de cantidad guardan `argumento`, `Asignar` usa `expr` y `BinOp` usa `op`, `izq` y `der`. Los literales conservan `valor`. |
| Ramas de `Si` y cuerpo de `Repetir` como `Bloque` | Listas de sentencias | Más simple de recorrer para P4 y P5; es la forma del ejemplo del enunciado (`Si(cond, cuerpo, si_no)`) |
| `Mostrar` y `Evento` con argumento obligatorio | Argumento opcional | Decisión P2-05: la semántica da un mensaje más claro |
| Errores impresos al final en `stderr` | El lexer y el parser los imprimen al encontrarlos, en `stdout` | Evita imprimir cada error dos veces |
| Tokens en `--debug` como `LexToken(...)` | Tabla de tokens de P1 (`imprimir_tokens`) | Más legible en el video y en el informe |

**Se conservó de P3:** `formatear_ast` (casi sin cambios), el flujo de `main.py` en dos pasadas, el
modo `--debug`, la interfaz propuesta para `semantica.py` e `interprete.py`, el programa de ejemplo y
el texto de las secciones 1 y 3.

### Verificación con el proyecto integrado

Se revisó la adaptación sobre `origin/main` en el commit `564a661` con el lexer, el parser, la semántica y el intérprete del equipo.

- `python -m unittest discover -s codigo -q` ejecutó 96 pruebas correctamente.
- Los cinco programas de `pruebas/validos/` llegaron a la simulación y terminaron con código 0. El caso de derrota también ejecutó la partida.
- Los cinco programas de `pruebas/invalidos/` terminaron con código 1 antes de la simulación.
- `python codigo/main.py pruebas/ast/01_ejemplo_readme.dsl --debug` mostró el AST y ejecutó la rama `ELSE`. El estado final fue día 2, km 15, salud 100, energía 60, dinero $24 y comida 8.
