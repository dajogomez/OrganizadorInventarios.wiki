### Generar una alerta 
## Identificación

| Campo| Información|
| -----| ---- |
| Autor | Juan Esteban Gómez  |
| Nombre | Generar una alerta |
| Descripción | Debe generar una alerta en pantalla cada vez que se haga un reporte cuando queden dos existencias de un producto en el inventario |
| Datos entrada|  Cantidad del producto. |
| Datos salida| N/A |
| Actor | Usuario |
| Requerimiento  base  | RQ_005|
| Precondiciones  | Tener la base de datos y la tabla para poder realizar el registro|
| Postcondiciones | N/A |
| Mockup| ![Alerta](https://user-images.githubusercontent.com/72029740/116322583-f3edcd80-a781-11eb-9b00-d37c3234206e.PNG) |

## Flujo

| Actor | Sistema|
| -----| ---- |
| 1. Usa el botón para generar el reporte |  |
| | 2. Busca la base de datos|
| | 3. Se conecta a la base de datos|
| | 4. Verifica si la cantidad de productos de cualquier producto es <= 2  |
| | 5. Mensaje en pantalla " El producto "código de producto" se está agotando " |

## Excepciones

| Paso | Solución|
| -----| ---- |
| 2. No se conecta a la base de datos | |
|  | 2.1 Mensaje en pantalla "No se pudo realizar la conexión a la base de datos o a la tabla " |
|  | 2.2 Volver a la ventana principal |
| 4. La cantidad de todos los productos es > a 2   |   |
|  | 4.1. No muestra ningún mensaje en pantalla |