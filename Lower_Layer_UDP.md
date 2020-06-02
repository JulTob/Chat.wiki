* Es un paquete de comunicaciones que ofrece un servicio de
mensajes en el nivel de transporte:
extremo a extremo
  + no orientado a conexión
  + no fiable
+ Ofrece un servicio similar a UDP con una interfaz más fácil de
usar que permite:
  + Construir End_Points (dirección IP + puerto)
  + Construir y procesar mensajes
  + Enviar y recibir mensajes
+ A partir de ahora utilizaremos LLU para hacer referencia a los
tipos, funciones y procedimientos de este paquete

```
package LLU renames Lower_Layer_UDP;
```