# API

Ver [aquí](https://restfulapi.net/http-methods/) para un resumen de métodos REST.

## `/events`, `/waypoints`, `/areas`
GET, POST. 

POST requiere permisos de administrador.

## `/events/<id>`, `/waypoints/<id>`, `/areas/<id>`
GET, PUT, DELETE. 

PUT, DELETE requieren permisos de administrador.

## `/users`
GET, POST. Ambos requieren permisos de administrador.

## `/users/<id>`
GET, PUT, DELETE. Los tres requieren permisos de administrador.

## `/my_events`, `/my_classes`, `/my_friends`, `/contacts`, `/groups`, `/groups/<id>/members`
GET, POST. Ambos requieren que se haya iniciado sesión.

GET a `/groups/<id>/members` también requiere que el usuario actual sea miembro del grupo en cuestión. POST a `/groups/<id>/members` también requiere que el usuario actual sea el administrador del grupo en cuestión.

## `/my_events/<id>`, `/contacts/<id>`, `/groups/<id>`, `/groups/<id>/members/<member_id>`
GET, PUT, DELETE. Los tres requieren que se haya iniciado sesión. 

GET a `/groups/<id>` también requiere que el usuario actual sea miembro del grupo en cuestión.

PUT y DELETE a `/groups/<id>` también requieren que el usuario actual sea el administrador del grupo en cuestión.

GET a `/groups/<id>/members/<id>` también requiere que el usuario actual sea miembro del grupo en cuestión. PUT y DELETE a `/groups/<id>/members/<id>` también requieren que el usuario actual sea el administrador del grupo en cuestión.

## `/routes`

GET, POST. Ambos requieren permisos de administrador.

## `/routes/<id>`
GET, PUT, DELETE. Los tres requieren permisos de administrador.