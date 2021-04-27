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
| Requerimiento  base  | RQ_004|
| Precondiciones  | Tener un archivo de Excel para cargar con los siguientes datos: cantidad del proucto .   . N/A|
| Postcondiciones | N/A |
| Mockup| ![Alerta](https://user-images.githubusercontent.com/72029740/116322583-f3edcd80-a781-11eb-9b00-d37c3234206e.PNG) |

## Flujo

| Actor | Sistema|
| -----| ---- |
| 1. usa el botón para generar el reporte |  |
| | 2. busca el archivo de Excel  |
| | 3. verifica que los datos no estén vacíos   |
| | 4. verifica si la cantidad de productos de cualquier producto es <= 2  |
| | 5. Mensaje en pantalla " el producto "código de producto" se está agotando " |

## Excepciones

| Paso | Solución|
| -----| ---- |
| 2. No hay ningún archivo |2.1. Mensaje en pantalla "no hay ningún archivo" |
|  |  2.2. Volver a la pantalla|
| 3. El archivo está vacío  | 3.1. no verifica la cantidad de productos |
|  | 3.1. Mensaje en pantalla "el archivo está vacío " |
|  |  3.2. Volver a la ventana principal |
| 4. la cantidad de todos los productos es > a 2   | 4.1. no muestra ningún mensaje en pantalla  |