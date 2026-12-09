Lo que hace es transformar todas los dígitos a positivos o desprecia su signo y los deja positivos:
$|A| = B$  v  $|A| = -B$.
Si tomamos como ejemplo a: $\left|3+4x\right| = 4$ vamos a terminar con dos resultados:
1. Caso 1 (B):
	- $\left|3+4x\right| = 4$
	- $3+4x = 4$
	- $4x = 4-3$
	- $x = \frac {1}{4}$

2. Caso 2 (-B):
	- $\left|3+4x\right| = -4$
	- $4x = -4-3$
	- $4x = -7$
	- $x = \frac {-7}{4}$

Como tal, vemos que tenemos un conjunto de soluciones, donde x puede ser igual a $\frac {1}{4}$ o $\frac {-7}{4}$.

# Propiedades
## Valores de B
Según el valor que tengas de B, tendrás 3 posibles casos como solución:
- Si  es **positivo**  ($B>0$), tiene dos soluciones ($|A| = B$  v  $|A| = -B$).
- Si es**cero** ($B=0$), tiene una solución.
- Si es **negativo**: ($B<0$), no tiene solución.

### Ecuación igualada a = 0
Si tu llegas a tener un caso donde "B" es igual a 0, lo único que tienes que hacer es mover los dígitos de un lado a otro, así después podrás aplicar la formula inicial ($|A| = B$  v  $|A| = -B$) y resolver adecuadamente:
$\left|3+6x\right|-9 = 0$
Como recomendación, has el ejercicio tu mismo y después comparas la respuesta:
- Respuesta: $x= \{1;-2\}$
1. Caso (B):
   - $\left|3+6x\right|-9 = 0$
   - $3+6x = 9$
   - $6x = 9-3$
   - $6x = 6$
   - $x = \frac {6}{6}$
   - $x = 1$
1. Caso (-B)
   - $\left|3+6x\right|-9 = 0$
   - $3+6x = -9$
   - $6x= -9-3$
   - $6x= -12$
   - $x= \frac{-12}{6}$
   - $x= -2$
### División de valores absolutos
En el caso de que en una ecuación tengas un valor absoluto en cada lado, lo que tienes que hacer es pasarlos a dividir a un lado para igualar a 1, ya que al hacerlo, puedes aplicar la misma propiedad que en las potencias, raíces y log que es encerrar los componentes de la división en el valor absoluto, para así empezar los despejes de la variable para encontrar sus valores.
Su formula es:
$\left|\frac{x}{y}\right|= |x|/|y|$
En ciertos casos, también es necesario encontrar la restricción de la variable **siempre y cuando la variable este en el denominador**,  con el fin de asegurarse de que los valores de la variable sean correctos:
- Ejemplo: $\left|6x-4\right| =\left|12-3x \right|$
  1. Con restricción:
    - $\left|\frac{6x-4}{12-3x }\right| =\frac {\left|12-3x \right|}{\left|12-3x \right|}$
    - $\left|\frac{6x-4}{12-3x }\right| =1$ 
    - Se busca el valor de la restricción despejando solamente el valor de x en el denominador:
      - $12-3x=0$
      - $-3x=-12$
      - $x=\frac {-12}{-3}$
      - $x=4$
      - x al tener el valor de la restricción sabremos si los resultados finales del valor absoluto son correctos o no.
    - Caso (B):
      - $\left|\frac{6x-4}{12-3x }\right| =1$ 
      - $6x-4 =1(12-3x)$
      - $6x-4 =12-3x$
      - $6x+3x =12+4$
      - $9x=16$
      - $x=\frac {16}{9}$
    - Caso (-B):
      - $\left|\frac{6x-4}{12-3x }\right| =-1$ 
      - $6x-4 =-1(12-3x)$
      - $6x-4 =-12+3x$
      - $6x-3x =-12+4$
      - $3x=-8$
      - $x=\frac {-8}{3}$
  - Como vemos, el conjunto solución de x para este ejercicio es: $x=\{\frac {16}{9};\frac {-8}{3}\}$, donde ambas soluciones cumplen la restricción $x \neq 4$.
### Suma y multiplicación
Para ambos casos es casi lo mismo, sin embargo, para lo que es suma, hay una desigualdad que también se conoce como desigualdad triangular:, puesto que la suma de sus dígitos es menor o igual a su suma por separado:
$\left|x+y\right| ≤ |x|+|y|$
1. Ejemplo: $\left|4+2\right| ≤ |4|+|2|$
   -  $\left|6\right| ≤ 6$
   - $6 ≤ 6$
