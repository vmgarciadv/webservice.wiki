# Métodos POST y PUT para ingresar y modificar facultades
## Acción: Ingresar una nueva facultad
## Método: POST
## URL: http://localhost:8000/v1/faculties/
## Formato archivo JSON:
{

    "name": "Ingenieria",

    "description": "Facultad de ingenieria"

}
## Acción: Modificar una facultad
## Método: PUT
## URL: http://localhost:8000/v1/faculties/{id}/
## Formato archivo JSON:
{

    "id": 2,

    "name": "Ingenieria",

    "description": "Facultad de ingenieria"

}