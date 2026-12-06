El orden importa
# Principios
## de adición
Se usa cuando un evento A no deja que otro evento B suceda, es decir es excluyente. O es una o es otra, pero no las dos a la vez. 
	$\therefore$
	Evento A "m" maneras
	Evento B "n" maneras
	Entonces: A o B $\rightarrow$ "m + n" maneras
		Por ejemplo:
		Carlitos adora recibir golpes, sus 3 amigos le golpean en la cara, mientras que sus 4 amigas le golpean en los testículos... ¿De cuantas maneras le golpean a Carlitos?
			El evento A seria los golpes en la cara, 3 (m) amigos.
			El evento B son los golpes en sus testículos, 4 (n) amigas.
			El total de eventos que pueden ocurrir son 7: m + n = 3 + 4 = 7.
Prácticamente lo usas cuando de los dos eventos o mas que hayan, *solamente puede suceder uno* de ellos.
## de multiplicación
Se usa cuando dos eventos suceden si o si, a veces sucede A y B le sigue después es decir, te vas con todas a la vez c:.
Si:
	Evento A "m" maneras
	Evento B "n" maneras
	Entonces: A y B $\rightarrow$ "m $\cdot$ n" maneras
		Por ejemplo:
		Si yo tengo que ir a mis clases de conducción pasando por 7 estaciones de transmilleno y si o si tengo que hacer mínimo 1 parada en Santa Isabel y después pasar por Paloquemao y solo hay 3 Transmilenios y 5 Transmilenios respectivamente que me sirven: ¿De cuantas formas puedo llegar a mis clases?
			Evento A: Para en Santa Isabel, hay 3 rutas (m).
			Evento B:  Pasar por Paloquemao, hay 5 rutas (n).
			Entonces: Como los dos eventos sucederán, multiplica 3 con 5 para saber las rutas que te sirven:
				$$m \cdot n =  3 \cdot 5 = 15 $$
# Factorial
Es el producto de una serie consecutiva de números enteros, es decir una escalerita descendente que se multiplica secuencialmente c:.
$$ 4! = 4 \cdot 3 \cdot 2 \cdot 1 = 24 = 4! $$
	Además de que tu puedes truncar un factorial, es decir, tomando el ejemplo anterior, si te piden que lo trunques en 3, lo que haces es seguir la escalera normal desde el 1 hasta el numero pedido y luego lo separas con un factorial y luego lo multiplicas por los numero restante hasta el limite:
	Ejemplo: $$ 1 \cdot 2 \cdot 3 = 3! \mid \text {truncado }= 3! \cdot 4 $$

# Permutación
La permutación [[nos permite ordenar las secuencias dadas]], usando n para el numero total de datos a organizar y le acompañamos con un factorial:
Si tenemos 4 personas que quieren sentarse en 4 sillas. ¿Cuál es la cantidad total de formas en las que se pueden sentar?
$$ 4! = 4 \cdot 3 \cdot 2\cdot 1 = 24 $$
Esto se le conoce como *[[permutación lineal]]*, con la forma "n!", se usa cuando el numero total de datos a organizar es *igual* a la cantidad de organización, como en el ejemplo dado, 4 personas, 4 sillas. 
	- [[Permutación con k menor que n]]:bSi tu tienes una diferencia entre los datos, donde k < n, es decir: Los *lugares de organización son menores* que los datos a organizar. Tu tomas la siguiente formula:
		$P^n_k$ = $\frac {n!}{(n-k)!}$
		Donde:
			n es el numero de datos a organizar.
			k es el numero de formas de organización.
	- [[Permutación con repetición]]: Lo usas cuando en la permutación k es mayor que n [(k > n),] o cuando también hay categorías que se repiten en 2 o mas ocasiones. 
		- Formula: $$P^n_{n_1;n_2;...;n_k} = \frac {n!}{n_1!\cdot n_2!\cdot...n_k!}$$
		Donde: 
		n es el numero *total de datos* .
		k es la cantidad de grupos o categorías que hay.
		Por ejemplo:
				Si tenes 2 pastor coli, 1 pitbull, 3 border coli y 1 american bully. Y los queres dejar en 7 cuartos, uno en cada uno. ¿De cuantas formas los puedes guardar?
					Respuesta: 420 formas
						Explicación:
						1. Revisa la cantidad de datos que tenes (n): 2 Pc., 1 Pt, 3 Bc y 1 Ab, sabiendo eso súmalos: 2+1+3+1 = 7. Tenes 7 datos (n) en total a organizar.
						2. Ahora buscamos el valor de k: k tiene 4 categorías (Pc, Pt, Bc y Ab), ósea habrán 4 categorías y cada una de sus categorías tiene la siguiente cantidad: Pc se repite 2 veces, Pt se repite 1 vez, Bc se repite 3 veces y Ab solamente 1 vez. Entonces k = 4 y los valores de cada lista son: $n_1$ = 2, $n_2$ = 1, $n_3$ = 3 y $n_4$ = 1.
						3. Teniendo los valores de n y k podemos usar la formula:
							$P^7_{2, 1, 3, 1}$ = $\frac {7!}{2!\cdot 1!\cdot 3!\cdot 1!}$  
						4. Teniendo la formula opera como te parezca mejor:
							$P^7_{2, 1, 3, 1}$ = $\frac {7 \cdot6\cdot5\cdot4\cdot3!}{2!\cdot 1!\cdot 3!\cdot 1!}$ $\rightarrow$ = $\frac {7 \cdot6\cdot5\cdot4}{2}$   $\rightarrow$ = $\frac {840}{2}$ = 420 
	- [[Permutación circular]]: Esta la usas cuando tenes los datos *al rededor de* un objeto circular.
		- Formula: $$ Pc_n = (n-1)! $$