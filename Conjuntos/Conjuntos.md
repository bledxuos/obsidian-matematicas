Los conjuntos son la agrupación de diferentes elementos que poseen características similares o no, pero que forman un grupo como tal, como numeros, frutas, vehiculos, etc. 
==Dentro de los conjuntos== podemos tener otros conjuntos (subconjuntos ($\subseteq$)), por ejemplo, una tienda seria el conjunto A, mientras que sus productos serian su subconjunto, lo que esta dentro del mismo. 
Los conjuntos los podemos representar alfabéticamente o por medio de palabras, según sea conveniente, dentro del caso de la tienda, se usaría la letra "T" de "Tienda" para representar el conjunto inicial, mientras que sus productos podrían ser representados por la letra "P".
	 Partes de un conjunto:
	 1. Conjunto(s): Es el grupo como tal de ciertos elementos. Estos se expresan con letras ==mayúsculas==.  
	 2. Elemento(s): Son las cosas que integran uno o mas conjuntos. A diferencia de los conjuntos, estos se expresan con letras ==minúsculas==.
	 3. [[Pertenencia]]: Es la característica o relación que **vincula** un elemento con un conjunto.
Por ultimo, en todo conjunto *siempre* esta el *conjunto vacío*, siempre....
## formas de conjuntos
Sabiendo esto entonces, podemos dar paso a la siguiente forma de ver los conjuntos de diferentes formas:
- C. Finitos: Es cuando sus elementos pueden ser contados o tienen una cierta *cantidad máxima*.
- C. Infinitos: No tienen un tope máximo de elementos, *no tienen fin*.
- C. Vacíos: No poseen un elemento, ósea literalmente no tienen nada, por ejemplo: Mi cuerpo no tiene corazón (Lo tiene ella...).
	- Todo conjunto vacío puede ser subconjunto de cualquier otro conjunto, es como Italia en la segunda guerra mundial, estaba en todo lado sin un bando fijo, un rato en el eje, otro en los aliados... 
- C. Unitarios: Son conjuntos que tienen *solamente un elemento*, por ejemplo mi cuerpo tiene solo un corazón (Es mentira).
- C. Universal: Es el conjunto donde están los demás conjuntos, literalmente como el espacio contiene a los planetas, estrellas, nébulas, asteroides y demás. Es decir, contiene todos los conjuntos.
- C. Homogéneos: Son conjuntos que tienen elementos con una característica en común, categoría o clasificación, como: Un grupo de personas con pelo negro.
- C. Heterogéneos: Sus elementos son de diferentes categorías, clasificaciones o características, como una ciudad.
- C. Equivalentes: Es cuando dos conjuntos o mas tienen una misma cantidad de elementos.
- C. Iguales: Es cuando dos o mas conjuntos tienen los mismos elementos.
## Formas de representar los conjuntos
### Diagramas de Venn - Euler
Gráficamente los conjuntos se representan  por medio de figuras y sus elementos se ponen dentro de las mismas, pueden haber miles de formas de representarlos, desde figuras geométricas hasta con animales o lo que quieras. Sin embargo, con los diagramas de "Venn - Euler" se representan con círculos, generalmente:
![[Pasted image 20260820230042.png|502]]
Si un conjunto tiene elementos, gráficamente se ponen dentro del área de la figura, pueden ser puntos, la misma figura o lo que sea, tampoco afecta el orden o el lugar donde se pongan, depende de como los quieras organizar:
Séase C mi cuerpo, N lo que ella tiene, co mi corazon, p mis pulmones, c mi cerebro, d mi diafragma:
- $C = \{p, c, d\} \mid  N= \{co\}$
- $ $co \notin C \mid co \in N$  
- Gráficamente se vería así:
![[Pasted image 20260820230922.png|542]]

