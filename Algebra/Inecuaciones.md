Estas operaciones desaparecemos el = para introducir los símbolos <, >, $\leq$, $\geq$ para establecer desigualdades, precisamente por eso ya no esta el igual, ya que acá no hay una igualdad.
# Símbolos

- < Menor que, por ejemplo: $x<b$, donde x es menor que b.
- > Mayor que, por ejemplo: $x>b$, ahora x es mayor que b.
- $\leq$ Menor o igual que, por ejemplo $x \leq b$, x es menor o igual que b.
- $\geq$ Mayor o igual que, por ejemplo: $x \geq b$ y ahora x es mayor o igual que b.

Prácticamente, en los primeros 2 símbolos, la variable x puede acercarse al valor de la variable b, pero NO llegara a tener el mismo valor que b y viceversa. Con los  últimos 2 x puede acercarse o tomar el mismo valor b y puede puede tomar el mismo valor que x.

---
# Formas de expresarlos

Estos tienen también un conjunto solución que puede ser expresado de 3 maneras:
1. Algebraicamente: Es mostrar literalmente el despeje: $x+3>0$ $\rightarrow$ $x>-3$
2. Gráficamente: Usas las rectas para mostrar el C.S. De la inecuación: ![[Ej. inecuación-grafica]]
3. Con intervalos: El C.S. de  $x>-3$ $\rightarrow$ (-3,  +$\infty$)
   - Al momento de representar los intervalos se hace de dos maneras según el resultado:
     1. Usas los () para cuando es menor o mayor que (< y >).
     2. Usas las [] para cuando es menor o mayor e igual que ($\leq$, $\geq$).

---
# Propiedades

La mas importante de todas (según yo) y si puedes tatúatela a fuego: Cuando se **multiplica o divide** la ecuación por un **termino negativo**, la desigualdad cambia de posición: 
- $\frac {2x}{-3}<6$  
- $-3\cdot \frac {2x}{-3}>6(-3)$  
- $2x>-18$ 
- $x> \frac {-18}{2}$ 
- $x>-9$  

1. Si $a<b$ y $b<c$, entonces $a<c$.
   Por ejemplo: a = 4, b = 3 y c = 2: $4<3$ y $3<2$, so $4<2$.
2. Si $a<b$, entonces $a+c<b+c$.
   Por ejemplo: a = 3, b = 4 y c = 1: $3+1<5+1$ $\rightarrow$ $4<6$
3. Si $a<b$ y $c>0$, entonces $ac<bc$.
   Por ejemplo: a = 3, b = 5 y c = 2: $3<5 \text{ y } 2>0$ so $3\cdot2<5\cdot2$  
4. Si $a<b$ y $c<0$, entonces $ac>bc$.
   Por ejemplo: a = 3, b = 5 y c = -2: $3<5 \text{ y } -2>0$ so $3(-2)>5(-2)$   
5. Si $0<a<b$ so $\frac{1}{a}>\frac{1}{b}$.
   Por ejemplo: a=3 y b= 5:  $0<3<5$, entonces $\frac{1}{3}>\frac{1}{5}$ 

---
# Operación de desigualdades

El proceso es similar a una igualdad en lo que respecta a los despejes, pero, ya hay unos cambios mas notables:
1. Al momento de multiplicar o dividir la ecuación por un factor negativo, el símbolo de la desigualdad se cambia por su contraparte, por ejemplo: $-4x+3>16$ Si dividimos la desigualdad por -4, intercambiamos su signo mayor que, por menor que: $-4x + 3 > 16 \rightarrow x+3< \frac {16}{-4}$.
2. Cuando se tiene la respuesta, y la desigualdad indica el valor que es mayor o menor que puede tomar la variable, tomando el ejemplo anterior: $-4x + 3 > 16$ $\rightarrow$ $x<\frac {13}{-4}$ x tiene un valor inferior a -3.25, pudiendo ser -3, -2, -1, etc. Pero si fuese mayor o igual que o menor o igual que, ahí si podría tomar el valor de -3.25.

## Lineales

Estas tienen solamente potencias de 1:

$$
3x + 5 < 4
$$

Solo se debe despejar la variable y evaluar la ecuación en caso de querer confirmar:

$$
3x < -1
$$

$$
x< \frac  {-1}{3} =0. \overline {3}
$$

Como vemos, el valor de x es menor que 0.3 periódico (numero racional), para lo cual x puede tomar el valor de 0, -1, -2, -3 hasta le infinito negativo, tal que así: C.S = $(-\infty, 0.2 )$.

## Cuadraticas

Estas tienen potencias cuadradas y al 1, para resolver las se pueden tomar diferentes caminos, lo ideal es que la ecuación tenga todos los factores en un solo lado, dejándola "igualada" a 0. Para usar el método del cementerio, puedes usar: 
- El método de Ruffini. 
- Factorización.

Evaluemos la siguiente inecuación: $x^2 + 2x  -8$ $\geq$ 0
1. Factorizamos con el método de Ruffini, teniendo: (x+4)(x-2)
2. Sustituimos la factorización con la ecuación: (x+4)(x-2) $\geq$ 0
3. Ahora revisamos los puntos donde se anulan cada factor:
   - x+4 = 0 $\rightarrow$ x = -4
   - x-2 = 0 $\rightarrow$ x = 2
4. Ahora buscamos los intervalos donde la recta se divide, en este caso, se obtienen 3:
     - El primero es con -4, en el cual se pueden tomar cualquier numero desde el -4, quedando como: $(-\infty, -4)$.
     - El segundo es el resultado de la factorización, donde podemos tomar cualquier numero desde el -4 hasta el 2: (-4, 2).
     - El tercero es evaluando los valores que se pueden tomar desde el 2 en adelante, quedando como
     ![[Intervalo ejemplo inecuación cuadratica]]
