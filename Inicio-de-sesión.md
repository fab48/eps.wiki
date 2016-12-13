
## Inicio de sesion (PETICION POST)

Parametros:
```
{
  email: "example@email.com",
  password: "password"
}
```
Dirección:
```
http://direccion_ip/api/v1/auth/sign_in
```
Salida:
```
{
  "id":78,
  "provider":"email",
  "uid":"patient1@gmail.com",
  "name":"Carlos",
  "nickname":null,
  "image":null,
  "email":"patient1@gmail.com",
  "created_at":"2016-12-13T12:12:58.175Z",
  "updated_at":"2016-12-13T12:12:58.380Z",
  "last_name":"Moreno",
  "document":"265",
  "position":null,
  "gender":"MALE",
  "birthdate":"1992-12-12T00:00:00.000Z",
  "phone":"5555555",
  "cite_id":null,
  "doctor_id":null
}
```