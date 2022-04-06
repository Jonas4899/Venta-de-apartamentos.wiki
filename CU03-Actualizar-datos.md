## Identificación

| Campo | Información|
| -----| ---- |
| Nombre | Actualizar datos de una venta |
| Descripción | Actualizar los datos asociados a una venta. Primero se pide obligatoriamente: Número de identificación. Posteriormente el usuario podrá modificar opcionalmente los siguientes datos: Nombre completo, valor pagado, Número de piso y apartamento. |
| Datos entrada| Número de identificación, Nombre completo (opcional), valor pagado (opcional), número de piso (opcional), número de apartamento (opcional) |
| Datos salida| Mensaje de confirmación de actualización de la venta. |
| Actor | usuario |
| Requerimiento  base  | RQ03 |
| Precondiciones  | N/A |
| Postcondiciones | N/A |
| Mockup|  |
| Autor | Jonathan David Salcedo Diaz - 06/04/2022 |

***

## Flujo

| Actor | Sistema|
| -----| ---- |
| 1. Registrar la identificación | |
| 2. Pulsar el botón actualizar. | 3. Buscar venta asociada con la identificación registrada. |
| | 4. Ir a pantalla para modificar los datos de la venta |
| 5. Registrar los datos que se deseen actualizar. | |
| 6. Pulsar el botón guardar. | 7. Validar que los datos no estén vacíos. |
| | 8. Actualizar los datos en la venta. |
| | 5. Mensaje de confirmación de actualización de la venta. |

***

## Excepciones

| Paso | Solución|
| -----| ---- |
| 3. Los datos son vacíos | 3.1. No almacenar venta |
|  | 3.2. Mensaje en pantalla "Datos vacíos." |
|  | 3.3. Volver a la pantalla de crear venta |
| 4. El valor registrado no coincide con ninguna venta. | 4.1. Mensaje en pantalla "El número de piso debe ser entre 1 y 24". |
|  | 4.3. Volver a la pantalla de inicio. |