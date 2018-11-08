## Caso de Doña Claris
Doña Claris es una emprendedora artesanal, la cual quiere construir una tienda online en la cual venderá sus productos que realiza a mano.

Para ello doña Claris, contrata la ayuda de un equipo de desarrolladores para asi dar inicio a su tienda online.
<pre>
                                <img src="https://image.ibb.co/jzzkyV/z.png" alt="z" width=300 height=200>
Esta es una tienda es sencilla la cual posee los componentes principales básicos: <i>un servidor web</i> y <i>una base de datos</i>.
* <b>Servidor web:</b> para atender las peticiones y manipular los datos.
* <b>Base de datos:</b> almacena cierta información de su negocio.
Los sub componentes que integran al negocio están almacenados en un mismo lugar.
                                     <img src="https://image.ibb.co/e1D3JV/zz.png" alt="zz" width=200 height=300>
</pre>

Doña Claris, está produciendo ganancias dentro de su localidad. Al pasar el tiempo el negocio se expandió hacia el extranjero, el cual le está produciendo ventas fuera de la localidad.
<pre>
                        <img src="https://image.ibb.co/n0aQyV/zzz.png" alt="zzz" width=400 height=200>
</pre>

### Intervención de los microservicios.
Aquí surge un problema en la aplicación. Hay que tener en cuenta que en si la aplicación ya funciona correctamente y cumple con sus funciones normales.

La aplicación llega a un punto que ya no es eficiente, por ende, ya no es escalable. Ya que los recursos se ven limitados, debido a las grandes peticiones _http_ que recibe la aplicación.

>La _escalabilidad_ se refiere a que se pueda levantar recursos bajo demanda, así se posea demasiada demanda se tiene la capacidad de incrementar los recursos para abastecer a la cantidad de solicitudes.

__¿Para ayudar a doña Claris con su problema?__
>Se presenta una solución con temas de microservicios.

Para ello hay que moldear la arquitectura que posee en un inicio. Hay que separar cada componente de negocio y así cada uno de ellos funcionara como servicio aislado.
<pre>
                     <img src="https://image.ibb.co/eLxkXq/zzzz.png" alt="zzzz" width=400 height=200>
Ahora para hacer que estos micro servicios se puedan comunicar se lo puede realizar por medio de peticiones <i>http</i><br>las cuales se las pueden manejar en una <i>api</i>.
Este api se conectará al microservicio principal (el que posee las operaciones fundamentales que puede hacer).
</pre>

Un ejemplo es cuando se desea _consultar a los clientes_ desde la interfaz principal del sitio web, esta tendrá que hacerle pedidos al microservicio correspondiente a los clientes y de tal manera esta, no se conectaría directamente a la base de datos. 
>El micro servicio cliente posee sus operaciones para consultar los clientes que se posea.

<pre>
                      <img src="https://image.ibb.co/k5C2Cq/x.png" alt="x" width=400 height=200>
</pre>

Otro caso que se puede encontrar es, cuando un micro servicio se cae, pero en este caso solo ese microservicio será el que dejaría de funcionar, de tal manera el negocio no entraría en conflictos.
<pre>
                      <img src="https://image.ibb.co/iM9Vhq/xx.png" alt="x" width=400 height=200>
</pre>

En el caso que se desee escalar, por ejemplo. Se da la circunstancia que inventarios esta incrementando _CPU_ de su servidor, por lo que se requiere escalar el número de _CORE_ para poder seguir realizando las transacciones u operaciones. 
<pre>
                      <img src="https://image.ibb.co/iPoHTV/xxx.png" alt="x" width=400 height=200>
La ventaja de los micro servicios es la que permite de escalar solo el microservicio que requiera mas recursos, <br>y así evitamos el malgasto de recursos innecesarios.
</pre>

Una gran ventaja de los micro servicios, es que no se depende de una sola tecnología, al contrario, cada uno de ellos puede poseer sus propias tecnologías, ya que puede producirse que en un inicio se estaba trabajando en java, y con la actualizaciones y mejoras que se presentan, se busca implementar tecnologías actúales.
<pre>
                      <img src="https://image.ibb.co/hRLBNq/xxxx.png" alt="x" width=400 height=200>
</pre>

___Ejemplo obtenido de:___

   vida MRR. (2018). Un ejemplo de microservicios. YouTube. Retrieved from https://www.youtube.com/watch?v=qAcUGw7HhxM


