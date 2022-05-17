## Identificación

| Campo | Información|
| -----| ---- |
| Nombre | Almacenar ventas. |
| Descripción | Guardar en un archivo binario, una lista que contenga las ventas registradas. |
| Datos entrada| Lista de ventas registradas |
| Datos salida| N/A |
| Actor | usuario |
| Requerimiento  base  | RQ01 |
| Precondiciones  | N/A |
| Postcondiciones | N/A |
| Autor | Jonathan David Salcedo Diaz - 13/05/2022 |

***

## Flujo

| Actor | Sistema|
| -----| ---- |
| 1. Registrar una venta. | 2. Validar que las nuevas ventas registradas contengan un apartamento diferente a las ya existentes. |
| | 3. Guardar la lista de ventas. |
***

## Excepciones

| Paso | Solución|
| -----| ---- |
| 2. El apartamento coincide en 2 ventas diferentes. | 2.1 No guardar la nueva venta registradas. |
| | 2.2 Mostrar mensaje en pantalla "El apartamento ya ha sido apartado anteriormente." |