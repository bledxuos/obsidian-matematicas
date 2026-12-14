# Terminología
- Términos: Son los números o letras que componen a un elemento.
- Elemento: Son el conjunto de dos o mas variables o números de una operación.
- Monomios: Son una operación con un *elemento*: 2x.
	- Binomio: Son operaciones con *dos* elementos: 2x + 3m.
	- Trinomio: Lo mismo que las otras dos, pero tienen son tres elementos: 2x + 3m + 4e.
	- Polinomios: Son operaciones con mas de 4 elementos: 2x + 3m + 4e + 5l + 6k.....
	- Aclaro que se diferencian por sumas y restas.
- Coeficiente: Es el numero que acompaña a la variable.
- Variable: Representados con letras, son términos que pueden cambiar de valor, suelen ser el termino que buscamos despejar.
- Exponente: Es el numero que indica por cuantas veces vamos a multiplicar ese número por si mismo.
![[Pasted image 20260919174436.png|198]]

# Reglas de algebra
## Suma y resta
Solo puedes sumar o restar los elementos que tengan las mismas variables y exponentes.
Dentro de sus propiedades tenemos:
- Propiedad aditiva y sustractiva: La forma en la que se suman los factores NO afecta el resultado: $a+b=c+b$, la condición es que los valores de las variables (a, b, c) son reales y b es diferente de 0.
## Multiplicación Y división
Puedes combinar los elementos a pesar de que tengan diferentes variables o exponentes, en caso de multiplicar, sumas los exponentes y multiplicas los coeficientes. 
Para la división restas los exponentes de la misma variable y divides o simplificas los coeficientes.
## El uno siempre esta ahi
Como dice el titulo, los términos y elementos suelen estar acompañados por el numero 1: $x$ = $1x$ $\mid$ $m + n + c$ = $1m + 1n + 1c$

# El trio
Los llame así ya que literalmente los 3 se complementan entre si, el exponente busca saber el producto de haber multiplicado tantas veces x numero, las raíces buscan revertir el proceso de la potencia y los logaritmos buscan esa potencia, son como los 3 mosqueteros: "Uno para todos y todos para uno".
## exponentes
Los vemos como un numero que esta en la parte superior derecha de un elemento (como en la imagen), los exponentes indican cuantas veces vamos a multiplicar ese elemento por si mismo:
$3^2$ = 3 $\cdot$ 3 = 9
$m^3$ = m $\cdot$ m $\cdot$ m 
### Reglas
1. Si tienes un numero que no tiene exponente, significa que esta elevado a la 1: $m$ = $m^1$ 
   No se suele poner por comodidad o pereza, pero sigue estando ahí.
2. Si tenes una multiplicación con mismas variables, mantienes la variable y sumas sus exponentes:
	   $m^a$ $\cdot$ $m^b$ = $m^{a+b}$ $\rightarrow$ m $\cdot$ $m^2$ = $m^3$  
3. Si estas *dividiendo* los elementos, mantienes la variable y restas sus exponentes: $\frac {m^a}{m^b}$ = $m^{a-b}$
	Aclaro que si el denominador es negativo, al momento de usar la regla, lo multiplicas por el - que acompaña b, ya que el exponente de la variable negativa toma el valor de b dentro de la formula.
4. Paréntesis con potencia: Lo que haces es multiplicar los exponentes que estén *dentro* del paréntesis con el exponente del paréntesis:
   $(x^a)^b$ = $x^{ab}$
	Si tenes una suma o resta dentro del paréntesis, no repartes el exponente, primero resuelves la suma o resta, después con su resultado, siempre y cuando no quede con suma o resta, multiplicas los exponentes.
5. Cuando hay un paréntesis con diferentes términos, lo que se hace es usar la propiedad distributiva y elevas cada numero a esa potencia: $(ab^2)^2=a^2b^4$ 
   Esto aplica para cualquier proceso matemático que se este haciendo dentro del paréntesis, séase suma, resta, multiplicación, división, raíces, logaritmos, etc.
6. Si tienes potencia 0, el producto es 1: $3^0=1$  

## Raíces
Las raíces lo que se encargan de hacer es de encontrar la potencia de un numero: $\sqrt {4}=2$
La raíz cuadrada de cuatro es dos, ya que al multiplicar $2\cdot2$ obtenemos 4, que es precisamente lo que busca la raíz.
### Partes de la raíz
![[Partes de la raíz]]

