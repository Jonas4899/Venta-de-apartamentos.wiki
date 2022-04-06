## Identificación

| Campo | Información|
| -----| ---- |
| Nombre | Consultar información de una venta |
| Descripción | Consultar la información de una venta requiriendo obligatoriamente: Número de identificación |
| Datos entrada| Número de identificación |
| Datos salida| Mensaje que contiene: Nombre completo del cliente, número de piso, número de apartamento, valor del apartamento, valor pagado y el saldo. |
| Actor | usuario |
| Requerimiento  base  | RQ02 |
| Precondiciones  | N/A |
| Postcondiciones | N/A |
| Mockup|  |
| Autor | Jonathan David Salcedo Diaz - 28/03/2022 |

***

## Flujo

| Actor | Sistema|
| -----| ---- |
| 1. Registrar los datos entrada |  |
| 2. Pulsar sobre botón "Consultar"| 3. Validar que los datos no estén vacíos. |
| | 4. Buscar la venta que coincida con el valor registrado por el usuario. |
| | 5. Mensaje que contiene: Nombre completo del cliente, número de piso, número de apartamento, valor del apartamento, valor pagado y el saldo. |

***

## Excepciones

| Paso | Solución|
| -----| ---- |
| 3. Los datos son vacíos | 3.1. No almacenar venta |
|  | 3.2. Mensaje en pantalla "Datos vacíos." |
|  | 3.3. Volver a la pantalla de crear venta |
| 4. El valor registrado no coincide con ninguna venta. | 4.1. Mensaje en pantalla "No se ha encontrado venta asociada a la identificación ingresada". |
|  | 4.3. Volver a la pantalla de inicio. |