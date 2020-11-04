# Descripción de las estructuras de datos utilizadas:
Durante el desarrollo del proyecto, con el propósito de cumplir con los objetivos del mismo y empleando los temas aprendidos en el desarrollo del curso de Algoritmos estructura de datos lineales I, es necesario emplear el manejo de datos así como el almacenamiento de los mismos. Por lo cual se implementaron las siguientes estructuras:
## **Estructura de datos lineales**
### **Pilas**
Estas son aprovechadas en la aplicación del "Deck" que almacena 16 cartas de la cual el jugador puede acceder únicamente a la que esta en la parte superior, de esta manera se aprovecha la propiedad de las pilas; donde la ultima carta ingresada es la primera en salir, básicamente cumple con la función de las pilas donde el dato en la parte superior de la pila es el que puede ser accesado.
### **Lista doble enlazada**
Uno de los características del proyecto es que el usuario debe de poder tener acceso a un historial en el que puede observar con detalles las partidas anteriores ascendiendo y retrocediendo a su gusto. Esta ultima característica la cumple la lista doble enlazada, ya que al poseer un enlace con los elementos anteriores facilita esta navegación por los datos almacenados.
### **Lista circular doblemente enlazada**
Para optimizar el almacenamiento de datos y tomando en cuenta que el usuario dispone de una mano de cartas de la cual puede hacer uso de cualquiera de ellas, se dispone de una lista circular doblemente enlazada para hacer uso del almacenamiento de la mano de cartas, mejorando la búsqueda y acceso de los datos, ya que este tipo de lista al poseer enlaces en ambas direcciones (exceptuando el ultimo elemento) dispone una velocidad de acceso superior que es lo que se busca para mejorar la experiencia del usuario.
