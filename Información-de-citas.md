## Ver toda la lista de citas(GET)

> Se debe estar logeado para esta petición

Parametros:
```
{ }
```
Dirección:
```
http://direccion_ip/api/v1/cites
```

## Eliminar una cita(DELETE)

Parametros:
```
{ id: Identificador de la cita }
```

Dirección:
```
http://direccion_ip/api/v1/cites/:id
```

Salida:
```
Exito:
{ 
  "status":"ok",
  "message":"La cita ya no se encuentra disponible"
}

Error:
{
  status: "error",
  message: "Error al cambiar el estado de la cita" 
}
```

## Ver las citas de un doctor(GET)

Parámetros:
```
{
  id: Identificador del doctor
}
```

Dirección:
```
http://direccionIp/api/v1/cites_doctors/:id
```

Salida:
```
{"user":
  [
    {   
      "id":41,
      "date_cite":"2020-12-12T10:00:00.000Z",
      "end_cite":"2020-12-12T09:50:00.000Z",
      "patient":
        {   
          "id":119,
          "provider":"email",
          "uid":"patient1@gmail.com",
          "name":"Carlos",
          "nickname":null,
          "image":null,
          "email":"patient1@gmail.com",
          "created_at":"2016-12-18T20:28:26.038Z",
          "updated_at":"2016-12-18T20:28:26.038Z",
          "last_name":"Moreno",
          "document":"891",
          "position":null,
          "gender":"MALE",
          "birthdate":"1992-12-12T00:00:00.000Z",
          "phone":"5555555",
          "cite_id":null,
          "doctor_id":null
        }   
      },  
      {   
      "id":42,
      "date_cite":"2020-12-12T10:00:00.000Z",
      "end_cite":"2020-12-12T09:50:00.000Z",
      "patient":
        {   
          "id":121,
          "provider":"email",
          "uid":"patient2@gmail.com",
          "name":"Carlos",
          "nickname":null,
          "image":null,
          "email":"patient2@gmail.com",
          "created_at":"2016-12-18T20:28:26.144Z",
          "updated_at":"2016-12-18T20:28:26.144Z",
          "last_name":"Moreno",
          "document":"275",
          "position":null,
          "gender":"MALE",
          "birthdate":"1992-12-12T00:00:00.000Z",
          "phone":"5555555",
          "cite_id":null,
          "doctor_id":null
        }   
    }   
  ]
}
```