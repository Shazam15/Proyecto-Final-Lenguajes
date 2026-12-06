# Bitácora DDR de P3 · AST y recorrido

Registro retrospectivo del 5 de diciembre de 2026. Los hechos iniciales corresponden a la entrega preparada el 3 de diciembre y a la adaptación registrada en el commit `a1d4624`. Codex redactó estas entradas a partir de la conversación y del código integrado.

## P3-01 · Usar el contrato del equipo al construir el AST

- **Decisión.** Conservar las reglas de P2 y usar los tipos de nodo y los tokens acordados. `main.py` consume `parser.analizar(texto)`, que usa el lexer de P1.
- **Alternativas.** Incorporar el parser de referencia que se escribió para la entrega inicial o integrar la Parte 3 sobre el parser de P2. Se integró sobre el de P2.
- **Criterio.** Mantener las interfaces que comparten el parser, la semántica y el intérprete. Las reglas del equipo ya tenían pruebas de precedencia y recuperación.
- **Uso de IA.** Ante «ahora si tengo que hacer la parte 3 encargate», Codex generó una versión de referencia con los nombres `ASSIGN`, `INTEGER` y `crear_lexer()`. Esos nombres se habían supuesto a partir del material disponible y resultaron incompatibles con `ASIGNAR`, `NUMERO` y `construir_lexer()`.
- **Verificación.** Codex comparó la adaptación con el código del equipo. El ejemplo del README produjo un `Asignar` y un `Si` con un `BinOp`, y recorrió la rama `ELSE` durante la partida. Las pruebas de lexer y parser pasaron.
- **Resultado.** Los dobles iniciales aceptaron la interfaz supuesta. La integración con los módulos reales permitió detectar y corregir esa diferencia.

## P3-02 · Reutilizar el AST después de la validación semántica

- **Decisión.** Pasar el mismo `Programa` a la semántica y al intérprete desde `main.py`. La simulación arranca cuando el análisis previo termina sin errores.
- **Alternativas.** Volver a analizar el texto para simularlo o entregar al intérprete el árbol que ya recibió la semántica. Se reutilizó el árbol.
- **Criterio.** Mantener la estructura que se validó y hacer que los errores previos detengan la ejecución antes de modificar el estado de una partida.
- **Uso de IA.** Codex propuso el flujo de dos pasadas al implementar la Parte 3 y verificó la adaptación con los módulos reales ante «tengo visual studio con el proyecto abierto miralo y has los cambio que luego tengo que hacer pull de eso».
- **Verificación.** En `origin/main` (`564a661`) pasaron 96 pruebas unitarias. Los cinco programas válidos llegaron a simulación con código 0 y los cinco inválidos se detuvieron antes de la simulación con código 1.
- **Resultado.** Los casos válidos e inválidos verificaron el orden de las fases desde el punto de entrada real.