- Índice: Indica cuantas veces ese numero debe multiplicarse por si mismo para crear el radicando.
- Signo radical: Es el signo de la raíz y señala la operación, si el índice es 2, no se pone, por eso es común ver raíces "sin índice", pero realmente esta, que es 2.
- Radicando: Es el numero que se extrae de la raíz.
- Vinculo: Este agrupa el radicando.
- Resultado: Es la raíz o el resultado que elevado al numero que indique el índice da como resultado el radicando.
### Reglas
- Condiciones:
  1. Si $y > 0$, entonces su raíz (z) es un numero real positivo: $z^x=y$. 
    Por ejemplo: $\sqrt{4}= 2^2=4$
  2. Si $y < 0$ y x es impar, su raíz (z) es un numero real negativo: $z^x=-y$
    Por ejemplo: $\sqrt[3]{-27}=-3$, ya que $(-3)^3=-27$.
  3. Si $y<0$ y x es par, su raíz no es un numero real, es un numero imaginario ($\mathbb{i}$).
    Por ejemplo: $\sqrt{-4}=2\mathbb{i}$.
  4. Si $y=0$ su raíz será 0.
    Por ejemplo: $\sqrt{0}=0$ 
- Mecánicas:
  1. Si tenemos una multiplicación dentro del radicando, entonces podemos separarle o juntarle: $\sqrt[x]{ya}=\sqrt[x]{y}\cdot\sqrt[x]{a}$
    Como condición, si o si debe ser una multiplicación y ambos índices deben ser iguales.
  2. Si se tiene una división y las raíces tienen el mismo índice, se pueden juntar o separar: $\sqrt[x]{\frac{y}{a}}= \frac{\sqrt[x]{y}}{\sqrt[x]{a}}$ 
  3. Si tienes una raíz dentro de otra raíz, multiplicas sus índices: $\sqrt[x]{\sqrt[b]{y}}=\sqrt[xb]{y}$ 
    Sin embargo, si por ejemplo tienes $\sqrt[x]{a\sqrt[b]{y}}$, NO multiplicas sus índices y radicandos, lo que haces es separar las raíces usando la propiedad de la multiplicación y ahí si, usas esta propiedad: $\sqrt[x]{a\sqrt[b]{y}}= \sqrt[x]{a}\cdot \sqrt[x]{\sqrt[x]{y}} \leftrightarrow \sqrt[xb]{y}$.
  4. Propiedades de los índices:
     1. Si tienes la raíz encerrada en un paréntesis, simplificas los índices (siempre que se pueda): $(\sqrt[x]{y})^x$, en caso de que no, multiplicas los radicandos de la raíz.
     2. La potencia del radicando se puede simplificar con el índice si $y >0$: $\sqrt[x]{y^x}=y$
        Pero si $y<0$ y x es impar, se mantendrá su signo: $\sqrt[x]{-y^x} =-y$
        Pero si $y<0$ y x es par, la raíz tendrá valor absoluto: $\sqrt[x]{-y^x}=|-y|=y$
    * El proceso de simplificar los índices nace ya que los índices pueden ser representados también como una división, permitiendo aplicar sus propiedades: $\sqrt[x]{y^b}= y^{\frac{b}{x}}$, por eso la propiedades 1 a 2 de las propiedades de los índices se simplifican.
    * Por ultimo, es posible ver aberraciones donde en el índice hayan operaciones como sumas, restas, potencias, etc. Puede pasar, en caso de, la resuelves primero y después resuelves la raíz: $\sqrt[x\pm b]{y}$ o $\sqrt[xb]{y}$ o $\sqrt[x^b]{y}$ o $\sqrt[\frac{x}{b}]{y}$ o $\sqrt[x^b]{y}$ o $\sqrt[\log{x}]{y}$, etc.     
5. Si sumas o restas las raíces, lo que haces es sumar o restar sus raíces, siempre y cuando tengan el mismo índice y radicando: $s\sqrt[x]{y}\pm i\sqrt[x]{y} = (s\pm i)\sqrt[x]{y}$ 
   Ejemplo de resta: $3\sqrt[x]{y} - 4\sqrt[x]{y} = 3-4\sqrt[x]{y} = \sqrt[x]{y}$
   Ejemplo de suma: $4\sqrt[x]{y} + 5\sqrt[x]{y} = 4+5\sqrt[x]{y}=9\sqrt[x]{y}$ 
