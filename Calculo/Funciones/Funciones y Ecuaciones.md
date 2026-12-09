# Funciones
Las funciones son un proceso matemático en el cual se calculan ciertos valores según el valor que se le de a "x", en otras palabras: Es una regla general aplicada a las conjuntos (A y B), donde el valor de x estará en función al valor dado. Ósea metemos algo y nos dan algo: 
- $f(x)$  = y

Donde:
- f Es el nombre de la función, su letra puede cambiar: f, g, h, t... Pero si te dan un valor de $f(x)$  para que lo evalúes en $g(x)$ no se puede porque sus funciones son diferentes.
- x Es la variable independiente que según su valor sustituirá todas las "x" del otro lado de la operación, también se le conoce como "**[^1]dominio**".
- y Es la variable dependiente que va cambiando su valor según el valor asignado a "x", esta a su vez es conocido como "[^2]Rango" o "Codominio".
- La imagen de los conjuntos son prácticamente el resultado del valor de entrada.
- El grado de la función se dará por el exponente mas alto.

Dentro de las funciones tenemos 3 formas diferentes de verlas:
	 1. Inyectiva: Son aquellas funciones donde cada elemento de llegada (El resultado/ codominio/rango) les corresponde un termino del conjunto de entrada (Dominio/variable independiente), correspondiéndoles como ==máximo 1 elemento==, pero les puede sobrar un elemento sin imagen. Se pueden identificar fácilmente cuando la función ==siempre== sube o siempre baja, como las lineales, cubicas o hiperbólicas y sus valores no se repiten dentro de las graficas.
	 2. Sobreyectiva: En este a todos los elementos del conjunto de llegada le corresponde ==mínimo 1 elemento== del conjunto de entrada (al igual que su rango es igual al codominio), pero puede tener mas de uno. En las graficas se identifican fácilmente porque sus elementos pueden estar en graficas que pueden ==subir o bajar varias veces abarcando todo el eje y==, algunas que no son sobreyectivas son las hipérboles.
	 3. Biyectiva: Es la unión de las funciones inyectivas y sobreyectivas, es decir: Si o si todos sus elementos de llegada deben ser imagen de al menos un elemento del conjunto de entrada y al menos uno de ellos es imagen de 2 o mas elementos entrada.

## Como graficar una función
Sabiendo que: $$ f(x) = x = y $$
Tomamos el valor de x ^ y para ponerlos en la grafica o tabla:
$\therefore$  $$ f(x) = 2x^2 $$

| x      | 1   | 2   | 3   | 4   |
| ------ | --- | --- | --- | --- |
| $f(x)$ | 2   | 8   | 18  | 32  |
También se puede escribir en parejas ordenadas:
$$ f(x) = \{(1, 2), (2, 8), (3, 18), (4, 32)...\} $$
O la otra forma seria poniendo los resultados dentro de una grafica.

## Tipos de Funciones
### Función general o lineal
$$ y = mx + b $$
Donde m es la pendiente 
Donde b es el punto de corte
- Para poder calcular M usamos la ==diferencia== de y: $\Delta$y = $y_2$ - $y_1$ y con x: $\Delta$x = $x_2$ - $x_1$ 
	  $\therefore$ $$ \frac{\Delta{y}}{\Delta{x}} $$
	Si m > 0: La pendiente sube de izquierda a derecha (->).
	Si m = 0: La recta sera horizontal.
	Si m < 0: La recta baja, es decir: ira de derecha a izquierda (<-).
- Para saber el valor de b miramos el punto donde las ==2 rectas se unen== (en x ^ y )
	Para encontrar su valor usamos la misma formula, pero en este caso despejando "y", quedando así: $$b = y-mx$$
![[Pasted image 20260903223250.png|293]]
### Funciones cuadráticas o parabólicas
Formula: $$ y= ax^2 + bx + c $$
Si a > 0 (Feliz): La función tendrá una forma de u.
Si a < 0 (Triste): La función tendrá una forma de n.
Con esa formula nos permite encontrar el ==punto mas alto o mas bajo== de la propia función, si, ese seria el ==vértice==.
- Para calcular el valor de x se usa:
	$$ x = \frac{-b}{2a} $$
	Usando los mismos valores dados por la formula cuadrática de arriba.
 #### Raices o ceros
 Sabiendo el vertice de la parabola, hay ciertos casos en los cuales:
 $$ x -> f(x) = y = 0 $$
Donde el valor de x dara 0 como resultado de la función (osea del valor "y"). Esto nos permite saber el valor del vertice de una parabola, donde en algunos casos puede pasar por 1 punto 0 del eje y o mas del plano, sabiendo esto, para saber si la parabola tiene una, dos o ninguna solucion se despeja, usando la [[formula general]] o cualquier otro [[metodo de despeje]], los 3 tipos de casos son:
1. Tiene ==dos== soluciones: Si tenemos la siguiente ecuación $$ y = x^2 + 5x + 6 $$
   Lo que tenemos que hacer es factorizar, usando el metodo de preferencia de cada uno, donde su resultado se veria asi: $$ x_1 =3 | x_2 = 2 $$
2. Tiene ==una== solución: Sucede cuando al haber factorizado, sus resultados son el mismo o directamente solo da uno, por ejemplo:  $$ y = x^2 + 4x + 4 $$
   Al haberle factorizado nos dara el siguiente resultado: $$ x_1 = 2 | x_2 = 2 $$
   En el cual, los dos valores siguen siendo el mismo.
3. ==No== tiene solución: Para este tipo de casos se identifica mas sencillamente con una formula general, ya que en la parte de la raíz, si el resultado de: $$\sqrt{b^2 - 4ac} $$
   Nos da un valor negativo, como -2, -3, -5... No tendrá solución dentro de los números reales ($\mathbb {R}$) ya que involucra los números imaginarios ($\mathbb{I}$).
