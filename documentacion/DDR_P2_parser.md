# Bitácora DDR: entradas de P2 (parser)

## Diseño de precedencia de operadores

Estoy trabajando en el analizador sintáctico de un lenguaje DSL para un juego de texto llamado UTP Trail. El lexer ya está implementado y utiliza PLY.

Necesito definir la precedencia y asociatividad de los operadores aritméticos, relacionales y lógicos.

Los operadores del lenguaje son:
- Lógicos: OR, AND, NOT.
- Relacionales: ==, !=, >, <, >=, <=.
- Aritméticos: +, -, *, /.
- Menos unario: -.

Antes de proponer código:
1. Explica qué problemas pueden aparecer si todos los operadores se incluyen en una única regla de expresiones.
2. Propón al menos dos formas de resolver la precedencia.
3. Explica las ventajas y desventajas de cada alternativa.
4. Recomienda pruebas que permitan comprobar la precedencia y la asociatividad.

No modifiques el código todavía. Quiero entender las alternativas antes de elegir una.

## Precedencia de NOT y comparaciones encadenadas

Analiza cómo debería comportarse NOT en expresiones como:

NOT km >= 30
NOT a AND b
NOT x != y

También quiero definir qué ocurre con comparaciones encadenadas, por ejemplo:

1 < km < 30

Compara las opciones de precedencia para NOT y las alternativas de asociatividad para los operadores relacionales.

Considera que el lenguaje utiliza expresiones booleanas para las condiciones de IF. Recomienda un comportamiento coherente y explica qué pruebas unitarias permitirían verificarlo.

No cambies la gramática hasta que revisemos la propuesta.

## Conflicto del ELSE colgante

Revisa la gramática actual de UTP Trail y analiza el comportamiento de las estructuras IF, THEN, ELSE y ENDIF.

El lenguaje utiliza ENDIF como cierre obligatorio de los condicionales.

Quiero entender:
1. Qué es el problema del ELSE colgante.
2. Por qué puede aparecer un conflicto shift/reduce.
3. Si utilizar ENDIF obligatorio elimina ese problema en nuestra gramática.
4. Cómo comprobarlo utilizando PLY.

Propón un ejemplo de condicionales anidados y una contraprueba que permita observar qué ocurre si se elimina ENDIF.

No afirmes que no existen conflictos sin comprobar la salida real del generador de parser.

## Recuperación de errores sintácticos

Estoy implementando la recuperación de errores sintácticos en el parser de UTP Trail utilizando PLY.

El objetivo es que el analizador pueda informar más de un error durante una ejecución, en lugar de detenerse inmediatamente ante el primero.

Analiza estas posibilidades:
- Detener el análisis al encontrar el primer error.
- Recuperar el análisis al encontrar el siguiente punto y coma.
- Utilizar también ENDIF, ENDREPEAT y END como puntos de sincronización.

Compara las alternativas y explica qué limitaciones tiene la recuperación de errores de PLY.

Después, propón una implementación pequeña y un conjunto de programas DSL para comprobar su comportamiento, incluyendo errores consecutivos y errores dentro de bloques.

## Argumentos opcionales en la sintaxis

En UTP Trail, algunos comandos necesitan argumentos obligatorios, como AVANZAR, COMER, COMPRAR, TRABAJAR, MOSTRAR y EVENTO.

Sin embargo, quiero que el parser pueda construir el AST incluso cuando el argumento esté ausente, dejando su valor como None, para que la fase semántica pueda emitir un mensaje más específico.

Analiza cómo implementar este comportamiento en la gramática de PLY.

Explica:
1. Qué diferencia existe entre detectar la ausencia del argumento en el parser y hacerlo en la semántica.
2. Cómo representar el argumento ausente en el AST.
3. Qué cambios necesitaría la fase semántica.
4. Qué pruebas deberían comprobar que AVANZAR; es sintácticamente válido, pero semánticamente incorrecto.

No modifiques las reglas sin explicar primero las consecuencias para las demás fases.