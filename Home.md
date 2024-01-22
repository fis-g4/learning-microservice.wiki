# Microservicio de Clases y Materiales (Learning)

## Introducción

El Microservicio de Clases y Materiales (Learning) es una herramienta integral que facilita la gestión de contenidos educativos asociados a cursos específicos. Este servicio permite a los usuarios subir, visualizar y actualizar tanto materiales como clases, brindando un control detallado sobre el contenido educativo. Con funcionalidades que van desde la obtención de información detallada sobre clases y materiales hasta la posibilidad de asociarlos a cursos existentes, este microservicio proporciona flexibilidad y eficiencia en la administración de recursos educativos, contribuyendo así a una experiencia de aprendizaje más efectiva.


## Nivel de acabado al que se presenta
Nivel 10

## Descripción de la aplicación

El microservicio Learning se encarga de gestionar la lógica de negocio relacionada con las clases y materiales asociados a un curso específico. Este servicio ofrece diversas opciones para manejar de manera eficiente y efectiva los elementos clave del aprendizaje. A continuación, se detallan las funcionalidades principales:

### Materiales
En el ámbito de los materiales, el microservicio brinda la capacidad de acceder a la lista completa de materiales que has subido, permitiéndote tener un control detallado sobre tu contribución al curso. Además, ofrece la opción de examinar en detalle cualquier material específico si has comprado un curso y está asociado a el, proporcionando información completa sobre su contenido.

Además, el sistema te permite realizar un seguimiento de los usuarios que han adquirido los materiales que has subido, brindándote una visión clara del impacto de tu contenido en la audiencia. Puedes contribuir aún más al curso subiendo nuevos materiales, así como gestionar la asociación y desasociación de materiales a cursos existentes, lo que te brinda flexibilidad y control.

Para garantizar la actualización constante, el microservicio permite la modificación de la información asociada a un material existente y la eliminación de materiales que ya no son necesarios.

### Clases
En el ámbito de las clases, el microservicio ofrece la posibilidad de acceder a información detallada sobre cada clase, incluyendo el correspondiente video educativo. Esto permite a los usuarios obtener una comprensión completa de cada lección y facilita el proceso de aprendizaje.

Adicionalmente, puedes contribuir al contenido del curso subiendo nuevas clases y asociándolas de manera efectiva a cursos específicos. Si es necesario, la plataforma permite la actualización de la información asociada a una clase existente, proporcionándote la flexibilidad para mejorar y ajustar el contenido con el tiempo.

Para mantener la coherencia y relevancia del curso, el microservicio facilita la eliminación de clases que ya no son necesarias, garantizando así un ambiente de aprendizaje actualizado y enfocado en los objetivos del curso.

## Descomposición del microservicio de Learning

Este microservicio se compone de dos entidades principales:

- "Material", representa un material subido en la aplicación:
```interface IMaterial {
    title: string // Title of the material
    description: string // Description of the material
    price: number // Price of the material
    currency: 'USD' | 'EUR' // Currency of the price
    author: string // username of the user who uploaded the material
    purchasers: string[] // Array of usernames that have purchased the material
    courses: string[] // Array of courses that the material belongs to
    file: string // ID of the file in the blob-storage database
    type: 'book' | 'article' | 'presentation' | 'exercises' // Type of the file
}
```
- Clase, representa una clase de un curso determinado:
```interface IClass {
    title: string //Title of the class
    description: string //Description of the class
    order: number //If is the first class of the course, or the second...
    file: string //ID of the file in the blob-storage database
    courseId: string //ID of the course that the class belongs to
    creator: string //ID of the creator of the class
}
```
La estructura de nuestro código ha seguido la siguiente estructura:
- /db/models -> Contiene los modelos anteriormente mencionados, así como otra entidad extra usada para el patron materialized view

- /rabbitmq/operations.ts -> Archivo que aglutina la lógica de la mensajería asíncrona de nuestro microservicio con el exterior

- /tests/ -> Tests implementados tanto de materiales como clases

- /utils/ -> Contiene funciones necesarias usadas en la mayoría de endpoints

- /terraform/ -> Contiene todos los archivos necesarios para el despliegue continuo
```