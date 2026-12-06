# Anexo B: taller de calibración

Responsable: P4. Para copiar en `informe_tecnico.docx`.

Este anexo resuelve los tres ejercicios del taller de calibración sobre errores típicos de la IA al construir compiladores con PLY.

---

## B.1 Caza de errores en un lexer generado por IA

Cuando se pide a una IA un analizador léxico en PLY sin restricciones, suelen aparecer cuatro defectos clásicos:

1. **Palabras reservadas definidas como reglas de cadena (`t_IF = r'IF'`):**
   - *Problema:* en PLY todas las reglas de función (`def t_ID`) se evalúan **antes** que las reglas de cadena, sin importar el orden en el archivo. Si `t_ID` es una función y `t_IF` es una cadena, `IF` siempre será capturado como `ID`. Y si ambos son cadenas, `t_IF = r'IF'` captura el prefijo de identificadores como `IFX` (generando `IF` + `ID('X')`).
   - *Solución aplicada en el proyecto:* una única función `t_ID` que consulta el diccionario `reservadas` (`t.type = reservadas.get(t.value, 'ID')`).

2. **`t_error` que no avanza el puntero (`t.lexer.skip(1)`):**
   - *Problema:* si `t_error` solo imprime el error y no llama a `t.lexer.skip(1)`, PLY vuelve a leer el mismo carácter inválido o lanza `LexError` deteniendo el análisis en el primer error.
   - *Solución:* registrar el mensaje con `t.value[0]` (porque `t.value` contiene todo el resto de la entrada) y llamar a `t.lexer.skip(1)` para reportar varios errores léxicos por archivo.

3. **Falta de cálculo de columna y conteo de líneas en `\n`:**
   - *Problema:* PLY no mantiene columnas automáticamente y solo incrementa `lineno` si el programador define `t_newline` (`t.lexer.lineno += len(t.value)`). Además, las reglas de comentarios o cadenas no deben consumir `\n` sin contarlo.
   - *Solución:* calcular la columna buscando el último `\n` antes de `lexpos` en `lexdata`.

4. **Comentarios `//` después de `DIV` (`/`) o `#` sin escapar:**
   - *Problema:* PLY compila las regex con `re.VERBOSE`, donde `#` inicia un comentario de Python y los espacios se ignoran si no se escapan (`\#`). Además, `//` debe evaluarse antes que `/` (`DIV`).

---

## B.2 El `else` colgante (*dangling else*)

### El problema clásico
En gramáticas tipo C o Pascal donde el condicional no tiene delimitador de cierre:

```text
sentencia -> IF expr THEN sentencia
           | IF expr THEN sentencia ELSE sentencia
```

Una entrada anidada como:

```text
IF a THEN IF b THEN x; ELSE y;
```

es ambigua: el `ELSE y;` podría asociarse al `IF b` (interno) o al `IF a` (externo). En un parser LALR(1) como PLY, esto produce un **conflicto shift/reduce** en el estado donde el lookahead es `ELSE`: ¿desplazar (`shift`) `ELSE` para completar el `IF` interno, o reducir (`reduce`) el `IF` interno sin `ELSE` para que el `ELSE` pertenezca al `IF` externo? Por defecto PLY resuelve el conflicto haciendo `shift`, asociando el `ELSE` al `IF` más cercano.

### Cómo lo resuelve UTP Trail
En nuestra gramática ([`GRAMATICA.md`](GRAMATICA.md)), todo condicional se cierra explícitamente con `ENDIF`:

```text
si -> IF expr THEN sentencias ENDIF
    | IF expr THEN sentencias ELSE sentencias ENDIF
```

Al existir el terminal `ENDIF`, en `IF a THEN IF b THEN x; ELSE y; ENDIF ENDIF` el `ELSE` solo puede pertenecer al `IF` interno que aún no ha visto su `ENDIF`. El resultado comprobado con `python3 parser.py --tabla` es **0 conflictos shift/reduce y 0 reduce/reduce** en los 87 estados del autómata.

---

## B.3 Auditar una validación «segura»

Supongamos que una IA propone la siguiente función para validar los límites de `SET` y argumentos positivos:

```python
def validar_limites(nodo):
    if isinstance(nodo.expr, Numero):
        if nodo.nombre == 'salud' and (nodo.expr.valor < 0 or nodo.expr.valor > 100):
            return ["Error: salud fuera de rango"]
    return []
```

A simple vista parece segura, pero al auditarla contra el AST real de UTP Trail presenta **cuatro fallos**:

1. **No detecta números negativos:** en UTP Trail, el lexer entrega `-5` como `MENOS` + `NUMERO`, y el parser construye `UnOp('-', Numero(5))`, no `Numero(-5)`. Por lo tanto, `SET salud = -5;` y `AVANZAR -3;` burlan por completo `isinstance(nodo.expr, Numero)`.
2. **No detecta expresiones constantes compuestas:** `SET salud = 80 + 50;` genera un `BinOp('+', Numero(80), Numero(50))`, que tampoco es instancia de `Numero`.
3. **Detiene el análisis en el primer error (`return` temprano):** si un archivo tiene `SET salud = 150;` y `EVENTO TERREMOTO;`, solo reporta uno.
4. **Propaga errores en cascada o sin formato:** no incluye línea ni columna ni distingue tipos inválidos (`SET salud = "alta";`).

### Corrección implementada en `semantica.py`
- Se implementó `_evaluar_entero_constante(nodo)`, que evalúa recursivamente `Numero`, `UnOp('-')` y `BinOp` aritméticos sobre constantes (protegiendo `der != 0` en división), atrapando `-5`, `80 + 50` y `150` por igual.
- Los errores se acumulan en `self.errores` con `linea` y `columna` del nodo (`[Error semántico] línea L, col C: ...`) para reportarlos todos en una sola pasada.
- Se usa `TIPO_DESCONOCIDO` cuando una subexpresión ya falló para evitar falsos positivos en cascada.
