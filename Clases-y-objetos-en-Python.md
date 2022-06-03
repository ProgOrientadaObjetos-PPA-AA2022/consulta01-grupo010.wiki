 Las clases proveen una forma de empaquetar datos y funcionalidad juntos. (Cueva, 2013) nos adjunta que al crear una nueva clase, se crea un nuevo tipo de objeto, permitiendo crear nuevas instancias de ese tipo. Cada instancia de clase puede tener atributos adjuntos para mantener su estado. Las instancias de clase también pueden tener métodos (definidos por su clase) para modificar su estado.

 Comparado con otros lenguajes de programación, el mecanismo de clases de Python agrega clases con un mínimo de nuevas sintaxis y semánticas. Las clases de Python proveen todas las características normales de la Programación Orientada a Objetos: el mecanismo de la herencia de clases permite múltiples clases base, una clase derivada puede sobre escribir cualquier método de sus clases base, y un método puede llamar al método de la clase base con el mismo nombre. Los objetos pueden tener una cantidad arbitraria de datos de cualquier tipo. Igual que con los módulos, las clases participan de la naturaleza dinámica de Python: se crean en tiempo de ejecución, y pueden modificarse luego de la creación. 

 Para definir una clase en Python se utiliza la palabra reservada class.

 Poniendo como ejemplo una clase llamada Vehículo, esta establece una serie datos, como podrían ser llantas, color, velocidad, y las operaciones acelerar() y frenar().

 Cuando se crea una variable, en este caso de tipo Vehículo, realmente se está instanciando un objeto de dicha clase. En el siguiente ejemplo se crean dos objetos de tipo Vehículo:

>>> c1 = Vehiculo('rojo', 20)
>>> print(c1.color)
rojo
>>> print(c1.llantas)
4
>>> c2 = Vehiculo('azul', 30)
>>> print(c2.color)
azul
>>> print(c2.llantas)
4

 c1 y c2 son objetos, objetos de la clase. Ambos objetos pueden acelerar y frenar , porque su clase define estas operaciones y tienen un color, porque la clase Vehículo también define este dato. Lo que ocurre es que c1 es de color  rojo, mientras que c2 es de color  azul.
En resumen, se podría mencionar que:

* Objeto: Es una entidad que agrupa un estado o información (datos, atributos o propiedades) y unas funcionalidades. En Python, el estado del objeto se define a través de variables llamadas atributos, mientras que la funcionalidad se modela a través de funciones a las que se les conoce con el nombre de métodos del objeto.

* Clase: Una plantilla genérica a partir de la cuál instanciar los objetos; plantilla que es la que define qué atributos y métodos tendrán los objetos de esa clase. Otra definición de clase puede ser: “Descriptor de un conjunto de objetos que comparten los mismos atributos, métodos, relaciones y comportamiento
