# Conjuntos

Los conjuntos son la agrupación de diferentes elementos que poseen características similares o no, pero que forman un grupo, como números, frutas, vehículos, etc.

Dentro de los conjuntos podemos tener otros conjuntos (subconjuntos, $\subseteq$). Por ejemplo, una tienda sería el conjunto $A$, mientras que sus productos serían su subconjunto, es decir, lo que está dentro del mismo.

Los conjuntos se pueden representar alfabéticamente o por medio de palabras, según sea conveniente. En el caso de la tienda, se usaría la letra $T$ de «tienda» para representar el conjunto inicial, mientras que sus productos podrían representarse por la letra $P$.

## Partes de un conjunto

1. **Conjunto(s):** es el grupo de ciertos elementos. Se expresan con letras mayúsculas.
2. **Elemento(s):** son los objetos que integran uno o más conjuntos. Se expresan con letras minúsculas.
3. **[Pertenencia](Pertenencia.md):** es la relación que vincula un elemento con un conjunto.

Por último, en todo conjunto siempre está presente el *conjunto vacío*.

## Formas de conjuntos

- **Conjuntos finitos:** sus elementos pueden contarse o tienen una cantidad máxima.
- **Conjuntos infinitos:** no tienen un tope máximo de elementos; no tienen fin.
- **Conjuntos vacíos:** no poseen elementos.
  - Todo conjunto vacío puede ser subconjunto de cualquier otro conjunto.
- **Conjuntos unitarios:** tienen solamente un elemento.
- **Conjunto universal:** es el conjunto que contiene a los demás conjuntos.
- **Conjuntos homogéneos:** tienen elementos con una característica, categoría o clasificación en común.
- **Conjuntos heterogéneos:** sus elementos pertenecen a diferentes categorías o clasificaciones.
- **Conjuntos equivalentes:** dos o más conjuntos tienen la misma cantidad de elementos.
- **Conjuntos iguales:** dos o más conjuntos tienen los mismos elementos.

## Formas de representar los conjuntos

### Diagramas de Venn-Euler

Gráficamente, los conjuntos se representan por medio de figuras y sus elementos se colocan dentro de ellas. Con los diagramas de Venn-Euler se representan generalmente con círculos:

![Diagrama de Venn-Euler](../Adjuntos/Pasted%20image%2020260820230042.png)

Si un conjunto tiene elementos, gráficamente se colocan dentro del área de la figura.

Ejemplo: sea $C$ mi cuerpo, $N$ lo que ella tiene, $co$ mi corazón, $p$ mis pulmones, $c$ mi cerebro y $d$ mi diafragma.

- $C = \{p, c, d\} \mid N = \{co\}$
- $co \notin C \mid co \in N$

Representación gráfica:

![Ejemplo de conjuntos](../Adjuntos/Pasted%20image%2020260820230922.png)

### Determinación de conjuntos

Hay dos formas de expresar los conjuntos por escrito:

1. **Por extensión:** se enlistan los elementos del conjunto, separándolos por comas dentro de llaves.
   - $A = \{1, 2, 3, \ldots\}$ (los puntos suspensivos indican que el patrón continúa).
   - $B = \{a, b, c, d\}$
   - $C = \{\text{casa}, \text{perro}, \text{gato}\}$

2. **Por comprensión:** se establece la condición que deben cumplir los elementos para pertenecer al conjunto.
   - Forma escrita: $A = \{x \in \mathbb{N} \mid x + 1 = y \land y \geq 1\}$
   - Se lee: «$A$ es el conjunto de los $x$ pertenecientes a los números naturales tales que $x + 1$ es un número $y$ mayor o igual a $1$».

### Lenguaje de los conjuntos

El lenguaje de los conjuntos utiliza símbolos lógicos y de teoría de conjuntos.

Lenguaje proposicional:

- $\lnot$ = negación
- $\rightarrow$ = condicional
- $\lor$ = disyunción
- $\land$ = conjunción
- $\leftrightarrow$ = bicondicional

Lenguaje de los conjuntos:

- $\in$ = pertenece a
- $\notin$ = no pertenece a
- $\subset$ = subconjunto propio de
- $\subseteq$ = subconjunto de
- $\nsubseteq$ = no es subconjunto de
- $\supset$ = superconjunto de
- $\supseteq$ = superconjunto o igual a
- $\cup$ = unión
- $\cap$ = intersección
- $\setminus$ = diferencia de conjuntos
- $\varnothing$ = conjunto vacío
- $A - B$ = diferencia: elementos que están en $A$, pero no en $B$.
- $A^c$ = complemento: todo lo que está fuera de $A$.
- $\Delta$ = diferencia simétrica: elementos que no tienen en común los conjuntos.

