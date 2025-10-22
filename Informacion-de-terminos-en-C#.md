**Algunos términos muy usados durante la programación en C#**

* Propiedades: Elemento o característica de un objeto que define su estado o comportamiento, permitiendo el acceso y modificación controlada a través de métodos especiales llamados getters y setters (get y set). En C# visual studio pueden que se vean de color blanco.
* Atributos: Permiten describir y clasificar objetos al igual que permite personalizar su comportamiento. Podrían también definirse los atributos como etiquetas que se les colocan a algo para describir algo. En C# pueden que se vean de un color tipo verde y al pasarles el mouse encima puede que el visual studio muestre que sea un atributo, ejemplo, si un atributo se llama FromBody, al pasarle el cursor encima puede que aparezca un cuadro en el que se muestre el atributo con el nombre FromBodyAttribute.
* Parámetros: Suelen estar dentro de los paréntesis en un método o función. Básicamente son variables que se definen dentro de una función para recibir valores externos cuando esta es invocada. En C# visual studio pueden que se vean de color azul celeste.

****
**Estructura de una función en C#**

La estructura de una función en C# puede definirse de esta manera y orden: Modificador de acceso, tipo de dato, nombre de la función y parámetros. Esta es la manera más común en la que se estructura una funcion en C#. **Ejemplo:** 

modificador de acceso | tipo de dato (o tipo de retorno) | nombre de la función | (parámetros)

{

// Código de la función

return valor; // Opcional

}

****
**Diferencias entre IEnumerable, List y IQueryable**

****
**Que hace FromBody, FromQuery, FromRoute, FromHeader, ok**

FromBody: Atributo que indica que un parámetro o propiedad debe usar el cuerpo (body) de un request.

FromQuery: Atributo en el que en un método de acción se les da un valor a parámetros o propiedades según el query proporcionado en un request.

FromRoute: 

FromHeader: Atributo que indica que un parámetro o propiedad debe usar el encabezado (header) de un request.

ok:
****
**Partes de un httpRequest**

Dominio(hostname),puerto,ruta(pathname),query(search),hash(fragment)


