
| Campo| Información|
| -----| ---- |
| Autor | Juan Esteban Gómez  |
| Nombre | conexión a base de datos |
| Descripción | Mostrar la información del inventario con el siguiente formato: código, nombre, fecha de vencimiento, la fecha de registro , valor de cada producto , la cantidad comprada y la cantidad disponible|
| Datos entrada| código, nombre, fecha de vencimiento, la fecha de registro y valor de cada producto , la cantidad comprada y la cantidad disponible. |
| Datos salida| N/A |
| Actor | usuario |
| Requerimiento  base  | RQ_001|
| Precondiciones  | Tener la base de datos y la tabla para poder realizar el registro |
| Postcondiciones | N/A |
| Mockup| Muestra de la tabla ![tabla de Excel](https://user-images.githubusercontent.com/72029740/116322226-382c9e00-a781-11eb-8442-1745eaacd482.PNG) |

## Flujo

| Actor | Sistema|
| -----| ---- |  
| | 1. busca la base de datos  |
| | 2. se conecta a la base de datos |
| | 3. muestra la información de la base de datos|
| | 4. Mostrar en pantalla el mensaje de éxito |

## Excepciones

| Paso | Solución|
| -----| ---- |
| 2. No hay ninguna base de datos | |
|  |2.1. Mensaje en pantalla "no se encontró la base de datos" |
|  |  2.2. Volver a la ventana principal |

