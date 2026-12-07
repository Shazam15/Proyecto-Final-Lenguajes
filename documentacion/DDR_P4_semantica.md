# Bitácora DDR: entradas de P4 (semántica)

Registro de decisiones de diseño de la Parte 4 (`codigo/semantica.py` y `codigo/test_semantica.py`).

## P4-01 · Evaluar expresiones constantes y usar `TIPO_DESCONOCIDO` para no ocultar negativos ni propagar errores

- **Fecha:** 3 de diciembre de 2026
- **Decisión.** Implementar `_evaluar_entero_constante(nodo)` para calcular en tiempo de análisis nodos `Numero`, `UnOp('-')` y `BinOp` aritméticos constantes, y retornar `TIPO_DESCONOCIDO` cuando una subexpresión ya produjo un error semántico.
- **Alternativas.** (1) Comprobar únicamente `isinstance(nodo, Numero)` al validar límites y argumentos positivos; (2) retornar `None` o lanzar una excepción al primer error de tipo.
- **Criterio.** En UTP Trail, un número negativo como `-3` no llega como `Numero(-3)` sino como `UnOp('-', Numero(3))`. Comprobar solo `Numero` habría dejado pasar `AVANZAR -3;` y `SET salud = -5;` sin reportar error. Además, devolver `TIPO_DESCONOCIDO` evita reportar múltiples errores falsos en expresiones compuestas como `("hola" + 5) * 2`.
- **Uso de IA.** Se consultó la estructura de recorrido sobre el AST de `ast_nodos.py` y se detectó la necesidad de evaluar `UnOp('-', ...)` explícitamente al revisar `parser.py`, corrigiendo la comprobación ingenua sobre `Numero`.
- **Verificación.** Se ejecutaron `test_semantica.py` (`test_salud_fuera_de_rango`, `test_argumentos_negativos_o_cero`, `test_sumar_texto_con_numero`) y `main.py ../pruebas/invalidos/05_semantica_limites.dsl`, detectando `COMER -3;` y `SET salud = 150;` con línea y columna exactas.
- **Resultado.** La validación detecta negativos, cero y expresiones constantes fuera de rango sin detenerse en el primer fallo.

## P4-02 · Mantener el AST inmutable y devolver la lista de errores sin imprimir

- **Fecha:** 3 de diciembre de 2026
- **Decisión.** Hacer que `semantica.analizar(arbol)` devuelva una `list[str]` con los mensajes `[Error semántico] línea L, col C: ...`, sin imprimir en `stdout` y sin mutar los nodos del AST, utilizando una tabla de símbolos plana reiniciada en cada llamada.
- **Alternativas.** (1) Imprimir los errores directamente dentro de `semantica.py` como hacen `lexer.py` y `parser.py`; (2) anotar atributos de tipo directamente sobre los nodos del AST.
- **Criterio.** `main.py` espera recibir la lista de mensajes desde `semantica.analizar(arbol)` para imprimirlos en la sección `=== Semántica ===` en modo `--debug` y detener la segunda pasada si la lista no está vacía. Además, `ast_nodos.py` exige que el árbol permanezca intacto entre la primera pasada (semántica) y la segunda (simulación).
- **Uso de IA.** Se generó el esqueleto de `AnalizadorSemantico` y las pruebas de verificación de inmutabilidad (`repr(arbol)` antes y después) y captura de `stdout` vacía.
- **Verificación.** Pasaron las 96 pruebas unitarias (`python -m unittest discover -v`), incluyendo `test_reporta_todos_los_errores_sin_imprimir` y `test_main.py`, y se comprobó `04_semantica_tipos.dsl` con 3 diagnósticos y código de salida 1.
- **Resultado.** Integración limpia con `main.py` y `interprete.py` sin acoplamiento de entrada/salida.
