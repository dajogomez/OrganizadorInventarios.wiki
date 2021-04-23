### recibir un documento de Excel
## Identificación

| Campo| Información|
| -----| ---- |
| Autor | Juan Esteban Gómez  |
| Nombre | recibir un documento de Excel |
| Descripción | Debe recibir un documento de Excel para que a través de el se pueda obtener la información para realizar el reporte y el seguimiento pertinente |
| Datos entrada| código, nombre, fecha de vencimiento, la fecha de registro y valor de cada producto y la cantidad comprada. |
| Datos salida| N/A |
| Actor | usuario |
| Requerimiento  base  | RQ_001|
| Precondiciones  | Tener un archivo de Excel para cargar con los siguientes datos: código, nombre, fecha de vencimiento, la fecha de registro y valor de cada producto y la cantidad comprada   . N/A|
| Postcondiciones | N/A |
| Mockup| Se llega haciendo click en el botón registrar viaje. ![Demo (1)](https://user-images.githubusercontent.com/54365595/115477272-32770b80-a209-11eb-8186-ea46ac5a2655.png)|

## Flujo

| Actor | Sistema|
| -----| ---- |
| 1. Registrar los datos entrada |  |
| 2. Hacer click sobre botón "Guardar"| 3. Validar que los datos no estén vacíos  |
| | 4. Validar que las fechas sean mayores a hoy|
| | 5. Persistir la información, y devolver mensaje de éxito |
| | 6. Mostrar en pantalla el mensaje de éxito |

## Excepciones

| Paso | Solución|
| -----| ---- |
| 3. Los datos no son vacíos | 3.1. No almaceno  |
|  | 3.2. Mensaje en pantalla "Datos vacíos"|
|  | 3.3. Volver a la pantalla de almacenar|
