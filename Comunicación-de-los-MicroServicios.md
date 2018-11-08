Según (Kratzke, 2017),los sistemas de microservicios basados en la nube y distribuidos a menudo usan protocolo de transferencia de hipertexto (HTTP) y protocolos de estilo de transferencia de estado representativo (REST) para permitir diseños de sistema escalables. Si estos sistemas se implementan en nubes públicas, surgen requisitos adicionales para la transferencia de datos cifrados. 

Existen varios proyectos de fuente abierta que ofrecen un enfoque de microservicios en la parte superior de las infraestructuras específicas de proveedores de IaaS que utilizan este enfoque, por ejemplo, Mesos (The Apache Software Foundation, 2017), Kubernetes (The Linux Foundation, 2017), CoreOS (CoreOS, 2017a) y más. 

## Protocolos y estándares de comunicación

Las API o interfaces de microservicio se crean utilizando protocolos de comunicación de Internet como HTTP, estos protocolos se adhieren a estándares abiertos como REST y SOAP y usan tecnologías de intercambio de datos como XML y JSON. 

Los microservicios, aunque son independientes, son parte del panorama empresarial y deben participar en el proceso de negocio de la empresa. Para hacer esto dependen de otros componentes que, a su vez dependen de él.  

**REST.** Por sus siglas REpresentational State Transfer. Representa una manera simple para intercambiar datos entre clientes y servidores a través de HTTP, (Al-Fuqaha, Guizani, Mohammadi, Aledhari, & Ayyash, 2015) indica que REST se puede interpretar como un protocolo de conexión que se basa en la arquitectura cliente servidor, este protocolo se usa bastante en las aplicaciones de redes sociales y sobre todo en las aplicaciones móviles. 

**SOAP.** Por sus siglas (Simple Object Access Protocol). Es un conjunto de estándares especificados por la W3C (World Wide Web Consortium), es una alternativa a REST. 

SOAP es un protocolo de mensajería que traduce la información de un servicio web tanto en la solicitud como en la respuesta antes de enviarlos por medio de la red, este protocolo se basa en XML (Khan & Abbasi, 2015). 

## Contenedores para Servicios

La tecnología de los contenedores apareció en paralelo a la computación en la nube, para proporcionar una virtualización ligera que sirve como un mecanismo de aplicaciones. Los microservicios pueden ser empaquetados y distribuidos a través de la nube (Balalaie, Heydarnoori, & Jamshidi, 2016a). 

Los contenedores pueden ser sistemas operativos livianos dentro de un sistema host, ejecutando instrucciones nativas del procesador central, también ofrecen ahorros en el consumo de recursos sin la sobrecarga de virtualización, haciendo que los contenedores generan menos presión en los sistemas, que la estructura tradicional que se ejecuta como un proceso nativo (Ueda, Nakaike, & Ohara, 2016). 

Los contenedores ejecutan aplicaciones en una variedad de hosts y reduce los requisitos de memoria, aumenta la facilidad de migración y uso de aplicaciones, permite una implementación y copia de seguridad más rápidas y libera la capacidad del servido

A medida que la arquitectura de microservicios aumenta, el número de hosts crecerá más rápido. En el entorno de AWS Amazon Web Services, incluso puede haber microservicios que no requieren todos los recursos, incluso del tipo de instancia EC2 más pequeño. Esto da como resultado un exceso de aprovisionamiento y un aumento de los costos. Si los servicios se implementan en diferentes lenguajes de programación, esto significa que la implementación de cada servicio requerirá un conjunto completamente diferente de bibliotecas y frameworks, por lo que la implementación en un servidor será compleja (Huang et al., 2018). 
