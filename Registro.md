## Registro de usuario paciente (PETICION POST)
Parametros:
```
{⋅
  email: email,
  password: password,
  password_confirmation: password_confirmation,
  document: document,
  name: name,
  last_name: last_name,
  gender: gender,
  birthdate: birthdate,
  phone: phone,
  aditional_information: { 
                           blood_type: 'O+', 
                           civil_status: "soltero", 
                           occupation: "PROFESOR", live_with: ["vive con 1", "vive con 2"], 
                           religion: "religion", 
                           companion: "ESPOSA", 
                           place_of_birth: "Lugar de nacimiento",     
                           state: "DEPARTAMENTO", 
                           municipality: "MUNICIPIO", 
                           city: "CIUDAD", 
                           address: "DIIRECCION", 
                           cellphone: "3124444444", 
                           ethnicity: "ETNIA", 
                           education_level: "NIVEL DE EDUCACION"
                          }
}
```
Dirección:
```
http://direccion_ip/api/v1/auth/
```

## Registro de usuario doctor(PETICION POST)
Parametros:
```
{⋅
  email: "doctor@email.com",
  password: "12345678",
  password_confirmation: "12345678",
  document: "321321",
  type: "doctor",
  speciality: "GENERAL",
  medical_license: "123321",
  schedule: "7 AM - 4 PM",
  worked_days: [ "LUNES", "MIERCOLES", "VIERNES"]
}
```
Dirección:
```
http://direccion_ip/api/v1/auth/
```

## Registro de usuario administrador(PETICION POST)

Parametros:
```
{
  email: "admin@email.com",
  password: "12345678",
  password_confirmation: "12345678",
  document: "321321",
  type: "admin"
}
```
Dirección:
```
http://direccion_ip/api/v1/auth/
```

## Registro de usuario funcionario(PETICION POST)

Parametros:
```
{
  email: "functionary@email.com",
  password: "12345678",
  password_confirmation: "12345678",
  document: "321321",
  type: "functionary"
}
```
Dirección:
```
http://direccion_ip/api/v1/auth/
```

## Registro para un acudiente(PETICION POST)

Parametros:

```
{ 
  document: "321321", 
  name: "Juan", 
  last_name: "Perez", 
  address: "Avenida siempre viva 123", 
  relationship: "ESPOSA",  
  phone: "3333333"
  user: Id del usuario al que se quiere relacionar el acudiente
}
```

Dirección
```
http://direccionIp/api/v1/attendants
```

Salida 
```
{
  "status":"ok",
  "message":"Acudiente registrado exitosamente"
}
```