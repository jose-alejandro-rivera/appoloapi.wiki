A continuación se indican las definiciones de arquitectura y funcionamiento de los servicios expuestos por el backend en Node JS para el proyecto de appolo.

### Definición de Escritura

Variables globales: se definen aquellas variables que deben ser transversales en la aplicación , estas serian : Fecha y Usuario.

Nombre de variables: se manejan en español y asociadas al nombre que se encuentra en el modelo , se sigue la notación de que la primera palabra sera en minúscula y la segunda empieza por mayúscula. Ejemplo : procesoAnterior, flujo, paso, etc.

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

Response : 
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

Response : 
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





