### Determinación de conjuntos
 Hay dos formas de poder expresar los conjuntos de manera escrita (como se hizo antes) para poder saber que elementos pertenecen a un conjunto y cual es la condición para que pertenezcan:
 1. Por Extensión:  Se **enlista** la cantidad de elementos de un conjunto, metiéndolos dentro de una llave y separándolos por una coma: 
	 - A = \{1, 2, 3...\} Si tiene puntos suspensivos es porque el patrón continua.
	 - B = \{a, b, c, d\}
	 - C = \{casa, perro, gato\}
 2. Por Comprensión: Esta **establece la condición** para que uno o mas elementos sean parte de un conjunto:
	 - De forma escrita: A = {x $\in$ $\mathbb {N}$ $\mid$ x + 1 = y $\land$ y $\geq$ 1} 
	 - Y se lee así: "A es el conjunto de los pertenecientes a los números naturales x tales que x + 1 es un numero y mayor o igual a uno". 

### Lenguaje de los conjuntos
Como ya vimos en los ejemplos previos, los conjuntos tienen su propio lenguaje, que al inicio no se entiende nada y es confuso, pero ya una vez entendiendo todo, sigue siendo lo mismo, no cambia....
De igual forma, el lenguaje que se usa es el lenguaje proposicional:
	- $\not$   = Falso 
	- $\rightarrow$ = Condicional
	- $\lor$ = Disyunción
	- $\land$ = Conjunción
	- $\leftrightarrow$ = Bicondicional

 Lenguaje de los conjuntos:
		  -$\in$ = Es conjunto de
		 - $\notin$ = No es conjunto de 
		 - $\subset$ = Subconjunto de
		 - $\nsubseteq$ =No es subconjunto de
		 - $\subseteq$ = Subconjunto igual a
		 - $\nsubseteq$ = No es subconjunto igual de
		 - $\supset$ = Superconjunto 
		 - $\supseteq$ = Superconjunto igual a 
		 - $\cup$ = Unión
		 - $\cap$ = Intersección
		 - $\setminus$ = Diferencia de conjuntos
		 - $\varnothing$ = Conjunto vacío
		 - = Diferencia. Busca *lo que esta en el conjunto A, pero no el B*: A - B.
		- $A^c$ = Complemento, es todo lo que esta *fuera de A*.  
		- $\Delta$ = Diferencia simétrica, son los elementos que *no tienen en común* los conjuntos.
### Operaciones entre conjuntos
#### subconjunto de
Cuando tenemos un conjunto "A" que forma parte de un conjunto "B" se usa el símbolo $\subset$ para indicar que el elemento A es subconjunto de B: $A \subset B$
Por ejemplo: Séase A todos los números primos: A =  \{2, 3, 5, 7...\} y B todos los números naturales $B = \{x/x \text{ es un numero natural } \mathbb {N}\}$  
![[Pasted image 20260823212339.png|395]]
Viendo esto entonces, podemos decir que 
$A \subset B  \mid B \nsubset A$
Es decir, A es subconjunto de B, pero B no es subconjunto de A, ya que para ser subconjunto de A, tiene que ser un número primo.
##### Propiedades
Si A, B y C son conjuntos: 
1. $\varnothing$ $\subseteq$ A Un conjunto vacío puede ser un subconjunto de A.
2. A $\subseteq$ A A puede ser subconjunto de si mismo.
3. A $\subseteq$ B y B $\subseteq$ C entonces A $\subseteq$ C Si A es subconjunto de B y a su vez B es subconjunto de C, entonces A seria también un subconjunto de C.
Agregando que, dos conjuntos pueden ser iguales siempre y cuando estos sean subconjuntos del otro: A $\subseteq$ B y B $\subseteq$ A, por ejemplo:
A = \{Los órganos de una célula animal\} y B = \{mitocondria, aparato de golgi\}
Entonces:
$$x|$$ 
#### Union
Si vamos a unir dos conjuntos, se usa la letra $\cup$, tal que así:
Sea A y B dos conjuntos
A = {1, 2, 3, 4}
B = {0, 5, 6, 7}
La unión se define así:
$A \cup B = \{x\mid x \in A \lor x\in B\}$
Es decir si los elementos del conjunto de A se unen con los del conjunto B, se suman como tal, agregándolos todos en un solo grupo, tal que así:
![[Pasted image 20260823214248.png]]
$A \cup B = \{0, 1, 2, 3, 4, 5, 6, 7\}$
##### Propiedades
Si tenemos los conjuntos A, B y C: 
A $\cup$ A = A
A $\cup$ $\varnothing$ = A

