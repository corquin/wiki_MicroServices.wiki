La temática que se llevara a cabo, es la de crear un servicio web para la administración de datos de contactos (Apellido, Nombre, Cedula, Ciudad, Teléfono, etc.).
Se llevará a cabo el uso de una buena práctica de diseño de software, es el principio de "separación de responsabilidades" o "separation of concerns". La que consiste en que cada clase o componente, tenga una responsabilidad bien definida (es decir, que sus métodos no hagan más de un tipo de actividades). Con esta buena práctica se conseguirá un producto fácil de mantener, actualizar y corregir problemas o entre otros.

<pre>
<img src="https://image.ibb.co/iobKUf/prac1.png" alt="prac1" border="0" height="300" width="400">
1. Interactuar con el cliente del servicio (capa interfaz o presentación). Aquí agrupamos las clases y métodos que conforman el API del servicio web.
2. Ejecutar procesamientos y aplicar reglas de negocio. Estas son clases que tienen la “sabiduría” o conocimiento sobre la lógica de lo que hace el servicio web. Algunos llaman a estas clases, “servicios“.
3. Acceso a datos. Son las clases que se encargan de almacenar y extraer la información de un repositorio. Algunos las llaman Repository o Data Access Object (DAO).
</pre>

