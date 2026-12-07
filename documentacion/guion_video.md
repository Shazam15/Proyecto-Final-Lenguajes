# Guion del video de UTP Trail

**Duración total:** unos 11 minutos. El enunciado pide entre 7 y 15.

**Cómo grabar:**
- Cada uno graba su parte con la pantalla compartida y la cámara encendida.
- Antes de grabar, abrir una terminal en `codigo/`. Todos los comandos se ejecutan desde ahí.
- P5 une las partes en el orden de la tabla.

| # | Quién | Tema | Tiempo |
| --- | --- | --- | --- |
| 1 | P1 · Diego | Presentación, el lenguaje y el lexer | 2:30 |
| 2 | P2 · Samuel | El parser: gramática, precedencia y errores de sintaxis | 2:30 |
| 3 | P3 | El AST y las dos pasadas | 1:45 |
| 4 | P4 | La semántica | 1:45 |
| 5 | P5 | La simulación y las pruebas | 2:00 |
| 6 | P1 · Diego | Una decisión tomada con IA y el cierre | 0:45 |

Lo que pide el enunciado y quién lo muestra:

| Punto | Quién |
| --- | --- |
| El lenguaje | P1 |
| El lexer | P1 |
| El parser | P2 |
| Los errores | P1 (léxicos), P2 (sintácticos), P4 (semánticos) |
| Los programas válidos | P5 |
| El AST | P3 |
| La semántica | P4 |
| La simulación | P5 |
| La decisión tomada con IA | P1 |
| La participación de cada uno | todos |

---

## 1. P1 · Diego: el lenguaje y el lexer (2:30)

**En pantalla:** `../pruebas/ast/01_ejemplo_readme.dsl` abierto en el editor.

> Hola, somos el equipo de UTP Trail. Yo soy Diego y me tocó el lexer.
>
> UTP Trail es un juego de texto inspirado en Oregon Trail. Un estudiante tiene que recorrer 30 km hasta la UTP sin quedarse sin salud, energía, dinero ni comida.
>
> El lenguaje tiene nueve comandos, como `AVANZAR`, `DESCANSAR`, `COMER`, `COMPRAR` y `TRABAJAR`. También tiene variables con `SET`, condicionales `IF … ENDIF`, ciclos `REPEAT … TIMES` y bloques `BEGIN … END`. Las palabras reservadas van en mayúsculas.

**Ejecutar:**

```bash
python3 lexer.py ../pruebas/lexer/06_errores_lexicos.dsl
```

> El lexer está hecho con PLY y reconoce 40 tokens. Cada token guarda su tipo, su valor, la línea y la columna.
>
> Las palabras reservadas no tienen un patrón propio. Se reconocen como identificador y después se buscan en un diccionario. Así `AVANZAR` sale como palabra reservada, pero `AVANZAR2` sale como un ID completo y no se parte en dos.
>
> Cuando encuentra un carácter que no conoce, como esta `@`, el lexer reporta el error con su línea y su columna y sigue leyendo. Por eso aparecen todos los errores en una sola ejecución.

---

## 2. P2 · Samuel: el parser (2:30)

**En pantalla:** la tabla `precedence` en `parser.py`.

> Yo soy Samuel y me tocó el parser, también con PLY. La gramática es LALR(1).
>
> La regla de las expresiones es ambigua a propósito. Esta tabla de precedencia decide el orden: `OR` es lo más débil, después `AND`, `NOT`, las comparaciones, la suma y la resta, la multiplicación y la división, y por último el menos unario.
>
> Tres decisiones. Primera: las comparaciones son `%nonassoc`, así que `1 < km < 30` da error de sintaxis. Segunda: `NOT` va por debajo de las comparaciones, y por eso `NOT km >= 30` se lee como «no llegué». Tercera: cada `IF` cierra con `ENDIF`, y así el `ELSE` nunca queda ambiguo.

**Ejecutar:**

```bash
python3 parser.py --tabla
```

> El parser tiene 87 estados y 0 conflictos. La tabla de precedencia descarta 168 acciones. Si la quitamos, PLY reporta 156 conflictos shift/reduce, y si quitamos el `ENDIF`, aparece el conflicto del else colgante.

**Ejecutar:**

```bash
python3 main.py ../pruebas/parser/02_errores_sintacticos.dsl
```

