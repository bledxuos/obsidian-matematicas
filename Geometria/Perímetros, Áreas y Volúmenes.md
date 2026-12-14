# Área

## ¿Qué es?

Es la medida de la región o superficie encerrada por una figura plana; es decir, el interior de una figura plana.

El área se expresa en unidades de medida denominadas «superficiales», por ejemplo $u^2$ (unidad cuadrada). El exponente cuadrado aparece porque se multiplican dos dimensiones.

Imagina que un rectángulo tiene $5\ \text{cm}$ de base y $2\ \text{cm}$ de alto. Si multiplicas su base por su altura obtienes:

- $B = 5\ \text{cm}$
- $H = 2\ \text{cm}$

$$
B \cdot H = \text{Área} \rightarrow 5\ \text{cm} \cdot 2\ \text{cm} = 10\ \text{cm}^2
$$

## Áreas de las figuras geométricas

### Cuadrado

Multiplica cualquiera de sus lados por sí mismo:

$$
L \cdot L = L^2
$$

![Área del cuadrado](../Adjuntos/Pasted%20image%2020260723190614.png)

### Rectángulo

Multiplica la base del rectángulo por su altura:

$$
A = B \cdot H
$$

![Área del rectángulo](../Adjuntos/Pasted%20image%2020260723191429.png)

### Triángulo

Multiplica su base por la altura y divide entre $2$:

$$
A = \frac{b \cdot h}{2}
$$

![Área del triángulo](../Adjuntos/Pasted%20image%2020260723214055.png)

Si es un triángulo isósceles, acutángulo u otro tipo diferente de triángulo rectángulo, primero encuentra su altura y luego aplica la fórmula. Para encontrar la altura puedes usar el teorema de Pitágoras:

$$
h^2 = a^2 + b^2
$$

#### ¿Por qué se divide entre $2$?

Un triángulo rectángulo puede verse como la mitad de un rectángulo. Si duplicas y reflejas el triángulo, obtienes un rectángulo:

![Triángulo como mitad de un rectángulo](../Adjuntos/Pasted%20image%2020260723214301.png)

En triángulos no rectángulos también se puede trazar la altura para formar triángulos rectángulos y aplicar la misma lógica.

![Triángulo descompuesto en rectángulos](../Adjuntos/Pasted%20image%2020260723215259.png)

En conclusión: el área del triángulo es la mitad del área de un rectángulo equivalente.[^1]

### Fórmula de Herón

Otra forma de encontrar el área de un triángulo es usando la fórmula de Herón, siempre y cuando conozcas *todos los lados* del triángulo:

$$
A = \sqrt{s(s-a)(s-b)(s-c)}
$$

Donde:

- $A$: área.
- $s$: semiperímetro, que se obtiene dividiendo el perímetro entre $2$.
  $$
  s = \frac{P}{2}
  $$
- $a$, $b$, $c$: lados del triángulo.

![Fórmula de Herón](../Adjuntos/Pasted%20image%2020260723222622.png)

[^1]: Es como el meme: «Todos los caminos llevan a Roma»; aquí, muchos caminos llevan al rectángulo.

## Rombo

Para calcular su área se usa la siguiente fórmula:

$$
A = \frac{D \cdot d}{2}
$$

Donde:

- $D$ es la diagonal mayor.
- $d$ es la diagonal menor.

Para calcular su perímetro, multiplica la longitud de un lado por $4$ ($L \cdot 4$).

![Rombo](../Excalidraw/Rombo.md)

## Romboide

Usa la misma lógica del rectángulo para el área:

$$
A = B \cdot h
$$

Perímetro:

$$
P = 2(a + b)
$$

## Trapecio

Área:

$$
A = \frac{(B + b) \cdot h}{2}
$$

Perímetro:

$$
P = a + c + B + b
$$

Donde $B$ corresponde a la base mayor y $b$ a la base menor.

## Círculo

Su área es:

$$
A = \pi \cdot r^2
$$

Su perímetro (longitud de la circunferencia) es:

$$
P = 2 \cdot \pi \cdot r
$$

## Polígono regular (5 lados o más)

Un polígono regular es una figura que posee la *misma medida en sus lados y ángulos*.

$$
A = \frac{P \cdot a}{2}
$$

Donde:

- $P$: perímetro de la figura.
- $a$: apotema de la figura (línea que va desde el centro hasta la mitad de uno de sus lados).
- $A$: área.

Si solo tienes la apotema, puedes usar relaciones trigonométricas o el teorema de Pitágoras para obtener datos faltantes.

Para calcular el ángulo central relacionado:

$$
\theta = \frac{360°}{2n}
$$

Donde $n$ es la cantidad de lados del polígono.

![Polígono regular](../Adjuntos/Pasted%20image%2020260725223612.png)

---

# Sacar áreas y perímetros de figuras sombreadas

Si una circunferencia es tangente a una recta, el radio en el punto de tangencia forma un ángulo de $90°$ con la recta:

![Circunferencia tangente](../Adjuntos/Pasted%20image%2020260918172337.png)

En algunos problemas, se puede descomponer la figura en triángulos ($a, b, c, \ldots$) y sumar sus áreas. Por ejemplo:

$$
A = \frac{a \cdot r}{2} + \frac{b \cdot r}{2} + \frac{c \cdot r}{2} + \ldots
$$

O, de forma general:

$$
A = \frac{P_{(n)} \cdot r}{2}
$$

---

# Volumen

El volumen agrega una tercera dimensión. Una fórmula general para prismas es:

$$
V = A_{\text{base}} \cdot h
$$

O visto de otra manera:

$$
V = b \cdot h \cdot a
$$

Esta fórmula se usa especialmente para prismas rectangulares.[^2]

## Cilindros

Para calcular el volumen de un cilindro:

$$
V = \pi \cdot r^2 \cdot h
$$

## Esferas

Para calcular el volumen de una esfera:

$$
V = \frac{4}{3} \cdot \pi \cdot r^3
$$

Si tienes *media esfera*:

$$
V = \frac{1}{2} \cdot \frac{4}{3} \cdot \pi \cdot r^3
$$

---

# Figuras geométricas

![Figuras geométricas](../Excalidraw/Figuras%20geometricas.md)

[^2]: Los prismas son figuras tridimensionales con largo, alto y ancho.
