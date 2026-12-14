# Permutación

En la permutación, el orden **sí importa**.

# Principios

## Principio de adición

Se usa cuando un evento $A$ no permite que ocurra otro evento $B$; es decir, son eventos excluyentes. Ocurre uno u otro, pero no ambos a la vez.

- Evento $A$: $m$ maneras.
- Evento $B$: $n$ maneras.

Entonces: $A$ o $B \rightarrow m + n$ maneras.

### Ejemplo

A Carlitos le golpean sus amigos: $3$ amigos le golpean en la cara y $4$ amigas le golpean en los testículos. ¿De cuántas maneras pueden golpear a Carlitos?

- Evento $A$: golpes en la cara, $3$ ($m$).
- Evento $B$: golpes en los testículos, $4$ ($n$).
- Total de eventos posibles: $m + n = 3 + 4 = 7$.

En la práctica, se usa cuando, entre dos o más eventos, **solo puede suceder uno**.

## Principio de multiplicación

Se usa cuando dos eventos suceden de forma conjunta o consecutiva: ocurre $A$ y también ocurre $B$.

- Evento $A$: $m$ maneras.
- Evento $B$: $n$ maneras.

Entonces: $A$ y $B \rightarrow m \cdot n$ maneras.

### Ejemplo

Para ir a clases de conducción, debes pasar por $7$ estaciones de TransMilenio y hacer mínimo una parada en Santa Isabel y después pasar por Paloquemao. Si solo hay $3$ rutas que te sirven para Santa Isabel y $5$ rutas que te sirven para Paloquemao, ¿de cuántas formas puedes llegar a tus clases?

- Evento $A$: parar en Santa Isabel, $3$ rutas ($m$).
- Evento $B$: pasar por Paloquemao, $5$ rutas ($n$).

Como ambos eventos deben ocurrir, se multiplican:

$$
m \cdot n = 3 \cdot 5 = 15
$$

# Factorial

El factorial es el producto de una serie consecutiva de números enteros positivos, en orden descendente.

$$
4! = 4 \cdot 3 \cdot 2 \cdot 1 = 24
$$

Además, un factorial se puede truncar. Por ejemplo, si tomas $4!$ y lo truncas en $3!$:

$$
4! = 4 \cdot 3! = 4 \cdot 3 \cdot 2 \cdot 1
$$

# Permutación

La permutación [nos permite ordenar las secuencias dadas](nos%20permite%20ordenar%20las%20secuencias%20dadas.md). Se usa $n$ para el número total de datos a organizar.

## Ejemplo

Si $4$ personas quieren sentarse en $4$ sillas, ¿cuál es la cantidad total de formas en las que se pueden sentar?

$$
4! = 4 \cdot 3 \cdot 2 \cdot 1 = 24
$$

Esto se conoce como *[permutación lineal](permutaci%C3%B3n%20lineal.md)*, con la forma $n!$. Se usa cuando el número total de datos a organizar es **igual** a la cantidad de lugares disponibles.

## [Permutación con k menor que n](Permutaci%C3%B3n%20con%20k%20menor%20que%20n.md)

Si hay una diferencia entre los datos, donde $k < n$ (es decir, los *lugares disponibles son menores* que los datos a organizar), se usa la siguiente fórmula:

$$
P^n_k = \frac{n!}{(n-k)!}
$$

Donde:

- $n$ es el número de datos a organizar.
- $k$ es el número de lugares o formas de organización.

## [Permutación con repetición](Permutaci%C3%B3n%20con%20repetici%C3%B3n.md)

Se usa cuando hay elementos que se repiten dentro del conjunto.

### Fórmula

$$
P^n_{n_1; n_2; \ldots; n_k} = \frac{n!}{n_1! \cdot n_2! \cdot \ldots \cdot n_k!}
$$

Donde:

- $n$ es el número *total de datos*.
- $n_1, n_2, \ldots, n_k$ es la cantidad de veces que se repite cada categoría.

### Ejemplo

Si tienes $2$ pastor collie, $1$ pitbull, $3$ border collie y $1$ American bully, y los quieres ubicar en $7$ cuartos (uno en cada uno), ¿de cuántas formas los puedes organizar?

**Respuesta:** $420$ formas.

**Explicación:**

1. Calcula la cantidad total de datos ($n$): $2 + 1 + 3 + 1 = 7$.
2. Identifica las repeticiones por categoría: pastor collie ($2$), pitbull ($1$), border collie ($3$), American bully ($1$).
3. Aplica la fórmula:

$$
P^7_{2,1,3,1} = \frac{7!}{2! \cdot 1! \cdot 3! \cdot 1!}
$$

4. Opera:

$$
P^7_{2,1,3,1} = \frac{7 \cdot 6 \cdot 5 \cdot 4 \cdot 3!}{2! \cdot 1! \cdot 3! \cdot 1!} = \frac{7 \cdot 6 \cdot 5 \cdot 4}{2} = \frac{840}{2} = 420
$$

## [Permutación circular](Permutaci%C3%B3n%20circular.md)

Se usa cuando los datos se organizan alrededor de un objeto circular.

### Fórmula

$$
Pc_n = (n-1)!
$$
