Lo que hace es transformar todas los dígitos a positivos o desprecia su signo y los deja positivos:
$|w| = a$  v  $|w| = -a$.
Si tomamos como ejemplo a: $\left|3+4x\right| = 4$ vamos a terminar con dos resultados:
1. Caso 1 (a):
	- $\left|3+4x\right| = 4$
	- $3+4x = 4$
	- $4x = 4-3$
	- $x = \frac {1}{4}$

2. Caso 2 (-a):
	- $\left|3+4x\right| = -4$
	- $4x = -4-3$
	- $4x = -7$
	- $x = \frac {-7}{4}$

Como tal, vemos que tenemos un conjunto de soluciones, donde x puede ser igual a $\frac {1}{4}$ o $\frac {-7}{4}$.

# Propiedades
## Valores de a
Según el valor que tengas de a, tendrás 3 posibles casos como solución:
- Si a es **positivo**  ($a>0$), tiene dos soluciones ($|w| = a$  v  $|w| = -a$).
- Si es **cero** ($a=0$), tiene una solución.
- Si es **negativo**: ($a<0$), no tiene solución.

### Ecuación igualada a = 0
Si tu llegas a tener un caso donde a es igual a 0, lo único que tienes que hacer es mover los dígitos de un lado a otro, así después podrás aplicar la formula inicial ($|w| = a$  v  $|w| = -a$) y resolver adecuadamente:
$\left|3+6x\right|-9 = 0$
Como recomendación, has el ejercicio tu mismo y después comparas la respuesta:
- Respuesta: $x= \{1;-2\}$
1. Caso (a):
   - $\left|3+6x\right|-9 = 0$
   - $3+6x = 9$
   - $6x = 9-3$
   - $6x = 6$
   - $x = \frac {6}{6}$
   - $x = 1$
2. Caso (-a)
   - $\left|3+6x\right|-9 = 0$
   - $3+6x = -9$
   - $6x= -9-3$
   - $6x= -12$
   - $x= \frac{-12}{6}$
   - $x= -2$
### Valor absoluto en ambos lados de la ecuación
En el caso de que en una ecuación tengas un valor absoluto en cada lado, lo que tienes que hacer es pasarlos a dividir a un lado para igualar a 0 y empezar los despejes de la variable para encontrar sus valores.
En ciertos casos, también es necesario encontrar la restricción de la variable siempre y cuando la variable este en el denominador,  con el fin de asegurarse de que los valores de la variable sean correctos:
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
    - Caso (a):
      - $\left|\frac{6x-4}{12-3x }\right| =1$ 
      - $6x-4 =1(12-3x)$
      - $6x-4 =12-3x$
      - $6x+3x =12+4$
      - $9x=16$
      - $x=\frac {16}{9}$
    - Caso (-a):
      - $\left|\frac{6x-4}{12-3x }\right| =-1$ 
      - $6x-4 =-1(12-3x)$
      - $6x-4 =-12+3x$
      - $6x-3x =-12+4$
      - $3x=-8$
      - $x=\frac {-8}{3}$
  - Como vemos, el conjunto solución de x para este ejercicio es: $x=\{\frac {16}{9};\frac {-8}{3}\}$, donde ambas soluciones cumplen la restricción $x \neq 4$.
### |A| = |B|
Esta es una forma mas rápida de resolver los ejercicios cuando se tienen valores absolutos en ambos lados de la igualdad y no se quiere hacer divisiones, consiste en quitar los valores absolutos y después despejar la variable: $10-\left|x+7\right| = 5+\left|3-5x \right|$
