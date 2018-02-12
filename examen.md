Recursividad serie Fibonacci
Java 

package seriefibonacci;
import java.util.Scanner;
public class SerieFibonacci {
 public static void main(String[] args) {
         Scanner sc = new Scanner(System.in);
        int numero,fibo1,fibo2,i;
        do{
            System.out.print("Introduce numero mayor que 1: ");
            numero = sc.nextInt();
        }while(numero<=1);
        System.out.println("Los " + numero + " primeros términos de la serie de Fibonacci son:"); 

        fibo1=1;
        fibo2=1; 
     System.out.print(fibo1 + " ");
        for(i=2;i<=numero;i++){
             System.out.print(fibo2 + " ");
             fibo2 = fibo1 + fibo2;
             fibo1 = fibo2 - fibo1;
        }
        System.out.println();
    }
}
![java](https://github.com/CharlieHernandez/EXAMEN-2/blob/master/F2.png)

Python

fibonacci=[]

x=0

y=1

num = int(input("Numero de elementos:"))

for n in range(num):

    fibonacci.append(x+y)

    aux = x + y

    x = y

    y = aux

print(fibonacci)

![python](https://github.com/CharlieHernandez/EXAMEN-2/blob/master/F.png)
2.- factorial 
Java

package factorial;
import java.util.InputMismatchException;
import java.util.Scanner;
public class factorial{
 public static void main(String[] args) {
       Scanner entrada=new Scanner(System.in);
               System.out.print("Indica el numero a calcular su factorial ");
                   int valorCalcular=0;
                         while(valorCalcular<1) {
			try {
			valorCalcular=entrada.nextInt();
                                                    if(valorCalcular<1)
				System.out.println("El valor tiene que ser superior a 0");
			}catch(InputMismatchException e) {
				
				System.out.println("El valor tiene que ser numerico...");
				entrada.nextLine();
			}
		}
 
		long factorial=1L;
		for(int i=valorCalcular;i>0;i--) {
			factorial=factorial*i;
		}
 
		System.out.println("El factorial de " + valorCalcular + " es " + factorial);
	}
 
}
![java](https://github.com/CharlieHernandez/EXAMEN-2/blob/master/5.png)
Python

def factorial(x,n):

 if(n>0):

  x=factorial(x,n-1)

  x=x*n

 else:

  x=1

 return x

n=int(input("ingresa un numero  \n"))

x=1

x=factorial(x,n)

print (x)
![python](https://github.com/CharlieHernandez/EXAMEN-2/blob/master/6.png)
ARREGLOS UNIDIMENSIONALES
Un arreglo unidimensional es un tipo de datos estructurado que está formado por una colección finita y ordenada de datos del mismo tipo. Es la estructura natural para modelar listas de elementos iguales. Los datos que se guarden en los arreglos todos deben ser del mismo tipo. El tipo de acceso a los arreglos unidimensionales es el acceso directo, es decir, podemos acceder a cualquier elemento del arreglo sin tener que consultar a elementos anteriores o posteriores, esto mediante el uso de un índice para cada elemento del arreglo que nos da su posición relativa. Para implementar arreglos unidimensionales se debe reservar espacio en memoria. Los arreglos nos permiten hacer un conjunto de operaciones para manipular los datos guardados en ellos, estas operaciones son: ordenar, buscar, insertar, eliminar, modificar entre otras.

REPRESENTACIÓN EN MEMORIA: Los arreglos guardan en memoria la cantidad de espacios que se le indican en la declaración.

RECURSIVIDAD_ARREGLOS_UNIDIMENSIONALES CON PYTHON
![](https://github.com/CharlieHernandez/EXAMEN-2/blob/master/1.png)
RECURSIVIDAD_ARREGLOS_UNIDIMENSIONALES CON JAVA
![](https://github.com/CharlieHernandez/EXAMEN-2/blob/master/2.png)
ARREGLOS MULTIDIMENSIONALES
Los Arreglos multidimensionales no están limitados a dos índices (dos dimensiones). Pueden contener tantos índices como sea necesario, aunque es raro tener que representar más de 3 dimensiones. Solo considere la cantidad de memoria que un arreglo con muchos índices puede requerir.

Por ejemplo: char century [100][365][24][60][60];

Assigna un char para cada segundo contenido en un siglo, que es más de 3 mil millones de chars! Esto consumiría cerca de 3000 megabytes de memoria RAM si pudiéramos declararlo.

Los arreglos multidimensionales no son más que una abstracción, ya que podemos obtener los mismos resultados con un simple arreglo poniendo un factor entre sus indices: int matriz [3][5]; es equivalente a int vector [15]; (3 * 5 = 15)

RECURSIVIDAD_ARREGLOS_MULTIDIMENSIONALES CON PYTHON
![](https://github.com/CharlieHernandez/EXAMEN-2/blob/master/3.png)
RECURSIVIDAD_ARREGLOS_MULTIDIMENSIONALES CON JAVA
![](https://github.com/CharlieHernandez/EXAMEN-2/blob/master/4.png)

