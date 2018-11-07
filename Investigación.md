## Qué son los microservicios?
Los microservicios son un patrón de diseño software a nivel arquitectónico que implementa servicios mediante la colaboración con otros servicios más pequeños y autónomos.
> Los microservicios son una más de las arquitecturas software existentes. Conocida como MSA (MicroServices Architecture), suele verse como un subconjunto de la más conocida Arquitectura Orientada a Servicios o SOA (Services Oriented Architecture). - (Ladera, 2015). 

Si bien no existe un estándar o definición formal para los microservicios , hay ciertas características que nos ayudan a identificarlos. 
(Esaú, 2016) menciona: 
> Por tanto, tendremos una aplicación modular a base de 'pequeñas piezas', que podremos ir ampliando o reduciendo a medida que se requiera".

En los microservicios podemos encontrar caracteristicas las cuales (Esaú, 2016) afirma que son las principales:
- **Software:** Descompuesto en diferentes partes independientes cada uno de los servicios puede ser desplegado y modificado sin afectar a otros aspectos funcionales de la aplicación.
- **Organización:** La manera en la que están organizados supone un contraste con el entorno monolítico. Ya que tienen en cuenta aspectos como las capacidades, necesidades y preferencias del negocio o cliente donde será implantado. 
- **Arquitectura:** Cada módulo es independiente ya que, cada uno de ellos cuenta con su propia base de datos, es decir, no acuden todos a la misma. Así evitamos la sobrecarga y la caída de la aplicación.
- **Sistema de aviso y actuación:** Cuando existen varios servicios comunicados entre sí, se necesita contar con sistemas de aviso y actuación por si se registrara algún fallo de estos servicios. Es decir, nos daría una advertencia, envío de un mail a soporte, etc. Este sistema es positivo ya que favorece a una buena gestión entre los módulos funcionales restantes.