# Bienvenidos a la wiki del subidor de notas. 

### Para listar las comisiones:

#### API
 * api/comision      
 * api/nota  

#### WEB
* notas
* comisiones

### Helpers API
Leer todas las notas
> http://alumnos.local/api/nota

Guardar en la API (vía post)

> http://alumnos.local/api/

Recibe los siguientes parámetros:
 * comision_id
 * alumno_id
 * nota

*** Cuando crea la nota, devuelve json (201)

*** En caso no encontrar alumnos o comisiones devuelve el error en json y un 404

### Helpers WEB

Leer todas las notas

> http://alumnos.local/notas

Leer todas las comisiones

> http://alumnos.local/comisiones