2. Ejemplo: $\left|3x+5\right| ≤ |3x|+|5|$
   -  Primero hay que conocer los valores de cada intervalo al despejar:
     - 3x = 0 se despeja la x, quedándonos con que: x = 0. A lo cual, si x es mayor o igual a 0, no cambia de signo, si es menor de 0, x es negativo.
     - 3x+5 al despejar la variable nos da como resultado $\frac{-5}{3}$. Y si 3x+5 es mayor a este valor o igual, es positivo o cero, siempre y cuando sea 3x+5=0. Si si su valor es o menor a $\frac{-5}{3}$ será negativo.
   - Como ya se tiene el intervalo de la ecuación $\frac {-5}{3}$ y 0, lo que toca hacer es ver cual es el numero dentro de la recta real que satisface la ecuación, haciendo que tengamos 3 casos: 
     1. $(-\infty, -\tfrac{5}{3})$ Se tienen en cuenta los números inferiores a $\frac {-5}{3}$.
     2. $[-\tfrac{5}{3}, 0)$ Son los números que están en el intervalo encontrado.
     3. $[0, +\infty)$ Se tienen en cuenta los números mayores a 0.
   -  Ahora se revisan los intervalos en cada factor para ver cual cumple:
	1. $[0,+\infty)$ Como x es mayor a 0, 3x+5 $\ge 0$  y $3x \ge 0$.
	   - Posteriormente quitamos los valores de cada factor sin cambiar su signo (ya que son mayores o iguales a 0): $\left|3x+5\right|$, |3x|y |5| $\rightarrow$ 3x+5, 3x y 5
	   - Luego se resuelve la desigualdad, restando 3x+5 a cada lado de la ecuación: 
	     - $3x+5 -3x-5 ≤ 3x+5-3x-5 = 0≤0$
	     Viendo que el intervalo cumple al no estar por debajo de 0, confirmamos que todos los reales positivos satisfacen la ecuación.
	2.  $[-\tfrac{5}{3}, 0)$ Ahora 3x < 0 pero 3x+5 $\ge$ 0 se mantiene igual.
	   - Como 3x < 0 su valor es negativo, a lo cual, cuando se quite su valor absoluto será -, los demás siguen iguales: $\left|3x+5\right|$, |3x|y |5| $\rightarrow$ 3x+5, -3x y 5
	   - Ahora se resuelve normal, teniendo que sumar 3x y restar 5 a ambos lados de la ecuación:
	     $3x+5+3x-5 ≤ +3x+5-3x-5 \rightarrow 6x≤0$
	   - Despejamos la variable dividiendo 6 en cada lado, lo que nos deja con: $x≤0$, que como vemos, sigue estando dentro del intervalo y no lo sobrepasa.	
	1. $(-\infty, -\tfrac{5}{3})$ Con este 3x y 3x+5 son negativos, puesto que son inferiores a 0: 3x < 0 y 3x+5 < 0.
	   -  Procedemos a quitarles sus valores absolutos y a cambiarles el signo: $\left|3x+5\right|$ y |3x|$\rightarrow$ -3x-5, -3x. |5| $\rightarrow$ 5.
	   - Luego operamos normal, sumando 3x a cada lado de la ecuación: $-3x-5+3x ≤ 3x+5-3x \rightarrow -5≤5$ 
	   - Este intervalo es verdadero ya que no depende del valor de x.
	4. Como ya se comprobó los 3 posibles intervalos, simplemente se unen:
	   $(-\infty, -\tfrac{5}{3}) \cup [-\tfrac{5}{3}, 0) \cup [0, +\infty) = \mathbb{R}$ o lo que seria $x=\{-\infty,+\infty\}$ 
   - Respuesta, todos los reales:  $x=\{-\infty,+\infty\}$

Con la multiplicación es casi lo mismo, pero sin desigualdades:
$\left|x\cdot y\right|=|x|\cdot|y|$ 
Donde también, el producto es igual en ambas partes, estando dentro del valor absoluto o separados:
- Ejemplo: $\left|4\cdot 3\right|=|4|\cdot|3|$
  Respuesta: 12 = 12
  - Solución:
    - Se liberan los valores absolutos y se multiplican:
      $\left|4\cdot 3\right|$ y $|4|\cdot|3|$ $\rightarrow$ $4\cdot3 = 4\cdot3$ = 12=12. 

### |A| = |B|
Cuando se tiene la situación donde:
 - $|A| = |B| \Leftrightarrow A = B$ o $A = -B$ 
La ecuación tiene **valores absolutos en ambos lados de la igualdad**, permite quitar los valores absolutos y después despejar la variable, si el valor absoluto es similar al ejemplo 2 "Ecuación igual a = 0" no se puede usar la propiedad.
Ejemplo: $\left|x+7\right| =\left|3-5x \right|$ 
1. Caso (B):
   - $x+7 =3-5x$
   - $x+5x =3-7$
   - $6x =-4$
   - $x =\frac{-4}{6}$
   - $x=\frac{-2}{3}$
2. Caso (-B): 
   - $x+7 = -(3-5x)$
   - $x+7 = -3+5x$
   - $x-5x = -3-7$
   - $-4x = -10$
   - $x=\frac{10}{4}$
   - $x=\frac{5}{2}$
El conjunto solución de x es $x=\{\frac{-2}{3};\frac{5}{2}\}$.

# Función (f|x|)
Como el valor final de f siempre será positivo a pesar del valor de x, la función toma esa esa forma triangular.
![[Pasted image 20261208204611.png]]

Su formula es:
$y=|x|$ 
---
En conclusión, sus propiedades son similares con las potencias, raíces, logaritmos y raíces en lo que respecta a la suma, división y multiplicación.
Con el valor absoluto tendremos el valor positivo de dicho digito a pesar de que sea negativo, ya que su función es tomar el digito nada mas en su "forma base" o positiva.