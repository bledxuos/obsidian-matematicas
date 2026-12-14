# Combinación

En la combinación, el orden **no importa**.

## Fórmula

$$
C(n,k) = \frac{n!}{k! \cdot (n-k)!}
$$

Donde:

- $n$ es la cantidad total de datos.
- $k$ es la cantidad de datos que se van a elegir.

## Regla práctica

- Para permutación y combinatoria: si se usa el condicional **y**, calcula la combinación, probabilidad o permutación de cada caso y después **multiplica** los resultados.
- Si se usa el condicional **o**, **suma** los resultados.

---

# Tip

Método «sayayín» del profesor Sigifredo Ibáñez Matos (profesor de un preICFES).

Si tienes $n$ y $k$, organízalos de la siguiente manera:

$$
\frac{\downarrow n}{\uparrow k}
$$

Donde:

- $k$ indica la cantidad de líneas que vas a poner.
- Las flechas indican el orden para organizar los datos.

Una vez puestas las líneas, en la parte inferior organizas los datos de manera ascendente, empezando desde $1$ hasta $k$. En la parte superior, los organizas de manera descendente, empezando por $n$, hasta completar las líneas.

## Ejemplo

Si tienes un plato de comida con $5$ alimentos, pero solo puedes comer $3$ antes de quedar saciado, ¿cuál es la cantidad de combinaciones posibles de alimentos que pudiste haber comido, sin repetir?

### Solución

1. Asigna los valores de $n$ y $k$:
   - $n = 5$ (total de alimentos).
   - $k = 3$ (cantidad de alimentos que se eligen).
2. Plantea la fracción:
   $$
   \frac{5}{3}
   $$
3. Pon la cantidad de líneas que indica $k$:
   $$
   - \cdot - \cdot -
   $$
4. Rellena la parte inferior de manera ascendente desde $1$ hasta $k$, y la parte superior de manera descendente desde $n$:

![Método de combinación](../../../Adjuntos/Pasted%20image%2020261007191025.png)

5. Opera como una fracción:

$$
\frac{5 \cdot 4 \cdot 3}{3 \cdot 2 \cdot 1} = 10
$$

**Respuesta:** se pudieron haber comido $10$ combinaciones posibles de alimentos.
