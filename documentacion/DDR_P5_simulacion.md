# Bitácora DDR: entradas de P2 (simulación)

## Diseño del intérprete

Estoy desarrollando el intérprete de UTP Trail. El parser ya genera un AST y la fase semántica valida el programa antes de ejecutarlo.

Necesito diseñar el funcionamiento del intérprete.

El juego administra:
- Salud.
- Energía.
- Dinero.
- Comida.
- Distancia recorrida.
- Día actual.

Los comandos incluyen AVANZAR, DESCANSAR, COMER, COMPRAR, TRABAJAR, EVENTO, MOSTRAR y ESTADO.

Analiza cómo separar:
1. El recorrido de los nodos del AST.
2. La evaluación de expresiones.
3. La ejecución de comandos.
4. La modificación del estado del juego.
5. La detección de victoria o derrota.

Primero describe la arquitectura y las responsabilidades de cada componente. Después presenta una implementación por partes que respete los nodos existentes.

## Evaluación de expresiones y estructuras de control

Revisa cómo debería evaluar el intérprete las expresiones y estructuras de control de UTP Trail.

Quiero comprobar el comportamiento de:
- Operaciones aritméticas.
- Comparaciones.
- AND, OR y NOT.
- Condicionales IF/ELSE.
- Ciclos REPEAT.
- Bloques BEGIN/END.

Utiliza ejemplos pequeños de programas DSL para explicar el resultado esperado de cada operación.

Presta atención a los condicionales anidados y a las repeticiones. También analiza qué debe suceder cuando una partida llega a 30 km o cuando la salud llega a cero durante un ciclo.

No asumas que una ejecución correcta del parser significa que la simulación también es correcta.

## Diseño de programas de prueba

Necesito diseñar un conjunto de programas DSL para probar la simulación de UTP Trail.

Quiero cinco programas válidos y cinco inválidos.

Los válidos deberían cubrir:
- Una partida que termina en victoria.
- Uso de variables y expresiones.
- Condicionales.
- Repeticiones.
- Una derrota por agotamiento de salud.

Los inválidos deberían cubrir:
- Caracteres ilegales.
- Cadenas sin cerrar.
- Errores sintácticos.
- Variables no declaradas y tipos incompatibles.
- Argumentos ausentes, valores fuera de rango y eventos inexistentes.

Para cada programa, proporciona:
1. Objetivo de la prueba.
2. Código DSL.
3. Resultado esperado.
4. Fase que debería procesarlo o rechazarlo.
5. Condiciones que permitirían determinar si pasó o falló.

No inventes resultados de ejecución. Distingue claramente entre resultados esperados y resultados realmente comprobados.

## Verificación de las ejecuciones

Revisa las pruebas de simulación de UTP Trail y ayúdame a verificar que las salidas coincidan con el comportamiento esperado.

Para cada archivo DSL:
- Identifica el estado inicial.
- Sigue los comandos en el orden en que se ejecutan.
- Calcula los cambios de salud, energía, dinero, comida, distancia y día.
- Determina si la partida debería terminar en victoria, derrota o quedar incompleta.
- Comprueba si el programa debería devolver código de salida 0 o 1.

Si encuentras una discrepancia, señala el comando y el estado donde aparece. No cambies el resultado esperado para que coincida con una salida incorrecta.

