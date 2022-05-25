## Identificación

| Campo | Información|
| -----| ---- |
| Nombre | Consultar venta |
| Descripción | Consultar la información de una venta requiriendo obligatoriamente: Número de identificación |
| Datos entrada| Número de identificación |
| Datos salida| Tabla que contiene: Nombre completo del cliente, número de piso, número de apartamento, valor del apartamento, valor pagado, el saldo restante y el estado de la compra. |
| Actor | usuario |
| Requerimiento  base  | RQ01 |
| Precondiciones  | N/A |
| Postcondiciones | N/A |
| Mockup| ![ventana_consultar](https://user-images.githubusercontent.com/79616003/170363971-013c7369-2494-4c8a-b194-981f0b78a2c8.png) |
| Autor | Jonathan David Salcedo Diaz - 18/05/2022 |

***

## Flujo

| Actor | Sistema|
| -----| ---- |
| 1. Registrar los datos entrada |  |
| 2. Pulsar sobre botón "Consultar"| 3. Validar que los datos no estén vacíos. |
| | 4. Buscar la venta que coincida con la identificación registrada por el usuario. |
| | 5. Mostar tabla que contiene: Nombre completo del cliente, número de piso, número de apartamento, valor del apartamento, valor pagado, el saldo restante y el estado de la compra. |

***

## Excepciones

| Paso | Solución|
| -----| ---- |
| 3. Los datos son vacíos | 3.1 Mensaje en pantalla "Datos vacíos". |
|  | 3.2 Volver a la pantalla de inicio. |
| 4. El valor registrado no coincide con ninguna venta. | 4.1. Mensaje en pantalla "No se ha encontrado venta asociada a la identificación ingresada". |
|  | 4.3. Volver a la pantalla de inicio. |