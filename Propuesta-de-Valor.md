# SHAMP – Propuesta de Valor
## Nombre: Propuesta por el cliente
### Descripción 
Esta propuesta busca permitir a un usuario contactar a un artista de su preferencia para solicitarle un diseño específico, este diseño es exclusivo del cliente y no puede ser puesto en venta por el artista. 

### Funcionalidades Variables
Para lograr esta funcionalidad es necesario incluir los siguientes parámetros:
* **Comunicación:** para lograr que el producto sea lo más fiel al concepto y las necesidades del cliente, debe existir una comunicación fluida entre este y el artista, por lo cual se manejará un chat entre los dos.
* **Producto personalizado:** el artista debe entregar un diseño que se ajuste a las necesidades del cliente y este diseño no podrá ser comercializado por el artista.
* **Pagos Anticipados:** una vez el artista y el cliente hayan acordado un monto a pagar por el diseño solicitado, el cliente deberá realizar un pago correspondiente al 40% del valor acordado. Este dinero no será reembolsable si cliente desiste de su solicitud de diseño.
* **Facturación de producto:** cuando exista común aceptación por parte del artista y del cliente del producto final, el cliente tendrá que pagar el monto restante, es decir el 60% adicional valor acordado. 

### Ventajas
* **Brindar servicios adicionales a los clientes y proveedores, permitiendo a los clientes obtener productos únicos que se ajusten a sus necesidades. 
* **Ofrecer servicios adicionales de diseño personalizado, permitiendo a los artistas recibir mayores ganancias.
* **Brindar servicios a campañas publicitarias y/o empresariales o donde se requiera de logos personalizados.
 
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