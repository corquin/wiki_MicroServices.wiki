## Qué son los microservicios?
Los microservicios son un patrón de diseño software a nivel arquitectónico que implementa servicios mediante la colaboración con otros servicios más pequeños y autónomos.
> Los microservicios son una más de las arquitecturas software existentes. Conocida como MSA (MicroServices Architecture), suele verse como un subconjunto de la más conocida Arquitectura Orientada a Servicios o SOA (Services Oriented Architecture). - (Ladera, 2015). 

Si bien no existe un estándar o definición formal para los microservicios, hay ciertas características que nos ayudan a identificarlos. 
(Esaú, 2016) menciona: 
> Por tanto, tendremos una aplicación modular a base de 'pequeñas piezas', que podremos ir ampliando o reduciendo a medida que se requiera".

En los microservicios podemos encontrar características las cuales (Esaú, 2016) afirma que son las principales:
- **Software:** Descompuesto en diferentes partes independientes cada uno de los servicios puede ser desplegado y modificado sin afectar a otros aspectos funcionales de la aplicación.
- **Organización:** La manera en la que están organizados supone un contraste con el entorno monolítico. Ya que tienen en cuenta aspectos como las capacidades, necesidades y preferencias del negocio o cliente donde será implantado. 
- **Arquitectura:** Cada módulo es independiente ya que, cada uno de ellos cuenta con su propia base de datos, es decir, no acuden todos a la misma. Así evitamos la sobrecarga y la caída de la aplicación.
- **Sistema de aviso y actuación:** Cuando existen varios servicios comunicados entre sí, se necesita contar con sistemas de aviso y actuación por si se registrara algún fallo de estos servicios. Es decir, nos daría una advertencia, envío de un mail a soporte, etc. Este sistema es positivo ya que favorece a una buena gestión entre los módulos funcionales restantes.

Al momento que se requiera realizar una tarea es habitual que se impliquen a varios servicios. Para ello existen dos visiones principales la cual permitirá que los servicios se coordinen entre sí.
(Ladera, 2015) detalla las siguientes visiones:
1. **Orquesta:** Es la opción más clásica. Se basa en que un componente será el que coordine las llamadas a los servicios que necesita de forma secuencial, típicamente mediante llamadas de petición/respuesta. Este componente se encargaría de gestionar los errores.
2. **Coreografia:**  Es la opción que más encaja con la arquitectura de microservicios, pero también más compleja de gestionar. Los servicios no se llaman entre sí, sino que se utiliza un sistema de eventos, de forma que cuando un servicio termina su tarea, deja un mensaje y todos aquellos servicios suscritos a ese canal son notificados, de forma que puedan realizar su trabajo.

>     Ejemplo

> En una tienda virtual en la que, al terminar una compra, se emite el pedido, se envía un email con la factura y se actualiza la información del usuario para registrar la compra.

> En el caso de la _orquestación,_ al terminar la compra se llamaría al servicio de emisión de pedidos, al responder, se llamaría al servicio de facturas y cuando este termine, se llamaría al de actualización de usuarios.

> En el caso de la _coreografía,_ los servicios de pedidos, facturas y actualización de usuarios están suscritos a un canal de compras. Al terminar la compra se dejaría un mensaje en este canal que sería recibido por todos los servicios suscritos.


