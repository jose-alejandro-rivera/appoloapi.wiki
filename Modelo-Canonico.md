A continuación se indican las definiciones de arquitectura y funcionamiento de los servicios expuestos por el backend en Node JS para el proyecto de appolo.

### Definición de Escritura

Variables globales: se definen aquellas variables que deben ser transversales en la aplicación , estas serian : Fecha y Usuario.

Nombre de variables: se manejan en español y asociadas al nombre que se encuentra en el modelo , se sigue la notación de que la primera palabra sera en minúscula y la segunda empieza por mayúscula. Ejemplo : procesoAnterior, flujo, paso, etc.

Url o Endpoint : para el consumo de servicios se establece colocar la primera palabra en minúscula y la separación con slash /, la primera palabra indicara la  palabra la entidad a la que corresponde y la segunda palabra la acción que realiza. Ejemplo: campos/listar,flujo/crear.

### Definición de Estructura
La estructura esta definida por controladores principales donde están los métodos correspondientes según sea requerido por el modelo, estos controladores a su vez tienen un archivo de rutas. Los controladores se definen como : 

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

## Lista de Servicios

http://localhost:3000/appolo/flujo (GET : información de categorías y paso)
http://localhost:3000/appolo/flujo/crear (POST: información de acuerdo a la trama del flujo)
http://localhost:3000/appolo/flujo/listar (GET: listado de flujos creados, debe incluir la categoría y el flujo paso asociado)
http://localhost:3000/appolo/categoria/flujo/crear (POST : crea una nueva categoría)
http://localhost:3000/appolo/categoria/flujo/listar (GET: listado de las categorías de flujo creadas)
http://localhost:3000/appolo/flujo/paso (GET: listado de flujos y pasos creados activo)
http://localhost:3000/appolo/flujo/paso/crear (POST : crea una nueva flujo paso)
http://localhost:3000/appolo/flujo/paso/listar (GET: listado de flujo paso, debe incluir el flujo y pasos asociados)
http://localhost:3000/appolo/paso (GET: listado de cuestionarios y procesos creados activo)
http://localhost:3000/appolo/paso/crear (POST : crea un nuevo paso)
http://localhost:3000/appolo/paso/listar (GET: listado de pasos, debe incluir proceso asociado y información de cuestionario , el cuestionario a su vez trae los pasos que tiene asociados)
http://localhost:3000/appolo/cuestionario/crear(POST : crea un nuevo cuestionario)
http://localhost:3000/appolo/cuestionario/listar (GET: listado de cuestionario)
http://localhost:3000/appolo/campo/crear(POST : crea un nuevo campo)
http://localhost:3000/appolo/campo/listar (GET: listado de campos)
http://localhost:3000/appolo/campo/lista/crear(POST : crea un nuevo campo lista)
http://localhost:3000/appolo/campo/lista/listar (GET: listado de capos de lista)
http://localhost:3000/appolo/proceso/crear(POST : crea un nuevo proceso)
http://localhost:3000/appolo/proceso/listar (GET: listado de proceso)

### Flujo
metodo: GET
Endpoint: http://localhost:3000/api/flujo/categorias
Response:
```json
[
    {
        "Id_CategoriaFlujo": 1,
        "NomCategoriaFlujo": "Instalacion de servicion fija",
        "Activo": true,
        "Fecha": "2019-10-31T09:34:00.000Z",
        "Usuario": "soporte"
    }
]
```

metodo: GET
Endpoint: http://localhost:3000/api/flujos/por/categorias/1
Response:
```json
{
        "Id_Flujo": 1,
        "NomFlujo": "Intalacion de Internet",
        "CodCategoriaFlujo": 1,
        "CodPaso_Inicial": 1,
        "Descripcion": "clientes nuevos con 50 canales",
        "Orden": 1,
        "Activo": true,
        "Fecha": "2019-10-31T09:54:00.000Z",
        "Usuario": "soporte"
    }
```

metodo: GET
Endpoint: http://localhost:3000/api/flujo/list/1
Response:
```json
```






### Por definir
metodo: GET
Endpoint: http://localhost:3000/appolo/flujo 
Response:
```json
{ 
   "status":200,
   "data":{ 
      "categorias":[ 
         { 
            "Id_CategoriaFlujo":1,
            "NomCategoriaFlujo":"Instalacion",
            "Activo":true,
            "Fecha":"2019-10-30T10:04:00.000Z",
            "Usuario":"soporte"
         }
      ],
      "pasos":[ 
         { 
            "Id_Paso":1,
            "NomPaso":"Paso uno",
            "Descripcion":"primer paso en el flujo",
            "Activo":true,
            "CodCuestionario":1,
            "CodProceso":1,
            "Fecha":"2019-10-30T14:19:00.000Z",
            "Usuario":"login"
         }
      ]
   }
}
```


metodo: POST
Endpoint: http://localhost:3000/appolo/flujo/crear 
Request:
```json
      {
         "NomFlujo":"Instalacion de Internet",
         "CodCategoriaFlujo":1,
         "CodPaso_Inicial":1,
         "Descripcion":"proceso realizado en casa",
         "Orden":1,
         "Activo":true,
         "Fecha":"2019-10-30T16:07:00",
         "Usuario":"soporte"
      }
```
Response:
```json

{
    "status": 200,
    "msg": "registro creado exitosamente"
}

{
    "status": 201,
    "msg": "Error al realizar la consulta"
}

{
    "status": 500,
    "msg": "Error"
}
```
metodo: GET
Endpoint: http://localhost:3000/appolo/flujo/lista
Response:
```json
[  
{ 
   "NomFlujo":"Instalacion de Internet",
   "CategoriaFlujo":{ 
      "Id_CategoriaFlujo":1,
      "NomCategoriaFlujo":"Instalacion",
      "Activo":true,
      "Fecha":"2019-10-30T10:04:00.000Z",
      "Usuario":"soporte"
   },
   "Paso_Inicial":{ 
      "Id_Paso":1,
      "NomPaso":"Paso uno",
      "Descripcion":"primer paso en el flujo",
      "Activo":true,
      "CodCuestionario":1,
      "CodProceso":1,
      "Fecha":"2019-10-30T14:19:00.000Z",
      "Usuario":"login"
   },
   "Descripcion":"proceso realizado en casa",
   "Orden":1,
   "Activo":true,
   "Fecha":"2019-10-30T16:07:00",
   "Usuario":"soporte"
}
]
```
### Proceso

Tipo Servicios: GET

EndPoint : http://localhost:3000/appolo/proceso/listar

Response : 
```json
{ 
   "status":200,
   "data":[ 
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



















