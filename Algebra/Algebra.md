# Terminología

- **Términos:** son los números o letras que componen un elemento.
- **Elemento:** es el conjunto de dos o más variables o números en una expresión.
- **Monomio:** es una expresión con un *solo* término. Ejemplo: $2x$.
  - **Binomio:** es una expresión con *dos* términos. Ejemplo: $2x + 3m$.
  - **Trinomio:** es una expresión con *tres* términos. Ejemplo: $2x + 3m + 4e$.
  - **Polinomio:** es una expresión con más de un término (generalmente se usa para cuatro o más). Ejemplo: $2x + 3m + 4e + 5l + 6k\ldots$
  - Aclaro que se diferencian por sumas y restas.
- **Coeficiente:** es el número que acompaña a la variable.
- **Variable:** representada con letras, es un término cuyo valor puede cambiar. Suele ser el término que buscamos despejar.
- **Exponente:** es el número que indica cuántas veces se multiplica una base por sí misma.

![Diagrama de términos algebraicos](../Adjuntos/Pasted%20image%2020260919174436.png)

# Reglas de álgebra

## Suma y resta

Solo puedes sumar o restar los elementos que tengan las mismas variables y exponentes.

Dentro de sus propiedades tenemos:

- **Propiedad aditiva y sustractiva:** la forma en la que se suman los términos no afecta el resultado. Por ejemplo: $a+b=c+b$ implica condiciones sobre los valores; en general, al operar en ecuaciones, lo que se hace a un lado debe hacerse al otro.

## Multiplicación y división

Puedes combinar elementos aunque tengan diferentes variables o exponentes.

- En la multiplicación, multiplicas los coeficientes y sumas los exponentes de las variables iguales.
- En la división, divides o simplificas los coeficientes y restas los exponentes de la misma variable.

## El uno siempre está ahí

Como dice el título, los términos y elementos suelen estar acompañados por el número $1$:

$x = 1x \mid m + n + c = 1m + 1n + 1c$

# El trío

Los llamé así porque los tres se complementan entre sí: el exponente busca el producto de multiplicar tantas veces un número; las raíces buscan revertir el proceso de la potencia; y los logaritmos buscan esa potencia. Son como los tres mosqueteros: «Uno para todos y todos para uno».

## Exponentes

Los vemos como un número en la parte superior derecha de un elemento. Los exponentes indican cuántas veces vamos a multiplicar ese elemento por sí mismo:

$3^2 = 3 \cdot 3 = 9$

$m^3 = m \cdot m \cdot m$

### Reglas

1. Si un número no tiene exponente escrito, significa que está elevado a la $1$: $m = m^1$.
   No se suele escribir por comodidad, pero sigue estando ahí.
2. Si tienes una multiplicación con la misma base, mantienes la base y sumas los exponentes:
   $m^a \cdot m^b = m^{a+b} \rightarrow m \cdot m^2 = m^3$
3. Si estás *dividiendo* elementos con la misma base, mantienes la base y restas los exponentes:
   $\frac{m^a}{m^b} = m^{a-b}$
   Aclaro que si el exponente del denominador es negativo, al aplicar la regla debes considerar el signo.
4. **Potencia de una potencia:** multiplicas los exponentes:
   $(x^a)^b = x^{ab}$
   Si tienes una suma o resta dentro del paréntesis, no se «reparte» el exponente: primero resuelves la operación interna cuando sea posible.
5. Cuando hay un paréntesis con diferentes factores, se eleva cada factor a esa potencia:
   $(ab^2)^2 = a^2b^4$
   Esto aplica cuando dentro del paréntesis hay multiplicación o división.
6. Si tienes potencia $0$ (con base distinta de $0$), el resultado es $1$: $3^0 = 1$.

## Raíces

Las raíces se encargan de encontrar la base que, elevada a cierto exponente, da el radicando:

$\sqrt{4} = 2$

La raíz cuadrada de cuatro es dos, ya que $2 \cdot 2 = 4$.

### Partes de la raíz

[Partes de la raíz](../Excalidraw/Partes%20de%20la%20ra%C3%ADz.md)

- **Índice:** indica cuántas veces ese número debe multiplicarse por sí mismo para obtener el radicando.
- **Signo radical:** es el símbolo de la raíz. Si el índice es $2$, no se escribe.
- **Radicando:** es el número al que se le extrae la raíz.
- **Vínculo:** agrupa el radicando.
- **Resultado:** es la raíz; elevada al índice, da como resultado el radicando.

### Reglas

- **Condiciones:**
  1. Si $y > 0$, entonces su raíz (real principal) es un número real positivo: $z^x = y$.
     Por ejemplo: $\sqrt{4} = 2$, ya que $2^2 = 4$.
  2. Si $y < 0$ y $x$ es impar, su raíz es un número real negativo.
     Por ejemplo: $\sqrt[3]{-27} = -3$, ya que $(-3)^3 = -27$.
  3. Si $y < 0$ y $x$ es par, su raíz no es un número real; es un número imaginario ($i$).
     Por ejemplo: $\sqrt{-4} = 2i$.
  4. Si $y = 0$, su raíz será $0$.
     Por ejemplo: $\sqrt{0} = 0$.

