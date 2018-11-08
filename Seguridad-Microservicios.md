Los microservicios proporcionan escalabilidad, incluida la disponibilidad y la tolerancia a fallas, esto sin embargo tiene un costo:  
> (Dragoni, Lanese, et al., 2017) indica que, tener múltiples entidades independientes introduce una sobrecarga administrativa adicional, en particular para implementación, administración, monitoreo y seguridad. 

Si bien existen enfoques para mitigar estos problemas, aunque aún están lejos de ser satisfactorios, al menos en lo que respecta a la seguridad. 

Los microservicios para su comunicación usan protocolos como REST, JSON, esto hace enfoque a la seguridad de los datos que se están transmitiendo, por lo cual se aplica sistemas de cifrado adicional. 

> Los microservicios hacen reutilización de los servicios, por lo cual se necesita implementar servicios de autenticación lo que garantiza la seguridad de los datos (Dragoni et al., 2016). 

## Protocolo OAuth2

En (Ziadé, 2017) indica como parte más importante de la seguridad al protocolo OAuth2, el cual es un estándar ampliamente adoptado, que protege las aplicaciones web y sus interacciones con los usuarios y otras aplicaciones web.

La idea principal de OAuth2 es que un servicio se encarga de autenticar a la persona que llama, y puede otorgar acceso en forma de códigos o tokens. Esas claves pueden ser utilizadas por usuarios o servicios para acceder a un recurso, siempre que el servicio que proporciona dicho recurso acepte esa clave. 

 
 