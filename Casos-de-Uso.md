## Listado general de casos de uso

| Código| Nombre corto | Prioridad | 
|-------------------------|---------------|-------------------------|
| [CU01](CU01-crear-cita) | Crear Cita.   | Alta | 

***

| Campo | Información|
| -----| ---- |
| Nombre | Crear nueva compra de apartamento |
| Descripción | Crear una nueva compra con los siguientes datos: nombre completo del cliente, identificación del cliente, valor pagado, piso y número de apartamento, valor del apartamento ($150 millones, $180 millones, $200 millones) |
| Datos entrada| nombre completo del cliente, identificación del cliente, valor pagado, piso y número de apartamento, valor del apartamento |
| Datos salida| N/A |
| Actor | usuario |
| Requerimiento  base  | RQ01|
| Precondiciones  | N/A|
| Postcondiciones | N/A |
| Mockup| ![Mesa de trabajo – 1](https://user-images.githubusercontent.com/79616003/160504738-3a935677-466b-4ebc-b8a9-a18d73cfff65.png)|

***

## Flujo

| Actor | Sistema|
| -----| ---- |
| 1. Registrar los datos entrada |  |
| 2. Hacer click sobre botón "Guardar"| 3. Validar que los datos no estén vacíos.  |
| | 4. Validar que el valor de número de piso este entre 1 y 24.|
| | 5. Validar que el numero de apartamento sea entre 01 y 10. |
| | 6. Validar que el valor del apartamento sea $150 millones, $180 millones o $200 millones. |
| | 7. Generar el mensaje de creación de la venta. |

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
| 6. El valor del precio del apartamento no coincide con ninguna de las opciones | 6.1. No almacenar venta |
|  | 6.2. Mensaje en pantalla "El precio del apartamento debe ser: $150 millones, $180 millones o $200 millones." |
|  | 6.3. Volver a la pantalla de crear venta |