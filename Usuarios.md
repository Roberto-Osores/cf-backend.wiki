# Registro de nuevo Usuario
Crea un nuevo usuario en base a los datos proporcionados.

## Authentication
No requiere authentication.

## URL
`POST /api/users`

## Request Data
| Parametro |   Tipo  | Descripcion | Requerido? |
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

| Parametro |   Tipo  | Descripcion |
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

***
***

# Login Usuario / Ingreso de Usuario
Recibe como request el correo electrónico y contraseña del usuario; lo compara con los valores de la base de datos y en caso de encontrar una coincidencia, envía un token JWT en la response.

## Authentication
No requiere authentication. Como response exitosa envía un token JWT.

## URL
`POST /api/users/login`

## Request Data
| Parametro |   Tipe  | Description | Requerido? |
| --- | --- | --- | --- |
| email | string | Correo electrónico del usuario. | Requerido |
| password | string | Contraseña del usuario. | Requerido |

## Ejemplo de Request
`{
  "email": "johndoe@gmail.com",
  "password": "strongpassword"
}`

## Response Data

| Parametro |   Tipo  | Descripcion |
| --- | --- | --- |
| token | Bearer Auth | Token JWT |

## Ejemplo de Response

`{
  "name": "string",
  "lastname": "string",
  "email": "string"
}`

***
***

#Detalles de Usuario
Recibe como request el token y envía en la response los datos del usuario

## Authentication
Requiere authentication.

## URL
`POST /api/users/details`

## Request Data
| Parameter |   Type  | Requerido? | Descripcion |
| --- | --- | Requerido | --- |
| token | Bearer Auth | Token JWT |

## Response Data

| Parameter |   Type  | Descripcion |
| --- | --- | --- |
| token | Bearer Auth | Token JWT |

## Ejemplo de Response

`{
  "id": 41,
  "name": "John",
  "lastname": "Doe",
  "email": "johndoe@gmail.com"
}`

***
***