### Operaciones entre conjuntos

#### Subconjunto de

Cuando un conjunto $A$ forma parte de un conjunto $B$, se usa el símbolo $\subset$ o $\subseteq$ para indicarlo: $A \subset B$.

Por ejemplo: sea $A$ el conjunto de números primos, $A = \{2, 3, 5, 7, \ldots\}$, y $B$ el conjunto de números naturales, $B = \{x \mid x \text{ es un número natural } \mathbb{N}\}$.

![Subconjunto](../Adjuntos/Pasted%20image%2020260823212339.png)

Entonces:

$A \subset B \mid B \nsubseteq A$

Es decir, $A$ es subconjunto de $B$, pero $B$ no es subconjunto de $A$.

##### Propiedades

Si $A$, $B$ y $C$ son conjuntos:

1. $\varnothing \subseteq A$.
2. $A \subseteq A$.
3. Si $A \subseteq B$ y $B \subseteq C$, entonces $A \subseteq C$.

Además, dos conjuntos son iguales si y solo si $A \subseteq B$ y $B \subseteq A$.

#### Unión

Si se unen dos conjuntos, se usa el símbolo $\cup$.

Ejemplo:

- $A = \{1, 2, 3, 4\}$
- $B = \{0, 5, 6, 7\}$

La unión se define así:

$A \cup B = \{x \mid x \in A \lor x \in B\}$

![Unión de conjuntos](../Adjuntos/Pasted%20image%2020260823214248.png)

$A \cup B = \{0, 1, 2, 3, 4, 5, 6, 7\}$

##### Propiedades

- $A \cup A = A$
- $A \cup \varnothing = A$

#### Intersección

Si tenemos dos conjuntos: $A = \{0, 2, 4, 6\}$ y $B = \{1, 2, 3, 4\}$, al intersecarlos se toman solo los elementos en común:

$A \cap B = \{x \mid x \in A \land x \in B\}$

![Intersección de conjuntos](../Adjuntos/Pasted%20image%2020260823221149.png)

$A \cap B = \{2, 4\}$

---

# Conjunto de números

## Números naturales

Son los números usados para contar: $1, 2, 3, 4, 5, \ldots$

Se denotan con el símbolo $\mathbb{N}$.

Según esta definición, no se incluye el $0$.

Aclaración: la diferencia de dos números naturales puede dar un número negativo.

## Números enteros

Representados con el símbolo $\mathbb{Z}$. Incluyen los números negativos, el cero y los números positivos:

$\mathbb{Z} = \{\ldots, -2, -1, 0, 1, 2, \ldots\}$

## Números racionales

Denotados con el símbolo $\mathbb{Q}$, son todos los números que se pueden representar como una fracción, incluyendo decimales periódicos o decimales finitos. Por ejemplo: $\frac{4}{9} = 0.\overline{4}$ y $\frac{1}{2} = 0.5$.

## Números irracionales

Denotados por el símbolo $\mathbb{I}$, son números con decimales infinitos no periódicos y no se pueden representar como fracción, como $\pi$, $e$ o $\sqrt{2}$.

Agregando que toda raíz no exacta (por ejemplo, de números primos como $\sqrt{3}$, $\sqrt{5}$, $\sqrt{7}$) es irracional.

## Números reales

Incluyen los conjuntos numéricos anteriores (excepto los imaginarios):

$\mathbb{R} = \{\mathbb{N}, \mathbb{Z}, \mathbb{Q}, \mathbb{I}\}$

En conclusión:

$\mathbb{N} \subset \mathbb{Z} \subset \mathbb{Q} \subset \mathbb{R}$

## Números imaginarios

También conocidos como números complejos (en un sentido amplio del conjunto $\mathbb{C}$), surgen de operaciones como la raíz de un número negativo:

$\sqrt{-4} = 2i$

Nacieron de la necesidad de resolver problemas matemáticos que no tenían solución en los números reales.

---

# Periodicidad

La periodicidad permite identificar cuándo uno o varios dígitos decimales se repiten de forma infinita. Se marca con una línea sobre el número o los números que se repiten.

## Periódicos puros

Son aquellos números cuya parte decimal se repite completamente:

- $1.\overline{2}$
- $126.\overline{3}$
- $1.\overline{35}$

## Periódicos mixtos

Son aquellos decimales que tienen una parte no periódica antes del período:

- $8.3\overline{4}$
- $9.5684\overline{2}$

$x, \cdot $
