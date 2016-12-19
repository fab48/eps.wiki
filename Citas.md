## Crear cita(POST)

> Se debe estar logeado para esta peticion

```
{
  patient_id: patient.id,
  doctor_id: doctor.id,
  date_cite: "2016-12-12 10:00",
  end_cite: "2016-12-12 10:20",
  authorized: booleano,
  valuation: booleano
}
```
Dirección:
```
http://direccion_ip/api/v1/cites
```

Salida exitosa
```
{ 
  status: "ok", 
  message: "cita registrada exitosamente" 
}
```
Salida por error
```
{
  status: "error", 
  message: "la cita no pudo ser asignada" 
}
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
