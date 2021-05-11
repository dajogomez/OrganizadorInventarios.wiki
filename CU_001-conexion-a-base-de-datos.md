
| Campo| Información|
| -----| ---- |
| Autor | Juan Esteban Gómez  |
| Nombre | conexión a base de datos |
| Descripción | Debe hacer una conexión a una base de datos en donde se va a encontrar la información para realizar el reporte y el seguimiento pertinente |
| Datos entrada| código, nombre, fecha de vencimiento, la fecha de registro y valor de cada producto , la cantidad comprada y la cantidad disponible. |
| Datos salida| N/A |
| Actor | usuario |
| Requerimiento  base  | RQ_001|
| Precondiciones  | Tener una base de datos con los siguientes campos: código, nombre, fecha de vencimiento, la fecha de registro y valor de cada producto , la cantidad comprada y la cantidad disponible . N/A|
| Postcondiciones | N/A |
| Mockup| Muestra de la tabla ![tabla de Excel](https://user-images.githubusercontent.com/72029740/116322226-382c9e00-a781-11eb-8442-1745eaacd482.PNG) |

## Flujo

| Actor | Sistema|
| -----| ---- |
| 1. crea la base de datos |  |
| | 2. busca la base de datos  |
| | 3. verifica que la base exista |
| | 4. Mostrar en pantalla el mensaje de éxito |

## Excepciones

| Paso | Solución|
| -----| ---- |
| 2. No hay ninguna base de datos |2.1. Mensaje en pantalla "no se encontró la base de datos" |
|  |  2.2. Volver a la ventana principal |

