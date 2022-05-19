## Identificación

| Campo | Información|
| -----| ---- |
| Nombre | Actualizar datos de una venta |
| Descripción | Actualizar los datos asociados a una venta. Primero se pide obligatoriamente: Número de identificación. Posteriormente el usuario podrá modificar opcionalmente los siguientes datos: Nombre completo, valor pagado, Número de piso y apartamento. |
| Datos entrada| Número de identificación, Nombre completo (opcional), valor pagado (opcional), número de piso (opcional), número de apartamento (opcional) |
| Datos salida| Mensaje de confirmación de actualización de la venta. |
| Actor | usuario |
| Requerimiento  base  | RQ02 |
| Precondiciones  | N/A |
| Postcondiciones | N/A |
| Mockup| ![consultar](https://user-images.githubusercontent.com/79616003/162097218-9a886325-ccc5-43b1-89fb-d74f7ef60302.png)![actualizar_venta](https://user-images.githubusercontent.com/79616003/162097107-6cb71442-ac9b-4f43-8675-569c1d4404dc.png) |
| Autor | Jonathan David Salcedo Diaz - 06/04/2022 |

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
| | 10. Validar que el piso y número de apartamento sean diferentes en comparación a las demás ventas. |
| | 11. Si el saldo restante es igual a cero, cambiar el estado de la venta a "vendido". |
| | 12. Mensaje de confirmación de actualización de la venta. |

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
| 10. El piso y número de apartamento coinciden con otra venta. | 10.1 Mensaje en pantalla "El apartamento escogido pertenece a otra venta." |
| | 10.2 Volver a la pantalla de modificación de datos de la venta. |