5. Ahora, teniendo ya factorizada la inecuación y sus intervalos, hacemos una tabla donde tomamos un valor del intervalo y lo comprobamos con la factorización para revisar su signo resultante:

| Intervalo | $(-\infty, -4)$ | (-4, 2) | $(2, \infty)$ |
| --------- | --------------- | ------- | ------------- |
| (x+4)     | -               | +       | +             |
| (x-2)     | -               | -       | +             |
| Resultado | +               | -       | +             |
- Explicación de la tabla: 
  - ¿Por qué esos valores?: Los 3 primeros intervalos son los que se obtuvieron al momento de evaluar el intervalo de (-4, 2) en la recta real (paso 4) y se ponen en la tabla para saber en donde la inecuación se cumple. 
    Los otros 2 valores de la columna izquierda: (x+4) y (x-2) son la factorización de la desigualdad inicial que tomamos también para revisar donde se cumple dicha desigualdad.
  - Signos: Esos signos salen después de tomar un valor cualquiera de los intervalos obtenidos y haberlo sustituido con x: Para el intervalo del medio (-4. 2) se toma por ejemplo 1, que al cambiarlo por x en ambas raíces dará como resultado los signos de la tabla:
    - x + 4: Donde x es igual a 1, queda como 1 + 5 = 6. Ahora despreciamos el numero y tomamos su signo, que es positivo.
    - x - 2: Donde x es igual a 1, queda como 1 - 2 = -1. Mismo proceso, despreciamos el numero tomamos el signo, quedando -.
  - Resultado: Este se obtiene después de aplicar la ley de signos de manera vertical en cada columna donde están los signos, por eso al final se tiene: +, - y  +. Como pro tip, en la columna final, el signo resultante siempre será +.
  - Como curiosidad, la tabla se le denomina "cementerio" ya que se usan cruces, como si fuesen tumbas.
6. El intervalo solución es $(-\infty, -4]$ u $[2, \infty)$. 
   - Se toman los intervalos con infinito pero no el del medio ya que la desigualdad pide ser mayor a 0, por eso el intervalo (-4, 2) no se toma y se representa con el símbolo "u" de unión, si la desigualdad pidiera que el resultado fuese menor a 0, si se tomaría.
   - Ahora, con respecto al paréntesis y la llave, se ponen según la desigualdad, en este caso, como se puede tomar un valor igual a 0, en el -4 y en el 2 se ponen corchos, si fuese estrictamente mayor (>), se pondría el paréntesis. Lo mismo pasa con los infinitos, al poderse tomar cualquier valor del infinito pero no el infinito mismo, se pone el paréntesis en vez del corcho.

## racionales

Dentro de estas desigualdades se tiene una condición: Al momento de tener que dividir o multiplicar la desigualdad con con un numero negativo, no se hará, ya que de hacerlo el valor de la desigualdad se invierte y por consecuente su resultado también. 
En vez de multiplicar o dividir la desigualdad con un factor negativo, lo que se hace es reducir los diferentes factores a su mínima expresión para después usar el método del cementerio:

Evaluemos la siguiente expresión: $\frac {16x^2+4}{x+5}>0$
- Reducimos los factores que podamos: $16x^2 + 4$ = $4(4x^2+1)$
- Ahora como tenemos los factores reducidos, lo que hacemos es calcular sus raíces:
  - $4x^2+1$ = 0 $\rightarrow$  $x = \frac {1 \mathbb{i}}{2}$. Como vemos, no tiene una raíz real, para lo cual podemos evaluar la ecuación de otra manera:
    - Como sabemos, cualquier numero real elevado al cuadrado que sustituya a x, siempre dará positivo, quedaría así: $x^2 \geq 0$ y si multiplicas la ecuación por 16, seguiría quedando positivo:  $16x^2 \geq 0$ y ahora, si le sumas 4 a ambos lados, seguiría quedando positivo $16x^2 +4 \geq 4 > 0$, que por aparte, $4>0$, haciendo que la ecuación siga siendo positiva en todo caso. Prácticamente lo que se hizo fue de desarmarla y ir revisando factor a factor si seguía siendo igual o no. 
    - Si el +4 hubiera sido -4, ahí si habría dado sus puntos críticos y por consecuente, dado raíces reales. 
  - x+5 = 0 $\rightarrow$ $x=-5$ 
- Teniendo en cuenta que solamente x+5 tiene puntos críticos, será este quien nos defina los intervalos de la inecuación racional:
  ![[Ejemplo inecuación racional]]

| Intervalo | $(-\infty, - 5)$ | $(-5, \infty)$ |
| --------- | ---------------- | -------------- |
| $16x^2+4$ | +                | +              |
| x+5       | -                | +              |
| Resultado | -                | +              |
- Explicación de la tabla:
  - Como vemos, paso algo similar a la tabla anterior, la columna final dio siempre un resultado positivo.
  - A pesar de que sabemos que $16x^2+4$ es siempre positivo, lo que hacemos es simplemente poner un signo positivo en la tabla, mientras que con x+5 ya se prueba el valor con -6 y 0 respectivamente en los intervalos $(-\infty, - 5)$ y $(-5, \infty)$.
  - Ahora, como la expresión pide estrictamente que sea mayor a 0, el intervalo que tomamos es $(-5, \infty)$.
- Solución: $x \in (-5, \infty)$.