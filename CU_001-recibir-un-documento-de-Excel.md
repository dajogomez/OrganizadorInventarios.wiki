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
| Mockup| Muestra de la tabla 
![tabla de Excel](https://user-images.githubusercontent.com/72029740/116322226-382c9e00-a781-11eb-8442-1745eaacd482.PNG) |

## Flujo

| Actor | Sistema|
| -----| ---- |
| 1. guarda el archivo en la carpeta del proyecto |  |
| | 2. busca el archivo de Excel  |
| | 3. verifica que los datos estén diligenciados |
| | 4. Mostrar en pantalla el mensaje de éxito |

## Excepciones

| Paso | Solución|
| -----| ---- |
| 2. No hay ningún archivo |2.1. Mensaje en pantalla "no hay ningún archivo" |
|  |  2.2. Volver a la ventana principal |
| 3. El archivo está vacío  | 3.1. Mensaje en pantalla "el archivo está vacío "|
|  |  3.2. Volver a la ventana principal |
