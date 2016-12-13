## Crear una nueva historia(POST)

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

## Ver una historia clinica(GET)

Parametros
```
{ id: Identificador de la historia clinica }
```

Dirección
```
http://direccionIp/api/v1/histories/:id
```

Salida:
```
{
  "id": Identificador de la historia,
  "valuation_format":{
                       "key1":"val1",
                       "key2":"val2"
                      },
  "evolution_format":{
                       "key1":"val1",
                       "key2":"val2"
                      },
  "format_not_pos":{
                     "key1":"val1",
                     "key2":"val2"
                   },
  "user_id": Identificador del usuario al que pertenece la historia
}
```

## Ver todas las historias de un paciente(GET)

Parametros:
```
{ id: Identificador del usuario }
```
Dirección
```
http://direccionIp/api/v1/histories_patients/:id
```
Salida
```
{
  "histories":[
                {
                  "id":20,
                  "valuation_format":{
                                       "key1":"val1",
                                       "key2":"val2"
                                     },
                  "evolution_format":{
                                       "key1":"val1",
                                       "key2":"val2"
                                     },
                  "format_not_pos":{
                                     "key1":"val1",
                                     "key2":"val2"
                                   },
                  "user_id":112
                },
                {
                  "id":21,
                  "valuation_format":{
                                       "key1":"val1",
                                       "key2":"val2"
                                     },
                  "evolution_format":{
                                       "key1":"val1",
                                       "key2":"val2"
                                     },
                  "format_not_pos":{
                                     "key1":"val1",
                                     "key2":"val2"
                                   },
                  "user_id":112
                }
              ]
}
```