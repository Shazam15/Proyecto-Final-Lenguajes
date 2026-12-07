# Reflexión individual · P4 (Semántica)

**Integrante:** XxDerek18xX  
**Pregunta 3:** ¿Qué sugerencia de la IA cambiaste o rechazaste, y por qué?

Fueron dos principalmente: una en donde había un problema con los números negativos. La IA sugería revisar solo si el dato es `Numero` (`if isinstance(expr, Numero)`). Pero, en este proyecto el parser convierte los negativos en una operación `UnOp('-', Numero(3))`, no en un `Numero`. Se tuvo que cambiar la función para calcular los negativos y sumas constantes en lugar de revisar solo `Numero`. También otra sugerencia era imprimir los errores dentro del analizador, por lo que los errores no se enviaban como una lista de mensajes hacia el `main`, rompiendo la interfaz esperada.