> Este programa tiene cuatro errores. Cuando el parser encuentra uno, salta hasta el siguiente punto y coma y sigue, así que los reporta todos. Cuando puede, da una pista, como «¿falta un `;` al final de la instrucción anterior?».

---

## 3. P3: el AST y las dos pasadas (1:45)

**Ejecutar** y desplazarse hasta la sección `=== AST ===`:

```bash
python3 main.py ../pruebas/ast/01_ejemplo_readme.dsl --debug
```

> Yo soy [nombre] y me tocó el árbol de sintaxis abstracta.
>
> El parser arma el árbol mientras reconoce el programa. Cada regla devuelve un nodo: `Asignar` para `SET`, un nodo por comando, `Si` con su condición y sus dos ramas, `Repetir` con la cantidad y el cuerpo, y `BinOp` y `UnOp` para las operaciones.
>
> Cada nodo guarda la línea y la columna de su token. Aquí, el `Si` está en la línea 8, y su condición es un `BinOp` con el operador `<` en la columna 12. Los paréntesis no crean nodos, porque solo sirven para agrupar.
>
> `main.py` recorre el mismo árbol dos veces. En la primera, la semántica busca errores sin ejecutar nada. En la segunda, si no hubo errores, el intérprete lo ejecuta. Así, un programa con un error en la última línea no llega a simular la mitad de la partida.

---

## 4. P4: la semántica (1:45)

**Ejecutar:**

```bash
python3 main.py ../pruebas/invalidos/05_semantica_limites.dsl
```

> Yo soy [nombre] y me tocó la semántica. Recorre el árbol con una tabla de símbolos que ya trae las variables del juego: salud, energía, dinero, comida, km y día.
>
> Hace cuatro validaciones: que las variables estén declaradas, que los tipos sean compatibles, que los comandos tengan un argumento positivo y que se respeten los límites del juego.
>
> Este programa rompe cinco reglas y salen los cinco errores, cada uno con su línea y su columna: falta el argumento de `AVANZAR`, se come una cantidad negativa, el ciclo se repite cero veces, la salud vale 150 y el evento `TERREMOTO` no existe.
>
> Un detalle: `-3` no llega como un número, sino como la operación «menos» aplicada a 3. Por eso la semántica calcula esas expresiones antes de compararlas.

**Ejecutar (opcional, si alcanza el tiempo):**

```bash
python3 main.py ../pruebas/invalidos/04_semantica_tipos.dsl
```

---

## 5. P5: la simulación y las pruebas (2:00)

**Ejecutar:**

```bash
python3 main.py ../pruebas/validos/03_condicional.dsl
```

> Yo soy [nombre] y me tocó la simulación y las pruebas.
>
> Si el programa pasa la semántica, el intérprete juega la partida y muestra el estado después de cada comando. Aquí, `PARCIAL` baja la energía y el `IF` decide descansar. Luego avanzamos hasta el km 30 y ganamos el día 3.

**Ejecutar:**

```bash
python3 main.py ../pruebas/validos/05_derrota.dsl
```

> Esta partida termina en derrota: tres lluvias dejan la salud en 0. El programa es correcto y la simulación también: perder es parte del juego, no un error.

**Ejecutar:**

```bash
python3 main.py ../pruebas/invalidos/01_caracter_ilegal.dsl
```

> Preparamos diez programas: cinco válidos y cinco inválidos. Hay uno inválido por cada fase: léxico, sintáctico y semántico. Ninguno de los inválidos llega a ejecutarse. Las diez salidas están en la sección de pruebas del informe.

---

## 6. P1 · Diego: una decisión tomada con IA y el cierre (0:45)

**En pantalla:** la entrada P1-02 de la bitácora.

> Usamos IA en todas las partes y registramos cada decisión en la bitácora. Un ejemplo: para calcular la columna de cada token, la IA supuso que todos los tokens de PLY traen el atributo `lexer`. Al ejecutar el lexer por primera vez, falló en el tercer token. Revisamos el código de PLY y vimos que ese atributo solo existe cuando la regla es una función. Lo corregimos pasando el lexer como parámetro y agregamos una prueba para ese caso.
>
> Esa es nuestra regla: la IA propone y nosotros verificamos con pruebas. Gracias.
