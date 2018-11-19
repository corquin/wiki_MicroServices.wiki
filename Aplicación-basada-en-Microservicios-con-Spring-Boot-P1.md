La temática que se llevara a cabo, es la de crear un servicio web para la administración de datos de contactos (Apellido, Nombre, Cedula, Ciudad, Teléfono, etc.).
Se llevará a cabo el uso de una buena práctica de diseño de software, es el principio de "separación de responsabilidades" o "separation of concerns". La que consiste en que cada clase o componente, tenga una responsabilidad bien definida (es decir, que sus métodos no hagan más de un tipo de actividades). Con esta buena práctica se conseguirá un producto fácil de mantener, actualizar y corregir problemas o entre otros.

<pre>
<img src="https://image.ibb.co/iobKUf/prac1.png" alt="prac1" border="0" height="300" width="400">
1. Interactuar con el cliente del servicio (capa interfaz o presentación). 
   Aquí agrupamos las clases y métodos que conforman el API del servicio web.
2. Ejecutar procesamientos y aplicar reglas de negocio. Estas son clases que 
   tienen la “sabiduría” o conocimiento sobre la lógica de lo que hace el servicio web. 
   Algunos llaman a estas clases, “servicios“.
3. Acceso a datos. Son las clases que se encargan de almacenar y extraer la información 
   de un repositorio. Algunos las llaman Repository o Data Access Object (DAO).
4. Para el transporte de información entre casas, se tiene un tipo de objeto llamado 
   <i>Data Transport Object</i> (DTO) o <i>Value Object</i> (VO) que se implementan como 
   objetos planos de java (Plain Old Java Object o POJO), es decir, simples contenedores 
   de datos, sin métodos o comportamiento.
</pre>

## Creando el proyecto
Usaremos un proyecto Maven que es genérico y puede usarse en eclipse, Netbeans, IntelliJ IDEA o cualquier otro IDE Java.
* Usando el sitio web de Spring Boot Initializr, en el cual podremos seleccionar los parámetros del proyecto, las librerías a incluir y descargar un zip que contiene nuestro proyecto base, el cual debemos importar en nuestro IDE favorito
* Utilizando Spring Tool Suite (STS) que es un conjunto de plugins para Eclipse, especialmente diseñados para hacernos muy productivos al desarrollar una aplicación de Spring. Usaremos esta opción que básicamente es una fachada pues STS se conecta a Spring Boot Initializr para hacer lo mismo que haríamos visitando el sitio web, sólo que importa automáticamente el proyecto en nuestro IDE.

Para crear el proyecto, en STS selecciona el menú “File/New/Spring Starter Project…” y en la ventana del asistente, ingresa los datos de tu proyecto.
En la siguiente ventana selecciona las librerías Web (clases para páginas y servicios web), JPA (Hibernate y otras librerías para acceder a la base de datos) y H2 (base de datos en memoria para facilitar el desarrollo y pruebas). Presiona el botón “Finish” para completar la generación del proyecto:

<img src="https://image.ibb.co/bxZOPf/1.png" alt="1" border="0">
