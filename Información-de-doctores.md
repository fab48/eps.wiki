## Ver la lista de doctores(GET)

> Se debe estar logeado para esta peticion

Parametros:
```
{ }
```
Dirección:
```
http://direccion_ip/api/v1/doctors
```
Salida
```
{
  "doctors" => [
                 {
                   "id"=>5, 
                   "speciality"=>"GENERAL", 
                   "medical_license"=>"123321", 
                   "schedule"=>"7 AM - 4 PM", 
                   "worked_days"=>["LUNES", "MIERCOLES", "VIERNES"], 
                   "user" => { 
                               "name"=>"Carlos", 
                               "last_name"=>"Moreno", 
                               "document"=>"984", 
                               "birthdate"=>"1990-12-12T00:00:00.000Z", 
                               "gender"=>"MALE", 
                               "phone"=>"5555555", 
                               "type"=>nil
                              }
                 }, 
                 {
                   "id"=>6, 
                   "speciality"=>"GENERAL", 
                   "medical_license"=>"123321", 
                   "schedule"=>"7 AM - 4 PM", 
                   "worked_days"=>["LUNES", "MIERCOLES", "VIERNES"], 
                   "user" => {
                               "name"=>"Carlos", 
                               "last_name"=>"Moreno", 
                               "document"=>"925", 
                               "birthdate"=>"1990-12-12T00:00:00.000Z", 
                               "gender"=>"MALE", 
                               "phone"=>"5555555", 
                               "type"=>nil
                              }
                 }
               ]
 }
```

## Ver la información de un doctor especifico (PETICIÓN GET)

> Se debe estar logeado para esta petición

Parámetros:
```
{
  id: Identificador del doctor(Diferente de la licencia y el documento)
}
```
Dirección:
```
http://direccion_ip/api/v1/doctors/:id
```
Salida:
```
{
  "id":20,
  "speciality":"GENERAL",
  "medical_license":"123321",
  "schedule":"7 AM - 4 PM",
  "worked_days":["LUNES","MIERCOLES","VIERNES"],
  "user": {
            "name":"Carlos",
            "last_name":"Moreno",
            "document":"1000",
            "birthdate":"1990-12-12T00:00:00.000Z",
            "gender":"MALE",
            "phone":"5555555"
          }
}
```