## Crear cita(POST)

> Se debe estar logeado para esta peticion

```
{
  patient_id: patient_id,
  doctor_id: doctor_id,⋅
  date_cite: "2016-12-12 10:00",
  authorized: boolean(true o false)
}
```
Dirección:
```
http://direccion_ip/api/v1/cites
```

## Crear servicio(POST)

> Se debe estar logeado para esta peticion

Parametros:
```
{
  name: "FONOAUDIOLOGIA"⋅
}
```
Dirección:
```
http://direccion_ip/api/v1/services
```
