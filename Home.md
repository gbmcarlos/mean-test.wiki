# MEAN Test

## Planificacion y estimacion

### Paso 1: 2 + 2 horas

#### Investigar su API: 0.5 hora

* Determinar que es cada parametro, y cuales son sus opciones y constraints.
* Determinar cambios en el path de la url

#### Disenyar el model: 0.5 horas
* Caracteristicas y taxonomias del modelo

#### Diseño básico de las vistas y del wrapper: 0.5 hora
* Determinar vistas y comportamiento
* Disenyar correspondencia de url y parametros y determinar rango de valores

#### Disenyar estructura basica del proyecto: 0.5 horas
* Determinar bundles, controladores, servicios, repositorios, y configuraciones

Extra: 2 horas

### Paso 2: 21 + 3 horas

#### Montar entorno: 2 horas
* Montar entorno, repositorio y documentacion del mismo

#### Implementar wrapper de la api: 3 horas
* Controladores y parametrizacion

#### Implementar vistas: 2 horas
* Maquetacion y disenyo

#### Funcionalidad basica en las vistas: 4 horas
* Angular y conexion minima con el backend

#### Busqueda minima funcional: 2 horas
* Composicion de la url y conexion con el wrapper

#### Filtrado y sorting: 4 horas
* Manejo de colecciones con angular y actualizacion de la busqueda

#### Perfeccionamiento: 4 horas

Extra: 3 horas

### Paso 3: 8 + 2 horas

#### Disenyo de la base de datos: 2 horas

#### Entorno y conexion a la base de datos: 2 horas

#### Integracion de las estadisticas: 4 horas

Extra: 2 horas

## Documentacion:

### Api investigation:

HTTP Get http://www.souqalmal.com/api/product

```
‘apiCountry’: default ‘ae’, mandatory
‘apiLanguage’: default ‘en’, mandatory
‘categoryId’: default ‘543857a388de100000ae90bb’, (credit cards), mandatory
‘filter’: url-encoded json:
filter:
{
  "quickFilter": [
    "islamic_finance",
    "monthly_fee",
    "cnl_product"
  ],
  "sort": "interestRate",
  "order": "ASC",
  "providers": [
    "543857e688de100000b05978",
    "543857e688de100000b059dd"
   ],
  "features": "balance-transfer",
  "category": "credit-cards",
  "userSalary": "10000",
  "email_address": "gbmcarlos2@gmail.com"
}
‘limit’
‘pageNum’: number page -1
‘order’: true o false
‘sort’: ‘interestRate’
```

Falta encontrar todas las opciones de algunos parametros, como providers y sort

### Model design:
```
{
   "_id": "",
   "timestamp": "",
   "category": "",
   "sort": {
       "filter": "",
       "direction": ""
   },
   "pageNum": "",
   "filters": [],
   "results_number": "",
   "results": [],
   "email_address": “”
}
```
### Disenyo del Frontend:

Single page. Un panel superior para los parametros “sort”, “features”, “userSalary”, “email_address”. Dos paneles a la izquierda, uno para los “quick_filters” y otro debajo para los “providers”. Disenyo de la presentacion del producto similar al original, basico.

### Disenyo del wrapper

Un solo punto de accesso que rediriga la peticion a la API original y devuelva el resultado. En el front se extraeran los datos necesarios. Al final, ser filtraran y eliminaran los que no se usen.

### Disenyo del proyecto

Estructur vertical. Dos bundles en el back, uno para el wrapper y otro para las stats en la db. Otro bundle en el front end para el comparador.

Back: Dos bundles, uno para el wrapper y otro para las stats. El wrapper sera un servicio en si, y las stats se insertaran el db a traves de un servicio que hara las veces de repositorio.

Front: un modulo para todo el front, controlador para los paneles de parametros y filtros y otro para los resultados y navegacion.
