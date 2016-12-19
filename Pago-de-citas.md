## Para pagar un valor x a de una cita(POST)

Parámetros:
```
{ 
  cite_id: cite.id, 
  amount: valor o monto
}
```

Dirección
```
http://direccionIp/api/v1/cites/:cite.id/payments
```

Salida exitosa
```
{
  status: "ok", 
  message: "Pago registrado exitosamente" 
}
```

Salida por errores:
> Si la cita no existe

```
{
  status: "error", 
  message: "Error en el id de la cita" 
}
```

> Otro error

```
{
  status: "error", 
  message: "Error al registrar el pago" 
}
```