#### Intersección
Si tenemos dos conjuntos: A = {0, 2, 4, 6} y B = {1, 2, 3, 4}, al momento de intersecarlos, solamente se hará con sus elementos en común, tal que así: $A \cap B = \{x \mid x \in A \land x \in B \}$
La intersección del conjunto A y B seria así:
![[Pasted image 20260823221149.png]]
$A \cap B = \{2, 4\}$
Como tal, se intersecaron los dos elementos en común del conjunto A y B, que son 2 y 4, ya que ambos conjuntos comparten esos dos elementos.

---
# Conjunto de números
	## Números naturales
Son *todos los números positivos* desde el 1 hasta el infinito: 1, 2, 3, 4, 5....100.... 1000.... etc.
Estos se denotan por el símbolo: $\mathbb {N}$ .
No se cuenta el 0, según la definición. 
En otras palabras los números naturales se denotan así: $\mathbb {N}$: {1, $\infty$}
	Aclaración: Si tu buscas la diferencia de dos números naturales, es posible que den un numero negativo.
## Números enteros
Representados con el símbolo $\mathbb {Z}$. Este conjunto incluye todos los *números* *negativos, el cero* y los números *positivos*: $\mathbb{Z}$: {-$\infty$, 0, $\infty$}.
Inclusive tu puedes expresar todo numero entero como producto de dos racionales.
## Números racionales
Denotados con el símbolo $\mathbb {Q}$, son todos los números que s*e pueden representar por medio de una fracción*, números que tienen una expresión con decimales periódicos o decimal cerrado: 4/9 = 0.$\overline{4}$ y 1/2 = 0.5. 
Desde los números racionales ($\mathbb {Q}$) se empiezan a usar los decimales, hasta entonces no.
## NÚMEROS IRRACIONALES
Denotado por el símbolo $\mathbb {I}$, son todos los números con *decimales infinitos sin un patrón* aparente o sin un limite de decimales, ni se pueden representar con fracciones, como: $\pi$, $e$, $\sqrt {2}$....    
	Agregando que toda *raíz prima* será irracional: $\sqrt {3}$, $\sqrt {5}$, $\sqrt {7}$... 
		
## Números reales
Son *todos los conjuntos de números* ya mencionados antes, *exceptuando a los imaginarios*. Incluyendo entonces: $\mathbb {R} = \{\mathbb {N}, \mathbb {Z}, \mathbb {Q}, \mathbb {I}\}$
En conclusión: $\mathbb {N}$ $\subset$ $\mathbb {Z}$ $\subset$ $\mathbb {Q}$ $\subset$ $\mathbb {I}$ $\subset$ $\mathbb {R}$   
## Números imaginarios
También conocidos como números complejos, son aquellos números que se originan a partir de operaciones fregadas de hacer, como una raíz negativa: $\sqrt{-4}$ = $2i$    
Prácticamente nacieron de la necesidad de resolver problemas en las olimpiadas que se hacían en Italia (alrededor del siglo VIII), *Gerolamo Cardano* fue uno de los creadores de los números imaginarios (el cabron se mato para cumplir con su profecía XD).
En otras palabras, son **los números que están mas allá que las soluciones que pueden dar las matemáticas** como tal.


---
# PERIOCIDAD
Esta nos permite saber cuando un numero o varios números se repiten de forma infinita, lo diferenciamos con una linea sobre el numero o los números.
## p. Puros
Son aquellos números donde su periócidad es igual, manteniendo los números: 
	1.222...
	126,333...
	1,3535...
## P. Mixta
Son aquellos decimales que tienen un numero diferente al del periódico:
	8,3444...
	9,5684222



