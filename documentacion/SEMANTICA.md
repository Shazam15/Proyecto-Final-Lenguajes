# UTP Trail: Análisis semántico

Material para la sección de validaciones semánticas del informe técnico. Responsable: P4.
Fuentes: `codigo/semantica.py`, `codigo/test_semantica.py` y `codigo/ast_nodos.py`.

---

## 1. Propósito de la fase semántica

El analizador léxico y el analizador sintáctico garantizan que el programa esté bien escrito según la gramática, pero no pueden detectar errores de significado. Por ejemplo, `SET salud = 150;`, `MOSTRAR "hola" + 5;` o `AVANZAR -3;` son sintácticamente válidos, pero carecen de sentido en **UTP Trail**.

La semántica recorre el AST (`Programa`) **antes** de la simulación (`interprete.ejecutar`) para detectar todos los errores de significado y detener la ejecución si existe al menos uno. El recorrido no modifica ningún nodo del árbol, de modo que el intérprete recibe exactamente el mismo AST validado.

---

## 2. Tabla de símbolos

La tabla de símbolos (`AnalizadorSemantico.tabla_simbolos`) es un diccionario `nombre -> tipo` que registra las variables disponibles y su tipo estático:

| Tipo | Descripción | Ejemplos |
| --- | --- | --- |
| `'numero'` | Enteros y variables del juego | `5`, `-3`, `2 * 3`, `salud` |
| `'texto'` | Cadenas entre comillas dobles | `"Hola UTP"` |
| `'booleano'` | Valores lógicos y comparaciones | `TRUE`, `FALSE`, `energia < 50` |
| `'desconocido'` | Centinela interno tras un error | Resultado de `"hola" + 5` o variable no declarada |

### Variables predeclaradas del juego

Al iniciar el análisis, la tabla se precarga con las 6 variables de estado del juego, todas de tipo `'numero'`:

| Variable | Tipo | Rango permitido al asignar con `SET` |
| --- | --- | --- |
| `salud` | `'numero'` | `0` a `100` |
| `energia` | `'numero'` | `0` a `100` |
| `km` | `'numero'` | `0` a `30` |
| `dinero` | `'numero'` | `>= 0` |
| `comida` | `'numero'` | `>= 0` |
| `dia` | `'numero'` | `>= 1` |

### Registro de variables de usuario (`SET`)

Cuando aparece `Asignar(nombre, expr)`:
1. Primero se analiza e infiere el tipo de `expr`. Esto impide que una autodeclaración inválida como `SET x = x + 1;` pase desapercibida.
2. Si `nombre` es una variable del juego, se exige que `expr` sea `'numero'` y se verifican sus límites si la expresión es constante.
3. Si `nombre` es una variable de usuario, se registra o actualiza en `tabla_simbolos[nombre]` con el tipo inferido. Se usa una tabla plana para todo el programa porque el lenguaje no posee declaraciones locales por bloque (`IF`, `REPEAT`, `BEGIN...END`).

---

## 3. Las 4 validaciones semánticas

### Validación 1: Variable no declarada
- **Qué revisa:** todo nodo `Variable(nombre)` debe existir en `tabla_simbolos` antes de ser leído.
- **Justificación:** si una variable nunca fue creada con `SET` ni pertenece al estado del juego (por ejemplo, `MOSTRAR gasolina;`), el intérprete no tendría ningún valor que leer en tiempo de ejecución.

### Validación 2: Tipos incompatibles
- **Qué revisa:**
  - Operadores aritméticos (`+`, `-`, `*`, `/`) y relacionales (`>`, `<`, `>=`, `<=`): ambos operandos deben ser `'numero'`. En `/` además se rechaza la división entre cero constante.
  - Operadores de igualdad (`==`, `!=`): ambos operandos deben tener el mismo tipo.
  - Operadores lógicos (`AND`, `OR`) y unario `NOT`: requieren `'booleano'`.
  - Menos unario (`-`): requiere `'numero'`.
  - Condición de `IF`: debe ser `'booleano'`.
  - Repeticiones de `REPEAT` y argumentos de `AVANZAR`, `COMER`, `COMPRAR`, `TRABAJAR`: deben ser `'numero'`.
- **Justificación:** la gramática unifica todas las expresiones bajo el no terminal `expr`, permitiendo combinaciones como `"hola" + 5` o `IF 1 THEN`. Validar los tipos evita operaciones indefinidas en la simulación.

### Validación 3: Argumento obligatorio y positivo
- **Qué revisa:**
  - `AVANZAR`, `COMER`, `COMPRAR`, `TRABAJAR`, `MOSTRAR` y `EVENTO` no pueden tener `argumento = None` (o `nombre = None` en `EVENTO`).
  - `AVANZAR`, `COMER`, `COMPRAR`, `TRABAJAR` y `REPEAT` rechazan valores constantes `<= 0` (por ejemplo, `AVANZAR -3;`, `COMER 0;`, `REPEAT 0 TIMES`).
- **Justificación:** el parser acepta argumentos omitidos (`AVANZAR;`) dejando `None` en el AST para que la semántica emita un mensaje específico. Asimismo, en el juego no tiene sentido avanzar, comer, comprar o trabajar cantidades nulas o negativas.

### Validación 4: Límites del juego
- **Qué revisa:**
  - En `EVENTO nombre;`, `nombre` debe pertenecer al conjunto `{'TRANQUE', 'LLUVIA', 'PARCIAL'}`.
  - En `SET` sobre variables del juego (`salud`, `energia`, `km`, `dinero`, `comida`, `dia`), si la expresión se puede evaluar estáticamente (`_evaluar_entero_constante`), el resultado debe estar dentro de los límites del dominio (por ejemplo, `salud` entre `0` y `100`).
- **Justificación:** los nombres de eventos llegan desde el lexer como `ID` genéricos y los números negativos llegan como `UnOp('-', Numero(...))`. Evaluar expresiones constantes en el AST permite detectar tanto `SET salud = 150;` como `SET salud = -5;` o `EVENTO TERREMOTO;`.

---

## 4. Formato de mensajes y recuperación

Todos los errores siguen el formato acordado por el equipo:

```text
[Error semántico] línea L, col C: mensaje claro
```

- `semantica.analizar(arbol)` **no detiene el recorrido** al encontrar el primer error: acumula todos los diagnósticos en `self.errores` y devuelve la lista completa sin imprimir en consola (`main.py` se encarga de imprimirlos).
- Cuando una subexpresión falla, `_inferir_tipo` devuelve `TIPO_DESCONOCIDO` para evitar errores secundarios en cascada sobre la misma expresión (por ejemplo, que `("hola" + 5) * 2` reporte dos errores en lugar de uno).
