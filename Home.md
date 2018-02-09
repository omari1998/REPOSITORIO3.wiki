TEMA 1 RECURSIVIDAD Fibonacci

1)FIBONACCI JAVA

La recursividad es una técnica potente de programación que puede utilizarse en lugar de la iteración para resolver determinados tipos de problemas.
Por ejemplo, para escribir un método que calcule el factorial de un número entero no negativo, podemos hacerlo a partir de la definición de factorial:
Si n = 0 entonces
0! = 1
si n>0 entonces
n! = n * (n–1) * (n–2) * ... * 3 * 2 * 1 
          ![RECURSIVA](https://i.warosu.org/data/sci/img/0070/49/1423098348367.png)

Un método es recursivo cuando entre sus instrucciones se encuentra una llamada a sí mismo.
La solución iterativa es fácil de entender. Utiliza una variable para acumular los productos y obtener la solución. En la solución recursiva se realizan llamadas al propio método con valores de n cada vez más pequeños para resolver el problema.
Cada vez que se produce una nueva llamada al método se crean en memoria de nuevo las variables y comienza la ejecución del nuevo método.
Para entender el funcionamiento de la recursividad, podemos pensar que cada llamada supone hacerlo a un método diferente, copia del original, que se ejecuta y devuelve el resultado a quien lo llamó.

public double factorial(int n){
double fact=1;
int i;
if (n==0)
fact=1;
else
for(i=1;i<=n;i++)
fact=fact*i;
return fact;
}

![EJEMPLO](https://lh5.googleusercontent.com/4Cn7pIr00Nckjq9S0boNEXwrEHya2qTUpyHnyw0r2bjVoyOvdDlGeisuotK-dx_h4qKydWrVdxXnulGDn1d0DdzQEmssK2LxUenMa-ZHfSwWFoXkQVKEsgk7DU3P0uDlxmEHsWG9)

2)FIBONACCI PYTHON

El número de términos que deseaba calcular para obtener la sucesión de Fibonacci. Ahora ya no sabemos cual va a ser el último valor en la sucesión, por ejemplo para 30 términos.

a, b = 0,1
for i in range(30):
    print(a, end=' ')
    a, b = b, a + b





