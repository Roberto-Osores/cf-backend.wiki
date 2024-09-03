# Registro de nuevo Usuario
Crea un nuevo usuario en base a los datos proporcionados.

## Authentication
No requiere authentication.

## URL
`POST /api/users`

## Request Data
| Parameter |   Type  | Description | Requirement Type |
| --- | --- | --- | --- |
| name | string | Nombre/s del usuario. | Requerido |
| lastname | string | Apellido/s del usuario. | Requerido |
| email | string | Correo electrónico del usuario. | Requerido |
| password | string | Contraseña elegida por el usuario. | Requerido |

## Ejemplo de Request
`{
  "name": "John",
  "lastname": "Doe",
  "email": "johndoe@gmail.com",
  "password": "strongpassword"
}`

## Response Data

| Parameter |   Type  | Description |
| --- | --- | --- |
| name | string | Nombre/s del usuario registrado. |
| lastname | string | Apellido/s del usuario registrado. |
| email | string | Correo electrónico del usuario registrado. |

## Ejemplo de Response

`{
  "name": "string",
  "lastname": "string",
  "email": "string"
}`