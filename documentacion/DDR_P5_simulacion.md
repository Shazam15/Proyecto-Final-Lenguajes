# Bitácora de decisiones de P5

Registro retrospectivo basado en el código del commit `d92bc51` y en las ejecuciones guardadas. El commit está fechado el 3 de diciembre de 2026. La fecha exacta de cada decisión y los prompts históricos quedan pendientes de confirmación.

## P5-01 · Ejecutar sobre el AST validado

- **Decisión.** Hacer que `main.py` ejecute el mismo AST tras la validación semántica y que el intérprete mantenga el estado de una partida por ejecución.
- **Alternativas.** Interpretar el texto DSL en una segunda lectura o ejecutar los comandos conforme el parser reconoce cada regla.
- **Criterio.** Reutilizar los nodos acordados por el equipo y evitar cambios en el estado del juego si el programa contiene errores previos.
- **Uso de IA.** ChatGPT implementó la P5 en la rama `p5-simulacion`. La implementación separa el recorrido del AST, la evaluación de expresiones y los efectos de los comandos. Prompt original pendiente de recuperar.
- **Verificación.** La salida de `03_condicional.dsl` muestra la rama ejecutada y la de `04_semantica_tipos.dsl` se detiene con tres diagnósticos, antes de mostrar el estado inicial.
- **Evaluación del resultado.** La evidencia coincide con el comportamiento esperado en esos casos.

## P5-02 · Comprobar resultados de partida y errores del lenguaje

- **Decisión.** Mantener cinco programas válidos y cinco inválidos, con la salida capturada y el código de retorno registrado por caso.
- **Alternativas.** Probar solo una partida que gana o depender exclusivamente de la suite unitaria.
- **Criterio.** Cubrir recorridos completos por el punto de entrada, incluidas la derrota, la partida incompleta y las tres fases que pueden rechazar un programa.
- **Uso de IA.** ChatGPT preparó los casos y la evidencia de ejecución. Prompt original pendiente de recuperar.
- **Verificación.** Las salidas guardadas muestran código `0` con salud en cero para `05_derrota.dsl` y código `1` con cinco diagnósticos para `05_semantica_limites.dsl`. La [sección de pruebas](Pruebas_P5.md) reúne las diez capturas.
- **Evaluación del resultado.** Los registros distinguen correctamente una derrota dentro del juego de un rechazo del programa.
