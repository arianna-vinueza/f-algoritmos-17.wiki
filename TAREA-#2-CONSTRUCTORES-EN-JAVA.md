FECHA: 25-10-2017<br>
TEMA: Constructores en Java<br>
DESARROLLO:<br>
# CONSTRUCTORES:
Cuando se construye un objeto es necesario inicializar sus variables con valores coherentes, imaginemos un objeto de la clase Persona cuyo atributo color de pelo al nacer sea verde, un estado incorrecto tras construir el objeto persona. La solución en los lenguajes orientados a objetos es emplear los constructores. Un constructor es un método perteneciente a la clase que posee unas características especiales:<br>
* Se llama igual que la clase.
* No devuelve nada, ni siquiera void.
* Pueden existir varios, pero siguiendo las reglas de la sobrecarga de funciones.
* De entre los que existan, tan sólo uno se ejecutará al crear un objeto de la clase.

Para modifVisibilidad se aplica las mismas normas que para atributos y métodos:
1. public: indica que es un método accesible a través de una instancia del objeto.
2. private: indica que a través de una instancia no es accesible el método. Al heredar el método se convierte en inaccesible.
3. protected: indica que a través de una instancia no es accesible el método. Al heredar si se puede usar desde la clase derivada.
4. Sin especificar: indica visibilidad de paquete, se puede acceder a través de una instancia, pero sólo de clases que se encuentren en el mismo paquete.<br>
nombreConstructor debe de coincidir con el nombre de la clase.
listaParámetros es la lista de los parámetros que tomará la función separados por comas y definidos cada uno de ellos como:
* tipo nombreParámetro	      
* La cláusula opcional throws es empleada para indicar que dentro del método se pueden generar errores en su ejecución, y que debemos estar preparados para tratarlos.
* listaExcepciones es el nombre de todos esos posibles errores, su utilización la veremos en el punto dedicado a la gestión de errores mediante try y catch.
