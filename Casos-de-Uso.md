## Listado general de casos de uso

| Campo| Información|
| -----| ---- |
| Autor | Jonas4899 - 28/03/2022 |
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
| 2. Hacer click sobre botón "Guardar"| 3. Validar que los datos no estén vacíos  |
| | 4. Validar que la fecha de nacimiento menor a hoy|
| | 5. Validar la fecha de cita sea mayor a hoy|
| | 6. Validar el tipo de fecha según la edad del paciente|
| | 7. Generar el mensaje de creación de la cita. |

***

## Excepciones

| Paso | Solución|
| -----| ---- |
| 3. Los datos no son vacíos | 3.1. No almaceno  |
|  | 3.2. Mensaje en pantalla "Datos vacíos"|
|  | 3.3. Volver a la pantalla de crear cita|

