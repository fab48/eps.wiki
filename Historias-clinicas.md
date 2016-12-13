## Crear una nueva historia

params
```
{
  user: Identificador de usuario,
  valuation_format: '{ "key1": "value1", "key2": "value2" }',
  evolution_format: '{ "key1": "value1", "key2": "value2" }',
  format_not_pos: '{ "key1": "value1", "key2": "value2" }',
}
```
> Nota: Las llaves y los valores en los diccionarios para valuation_format, evolution_format, format_not_pos debe ir en comillas dobles.

Dirección
```
http://direccionIp/api/v1/histories
```

Salida:
```
Exitosa: 

{ 
  "status":"ok", 
  "message":"Historia creada exitosamente"
}

Error: 

{
  status: "error", 
  message: "La historia no pudo ser creada" 
}
```