# USUARIOS
## Ver toda la lista de usuarios(GET)

> Se debe estar logeado para esta peticion

Parametros:
```
{ }
```
Dirección:
```
http://direccion_ip/api/v1/users
```

## Ver la información de un usuario especifico(GET)

> No aplica para la información de un doctor

> Se debe estar logeado para esta peticion

Parametros:
```
{ id: Identificador del usuario(Diferente a documento) }
```
Dirección:
```
http://direccion_ip/api/v1/users/:id
```
***

***
# PACIENTES

## Ver la lista de todos los pacientes(GET)

Parametros:
```
{ }
```
Dirección
```
http://direccion_ip/api/v1/patients
```
Salida:
```
{"patients":
            [
              {
                "id":34,
                "name":"Carlos",
                "last_name":"Moreno",
                "document":"548",
                "birthdate":"1992-12-12T00:00:00.000Z",
                "gender":"MALE",
                "phone":"5555555",
                "type":"Patient"
              },
              {
                "id":35,
                "name":"Carlos",
                "last_name":"Moreno",
                "document":"134",
                "birthdate":"1992-12-12T00:00:00.000Z",
                "gender":"MALE",
                "phone":"5555555",
                "type":"Patient"
              },
              {
                "id":36,
                "name":"Carlos",
                "last_name":"Moreno",
                "document":"750",
                "birthdate":"1992-12-12T00:00:00.000Z",
                "gender":"MALE",
                "phone":"5555555",
                "type":"Patient"
              }
             ]
}
```

## Ver información de un paciente(GET)

Parametros
```
{ id: Identificador del paciente(Diferente al documento) }
```
Dirección
```
http://direccion_ip/api/v1/patients/#{@patient.id}
```
Salida:
```
{
  "name":"Carlos",
  "last_name":"Moreno",
  "document":"461",
  "birthdate":"1992-12-12T00:00:00.000Z",
  "gender":"MALE",
  "type":"Patient",
  "phone":"5555555",
  "email":"patient1@gmail.com",
  "additional_information_user":{
                                  "blood_type":"O+",
                                  "civil_status":"SOLTERO",
                                  "occupation":"PROFESOR",
                                  "live_with":["ESPOSA","HIJOS"],
                                  "religion":"AGNOSTICO",
                                  "companion":"ESPOSA",
                                  "place_of_birth":"TUNJA",
                                  "state":"CUNDINAMARCA",
                                  "municipality":"MUNICIPIO",
                                  "city":"BOGOTA D.C.",
                                  "address":"Avenida siempre viva 123",
                                  "cellphone":"3124444444",
                                  "ethnicity":"NINGUNA",
                                  "education_level":"UNIVERSITARIA"
                                }
}
```