### Relaciones de Vieta
Son formas rápidas que te permiten encontrar las soluciones de una forma mas rapida, la primera formula es: Si quieres saber el resultado de la **suma de sus soluciones** 
$$ \frac {-b}{a} $$
Si quieres saber el producto de los terminos de la ecuación:
$$ \frac {c}{a} $$

![[Pasted image 20260903223453.png|176]]
### Funcion Cubica
Formula: $F(x)$ = a$x^3$ 
Si a > 0: La pendiente empieza de la parte superior izquierda y va hacia la parte baja derecha.
Si a< 0: La pendiente empieza de la parte inferior derecha y va hacia la parte superior izquierda.
![[Pasted image 20260903223701.png|209]]
### Funcion Hiperbola
Formula: $f(x)$ = $\frac 1x$  siempre y cuando x sea mayor o igual a 1
Es practicamente una curva en un segmento del plano cartesiano, si va de izquierda a derecha de manera decreciente es proporcionalmente inversa y positiva, mientras que si va de manera creciente de manera proporcional de derecha a izquierda sera negativa.
Dentro de las hiperbolas tenemos las areas de las figuras que se formen por debajo de la linea de la hiperbola, siendo su operacion algo como esto:
$$ f(x) -> \frac1x -> Ax$$
Donde A_x es el valor del area de la figura.
Donde x es el valor con el cual sabremos el area de a figura, siendo este igual al Ln.
Si tenemos el area y queremos saber el valor de x se voltea la estructura y se cambia el ln por "e" el numero de euler:
$$ Ax ->e^{Ax} -> x $$
Donde si nos dan el area de la hiperbola y nos piden el valor de x, solo se debe pasar por la formula para obtener su valor.
En ambos casos x es un valor tanto positivo como negativo.
![[Pasted image 20260903224156.png|336]]


## Conclusión 
Las funciones son practicamente una maquina que sigue ciertas reglas, donde tu le das un valor y ella, haciendo ciertos procesos te dara otro valor, estos valores son conjuntos de los numeros reales ($\mathbb {R}$), siempre tienen que ser positivos, ya que por ejemplo si la funcion involucra una raiz, como: $f(x)$ = $\sqrt {x}$ su valor sera un numero imaginario que **NO** esta dentro de los numeros reales. El conjunto de entrada, el valor de "x" se le denomina "A", que es el conjunto A, tambien llamado como "dominio", siendo esta la variable independiente o el eje x de la grafica, mientras que su resultado de la función se le denomina "y" o "rango" (en algunos casos "codominio"), siendo este el eje y de la grafica, la variable dependiente de la independiente, en su conjunto se le denomina "B". Sabiendo esto las funciones se dividen en 4 formas:
	1. Inyectiva: Es cuando la imagen (el resultado de la función) tiene como maximo una relacion con los elementos del conjunto de dominio y puede haber uno o mas elementos del conjunto B que pueden no ser imagen de un elemento del conjunto A, graficamente los podemos identificar cuando siempre o suben o bajan.
	2. Sobreyectiva: En esta **todos** los elementos del conjunto B son imagen de al menos uno o mas elementos del conjunto A. Este tipo de funciones se caracterizan porque *nada* sobra, incluyendo en sus graficas, si o si deben subir y bajar de forma repetida, pero siempre abarcando los segmentos x ^ y de una grafica e incluso pasar varias veces por un punto de la grafica, pero no puede estar solamente en los 2 superiores y no en los 2 inferiores. Las funciones que no son sobreyectivas son las hiperboles, mismas que solo estan presentes dentro de un segmento.
	3. Biyectiva: Es la suma de las funciones inyectivas y sobreyectivas, es decir, todos los elementos del conjunto B son imagen de al menos uno o mas elementos del conjunto A, pueden pasar por varios puntos de una grafica, pueden ocupar al menos un segmento del plano pero no puede quedar un elemento del conjunto B sin ser imagen de un elemento del conjunto A.
	4. No es ninguna de las anteriores: Pueden ser elementos del conjunto B que son imagen de varios elementos del conjunto A de formas repetidas pero sobran varios elementos del conjunto B que no son imagen de ninguno del conjunto A.
Al momento de operar una funcion se debe fijar en el valor que estan dandonos, no es lo mismo la funcion g a la funcion t $\therefore$ $$ g(x) \neq t(x) $$
Teniendonos que fijarnos en ese datico, una vez sabiendo el valor de la variable independiente "x" en estos casos, solo se debera sustituir dentro de la operacion para poder operar y conseguir el valor de la variable independiente.
En resumidas cuentas: 
¿Qué es una función?
Es prácticamente una grafica que se rige por ciertas [[reglas de sustitución y acatamiento de procesos matematicos]], tipo una **maquina de producción**; Tu pones algo dentro (Valor de la variable independiente "x") y la maquina te dara un valor segun esa variable, contemplando ciertos procesos, como: $$ f(x) = 23x^2 + 3 $$
Si cambiamos el valor de "x" segun el valor dado nos dara un resultado que podra ser graficado, ya que ese resultado nos dara el valor de "y" la variable dependiente de la grafica:

| x   | y   |
| --- | --- |
| 1   | 26  |
| 2   | 95  |
| 3   | 210 |
En este caso es una grafica cuadrática positiva, ya que su valor es superior a 0, formando una cóncava "feliz".
$$ f(x) = y $$

Ese es prácticamente su resumen, la variable dependiente depende (valga la redundancia) de la variable independiente, en este caso "x".