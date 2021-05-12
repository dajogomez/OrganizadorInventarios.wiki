### Generar un reporte 
## Identificación

| Campo| Información|
| -----| ---- |
| Autor | Juan Esteban Gómez  |
| Nombre | generar un reporte |
| Descripción | Debe generar una alerta cada vez que se haga un reporte cuando queden dos existencias de un producto en el inventario |
| Datos entrada|  cantidad del producto. |
| Datos salida| N/A |
| Actor | Usuario |
| Requerimiento  base  | RQ_005|
| Precondiciones  | Tener una base de datos para cargar con los siguientes datos: cantidad del proucto .   . N/A|
| Postcondiciones | N/A |
| Mockup| ![Alerta](https://user-images.githubusercontent.com/72029740/116322583-f3edcd80-a781-11eb-9b00-d37c3234206e.PNG) |

## Flujo

| Actor | Sistema|
| -----| ---- |
| 1. usa el botón para generar el reporte |  |
| | 2. busca la base de datos  |
| | 3. verifica que los datos no estén vacíos   |
| | 4. verifica si la cantidad de productos de cualquier producto es <= 2  |
| | 5. Mensaje en pantalla " el producto "código de producto" se está agotando " |

## Excepciones

| Paso | Solución|
| -----| ---- |
| 2. No hay ninguna base de datos |2.1. Mensaje en pantalla "no se encontró ninguna base de datos" |
|  |  2.2. Volver a la pantalla|
| 4. la cantidad de todos los productos es > a 2   | 4.1. no muestra ningún mensaje en pantalla  |