## Identificación

| Campo | Información|
| -----| ---- |
| Nombre | Crear nueva compra de apartamento |
| Descripción | Crear una nueva compra requiriendo obligatoriamente los siguientes datos: Nombre completo del cliente, tipo y número de identificación, cuota inicial (al menos el 10% del valor total del apartamento deseado), piso y número de apartamento |
| Datos entrada| Nombre completo del cliente, tipo y número de identificación del cliente, valor pagado, piso y número de apartamento |
| Datos salida| Tabla que contiene: Nombre completo del cliente, número de piso, número de apartamento, valor del apartamento y saldo restante. |
| Actor | usuario |
| Requerimiento  base  | RQ01|
| Precondiciones  | N/A|
| Postcondiciones | N/A |
| Mockup| ![mockup final](https://user-images.githubusercontent.com/79616003/160934676-74b297f2-af08-4fe9-96bc-0ec74806eae8.png) |
| Autor | Jonathan David Salcedo Diaz - 28/03/2022 |

***

## Flujo

| Actor | Sistema|
| -----| ---- |
| 1. Registrar los datos entrada |  |
| 2. Pulsar sobre botón "Guardar"| 3. Validar que los datos no estén vacíos.  |
| | 4. Validar que el valor de número de piso este entre 1 y 24.|
| | 5. Validar que el numero de apartamento sea entre 01 y 10. |
| | 6. Definir el valor del apartamento según el piso en el que se encuentre. Si el piso esta entre 1 y 8, el valor será $150 millones. Si el piso esta entre 9 y 16, el valor será $180 millones. Si el piso esta entre 17 y 24, el valor será $200 millones. |
| | 7. Validar que la cuota inicial sea superior o igual al 10% del valor total del apartamento escogido. |
| | 8. Calcular saldo a partir del valor del apartamento y el valor pagado por el cliente. |
| | 9. Mensaje que contiene: nombre completo del cliente, número de piso, número de apartamento, valor del apartamento y saldo |

***

## Excepciones

| Paso | Solución|
| -----| ---- |
| 3. Los datos son vacíos | 3.1. No almacenar venta |
|  | 3.2. Mensaje en pantalla "Faltan datos" |
|  | 3.3. Volver a la pantalla de crear venta |
| 4. El valor de número de piso esta fuera de rango| 4.1. No almacenar venta |
|  | 4.2. Mensaje en pantalla "El número de piso debe ser entre 1 y 24" |
|  | 4.3. Volver a la pantalla de crear venta |
| 5. El valor de número de apartamento esta fuera de rango | 5.1. No almacenar venta |
|  | 5.2. Mensaje en pantalla "El número de apartamento debe ser entre 1 y 10" |
|  | 5.3. Volver a la pantalla de crear venta |
| 7. La cuota inicial no es superior o igual al 10% del valor total del apartamento | 5.1. No almacenar venta |
|  | 5.2. Mensaje en pantalla "La cuota inicial debe ser superior o igual al 10% del valor total del apartamento." |
|  | 5.3. Volver a la pantalla de crear venta |