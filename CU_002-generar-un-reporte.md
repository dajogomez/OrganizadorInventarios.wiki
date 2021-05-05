### Generar un reporte 
## Identificación

| Campo| Información|
| -----| ---- |
| Autor | Juan Esteban Gómez  |
| Nombre | generar un reporte |
| Descripción | Debe generar un reporte donde se muestren los productos del inventario con el siguiente formato: código del producto / nombre del producto / cantidad disponible / cantidad de ventas / valor ventas totales del producto |
| Datos entrada| código del producto, nombre del producto, fecha de vencimiento, valor de cada producto y la cantidad comprada. |
| Datos salida| archivo txt |
| Actor | Usuario |
| Requerimiento  base  | RQ_002|
| Precondiciones  | Tener una base de datos para consultar con los siguientes datos: código del producto, nombre del producto, fecha de vencimiento, valor de cada producto y la cantidad comprada.   . N/A|
| Postcondiciones | N/A |
| Mockup| ![Reporte](https://user-images.githubusercontent.com/72029740/116322340-7de96680-a781-11eb-9f77-be225d74832e.PNG) ![txt](https://user-images.githubusercontent.com/72029740/116322454-bc7f2100-a781-11eb-860b-2eacec0b43eb.PNG) |

## Flujo

| Actor | Sistema|
| -----| ---- |
| 1. usa el botón para generar el reporte |  |
| | 2. busca la base de datos |
| | 3. verifica que los datos estén diligenciados |
| | 4. toma la información de la base de datos  |
| | 5. los guarda temporalmente  |
| | 6. crea un archivo txt  |
| | 7. pasa la información guardada al archivo txt  |

## Excepciones

| Paso | Solución|
| -----| ---- |
| 2. No hay ninguna base de datos |2.1. Mensaje en pantalla "no hay ningún archivo" |
|  |  2.2. Volver a la pantalla|
| 3. La base de datos está vacía  | 3.1. no guarda la información en el txt|
|  | 3.1. Mensaje en pantalla "la base de datos está vacía  " |
|  |  3.2. Volver a la ventana principal |