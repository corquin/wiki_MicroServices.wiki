Continuando con el microservicio construido en la parte 1, en esta segunda parte agregaremos el acceso a datos mediante consultas y actualizaciones a una base de datos relacional. 

Recordando, en la primera parte se dividio la aplicación en las tres capas lógicas y se procedio a construir la capa de interfaz. En esta segunda entrega se construira la capa de lógica de negocio y la de  de acceso a datos.

## Creando el modelo de datos
Spring Boot nos ofrece múltiples formas de almacenar nuestros datos mediante un gran número de integraciones con repositorios populares como bases de datos no relacionales (MongoDB, Cassandra, etc), directorios LDAP y bases de datos relacionales tradicionales (MySQL, PostgreSQL, Oracle, etc) utilizando JDBC y la especificación JPA.
