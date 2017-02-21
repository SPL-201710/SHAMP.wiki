# SHAMP – Propuesta de Valor
## Nombre: Propuesta por el cliente
### Descripción 
Bajo este esquema el cliente puede solicitar un diseño totalmente personalizado a alguno de los proveedores que están en la plataforma. El cliente pude verificar los diseños y sus creadores para seleccionar el que el consideré más alienado a sus gustos. Posterior a ello el cliente puede generar una negociación directa con el diseñador para establecer los parámetros del diseño y los costos que este va a tener 

### Funcionalidades Variables
Para lograr esta funcionalidad es necesario incluir ciertas opciones dentro de la plataforma: 
* **Comunicación:** es necesario permitir la comunicación directa entre el cliente y el diseñador a través de mensajes directos, ya que no todos los aspectos se pueden trabajar por medio de comentarios en los productos
* **Producto personalizado:** el proveedor debe poder generar un producto personalizado según las necesidades del cliente, el cual solo puede ser accedido por el cliente que lo solicito.
* **Pagos Anticipados:** debido a que el artista va a realizar un trabajo personalizado para un cliente, es necesario diseñar un esquema como pagos anticipados, en donde el cliente debe cancelar una porción del valor del diseño acordado con el artista para que se inicie la elaboración del mismo. Una vez se finalice el diseño y sea entregado al cliente , se debe cancelar la porción faltante.
* **Facturación de producto:** Como el entregable está completamente personalizado, la plataforma debe permitir la facturación del mismo teniendo en cuenta las negociaciones realizadas y el cobro de las comisiones pertinentes.

### Ventajas
Al incluir esta funcionalidad en la plataforma, se brindan servicios adicionales a los clientes y proveedores ya que no solo se permiten diseños ya generados, sino que es posible que un cliente realice todas las personalizaciones que desee a su diseño y obtenga un producto único. Para los proveedores pueden ofrecer servicios adicionales ya que no solo están atados a los diseños que ellos generan, sino que también puede ofrecer sus servicios de diseño personalizado.

Lo anterior puede ser muy útil para la generación de campañas publicitarias y/o empresariales en donde se requiere logos personalizados y un gran volumen de camisetas.
 
### Cambios a nivel de aplicación
A nivel de aplicación se deben realizar los siguientes cambios para soportar la funcionalidad
* **Mensaje:** se debe generar un módulo de mensajería que permita el intercambio de comunicaciones entre el cliente final y el diseñador. Estos mensajes deben permitir atar contenido gráfico para que tanto el usuario como el proveedor expongan necesidades y avances.
* **Manejo de Anticipos:** Se debe estructuran el manejo de anticipos para las ordenes personalizadas una vez se hayan definido las condiciones de negociación y entregable por parte del diseñador. Este valor de anticipo debe ser descontado del valor final una vez se haya entregado el diseño final y el cliente formalice la compra.
* **Productos privados:** Debido a que el diseño esta realizado exclusivamente para un cliente final el diseñador debe estar en la capacidad de generar un producto privado para que sea revisado y comprado exclusivamente por el cliente final que lo solicito. Con esto el diseñador generará un producto privado en la plataforma y enviará el link de acceso al cliente final para que pueda acceder al mismo y poder generar el proceso de compra.
* **Facturación de comisión:** por la generación de los productos personalizados se debe poder generar una comisión de facturación al diseñador por los servicios de intermediación entre el cliente.
* **Filtros:** sin importar si el diseño es general o personalizado, la aplicación debe permitir aplicar filtros al diseño. Estos filtros son predefinidos, por ejemplo (sepia, blur, black and White, etc) no implica que el usuario como tal puede alterar el diseño presentado. Esta opción se presenta cuando el usuario esta diseñando su camiseta, antes de agregarla al carrito de compras.

## Modelo de operación
Se presentan las etapas principales del modelo de operación para la creación de un producto personalizado dentro de la plataforma. Cada uno de los procesos requiere el desarrollo de una funcionalidad especifica adicional.
![](https://s31.postimg.org/krb495fq3/bpmn.png)


[Volver al inicio](http://www.github.com/SPL-201710/SHAMP/wiki/Home)