## Logaritmos
Estos nos permiten encontrar la potencia de un termino cuando tenemos la base y el resultado de dicha potencia, permiten bajar las potencias y mas:
$\log_z{y}=x$ $\leftrightarrow$ $z^x=y$  
Es como la raíz, pero ahora buscamos al índice, donde:
- z: es la base del logaritmo.
- y: es el resultado de haber elevado x veces a y. También se conoce como argumento.
- x: es la potencia que buscamos.
Por ejemplo: $\log_3{9}=2$, el resultado es 2 ya que si elevamos 3 al cuadrado, obtendremos 9.
Al momento de leer los log, los leemos de la siguiente manera: "logaritmo en base z de y es igual a x" o "logaritmo de y"
### Condiciones
- z > 0 
- z no puede ser 1
### Propiedades
1. $\log_z{1}=0$ Sucede que al tener como resultado de la potencia 1, ps la base fue elevada a 0.
2. $\log_z{z}=1$ Es así ya que estas elevando la base a 1.
3. $\log_z{(y\cdot v)} = \log_z{y}+\log_z{v}$  Para usar esta propiedad, si o si deben tener la misma base, no se puede separa el logaritmo si su interior tiene una suma o resta: $\log_z{(y\pm v)}$ 
4. $\log_z{\frac {y}{v}} = \log_z{y} - \log_z{v}$ 
5. $\log_z{y^b}= b\log_z{y}$
6. $\log_z{y} = \frac{\log_b{y}}{\log_b{z}}$ Esta propiedad se conoce como cambio de base, donde la base pasa a tener logaritmo de b y es el denominador, mientras que y tiene su logaritmo en base b y es divisor.
7. $\log_{10}{y} = \log{y}$ Es muy común ver logaritmos "sin base", sin embargo si esta y es 10, pero al igual que con el 1 en las potencias y 2 en raíces, no se pone ya que se sobre entiende que es en base 10 y al leerlo, no se menciona (o si quieres si). 
---
# Ecuaciones
Este es el momento donde nuestras vidas dejaron de ser felices y pasaron a ser pupirinices, con la llegada de las variables a las ecuaciones aritméticas que íbamos manejando. Pasamos de tener una igualdad matemáticas entre dos expresiones (a=b ; 2+2=4) a tener ahora incógnitas o variables dentro de las expresiones, las cuales pueden tomar cualquier valor (Conjunto solución) y se representan por medio de las letras, usualmente son: x, y, z.
- Ejemplo: $3x=6$.

Dentro de los valores que pueden tomar las variables se conocen como **conjunto solución (C.S)**, es usual verlos cuando hay mas de 2 soluciones para una ecuación y se representan de la siguiente forma: $x=\{a,b,c,d...\}$.
- Ejemplo: $|2x+4|=1$ 
  - Su C.S es $x=\{\frac{-5}{2},\frac{-3}{2}\}$
## Ecuaciones lineales
Son lineales ya que todos sus términos están elevados a 1:
$a+bx-c = d$
Al momento de despejar la variable deseada, en este caso será x:
1. Restamos a ambos lados a y sumamos a ambos lados c, con el fin de poder quitarlos del lado de la ecuación donde esta la variable a despejar (x): $a-a+bx-c+c=d+c-a \rightarrow bx=d+c-a$ 
2. Dividimos a ambos lados de la ecuación b: $\frac {bx}{b} = \frac{d+c-a}{b} \rightarrow x=\frac{d+c-a}{b}$ 
3. El despeje de x es. $x=\frac{d+c-a}{b}$ 
Lo que se hizo dentro del despeje es pasar de un lado a otro las variables con su reciproco opuesto, que también se conoce como: "paso b al otro lado de la ecuación a dividir", "paso "a" al otro lado de la ecuación restando", etc.
Literalmente es el mismo proceso pero resumido.
- Ejemplo: 4x-1+5 = 6
  - Respuesta: 0.5
    - Proceso:
      1. 4x-1+5 = 6 $\rightarrow$ 4x+4 = 6
      2. 4x = 6 - 4 $\rightarrow$ 4x = 2
      3. x = $\frac {2}{4}$ = $\frac {1}{2}$ = 0.5

Aunque no es necesario, se recomienda comprobar el resultado con la igualdad para rectificar que sea correcta la respuesta:
- 4(0.5) -1+5 = 6
- 2-1+5 = 6
- 6 = 6
## Ecuación cuadrática
Es lo mismo que la lineal, pero tiene al menos una variable elevada al cuadrado:
$ax^2+bx+c =0$
Bajo la misma ecuación se obtiene la formula cuadrática despejando x:
+ Se pasa C a restar al otro lado: $ax^2+bx =-c$
+ Se divide a en la ecuación: $x^2+\frac{b}{a}x=\frac{-c}{a}$ 
+ Se completa el cuadrado sumando $(\frac{b}{a})^2$: $x^2+\frac{b}{a}x+(\frac{b}{a})^2=\frac{-c}{a}+(\frac{b}{a})^2$.
+ Ahora se factoriza la ecuación:  $(x+\frac{b}{a})^2=\frac{b^2-4ac}{4a^2}$ 
+ Se usa raíz para quitar la potencia de x: $x+\frac{b}{a}=±\frac{\sqrt{b^2-4ac}}{2a}$ 
+ Por ultimo, se despeja x: $x=\frac{-b±\sqrt{b^2-4ac}}{2a}$  
De ahí nace la mítica formula cuadrática, la cual tiene el discriminante ($\sqrt{b^2-4ac}$) nos permite saber la cantidad de soluciones que tiene la ecuación:
1. Si el discriminante es mayor a 0 (x>0), hay 2 soluciones distintas.
2. Si el discriminante es 0, tiene una solución posible.
3. Si el discriminante es menor a 0 (x<0), no tiene soluciones reales.





