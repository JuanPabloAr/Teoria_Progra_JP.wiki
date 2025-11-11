## **Clases abstractas:**

Una clase abstracta es una clase que no puede ser instanciada directamente y se utiliza como una base para otras clases, lo cual permite definir métodos y propiedades que deben ser implementados por las clases derivadas. En otras palabras, las clases abstractas son no instanciables ya que no se pueden crear como un objeto, su propósito es servir como una plantilla para otras clases que heredan de ella. Contienen métodos abstractos, que son declaraciones de métodos sin implementación, obligando a las clases derivadas a proporcionar su propia implementación. Además, pueden contener métodos concretos (métodos con implementación), propiedades y campos.

### Sintaxix de una clase abstracta y un ejemplo de como se emplean las clases abstractas:

La declaración de una clase abstracta se realiza utilizando la palabra clave abstract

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


****
## Arreglos C#