- **Mecánicas:**
  1. Si hay una multiplicación dentro del radicando, se puede separar o juntar:
     $\sqrt[x]{ya} = \sqrt[x]{y} \cdot \sqrt[x]{a}$
     Condición: debe ser una multiplicación y ambos índices deben ser iguales.
  2. Si hay una división y las raíces tienen el mismo índice, se pueden juntar o separar:
     $\sqrt[x]{\frac{y}{a}} = \frac{\sqrt[x]{y}}{\sqrt[x]{a}}$
  3. Si tienes una raíz dentro de otra raíz, multiplicas sus índices:
     $\sqrt[x]{\sqrt[b]{y}} = \sqrt[xb]{y}$
     Sin embargo, si tienes $\sqrt[x]{a\sqrt[b]{y}}$, no multiplicas directamente de forma incorrecta: primero separas.
  4. **Propiedades de los índices:**
     1. Si tienes la raíz encerrada en un paréntesis, simplificas los índices cuando se pueda: $(\sqrt[x]{y})^x$.
     2. La potencia del radicando se puede simplificar con el índice si $y > 0$: $\sqrt[x]{y^x} = y$.
        Pero si $y < 0$ y $x$ es impar, se mantiene el signo: $\sqrt[x]{-y^x} = -y$.
        Si $y < 0$ y $x$ es par, la raíz tendrá valor absoluto: $\sqrt[x]{y^x} = |y|$.
     * El proceso de simplificar nace porque los índices pueden representarse como exponentes fraccionarios: $\sqrt[x]{y^b} = y^{\frac{b}{x}}$.
     * También pueden aparecer índices con operaciones; en ese caso, primero se resuelve la operación del índice y después la raíz.
  5. Si sumas o restas raíces, solo puedes hacerlo cuando tienen el mismo índice y el mismo radicando:
     $s\sqrt[x]{y} \pm i\sqrt[x]{y} = (s \pm i)\sqrt[x]{y}$

     Ejemplo de resta: $3\sqrt[x]{y} - 4\sqrt[x]{y} = -1\sqrt[x]{y}$

     Ejemplo de suma: $4\sqrt[x]{y} + 5\sqrt[x]{y} = 9\sqrt[x]{y}$

## Logaritmos

Los logaritmos permiten encontrar la potencia de un término cuando tenemos la base y el resultado de dicha potencia. También permiten bajar exponentes.

$$
\log_z{y} = x \leftrightarrow z^x = y
$$

Es como la raíz, pero ahora buscamos el exponente, donde:

- $z$: es la base del logaritmo.
- $y$: es el argumento (resultado de elevar $z$ a $x$).
- $x$: es la potencia que buscamos.

Por ejemplo: $\log_3{9} = 2$, porque $3^2 = 9$.

Al leer un logaritmo, se dice: «logaritmo en base $z$ de $y$ es igual a $x$» o «logaritmo de $y$ en base $z$».

### Condiciones

- $z > 0$
- $z \neq 1$
- $y > 0$

### Propiedades

1. $\log_z{1} = 0$
2. $\log_z{z} = 1$
3. $\log_z{(y \cdot v)} = \log_z{y} + \log_z{v}$ (misma base; no se aplica si dentro hay suma o resta).
4. $\log_z{\frac{y}{v}} = \log_z{y} - \log_z{v}$
5. $\log_z{y^b} = b\log_z{y}$
6. $\log_z{y} = \frac{\log_b{y}}{\log_b{z}}$ (cambio de base).
7. $\log_{10}{y} = \log{y}$ (logaritmo decimal).

---

# Ecuaciones

Una ecuación es una igualdad matemática entre dos expresiones. Cuando aparecen incógnitas o variables, estas pueden tomar valores que satisfacen la igualdad. Las variables suelen representarse con letras como $x$, $y$ o $z$.

- Ejemplo: $3x = 6$.

Los valores que puede tomar la variable forman el **conjunto solución (C.S.)**. Es común verlo cuando hay más de una solución:

$C.S. = \{a, b, c, d, \ldots\}$

- Ejemplo: $|2x+4| = 1$
  - Su conjunto solución es $x = \left\{-\frac{5}{2}, -\frac{3}{2}\right\}$.

## Ecuaciones lineales

Son lineales porque la variable está elevada a la $1$:

$a + bx - c = d$

Al despejar $x$:

1. Resta $a$ y suma $c$ en ambos lados:
   $a - a + bx - c + c = d + c - a \rightarrow bx = d + c - a$
2. Divide entre $b$ en ambos lados:
   $\frac{bx}{b} = \frac{d + c - a}{b} \rightarrow x = \frac{d + c - a}{b}$
3. El despeje final es:
   $x = \frac{d + c - a}{b}$

**Ejemplo:** $4x - 1 + 5 = 6$

- $4x + 4 = 6$
- $4x = 6 - 4$
- $4x = 2$
- $x = \frac{2}{4} = \frac{1}{2} = 0.5$

Comprobación:

- $4(0.5) - 1 + 5 = 6$
- $2 - 1 + 5 = 6$
- $6 = 6$

## Ecuación cuadrática

Tiene al menos una variable elevada al cuadrado:

$ax^2 + bx + c = 0$

A partir de esta ecuación se obtiene la fórmula cuadrática despejando $x$:

1. $ax^2 + bx = -c$
2. $x^2 + \frac{b}{a}x = \frac{-c}{a}$
3. Completar el cuadrado: $x^2 + \frac{b}{a}x + \left(\frac{b}{2a}\right)^2 = -\frac{c}{a} + \left(\frac{b}{2a}\right)^2$
4. Factorizar: $\left(x + \frac{b}{2a}\right)^2 = \frac{b^2 - 4ac}{4a^2}$
5. Aplicar raíz: $x + \frac{b}{2a} = \pm \frac{\sqrt{b^2 - 4ac}}{2a}$
6. Despejar $x$:

$$
x = \frac{-b \pm \sqrt{b^2 - 4ac}}{2a}
$$

El discriminante ($\Delta = b^2 - 4ac$) permite saber la cantidad de soluciones:

1. Si $\Delta > 0$, hay dos soluciones reales distintas.
2. Si $\Delta = 0$, hay una solución real.
3. Si $\Delta < 0$, no hay soluciones reales.
