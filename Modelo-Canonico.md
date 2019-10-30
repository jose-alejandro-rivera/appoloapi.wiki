A continuación se indican las definiciones de arquitectura y funcionamiento de los servicios expuestos por el backend en Node JS para el proyecto de appolo.

### Definición de Escritura

Variables globales: se definen aquellas variables que deben ser transversales en la aplicación , estas serian : Fecha y Usuario.

Nombre de variables: se manejan en español y asociadas al nombre que se encuentra en el modelo , se sigue la notación de que la primera palabra sera en minúscula y la segunda empieza por mayúscula. Ejemplo : procesoAnterior, flujo, paso, etc.

url o Endpoint : para el consumo de servicios se establece colocar la primera palabra en minúscula y la separación con guion bajo _ . Ejemplo: listar_campos,crear_flujo.

### Definición de Estructura
La estructura esta definida por controladores principales donde estan los metodos correspondientes segun sea requerido por el modelo, estos controladores a su vez tienen un archivo de rutas. Los controladores se definen como : 

* Utilitarios
* Flujo
* Paso
* Proceso
* Atención
* Cuestionario

Se tiene  aclara que en el controlador de utilitarios se desarrollan los servicios que pueden ser utilizados por otros, como : obtenerPorId, busquedaPorAtributo, ListaActivos.


# Servicios REST API
Dependiendo del abiente en el que se corra el servicio:
http://localhost:3000/appolo/

##Lista de Servicios

http://localhost:3000/appolo/crear_flujo (GET : información de categorías y flujo paso)
http://localhost:3000/appolo/crear_categoria_flujo (POST : crea una nueva categoría)

EX: 
Creación de un Flujo 

Servicio que liste los flujo pasos y las categorías de flujo.
Servicio de Creación de un flujo

Creación de un paso

Servicio que liste lo cuestionarios y procesos.
Servicio de registro de un paso.

### Proceso

Tipo Servicios: GET

EndPoint : /listaProcesos

Response : 
```json
{ 
   "Procesos":[ 
      { 
         "Id_Proceso":1,
         "NomProceso":"revision de tipo de cable",
         "Descripcion":"verificacion del servicio contratado por el cliente",
         "TipoServicio":"POST",
         "Servicio":"localhot:300\/getService",
         "Request":"",
         "Activo":true,
         "Fecha":"2019-10-29T17:07:00",
         "Usuario":"login"
      }
   ]
}
```


Tipo Servicios: POST

EndPoint : /crearProceso

Request : 
```json

      { 
         "NomProceso":"revision de tipo de cable",
         "Descripcion":"verificacion del servicio contratado por el cliente",
         "TipoServicio":"POST",
         "Servicio":"localhot:300\/getService",
         "Request":"",
         "Activo":true,
         "Fecha":"2019-10-29T17:07:00",
         "Usuario":"login"
      }
```


### Campo

Tipo Servicios: GET

EndPoint : /listaCampos

Response : 
```json
{ 
   "Campos":[ 
      { 
         "Id_Campo":1,
         "NomCampo":"Ciudad",
         "Descripcion":"Lugar perteneciente a un pais",
         "Tipo":"String",
         "Longitud":60,
         "Fecha":"2019-10-30T08:43:43.530",
         "Usuario":"login"
      }
   ]
}
```


Tipo Servicios: POST

EndPoint : /crearCampo

Request: 
```json
       { 
         "NomCampo":"Ciudad",
         "Descripcion":"Lugar perteneciente a un pais",
         "Tipo":"String",
         "Longitud":60,
         "Fecha":"2019-10-30T08:43:43.530",
         "Usuario":"login"
      }
```

### Cuestionario

Tipo Servicios: GET

EndPoint : /listaCuestionarios

Response : 
```json
{ 
   "Cuestionarios":[ 
      { 
         "Id_Cuestionario":1,
         "NomCuestionario":"Formulario de Ingreso",
         "Descripcion":"Es llenado en la instalacion de un nueo cliente",
         "Activo":true,
         "Fecha":"2019-10-30T08:53:00",
         "Usuario":"login"
      }
   ]
}
```


Tipo Servicios: POST

EndPoint : /crearCuestionario

Request: 
```json
       { 
         "NomCuestionario":"Formulario de Ingreso",
         "Descripcion":"Es llenado en la instalacion de un nueo cliente",
         "Activo":true,
         "Fecha":"2019-10-30T08:53:00",
         "Usuario":"login"
      }
```



















