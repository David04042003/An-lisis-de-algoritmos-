# Taller · Cinco familias en LeetCode

**Curso:** Análisis de algoritmos · ITM · 2026-2
**Estudiante:** _ERIC DAVID FLOREZ VASQUEZ_
**Usuario de LeetCode:** _Ericflorez17_
**Lenguaje:** Python 3

| # | Problema | Familia | Código | Evidencia |
| --- | --- | --- | --- | --- |
| 1 | [56. Merge Intervals](https://leetcode.com/problems/merge-intervals/) | Ordenamiento |  [imagen](56.png) |
| 2 | [200. Number of Islands](https://leetcode.com/problems/number-of-islands/) | Grafos |  [imagen](200.png) |
| 3 | [1143. Longest Common Subsequence](https://leetcode.com/problems/longest-common-subsequence/) | Programación dinámica | [imagen](1143.png) |
| 4 | [435. Non-overlapping Intervals](https://leetcode.com/problems/non-overlapping-intervals/) | Greedy || [imagen](435.png) |
| 5 | [39. Combination Sum](https://leetcode.com/problems/combination-sum/) | Backtracking | | [imagen](39.png) |

---

## 56. Merge Intervals

**Enlace:** https://leetcode.com/problems/merge-intervals/

**Familia:** ordenamiento

**Idea:** la clave es el extremo izquierdo (`start`). Se ordenan los intervalos por `start` y después una sola pasada mantiene el intervalo «abierto». Si el siguiente empieza antes o justo cuando termina el actual (`start <= end`), se ensancha el `end` con el `max`. Si no, se cierra el actual y se abre uno nuevo. Por eso `[1,4]` y `[4,5]` se fusionan.

**Complejidad** (`n` = número de intervalos):
- Tiempo: `O(n log n)`, dominado por el sort (la pasada de fusión es `O(n)`).
- Espacio: `O(n)` para la salida, más lo que use el sort.

![Accepted — Merge Intervals](56.png)

---

## 200. Number of Islands

**Enlace:** https://leetcode.com/problems/number-of-islands/

**Familia:** grafos

**Modelo:** el grafo está implícito en la grilla. Cada celda `'1'` es un vértice y hay una arista no dirigida entre dos celdas `'1'` vecinas en las cuatro direcciones (arriba, abajo, izquierda, derecha; la diagonal no cuenta). Las celdas `'0'` no son vértices. Contar islas es contar **componentes conexas**.

**Idea:** se recorre la grilla. Cada vez que aparece un `'1'` no visitado, se suma una isla y se lanza un DFS (iterativo, con pila) que hunde, poniendo en `'0'`, toda la componente para no contarla otra vez.

**Complejidad** (`m` filas, `n` columnas):
- Tiempo: `Θ(m·n)`, porque cada celda se visita una sola vez.
- Espacio: `O(m·n)` en el peor caso, por la pila del DFS.

![Accepted — Number of Islands](200.png)

---

## 1143. Longest Common Subsequence

**Enlace:** https://leetcode.com/problems/longest-common-subsequence/

**Familia:** programación dinámica

**Estado:** `dp[i][j]` es la longitud de la subsecuencia común más larga entre `text1[0..i)` y `text2[0..j)`.

**Base:** `dp[0][j] = dp[i][0] = 0`, porque un prefijo vacío no tiene nada en común con otro.

**Recurrencia:**
- si `text1[i-1] == text2[j-1]`: `dp[i][j] = 1 + dp[i-1][j-1]`
- si no: `dp[i][j] = max(dp[i-1][j], dp[i][j-1])`

**Respuesta:** `dp[n][m]`.

**Idea:** se llena la tabla de prefijos de arriba hacia abajo y de izquierda a derecha. Greedy («tomar la primera coincidencia») falla, y una recursión sin memo es un árbol exponencial; la tabla evita recalcular subproblemas.

**Complejidad** (`n = len(text1)`, `m = len(text2)`):
- Tiempo: `Θ(n·m)`.
- Espacio: `Θ(n·m)` con la tabla completa (se puede comprimir a `Θ(min(n, m))` guardando solo dos filas).

![Accepted — Longest Common Subsequence](1143.png)

---

## 435. Non-overlapping Intervals

**Enlace:** https://leetcode.com/problems/non-overlapping-intervals/

**Familia:** greedy (selección de actividades, contada al revés)

**Criterio greedy:** se ordenan los intervalos por `end`. En cada paso se acepta el siguiente intervalo que no se solapa con el último aceptado (`start >= último_end`); entre los que aún caben, se queda con el que **termina antes**, porque deja más espacio libre para los siguientes. Lo que no se eligió es lo que se borra, así que la respuesta es `n − (intervalos que se quedaron)`.

**Solape:** dos intervalos se solapan si uno empieza antes de que el otro termine. Si se tocan en un punto (`[1,2]` y `[2,3]`), no se solapan.

**Por qué es óptimo:** si una solución óptima eligiera otro primer intervalo, se puede cambiar por el que termina antes sin crear solapes y sin perder cantidad (argumento de intercambio).

**Complejidad** (`n` = número de intervalos):
- Tiempo: `O(n log n)`, dominado por el sort (la pasada es `O(n)`).
- Espacio: `O(1)` extra con sort in-place (`O(n)` si el lenguaje copia).

![Accepted — Non-overlapping Intervals](435.png)

---

## 39. Combination Sum

**Enlace:** https://leetcode.com/problems/combination-sum/

**Familia:** backtracking

**Estado de la búsqueda:** el índice `inicio` desde el que se puede tomar, el `resto = target − suma` y la combinación actual.

**Qué se elige:** un `candidates[i]` con `i >= inicio`. La llamada recursiva sigue en el mismo `i`, porque cada número se puede reutilizar. Como nunca se vuelve a índices menores, `[2,2,3]` y `[2,3,2]` no se generan dos veces.

**Qué se deshace:** al regresar de la llamada recursiva se quita el último elegido (`pop`) y el ciclo prueba el siguiente candidato. Eso es el *backtrack*.

**Poda:** los candidatos están ordenados; si `candidates[i] > resto`, se corta el ciclo porque los siguientes también se pasan. Cuando `resto == 0` se copia la combinación a la respuesta.

**Por qué no DP:** una tabla tipo Coin Change solo cuenta o minimiza (`O(n·target)`); aquí hay que **enumerar** todas las combinaciones.

**Complejidad** (`n = len(candidates)`, `t = target`, `m = min(candidates)`):
- Tiempo: exponencial en la profundidad máxima `t/m`; cota gruesa `O(n^{t/m})` (la poda y el índice creciente la reducen mucho en la práctica).
- Espacio: `O(t/m)` por la pila de recursión y la combinación actual, más el tamaño de la salida.

![Accepted — Combination Sum](39.png)
