Patrones de diseño

Los patrones de diseño (design patterns) son soluciones habituales a problemas comunes en el diseño de software. Cada patrón es como un plano que se puede personalizar para resolver un problema de diseño particular de tu código.
****
Algunos patrones de diseño son:

Repository: El patrón de diseño de repositorio es una capa de abstracción que actúa como un intermediario entre la lógica de negocio de una aplicación y su capa de almacenamiento de datos, ya sean bases de datos, archivos u otras fuentes de datos. Este patrón simplifica la interacción con los datos, centraliza la lógica de acceso, facilita el cambio de la tecnología de almacenamiento sin afectar el código principal y mejora la capacidad de prueba y mantenibilidad del software.

Factory: Factory Method es un patrón de diseño creacional que proporciona una interfaz para crear objetos en una superclase, mientras permite a las subclases alterar el tipo de objetos que se crearán.

Strategy: es un patrón de diseño de comportamiento que te permite definir una familia de algoritmos, colocar cada uno de ellos en una clase separada y hacer sus objetos intercambiables.

Builder: es un patrón de diseño creacional que nos permite construir objetos complejos paso a paso. El patrón nos permite producir distintos tipos y representaciones de un objeto empleando el mismo código de construcción.

Singleton: es un patrón de diseño creacional que nos permite asegurarnos de que una clase tenga una única instancia, a la vez que proporciona un punto de acceso global a dicha instancia.

IOC: El patrón de diseño Inversión de Control (IoC Inversion of Control) es un principio que invierte el flujo de control de un programa, donde un framework o contenedor externo gestiona la creación y el ciclo de vida de los objetos, en lugar de que la propia clase lo haga.

Decorator: es un patrón de diseño estructural que te permite añadir funcionalidades a objetos colocando estos objetos dentro de objetos encapsuladores especiales que contienen estas funcionalidades.
