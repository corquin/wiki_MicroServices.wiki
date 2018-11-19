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

Para crear el proyecto, en STS selecciona el menú "File/New/Spring Starter Project…" y en la ventana del asistente, ingresa los datos de tu proyecto.
En la siguiente ventana selecciona las librerías Web (clases para páginas y servicios web), JPA (Hibernate y otras librerías para acceder a la base de datos) y H2 (base de datos en memoria para facilitar el desarrollo y pruebas). Presiona el botón “Finish” para completar la generación del proyecto:

<img src="https://image.ibb.co/bxZOPf/1.png" alt="1" border="0" height="650" width="300">

Unos pocos segundos o minutos después, tendrás el proyecto listo en tu IDE. Prúebalo ejecutándolo como una aplicación Java normal: selecciona el proyecto, click derecho y pulsa el menú "Run as…/Java Application". También funciona con el menú "Run as…/Spring Boot Application"

## Agregando la capa DTO
Vamos a crear una clase simple (POJO) para representar a un contacto. Una buena práctica es agrupar las clases en paquetes según su responsabilidad: dao, dto, service, api. 

<img src="https://image.ibb.co/fcZ4x0/2.png" alt="2" border="0">

En el paquete dto o entity o como hayas llamado al que contendrá tus objetos de datos, crea la clase Contact y añade campos como un id único, nombre, apellido, teléfono, email y otros que consideres:

<pre>
package utpl.contactos.dto;
public class Contact {
    Long id;
    String firstName;
    String lastName;
    String phoneNumber;
    String email;
}
</pre>
>Después se debe generar el resto del código requerido por el POJO (los Getter and Setter, el Constructor y toString).

## Creando el API
Para crear la interfaz REST del servicio web, crea la clase ContacsApi en el paquete Api y agrega un método básico para consultar un contacto por un ID, así:

<pre>
package utpl.contactos.api; 
import utpl.contactos.dto.Contact; 
public class ContactsApi {     
    public Contact getById(){
        return new Contact(1L, "Edisson", "Torres", "+593 985 991 875", "eatorres5@utpl.edu.ec");
    }
}
</pre>
>Por ahora el contacto estará “quemado” (hard-coded) en el API pero más adelante cambiaremos esto para que lo consulte de la base de datos.

Ya tenemos nuestra clase Api pero aún le falta para que sea un servicio web: para que Spring reconozca una clase como servicio web y la trate como tal, debemos anotar la clase con @RestController. También debemos anotar cada método público que deseemos exponer a los clientes con la anotación @RequestMapping, así:

<pre>
@RestController
public class ContactsApi {     
    @RequestMapping(value="/product", method=RequestMethod.GET)
    public Contact getById(){
        return new Contact(1L, "Edisson", "Torres", "+593 985 991 875", "eatorres5@utpl.edu.ec");
    }
}
</pre>
>La anotación @RequestMapping recibe parámetros que nos ayudan a cambiar la definición del método hacia el exterior: los content type que recibe o entrega, los headers que requiere, etc. En este caso los básicos son value, para indicar la url en la cual “escuchará” este método y method que indica el método HTTP que iniciará la ejecución de esta operación. Por defecto es GET, así que en este caso podríamos no dejar sólo el parámetro value y el servicio funcionaría igual.

Ahora ejecuta la aplicación y dirige el navegador hacia http://localhost:8080/product (si no has cambiado las configuraciones por defecto) y verás algo similar a esto, según tu navegador:

<img src="https://image.ibb.co/ek2tPf/3.png" alt="3" border="0">

### Felicitaciones! ya tenemos el microservicio básico y operativo. 