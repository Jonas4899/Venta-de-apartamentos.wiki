## Identificación

| Campo | Información|
| -----| ---- |
| Nombre | Almacenar ventas. |
| Descripción |  |
| Datos entrada|  |
| Datos salida|  |
| Actor | usuario |
| Requerimiento  base  | RQ01 |
| Precondiciones  | N/A |
| Postcondiciones | N/A |
| Mockup|  |
| Autor | Jonathan David Salcedo Diaz - 13/05/2022 |

***

## Flujo

| Actor | Sistema|
| -----| ---- |
| 1. Registrar la identificación | |
| 2. Pulsar el botón actualizar. | 3. Validar que los datos no sean vacíos. |
| | 4. Buscar venta asociada con la identificación registrada. |
| | 5. Ir a pantalla para modificar los datos de la venta |
| 6. Registrar los datos que se deseen actualizar. | |
| 7. Pulsar el botón guardar. | 8. Validar que los datos no estén vacíos. |
| | 9. Actualizar los datos en la venta. |
| | 10. Mensaje de confirmación de actualización de la venta. |

***

## Excepciones

| Paso | Solución|
| -----| ---- |
| 3. Los datos son vacíos | 3.1. Mensaje en pantalla "Datos vacíos." |
| | 3.2 Volver a la pantalla de inicio. |
| 4. El valor registrado no coincide con ninguna venta. | 4.1 Mensaje en pantalla "No se ha encontrado venta asociada a la identificación ingresada". |
|  | 4.3. Volver a la pantalla de inicio. |
| 8. Los datos son vacíos | 8.1 Mensaje en pantalla "Datos vacíos." |
| | 8.2 Volver a la pantalla de inicio. |