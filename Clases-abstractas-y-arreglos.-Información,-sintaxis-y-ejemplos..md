## **Clases abstractas:**

Una clase abstracta es una clase que no puede ser instanciada directamente y se utiliza como una base para otras clases, lo cual permite definir métodos y propiedades que deben ser implementados por las clases derivadas. En otras palabras, las clases abstractas son no instanciables ya que no se pueden crear como un objeto, su propósito es servir como una plantilla para otras clases que heredan de ella. Contienen métodos abstractos, que son declaraciones de métodos sin implementación, obligando a las clases derivadas a proporcionar su propia implementación. Además, pueden contener métodos concretos (métodos con implementación), propiedades y campos.

### Sintaxis de una clase abstracta y un ejemplo de cómo se emplean las clases abstractas:

La declaración de una clase abstracta se realiza utilizando la palabra clave abstract

Ejemplo: 

     public abstract class Animal

     {
    
         public abstract void HacerSonido(); // Método abstracto

         public void EstaDurmiendo() // Método concreto

         {

            Console.WriteLine("El animal está durmiendo");

         }

     }

     public class Perro : Animal

     {

        public override void HacerSonido()

        {

           Console.WriteLine("El perro ladra.");

        }

     }

     public class Gato : Animal

     {

        public override void HacerSonido()

        {

           Console.WriteLine("El gato maúlla.");

        }

     }


        Animal miPerro = new Perro();
        miPerro.HacerSonido(); // Salida: El perro ladra.
        miPerro.Dormir();      // Salida: El animal está durmiendo.

        Animal miGato = new Gato();
        miGato.HacerSonido();  // Salida: El gato maúlla.
        miGato.Dormir();       // Salida: El animal está durmiendo.

En este ejemplo se muestra que existe la clase abstracta Animal, y después hay dos clases, Perro y Gato, que heredan de Animal y tienen su propia implementación del método HacerSonido. En otras palabras, en este ejemplo se utilizaron referencias de tipo Animal para crear instancias de Perro y Gato. Esto permite que el código sea más flexible y escalable, ya que podemos agregar más tipos de animales en el futuro sin cambiar la lógica existente.


****
## Arreglos C#
Un arreglo en C# es una colección de elementos del mismo tipo almacenados en posiciones contiguas de memoria. Tienen un tamaño fijo una vez creado, los indices comienzan en 0 y se accede a los elementos mediante su índice.

Ejemplo en C#

    using System;

    class Program
    {
      static void Main()
      {
        try
        {
            // Declaración e inicialización de un arreglo de enteros con tamaño fijo
            int[] numeros = new int[5];

            Console.WriteLine("Ingrese 5 números enteros:");

            // Llenar el arreglo con validación de entrada
            for (int i = 0; i < numeros.Length; i++)
            {
                Console.Write($"Número {i + 1}: ");
                string entrada = Console.ReadLine();

                if (!int.TryParse(entrada, out numeros[i]))
                {
                    Console.WriteLine("Entrada inválida. Intente de nuevo.");
                    i--; // Repetir la posición actual
                }
            }

            // Mostrar los elementos del arreglo
            Console.WriteLine("\nElementos ingresados:");
            for (int i = 0; i < numeros.Length; i++)
            {
                Console.WriteLine($"Índice {i} → {numeros[i]}");
            }

            // Ejemplo: Calcular la suma de los elementos
            int suma = 0;
            foreach (int num in numeros)
            {
                suma += num;
            }
            Console.WriteLine($"\nSuma total: {suma}");
        }
        catch (Exception ex)
        {
            Console.WriteLine($"Ocurrió un error: {ex.Message}");
        }
      }
    }

Ejemplo de otras maneras de inicializar un arreglo en C#:   

     // Inicialización directa
     string[] nombres = { "Juan", "Luis", "Jose" };

     // Inicialización con tamaño y valores
     double[] precios = new double[3] { 10.5, 20.15, 30.0 };