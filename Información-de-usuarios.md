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
