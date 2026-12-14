# Geometría analítica

Nacida gracias a los aportes de René Descartes y Pierre de Fermat (y con antecedentes en Euclides), la geometría analítica surgió de la necesidad de resolver problemas como determinar dónde caerá la bala de un cañón. Para ello se creó el plano cartesiano, que permite establecer relaciones entre dos o más variables con el fin de representar el espacio.

![Plano cartesiano](../Adjuntos/Pasted%20image%2020260905162200.png)

En este caso se tiene un plano de dos dimensiones (arriba-abajo y derecha-izquierda).

La distancia en la geometría euclidiana siempre será positiva (a no ser que se contemple la geometría proyectiva).

Si necesitas calcular la distancia entre dos puntos en un plano, puedes usar el teorema de Pitágoras.

$$
\frac{(x-h)^2}{-4a} = (y-k)
$$

Donde:

- $x$: coordenada horizontal.
- $h$: desfase horizontal (posición).
  - Si es negativo, se desplaza a la derecha.
  - Si es positivo, se desplaza a la izquierda.
- $y$: punto vertical o directriz.
- $k$: desfase vertical (posición).
- $a$: parámetro que determina la apertura y orientación.

## Parábolas

$$
(x - h) = \frac{1}{4a} \cdot (x-h)^2
$$

Si $a$ es mayor que cero, abre hacia un lado; si es menor que cero, abre hacia el lado contrario.

Parábola vertical:

$$
(y - h) = \frac{1}{4a} \cdot (y-h)^2
$$

Donde, si $a$ es mayor que cero, la parábola abre hacia arriba; si es menor que cero, abre hacia abajo.

## Círculo

Un círculo está formado por todos los puntos que equidistan de un centro; es decir, su radio es igual en todas las direcciones.

$$
\frac{x^2}{a^2} + \frac{r^2}{r^2} = 1
$$

### Elipses

Todo círculo es una elipse, pero no toda elipse es un círculo.

La elipse posee dos puntos denominados focos ($f$).

La fórmula de la elipse es:

$$
\frac{x^2}{a^2} + \frac{y^2}{b^2} = 1
$$

Donde:

- $a$: semieje en el eje $x$ (semieje mayor, según el caso).
- $b$: semieje en el eje $y$ (semieje menor, según el caso).

Con esto se puede calcular la distancia focal con la siguiente relación:

Si $a > b$:

$$
c^2 = a^2 - b^2
$$

Es importante que $a$ sea mayor que $b$ en esta forma; si $b$ es mayor, se deben cambiar de lugar:

Si $b > a$:

$$
c^2 = b^2 - a^2
$$

Para calcular su área se multiplica $\pi$ por sus semiejes:

$$
A_e = \pi \cdot a \cdot b
$$

![Elipse](../Adjuntos/Pasted%20image%2020260905171630.png)

### Hipérbolas

Al igual que las elipses, las hipérbolas tienen dos focos y asíntotas. La diferencia de las distancias desde cualquier punto de la hipérbola a los dos focos es constante:

$$
|zf_1 - zf_2| = k
$$

Donde:

- $k$ es la constante.

![Hipérbola](../Adjuntos/Pasted%20image%2020260905172143.png)
