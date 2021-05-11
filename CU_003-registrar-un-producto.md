### Generar un reporte 
## Identificación

| Campo| Información|
| -----| ---- |
| Autor | Juan Esteban Gómez  |
| Nombre | Registrar un producto |
| Descripción | Debe poder registrar nuevos productos al inventario pidiendo los siguientes datos: código, nombre, fecha de vencimiento, la fecha de registro y valor de cada producto y la cantidad comprada  |
| Datos entrada| código, nombre, fecha de vencimiento, la fecha de registro y valor de cada producto y la cantidad comprada |
| Datos salida| N/A |
| Actor | Usuario |
| Requerimiento  base  | RQ_002|
| Precondiciones  | Tener un archivo de Excel para cargar con los siguientes campos: código del producto, nombre del producto, fecha de vencimiento, valor de cada producto y la cantidad comprada    . N/A|
| Postcondiciones | N/A |
| Mockup| ![Actualizacion](https://user-images.githubusercontent.com/72029740/116322504-d9b3ef80-a781-11eb-8c85-ab9c1235ac3c.PNG) |

## Flujo

| Actor | Sistema|
| -----| ---- |
| 1. llena los campos de registro |  |
| 2. hace "Click" en el botón actualizar | |
| |3. validar que los datos no están vacíos  |
| | 4. validar que los datos correspondan al tipo de dato solicitado |
| | 5. guarda los datos registrados en el archivo de Excel  |

## Excepciones

| Paso | Solución|
| -----| ---- |
| 3. Todos los campos están vacíos  | |
|  |  3.1. No guarda los datos registrados |
|  |  3.2. Mensaje en pantalla "Los campos están vacíos |
|  |  3.2. Volver a la ventana principal|
| 4. Se digita una letra en un campo numérico   | |
|  | 4.1. Mensaje en pantalla "Alguno de los datos digitados en los campos no corresponde al tipo de dato solicitado "|
|  |  4.2. Volver a la ventana principal |