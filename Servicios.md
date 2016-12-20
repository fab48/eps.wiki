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

## Ver todos los servicios(GET)

> se debe estar logrado para esta petición

Parametros
```
{ }
```

Dirección
```
http://direccionIp/api/v1/services
```

Salida:
```
{
  "services":[
    {   
      "id":Identificador,
      "name":"Nombre servicio"
    },  
    {   
      "id":96,
      "name":"FONOAUDIOLOGIA"
    },  
    {   
      "id":97,
      "name":"PSICOLOGIA"
    },  
    {   
      "id":98,
      "name":"GENERAL"
    },  
    {   
      "id":99,
      "name":"CARDIOLOGIA"
    }   
  ]
}
```