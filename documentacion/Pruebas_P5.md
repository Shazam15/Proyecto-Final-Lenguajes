# Pruebas de simulación de UTP Trail (P5)

Se probaron diez archivos DSL con `python codigo/main.py <archivo.dsl>` desde la raíz del repositorio. Los cinco programas válidos llegaron a la simulación y devolvieron el código `0`. Los cinco inválidos devolvieron `1` con diagnóstico léxico, sintáctico o semántico. El resultado de la partida (victoria, derrota o partida incompleta) es independiente del código de salida del proceso.

Las figuras corresponden a las ejecuciones guardadas de la P5 (commit `d92bc51`).

## Programas válidos

### 1. Victoria con avance y descanso

Programa: [`01_basico.dsl`](../pruebas/validos/01_basico.dsl) · Código de salida: `0`.

`ESTADO` muestra los recursos iniciales. El primer avance deja la partida en 10 km, con 80 de energía y 9 de comida. El descanso inicia el día 2 y recupera la energía. El segundo avance llega a 30 km y anuncia la victoria.

![Captura 1. Victoria con avance y descanso](evidencia_p5/validos-01_basico.png)

### 2. Expresiones y administración de recursos

Programa: [`02_expresiones.dsl`](../pruebas/validos/02_expresiones.dsl) · Código de salida: `0`.

Las variables y expresiones determinan las cantidades. `TRABAJAR` sube el dinero a $30, `COMPRAR` lo baja a $24 y aumenta la comida. Tras la lluvia y `COMER`, la salud vuelve a 100. `MOSTRAR` imprime `TRUE` y la partida queda incompleta en 8 km.

![Captura 2. Expresiones y administración de recursos](evidencia_p5/validos-02_expresiones.png)

### 3. Selección de rama y ejecución de bloque

Programa: [`03_condicional.dsl`](../pruebas/validos/03_condicional.dsl) · Código de salida: `0`.

`PARCIAL` reduce la energía a 80. El condicional ejecuta el descanso y el tranque del bloque seleccionado. La partida avanza a 30 km y termina con victoria en el día 3.

![Captura 3. Selección de rama y ejecución de bloque](evidencia_p5/validos-03_condicional.png)

### 4. Repetición de avance y descanso

Programa: [`04_repeticion.dsl`](../pruebas/validos/04_repeticion.dsl) · Código de salida: `0`.

El ciclo repite tramos de 5 km. Se alcanza la meta en el día 6, con 4 unidades de comida. La simulación termina al llegar a 30 km.

![Captura 4. Repetición de avance y descanso](evidencia_p5/validos-04_repeticion.png)

### 5. Fin anticipado por salud agotada

Programa: [`05_derrota.dsl`](../pruebas/validos/05_derrota.dsl) · Código de salida: `0`.

Cada evento `LLUVIA` resta 10 de salud. Cuando la salud llega a 0, se anuncia la derrota y se detiene el recorrido. El programa es válido y sale con código `0`.

![Captura 5. Fin anticipado por salud agotada](evidencia_p5/validos-05_derrota.png)

## Programas inválidos

### 6. Carácter fuera del lenguaje

Programa: [`01_caracter_ilegal.dsl`](../pruebas/invalidos/01_caracter_ilegal.dsl) · Código de salida: `1`.

El lexer identifica `@` en la línea 1, columna 11. Se rechaza el programa antes de simular.

![Captura 6. Carácter fuera del lenguaje](evidencia_p5/invalidos-01_caracter_ilegal.png)

### 7. Cadena sin comilla de cierre

Programa: [`02_cadena_sin_cerrar.dsl`](../pruebas/invalidos/02_cadena_sin_cerrar.dsl) · Código de salida: `1`.

El lexer señala la cadena sin cerrar en la línea 1, columna 9. El parser también informa un fin de archivo prematuro.

![Captura 7. Cadena sin comilla de cierre](evidencia_p5/invalidos-02_cadena_sin_cerrar.png)

### 8. Varios errores sintácticos en un archivo

Programa: [`03_sintaxis.dsl`](../pruebas/invalidos/03_sintaxis.dsl) · Código de salida: `1`.

El parser informa un `=` inesperado en la línea 1 y un `DESCANSAR` inesperado en la línea 3; este último diagnóstico sugiere revisar el punto y coma anterior.

![Captura 8. Varios errores sintácticos en un archivo](evidencia_p5/invalidos-03_sintaxis.png)

### 9. Variables y tipos

Programa: [`04_semantica_tipos.dsl`](../pruebas/invalidos/04_semantica_tipos.dsl) · Código de salida: `1`.

La primera pasada identifica tres problemas: `gasolina` sin declarar, suma de texto con un número y condición de `IF` numérica.

![Captura 9. Variables y tipos](evidencia_p5/invalidos-04_semantica_tipos.png)

### 10. Argumentos, límites y eventos

Programa: [`05_semantica_limites.dsl`](../pruebas/invalidos/05_semantica_limites.dsl) · Código de salida: `1`.

La primera pasada informa cinco problemas: falta de argumento en `AVANZAR`, cantidad negativa en `COMER`, cero repeticiones, salud fuera de rango y evento `TERREMOTO` inexistente.

![Captura 10. Argumentos, límites y eventos](evidencia_p5/invalidos-05_semantica_limites.png)
