# Bitácora DDR: entradas de P3 (ast)

## Diseño de los nodos del AST

Estoy trabajando en el AST de UTP Trail, un lenguaje DSL para simular un juego de texto.

El equipo ya definió los nombres de los tokens y la estructura general del lenguaje. Necesito revisar qué nodos son necesarios para representar los programas.

Analiza las siguientes estructuras:
- Programa.
- Asignaciones.
- Comandos del juego.
- Condicionales IF/ELSE.
- Ciclos REPEAT.
- Bloques BEGIN/END.
- Operaciones binarias y unarias.
- Literales y variables.

Para cada estructura, explica qué información debería almacenar el nodo y cómo se relacionaría con los demás.

No inventes nombres de tokens ni cambies las interfaces existentes. Primero presenta una propuesta de estructura y algunos ejemplos de árboles resultantes.

## Construcción y recorrido del AST

Revisa la implementación actual de ast_nodos.py y explica cómo se construye y recorre el árbol de sintaxis abstracta.

Utiliza este ejemplo como referencia:

SET energia = 100;
IF energia < 50 THEN
    DESCANSAR;
ELSE
    AVANZAR 5;
ENDIF

Quiero conocer:
1. Qué nodos deberían generarse.
2. Cómo se representa la condición.
3. Cómo se almacenan las instrucciones de ambas ramas.
4. Cómo se recorre el árbol sin modificar su contenido.

Identifica posibles problemas de diseño y recomienda pruebas para comprobar que cada nodo conserva correctamente la información del programa.

## Compatibilidad con el parser y las demás fases

Necesito integrar el AST con los módulos existentes de UTP Trail.

Revisa las interfaces reales de:
- lexer.py
- parser.py
- ast_nodos.py
- semantica.py
- interprete.py
- main.py

Compara los nombres de tokens, las clases de nodos y los métodos utilizados por cada módulo.

Identifica incompatibilidades antes de modificar archivos. Presenta una tabla con:
- Interfaz esperada.
- Interfaz disponible.
- Diferencia encontrada.
- Cambio recomendado.
- Módulos que podrían verse afectados.

No reemplaces implementaciones completas ni cambies nombres acordados por el equipo. Prioriza adaptar los componentes para que trabajen juntos.

## Flujo de ejecución del programa

Analiza el flujo de ejecución de UTP Trail desde que el usuario proporciona un archivo DSL hasta que comienza la simulación.

Quiero que el programa siga este orden:

1. Análisis léxico.
2. Análisis sintáctico.
3. Construcción del AST.
4. Validación semántica.
5. Ejecución del intérprete.

Evalúa si es conveniente reutilizar el mismo objeto Programa después de la validación semántica, en lugar de volver a analizar el texto.

Explica qué debería suceder cuando una fase encuentra errores y cómo evitar que el intérprete modifique el estado del juego cuando el programa no es válido.

Propón pruebas de integración para verificar el flujo completo.

