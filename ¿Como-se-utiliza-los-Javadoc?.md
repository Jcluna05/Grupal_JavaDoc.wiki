# ¿Cómo se utilizan los Javadoc?

Los comentarios deben ser escritos siguiendo una serie de reglas, donde podrán figurar las propias etiquetas Javadoc junto con etiquetas HTML. 

La estructura de la documentación de Javadoc es muy similar a un comentario regular de varias líneas, con la diferencia de que los javadoc comienzan con /** y terminan en */. Dentro de estos comentarios se puede escribir código HTML donde se documenta las clases, los métodos, constructores, paquetes y atributos para que interprete javadoc. En principio, los atributos y métodos privados no es necesario documentarlos con Javadoc. 

Los comentarios de Javadoc pueden colocarse encima de cualquier clase, método o campo que queramos documentar y su sintaxis es la siguiente. 

Sintaxis: 

/** 

*Texto con alguna descripción (posibilidad de usar HTML)

*Etiquetas javadoc (comienzan por @)

*/ 