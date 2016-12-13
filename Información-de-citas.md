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