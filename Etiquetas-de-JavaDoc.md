# Etiquetas de JavaDoc

| Etiqueta | Descripción | Sintaxis | Introducida en JDF/SDK |
| -------- | ----------- | -------- | ---------------------- |
| **@author** | Agrega el autor de una clase. | @author name-text | 1.0 |
| **{@code}** | Muestra texto en fuente de código sin interpretar el texto como marcado HTML o etiquetas javadoc anidadas | {@code text} | 1.0 |
| **{@docRoot}** | Representa la ruta relativa al directorio raíz del documento generado desde cualquier página generada. | {@docRoot} | 1.3 |
| **@deprecated** | Agrega un comentario que indica que esta API ya no debe usarse. | @deprecated deprecatedtext | 1.0 |
| **@deprecated** | Agrega un comentario que indica que esta API ya no debe usarse. | @deprecated deprecatedtext | 1.0 |
| **@exception** | Agrega un subtítulo Throws a la documentación generada, con el nombre de la clase y el texto de descripción. | @exception class-name description | 1.0 |
| **{@inheritDoc}** | Hereda un comentario de la clase heredable o interfaz implementable más cercana | Hereda un comentario de la superclase inmediata | 1.4 |  
| **{@link}** | Inserta un enlace en línea con la etiqueta de texto visible que apunta a la documentación del paquete, la clase o el nombre de miembro especificados de una clase referenciada. | {@link package.class#member label} | 1.2 |
| **{@linkplain}** | Idéntico a {@link}, excepto que la etiqueta del vínculo se muestra en texto sin formato que en fuente de código. | {@linkplain package.class#member label} | 1.4 |
| **@return** | Agrega una sección "Devoluciones" con el texto de descripción. | @return description | 1.0 |
| **{@value}** | Cuando se usa {@value} en el comentario de documento de un campo estático, muestra el valor de esa constante. | {@value package.class#field} | 1.4 |
| **@throws** | Las etiquetas @throws y @exception son sinónimos. | @throws class-name description | 1.2 |
| **@since** | Agrega un encabezado "Desde" con el texto desde especificado a la documentación generada. | @since release | 1.1 |
| **@serialField** | Documenta un componente ObjectStreamField. | @serialField field-name field-type field-description | 1.2 |
| **serialData** | Documenta los datos escritos por los métodos writeObject () o writeExternal (). | @serialData data-description | 1.2 |
| **@serial** | Se utiliza en el comentario del documento para un campo serializable predeterminado. | @serial field-description include  exclude | 1.2 |
| **@see** | Agrega un encabezado | @see reference | 1.0 |
| **@version** | Agrega un subtítulo "Versión" con el texto de la versión especificado a los documentos generados cuando se usa la opción -version. |@version version-text |1.0 |
| **@param** | Agrega un parámetro con el nombre de parámetro especificado seguido de la descripción especificada a la sección "Parámetros". | @param parameter-name description | 1.0 |

> Aunque pongamos todas las etiquetas, no todas se muestran. 

> En función de los parámetros que se pasen al comando javadoc, seleccionamos cuales queremos ver. 

> En la documentación estándar de Java podemos comprobar donde podemos utilizar cada una de las distintas etiquetas.