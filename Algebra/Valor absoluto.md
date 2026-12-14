		# Valor absoluto

El valor absoluto transforma un número a su valor no negativo; es decir, toma su magnitud sin considerar el signo.

$$
|A| = B \quad \lor \quad |A| = -B
$$

Si tomamos como ejemplo $\left|3+4x\right| = 4$, obtendremos dos casos:

1. **Caso 1 ($B$):**
   - $\left|3+4x\right| = 4$
   - $3+4x = 4$
   - $4x = 4-3$
   - $x = \frac{1}{4}$

2. **Caso 2 ($-B$):**
   - $\left|3+4x\right| = -4$
   - $4x = -4-3$
   - $4x = -7$
   - $x = \frac{-7}{4}$

Por lo tanto, el conjunto solución es:

$$
x = \left\{\frac{1}{4},\; -\frac{7}{4}\right\}
$$

# Propiedades

## Valores de $B$

Según el valor de $B$, se presentan tres casos:

- Si $B > 0$, tiene dos soluciones ($|A| = B$ o $|A| = -B$).
- Si $B = 0$, tiene una solución.
- Si $B < 0$, no tiene solución.

### Ecuación igualada a $0$

Si tienes un caso donde la expresión está igualada a $0$, primero despeja para dejar el valor absoluto solo y luego aplica la propiedad.

Ejemplo:

$$
\left|3+6x\right| - 9 = 0
$$

**Respuesta:** $x = \{1, -2\}$

1. **Caso ($B$):**
   - $\left|3+6x\right| - 9 = 0$
   - $3+6x = 9$
   - $6x = 9-3$
   - $6x = 6$
   - $x = \frac{6}{6}$
   - $x = 1$

2. **Caso ($-B$):**
   - $\left|3+6x\right| - 9 = 0$
   - $3+6x = -9$
   - $6x = -9-3$
   - $6x = -12$
   - $x = \frac{-12}{6}$
   - $x = -2$

### División de valores absolutos

Si en una ecuación tienes un valor absoluto en cada lado, puedes usar la propiedad:

$$
\left|\frac{x}{y}\right| = \frac{|x|}{|y|}
$$

En algunos casos, también es necesario encontrar la restricción de la variable, **siempre y cuando la variable esté en el denominador**, para evitar una división entre cero.

**Ejemplo:** $\left|6x-4\right| = \left|12-3x\right|$

1. **Con restricción:**
   - $\left|\frac{6x-4}{12-3x}\right| = \frac{\left|12-3x\right|}{\left|12-3x\right|}$
   - $\left|\frac{6x-4}{12-3x}\right| = 1$
   - Restricción (denominador distinto de cero):
     - $12 - 3x = 0$
     - $-3x = -12$
     - $x = \frac{-12}{-3}$
     - $x = 4$
   - Por lo tanto, $x \neq 4$.

   - **Caso ($B$):**
     - $\left|\frac{6x-4}{12-3x}\right| = 1$
     - $6x - 4 = 1(12 - 3x)$
     - $6x - 4 = 12 - 3x$
     - $6x + 3x = 12 + 4$
     - $9x = 16$
     - $x = \frac{16}{9}$

   - **Caso ($-B$):**
     - $\left|\frac{6x-4}{12-3x}\right| = -1$
     - $6x - 4 = -1(12 - 3x)$
     - $6x - 4 = -12 + 3x$
     - $6x - 3x = -12 + 4$
     - $3x = -8$
     - $x = \frac{-8}{3}$

El conjunto solución es:

$$
x = \left\{\frac{16}{9},\; -\frac{8}{3}\right\}
$$

Ambas soluciones cumplen la restricción $x \neq 4$.

### Suma y multiplicación

#### Desigualdad triangular (suma)

Para la suma se cumple la desigualdad triangular:

$$
\left|x+y\right| \le |x| + |y|
$$

**Ejemplo 1:** $\left|4+2\right| \le |4| + |2|$

- $\left|6\right| \le 6$
- $6 \le 6$

**Ejemplo 2:** $\left|3x+5\right| \le |3x| + |5|$

1. Se identifican los puntos críticos:
   - $3x = 0 \Rightarrow x = 0$.
   - $3x + 5 = 0 \Rightarrow x = -\frac{5}{3}$.
2. Se analizan los intervalos:
   - $(-\infty, -\tfrac{5}{3})$
   - $[-\tfrac{5}{3}, 0)$
   - $[0, +\infty)$
3. Se revisa cada intervalo:

   1. $[0, +\infty)$: aquí $3x \ge 0$ y $3x + 5 \ge 0$.
      - $\left|3x+5\right| = 3x+5$, $|3x| = 3x$, $|5| = 5$.
      - $3x + 5 \le 3x + 5 \Rightarrow 0 \le 0$ (se cumple).

   2. $[-\tfrac{5}{3}, 0)$: aquí $3x < 0$, pero $3x + 5 \ge 0$.
      - $\left|3x+5\right| = 3x+5$, $|3x| = -3x$, $|5| = 5$.
      - $3x + 5 \le -3x + 5$
      - $6x \le 0 \Rightarrow x \le 0$ (se cumple dentro del intervalo).

   3. $(-\infty, -\tfrac{5}{3})$: aquí $3x < 0$ y $3x + 5 < 0$.
      - $\left|3x+5\right| = -3x - 5$, $|3x| = -3x$, $|5| = 5$.
      - $-3x - 5 \le -3x + 5 \Rightarrow -5 \le 5$ (se cumple).

4. Al unir los intervalos, la desigualdad se cumple para todos los reales:

$$
(-\infty, -\tfrac{5}{3}) \cup [-\tfrac{5}{3}, 0) \cup [0, +\infty) = \mathbb{R}
$$

**Respuesta:** $x \in \mathbb{R}$.

#### Multiplicación

Para la multiplicación se cumple:

$$
\left|x \cdot y\right| = |x| \cdot |y|
$$

**Ejemplo:** $\left|4 \cdot 3\right| = |4| \cdot |3|$

- $|12| = 4 \cdot 3$
- $12 = 12$

### $|A| = |B|$

Cuando se tiene una igualdad entre dos valores absolutos:

$$
|A| = |B| \Leftrightarrow A = B \quad \lor \quad A = -B
$$

Esta propiedad permite eliminar los valores absolutos y resolver la ecuación.

**Ejemplo:** $\left|x+7\right| = \left|3-5x\right|$

1. **Caso ($B$):**
   - $x + 7 = 3 - 5x$
   - $x + 5x = 3 - 7$
   - $6x = -4$
   - $x = \frac{-4}{6}$
   - $x = \frac{-2}{3}$

2. **Caso ($-B$):**
   - $x + 7 = -(3 - 5x)$
   - $x + 7 = -3 + 5x$
   - $x - 5x = -3 - 7$
   - $-4x = -10$
   - $x = \frac{10}{4}$
   - $x = \frac{5}{2}$

El conjunto solución es:

$$
x = \left\{-\frac{2}{3},\; \frac{5}{2}\right\}
$$

# Función $f(x)=|x|$

Como el resultado de $f(x)=|x|$ siempre es no negativo, su gráfica tiene forma de «V».

![Gráfica del valor absoluto](../Adjuntos/Pasted%20image%2020261208204611.png)

Su fórmula es:

$$
y = |x|
$$

---

En conclusión, el valor absoluto comparte algunas propiedades con operaciones como potencias, raíces y logaritmos en ciertos contextos (por ejemplo, en multiplicación y división). Además, permite trabajar con la magnitud de un número sin considerar su signo.
