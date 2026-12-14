# Funciones

Las funciones son un proceso matemático en el cual se calculan ciertos valores según el valor que se le dé a $x$. En otras palabras, son una regla que relaciona los conjuntos $A$ y $B$, donde el valor de salida depende del valor de entrada:

$$
f(x) = y
$$

Donde:

- $f$ es el nombre de la función; su letra puede cambiar: $f$, $g$, $h$, $t$, etc. Si te dan un valor de $f(x)$ para evaluarlo en $g(x)$, no se puede, porque son funciones diferentes.
- $x$ es la variable independiente; según su valor, se sustituyen todas las $x$ de la expresión. También se le conoce como **[^1]dominio**.
- $y$ es la variable dependiente; su valor cambia según el valor asignado a $x$. También se conoce como **[^2]rango** o **codominio**.
- La imagen de un elemento del dominio es el resultado obtenido al evaluarlo en la función.
- El grado de la función lo determina el exponente más alto.

Dentro de las funciones tenemos tres clasificaciones comunes:

- **Inyectiva:** a cada valor del rango le corresponde como máximo un valor del dominio; no se repiten imágenes para entradas distintas. Pueden sobrar elementos en el codominio sin imagen.
- **Sobreyectiva:** todo elemento del codominio es imagen de al menos un elemento del dominio (el rango coincide con el codominio).
- **Biyectiva:** es inyectiva y sobreyectiva a la vez; cada elemento del codominio corresponde exactamente a un elemento del dominio.

## Cómo graficar una función

Sabiendo que:

$$
f(x) = y
$$

Tomamos valores de $x$ y calculamos su correspondiente $y$ para ubicarlos en una tabla o gráfica.

Por ejemplo:

$$
f(x) = 2x^2
$$

| $x$    | 1   | 2   | 3   | 4   |
| ------ | --- | --- | --- | --- |
| $f(x)$ | 2   | 8   | 18  | 32  |

También se puede escribir en parejas ordenadas:

$$
f(x) = \{(1, 2), (2, 8), (3, 18), (4, 32), \ldots\}
$$

Otra forma es representar los puntos en una gráfica.

## Tipos de funciones

### Función lineal

$$
y = mx + b
$$

Donde:

- $m$ es la pendiente.
- $b$ es el punto de corte con el eje $y$.

Para calcular $m$ se usa la diferencia de $y$ y de $x$:

$$
\Delta y = y_2 - y_1
$$

$$
\Delta x = x_2 - x_1
$$

$$
m = \frac{\Delta y}{\Delta x}
$$

- Si $m > 0$: la pendiente sube de izquierda a derecha.
- Si $m = 0$: la recta es horizontal.
- Si $m < 0$: la recta baja de izquierda a derecha.

Para hallar $b$, se observa el punto donde la recta corta al eje $y$. También se puede despejar:

$$
b = y - mx
$$

![Función lineal](../../Adjuntos/Pasted%20image%2020260903223250.png)

### Funciones cuadráticas o parabólicas

Fórmula:

$$
y = ax^2 + bx + c
$$

- Si $a > 0$: la parábola abre hacia arriba (forma de «U»).
- Si $a < 0$: la parábola abre hacia abajo (forma de «n»).

Esta función permite encontrar el punto más alto o más bajo de la parábola, es decir, su **vértice**.

Para calcular el valor de $x$ del vértice se usa:

$$
x = \frac{-b}{2a}
$$

#### Raíces o ceros

Al analizar una función cuadrática, puede ocurrir que:

$$
f(x) = y = 0
$$

Esto permite encontrar los puntos donde la parábola corta al eje $x$. Para saber si la parábola tiene una, dos o ninguna solución real, se puede resolver mediante la [fórmula general](formula%20general.md) o cualquier otro [método de despeje](metodo%20de%20despeje.md).

Los casos son:

1. **Dos soluciones:** si tenemos la ecuación

$$
y = x^2 + 5x + 6
$$

Al factorizar, se obtiene:

$$
x_1 = -3 \mid x_2 = -2
$$

2. **Una solución:** ocurre cuando al factorizar se obtiene el mismo valor dos veces. Por ejemplo:

$$
y = x^2 + 4x + 4
$$

Al factorizar:

$$
x_1 = -2 \mid x_2 = -2
$$

3. **No tiene solución real:** se identifica fácilmente con la fórmula general. Si el discriminante

$$
\sqrt{b^2 - 4ac}
$$

da un valor negativo, no tendrá solución dentro de los números reales ($\mathbb{R}$), ya que involucra números complejos.

### Relaciones de Vieta

Son formas rápidas de relacionar las soluciones con los coeficientes de la ecuación.

Para la **suma de las soluciones**:

$$
x_1 + x_2 = \frac{-b}{a}
$$

Para el **producto de las soluciones**:

$$
x_1 \cdot x_2 = \frac{c}{a}
$$

![Relaciones de Vieta](../../Adjuntos/Pasted%20image%2020260903223453.png)

### Función cúbica

Fórmula:

$$
f(x) = ax^3
$$

- Si $a > 0$: la gráfica crece de izquierda a derecha.
- Si $a < 0$: la gráfica decrece de izquierda a derecha.

![Función cúbica](../../Adjuntos/Pasted%20image%2020260903223701.png)

### Función hipérbola

Fórmula:

$$
f(x) = \frac{1}{x}, \quad x \neq 0
$$

Es una curva que se ubica en cuadrantes opuestos del plano cartesiano. Si decrece de izquierda a derecha en los cuadrantes correspondientes, se relaciona con una proporcionalidad inversa.

Dentro de las hipérbolas también se puede estudiar el área bajo la curva. Por ejemplo:

$$
f(x) = \frac{1}{x} \rightarrow A(x)
$$

Donde $A(x)$ representa el área asociada y se relaciona con el logaritmo natural:

$$
A(x) = \ln(x)
$$

Si se conoce el área y se quiere hallar $x$, se usa la función exponencial:

$$
x = e^{A(x)}
$$

![Función hipérbola](../../Adjuntos/Pasted%20image%2020260903224156.png)

## Conclusión

Las funciones son, en esencia, una «máquina» que sigue ciertas reglas: ingresas un valor (variable independiente, $x$) y obtienes otro valor (variable dependiente, $y$), según la regla definida.

Por ejemplo:

$$
f(x) = 23x^2 + 3
$$

Si cambiamos el valor de $x$, obtendremos un resultado que puede graficarse:

| $x$ | $y$ |
| --- | --- |
| 1   | 26  |
| 2   | 95  |
| 3   | 210 |

En este caso, es una función cuadrática con $a > 0$, por lo que su gráfica forma una parábola cóncava hacia arriba.

$$
f(x) = y
$$

En resumen: la variable dependiente depende de la variable independiente.

[^1]: Dominio: conjunto de valores de entrada permitidos para $x$.
[^2]: Rango: conjunto de valores de salida que toma la función.
