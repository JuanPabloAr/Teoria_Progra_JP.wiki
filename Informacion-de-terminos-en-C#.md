## Algunos términos muy usados durante la programación en C#

* Propiedades: Elemento o característica de un objeto que define su estado o comportamiento, permitiendo el acceso y modificación controlada a través de métodos especiales llamados getters y setters (get y set). En C# visual studio pueden que se vean de color blanco.
* Atributos: Permiten describir y clasificar objetos al igual que permite personalizar su comportamiento. Podrían también definirse los atributos como etiquetas que se les colocan a algo para describir algo. En C# pueden que se vean de un color tipo verde y al pasarles el mouse encima puede que el visual studio muestre que sea un atributo, ejemplo, si un atributo se llama FromBody, al pasarle el cursor encima puede que aparezca un cuadro en el que se muestre el atributo con el nombre FromBodyAttribute.
* Parámetros: Suelen estar dentro de los paréntesis en un método o función. Básicamente son variables que se definen dentro de una función para recibir valores externos cuando esta es invocada. En C# visual studio pueden que se vean de color azul celeste.

****
## Estructura de una función en C#

La estructura de una función en C# puede definirse de esta manera y orden: Modificador de acceso, tipo de dato, nombre de la función y parámetros. Esta es la manera más común en la que se estructura una funcion en C#. **Ejemplo:** 

modificador de acceso | tipo de dato (o tipo de retorno) | nombre de la función | (parámetros)

{

// Código de la función

return valor; // Opcional

}

****
## Diferencias entre IEnumerable, List y IQueryable

IEnumerable: Es una interfaz que define una manera estándar en la que se pueden iterar una colección de objetos. Es usada para definir una colección que puede ser enumerada y para traer datos tambien.

List: Es una colección que representa una lista de objetos que pueden ser accedidos por index. Es una derivada de IEnumerable y puede tener mas funciones.

IQueryable: Es una interfaz que es usada para consultar datos de alguna fuente de datos. No es una colección de entidades si no que se enfoca en definir como se obtiene la colección. Es básicamente solo una consulta que define como se van a traer los datos pero la consulta misma no es ejecutad y no trae los datos hasta que sea ejecutada y enumerada (puede ser enumerada con IEnumerable).

****
## Que hace FromBody, FromQuery, FromRoute, FromHeader, ok

FromBody: Atributo que indica que un parámetro o propiedad debe usar el cuerpo (body) de un request.

FromQuery: Atributo en el que en un método de acción se les da un valor a parámetros o propiedades según el query proporcionado en un request.

FromRoute: Atributo en el que en un método de acción se les da un valor a parámetros o propiedades según el route data en el URL.

FromHeader: Atributo que indica que un parámetro o propiedad debe usar el encabezado (header) de un request.

Ok: Es un metodo utilizado en ASP.NET para devolver repuestas exitosas en las acciones de controladores de API. Tambien representa una respuesta HTTP de estado 200 que indica que la operación fue exitosa.
****
## Partes de un httpRequest

HttP(Esquema),Dominio(hostname),puerto,ruta(pathname),query(search),hash(fragment)
****
## Datos extras

Ejemplo de lo que significa el uso de puntos . en C# visual studio.
                
var customers = _repository.Customer.GetAllCustomers();  // Aqui lo que se esta haciendo es en la variable customers se guarda lo que obtiene el metodo GetAllCustomers() que esta dentro de la propiedad Customer la cual esta dentro de _repository. Basicamente en esta linea "_repository.Customer.GetAllCustomers();" los puntos indican que lo que esta a la derecha del punto esta adentro de lo que esta en la izquierda del punto, en este caso GetAllCustomers() esta adentro de Customer que esta adentro de _repository.
****

## Inyección de dependencias

La inyección de dependencias (Dependency Injection en ingles) es un patrón de diseño orientado a objetos en el que se suministran objetos a una clase en lugar de ser la propia clase la que cree dichos objetos. Esos objetos cumplen contratos que necesitan nuestras clases para poder funcionar (de ahí el concepto de dependencia). Nuestras clases no crean los objetos que necesitan, sino que se los suministra otra clase 'contenedora' que inyectará la implementación deseada a nuestro contrato. Básicamente, se trata de un patrón de diseño que se encarga de extraer la responsabilidad de la creación de instancias de un componente para delegarla en otro.

En otras palabras, la inyección de dependencias es una forma de hacer que una clase reciba referencias a los componentes que necesite para funcionar, en lugar de permitir que sea ella misma quien los instancie de forma directa o a través de factorías. La inyección de dependencias es una de las técnicas utilizadas en las que se implementa el principio de inversión de dependencias.