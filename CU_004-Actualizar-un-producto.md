### Generar un reporte 
## Identificación

| Campo| Información|
| -----| ---- |
| Autor | Juan Esteban Gómez  |
| Nombre | Actualizar un producto |
| Descripción | Debe poder actualizar un producto del inventario a través del código del producto solicitando los nuevos datos que son los siguientes: nombre del producto, fecha de vencimiento del producto, la fecha de registro y valor de cada producto y la cantidad comprada; luego de haber registrado los nuevos datos se actualizará pulsando un botón   |
| Datos entrada| Código, nombre, fecha de vencimiento, la fecha de registro y valor de cada producto y la cantidad comprada |
| Datos salida| N/A |
| Actor | Usuario |
| Requerimiento  base  | RQ_004|
| Precondiciones  | Tener la base de datos y la tabla para poder actualizar el registro |
| Postcondiciones | N/A |
| Mockup| ![mockupRegistro](https://user-images.githubusercontent.com/72029740/118027808-f7f42080-b327-11eb-99c5-55c7e04bf011.PNG) |

## Flujo

| Actor | Sistema|
| -----| ---- |
| 1. Llena los campos de registro |  |
| 2. Hace "Click" en el botón actualizar | |
| | 3. Validar que los datos no están vacíos  |
| | 4. Validar que los datos correspondan al tipo de dato solicitado |
| | 5. Conectar con la tabla y la base de datos  |
| | 6. Registrar los datos en la tabla de la base de datos   |

## Excepciones

| Paso | Solución|
| -----| ---- |
| 3. Todos los campos están vacíos  | |
|  |  3.1. No guarda los datos registrados |
|  |  3.2. Mensaje en pantalla "algún campo está vacío |
|  |  3.2. Volver a la ventana principal|
| 4. Se digita una letra en un campo numérico   | |
|  | 4.1. Mensaje en pantalla "Se digitó una letra en un campo de tipo numérico "|
|  | 4.2. Volver a la ventana principal |
| 5. No se conecta a la base de datos | |
|  | 5.1 Mensaje en pantalla "No se pudo realizar la conexión a la base de datos o a la tabla "|
|  | 5.2 Volver a la ventana principal |