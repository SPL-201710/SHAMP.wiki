# Sprint 1
A continuación se encuentra el enlace directo al video sobre el funcionamiento de la aplicación. [Link aquí.](https://youtu.be/VMquhsdfZXI)

## ASRs considerados durante este sprint
+ ASR 1
+ ASR 2

## Estilo de arquitectura seleccionado
El estilo de arquitectura seleccionado es Orientado a Servicios, con estilo específico Restful. Los conectores a utilizar son REST, servicios basados en las operaciones de petición/respuesta del protocolo HTTP.

Realizamos la elección de SOA ya que nos permite especializar servicios en tareas específicas, que manejen un bajo acoplamiento, y pueden de esta manera cumplir con los tiempos de respuesta propuestos para el sistema y así mismo favorecer al atributo de latencia.


## Tácticas de arquitectura utilizadas
Las tácticas de arquitectura utilizadas durante el sprint son:
* Reducción del overhead
* Mantener múltiples copias de datos
* Concurrencia

## Modelos y vistas diseñadas durante este sprint
* Vista funcional - Modelo de componentes 
* Vista de despliegue – Modelo de red

## Puntos de sensibilidad

### Componente Garantía: 
Para el escenario de garantías, un punto de sensibilidad es la consulta en un taller por la validez de la garantía de un vehículo, en este punto se deben realizar varias validaciones y reglas de negocio para asegurar que la garantía se puede hacer efectiva y entregar la respuesta al taller en los tiempos requeridos.

### Componente Cliente Pos venta:  
Este es un punto de sensibilidad en el que el sistema debe consultar de manera veloz la información de los clientes para ser analizada por las personas de mercadeo. En este punto el componente debe extraer la mayor cantidad de información de los clientes de las múltiples fuentes para ser presentada de forma consolidada.





