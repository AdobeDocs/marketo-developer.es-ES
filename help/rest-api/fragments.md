---
title: Fragmentos
feature: REST API
description: Utilice la API de REST de Marketo Asset para recuperar fragmentos, administrar su contenido y estado de aprobación e inspeccionar dependencias.
exl-id: 9dd532d1-1dd7-4581-86dd-1943fab66cbb
product_v2:
  - id: b27e5950-9033-45ac-9f86-eb22e567f615
    internal-label: Marketo Engage
feature_v2:
  - id: dca84292-69e9-4116-a575-667d31fa060d
    internal-label: APIs
subfeature_v2:
  - id: cf1396d8-ab85-4e93-b35d-d9b573024abf
    internal-label: REST APIs
role_v2:
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
source-git-commit: 653aace6d3cef4cb20c1e395a52bc85a03d2ee12
workflow-type: tm+mt
source-wordcount: '1401'
ht-degree: 8%
---
# Fragmentos

Los fragmentos son recursos de contenido reutilizables a los que otros recursos pueden hacer referencia, como correos electrónicos.

Consulte la [referencia de extremo de fragmento](https://developer.adobe.com/marketo-apis/api/asset#tag/Fragments-(New)) para obtener el esquema de API completo.

Los fragmentos creados con el nuevo diseñador de correo electrónico pueden aparecer en las respuestas de extremos de fragmentos v1, como [Obtener fragmentos](https://developer.adobe.com/marketo-apis/api/asset#operation/getSnippetUsingGET) (`GET /rest/asset/v1/snippets.json`). Algunos campos pueden ser nulos o estar incompletos. Para obtener información detallada del recurso, utilice los puntos finales de este artículo. Para enumerar fragmentos, use el [extremo de filtro](#filter) (`GET /rest/asset/v2/fragment/filter`).

Los fragmentos se identifican mediante su recurso `id` (por ejemplo, `699d6a06ee4ffd32f6a3604a`). Utilice este ID en la ruta y en los campos siguientes:

* `contentId`
* `assetId`
* `assetIds`

Se devolvió el ID de Marketo del fragmento en `externalId`.

## Encabezados de solicitud {#access}

Para autenticar solicitudes, envíe un token de acceso en el encabezado `Authorization`. Consulte [Autenticación](authentication.md) para obtener más información. Las solicitudes también requieren el encabezado `x-app-type`, establecido en `marketo`:

```text
Authorization: Bearer <access_token>
x-app-type: marketo
```

## Permisos

Para los usuarios solo de API, los permisos se comprueban por espacio de trabajo. La función API debe conceder el permiso en el espacio de trabajo que contiene el recurso.

| Extremo | Permiso requerido |
| --- | --- |
| [Obtener fragmento por identificador](https://developer.adobe.com/marketo-apis/api/asset#operation/getContentUsingGET_fragment) | Assets de solo lectura o Assets de lectura-escritura en el espacio de trabajo del fragmento |
| [Fragmentos de obtención masiva](https://developer.adobe.com/marketo-apis/api/asset#operation/bulkGetUsingPOST_fragment) | Assets de solo lectura o Assets de lectura-escritura en el espacio de trabajo de cada fragmento |
| [Fragmentos de lista](https://developer.adobe.com/marketo-apis/api/asset#operation/filterContentUsingGET_fragment) | Assets de solo lectura o Assets de lectura-escritura en el área de trabajo solicitada (o en el área de trabajo de `folderId`) |
| [Crear fragmento](https://developer.adobe.com/marketo-apis/api/asset#operation/createContentUsingPOST_fragment) | Assets de lectura-escritura en el espacio de trabajo de destino |
| [Actualizar fragmento](https://developer.adobe.com/marketo-apis/api/asset#operation/updateContentUsingPOST_fragment) | Assets de lectura-escritura en el espacio de trabajo del fragmento |
| [Clonar fragmento](https://developer.adobe.com/marketo-apis/api/asset#operation/cloneContentUsingPOST_fragment) | Assets de lectura y escritura tanto en el espacio de trabajo del fragmento de origen como en el de destino |
| [Actualizar estado del fragmento](https://developer.adobe.com/marketo-apis/api/asset#operation/stateTransitionUsingPOST_fragment) | Assets de lectura-escritura en el espacio de trabajo del fragmento |
| [Eliminar fragmento](https://developer.adobe.com/marketo-apis/api/asset#operation/deleteContentUsingPOST_fragment) | Assets de lectura-escritura en el espacio de trabajo del fragmento |
| [Fragmentos de eliminación en lotes](https://developer.adobe.com/marketo-apis/api/asset#operation/bulkDeleteUsingPOST_fragment) | Assets de lectura y escritura en el espacio de trabajo de cada fragmento |
| [Obtener fragmento usado por](https://developer.adobe.com/marketo-apis/api/asset#operation/getContentUsedByUsingPOST_fragment) | Assets de solo lectura o Assets de lectura-escritura |
| [Fragmentos de obtención masiva usados por](https://developer.adobe.com/marketo-apis/api/asset#operation/bulkUsedByUsingPOST_fragment) | Assets de solo lectura o Assets de lectura-escritura |

Cuando una solicitud suministra `workspaceId` junto con un `folderId`, el `workspaceId` debe coincidir con el área de trabajo de esa carpeta.

## Respuestas

Las respuestas correctas contienen `success`, `requestId` y, para la mayoría de los extremos, un `result`. La mayoría de los extremos devuelven `result` como una matriz de [objetos de fragmento](#fragment-object). El extremo del filtro devuelve un [objeto de página](#filter) en su lugar, y los extremos de eliminación devuelven el `result`.

### Objeto Fragment

Los objetos de fragmento contienen los campos siguientes:

| Campo | Tipo | Descripción |
| --- | --- | --- |
| `id` | cadena | ID de recurso del fragmento. |
| `name` | cadena | Nombre del fragmento. |
| `description` | cadena | Descripción del fragmento. |
| `appType` | cadena | Tipo de aplicación del recurso. |
| `metadata` | objeto | Información de auditoría del recurso. Ver [Metadatos](#metadata). |
| `settings` | objeto | Configuración del fragmento. Contiene `fragmentType` (cadena), `fragmentSubType` (cadena) y `supportedChannels` (matriz de cadenas). |
| `thumbnail` | objeto | Contiene `url`: la imagen en miniatura, normalmente un URI de datos codificado en Base64. |
| `status` | cadena | Estado del fragmento. |
| `state` | cadena | Estado de esta versión del fragmento. |
| `virtualId` | cadena | Identificador compartido por todas las versiones del fragmento. |
| `associatedStates` | matriz | Versiones/estados del recurso (por ejemplo, borrador o aprobado). Cada entrada contiene `contentId`, `externalId` y `state`. |
| `appData` | objeto | Ubicación del fragmento. Contiene `editorType`, `folderId` y `workspaceId`. |
| `externalId` | cadena | ID de Marketo del fragmento. |
| `editorContext` | objeto | Contexto del editor. Contiene `dynamicContent` (objeto). |
| `scriptEngine` | cadena | Motor de script utilizado para el fragmento. |
| `themeId` | cadena | ID de la temática asociada con el fragmento. |
| `data` | objeto | Contenido del fragmento. Contiene `html.body` (cadena), `text.body` (cadena) y `text.syncFromHtml` (booleano). Devuelto por:<ul><li>Obtener por identificador</li><li>Obtención masiva</li><li>Crear</li><li>Actualización</li><li>Clonar</li><li>Actualizar estado del fragmento</li></ul>No devuelto por el filtro. |

#### Metadatos

Los metadatos contienen los siguientes campos de auditoría:

| Campo | Tipo |
| --- | --- |
| `createdBy` | cadena |
| `createdAt` | cadena |
| `createdById` | cadena |
| `createdByAepId` | cadena |
| `modifiedBy` | cadena |
| `modifiedAt` | cadena |
| `modifiedById` | cadena |
| `modifiedByAepId` | cadena |

### Errores

Las respuestas de error contienen `success`, `requestId` y una matriz `errors`. Cada entrada puede contener los siguientes campos:

| Campo | Tipo | Descripción |
| --- | --- | --- |
| `key` | cadena | Clave de error. |
| `message` | cadena | Mensaje de error. |
| `code` | cadena | Código de error. |
| `dynamicMessage` | cadena | Mensaje de error con valores dinámicos. |
| `type` | cadena | Gravedad de la entrada: `info`, `warning` o `error`. |
| `source` | cadena | Origen de la entrada. Algunos ejemplos son:<ul><li>`validation`</li><li>`template`</li><li>`fragment`</li><li>`message_render`</li><li>`asset_publish`</li></ul> |
| `errorMessage` | cadena | Mensaje de error. |
| `errorPosition` | objeto | Ubicación en el contenido al que hace referencia la entrada (para errores de script/validación). |

## Consulta

Puede recuperar los metadatos del fragmento por ID de recurso, por una lista de ID o con el punto final del filtro.

### Por identificador

Devuelve un solo fragmento, incluido su contenido.

#### Solicitud

```http
GET /rest/asset/v2/fragment/{id}
x-app-type: marketo
```

#### Respuesta

```json
{
  "success": true,
  "requestId": "fa0f#1900ab15001",
  "result": [
    {
      "id": "699d6a06ee4ffd32f6a3604a",
      "name": "Test Fragment - 1",
      "description": "Test fragment",
      "appType": "marketo",
      "metadata": {
        "createdBy": "defaultUser",
        "createdAt": "2026-02-24T09:06:14Z+0000",
        "createdById": "apiuser@example.com",
        "createdByAepId": "defaultUser",
        "modifiedBy": "defaultUser",
        "modifiedAt": "2026-02-24T09:06:14Z+0000",
        "modifiedById": "apiuser@example.com",
        "modifiedByAepId": "defaultUser"
      },
      "settings": {
        "fragmentType": "visual",
        "supportedChannels": [
          "email"
        ]
      },
      "status": "draft",
      "state": "draft",
      "virtualId": "699d6a06ee4ffd32f6a36049",
      "associatedStates": [
        {
          "contentId": "699d6a06ee4ffd32f6a3604a",
          "externalId": "1",
          "state": "draft"
        }
      ],
      "appData": {
        "workspaceId": "1",
        "folderId": "1364"
      },
      "externalId": "1",
      "scriptEngine": "VELOCITY",
      "data": {
        "html": {
          "body": "<div><h1>Fragment content</h1></div>"
        },
        "text": {
          "body": "Fragment content",
          "syncFromHtml": true
        }
      }
    }
  ]
}
```

### Obtención masiva

Recupera varios fragmentos por ID en una sola solicitud, incluido su contenido. Se requiere `assetIds`. Cada solicitud acepta un máximo de 20 recursos.

#### Solicitud

```http
POST /rest/asset/v2/fragment/bulk/get
Content-Type: application/json
x-app-type: marketo
```

```json
{
  "assetIds": [
    "699d6a06ee4ffd32f6a3604a",
    "699d6a06ee4ffd32f6a36050"
  ]
}
```

#### Respuesta

La respuesta tiene el mismo formato que [By ID](#by-id), con un [objeto de fragmento](#fragment-object) por recurso en `result`.

### Filtro

El extremo del filtro busca dentro de un espacio de trabajo. El parámetro `workspaceId` es obligatorio.

| Parámetro | Tipo | Descripción |
| --- | --- | --- |
| `workspaceId` | cadena | Requerido. Identificador de Workspace utilizado para filtrar la solicitud de filtrado. |
| `folderId` | cadena | Filtra los resultados a una sola carpeta o programa. |
| `folderType` | cadena | Tipo de `folderId`: `Folder` o `Program`. |
| `status` | matriz de cadenas | Parámetro repetido que filtra por uno o más estados. |
| `pageIndex` | entero | Índice de página basado en cero para resultados paginados. |
| `pageSize` | entero | Número máximo de resultados por página. El valor máximo es 50. |
| `createdAtStart` | cadena | Devuelve los recursos creados en esta marca de tiempo o después de ella. |
| `createdAtEnd` | cadena | Devuelve los recursos creados en esta marca de tiempo o antes de ella. |
| `modifiedAtStart` | cadena | Devuelve recursos modificados en esta marca de tiempo o posteriormente. |
| `modifiedAtEnd` | cadena | Devuelve recursos modificados en esta marca de tiempo o antes. |
| `name` | cadena | Filtra los resultados por nombre de fragmento. |
| `fragmentType` | cadena | Filtra los resultados por tipo de fragmento. |
| `sortKey` | cadena | Selecciona el campo utilizado para ordenar los resultados. |
| `sortOrder` | cadena | Establece la dirección de ordenación: `ASC` o `DESC`. |
| `isCreatedByMe` | boolean | Limita los resultados a los recursos creados por el usuario actual. |
| `isModifiedByMe` | boolean | Limita los resultados a los recursos modificados por última vez por el usuario actual. |
| `scriptEngine` | cadena | Filtra los resultados por la configuración del motor de secuencias de comandos. |
| `isValueNonNullable` | cadena | Filtra en función de si el valor no admite valores NULL. |
| `includeArchived` | boolean | Incluye recursos archivados en los resultados. |

Para buscar un fragmento por su nombre, utilice el parámetro `name`.

#### Solicitud

```http
GET /rest/asset/v2/fragment/filter?workspaceId=1&fragmentType=visual&pageIndex=0&pageSize=20
x-app-type: marketo
```

#### Respuesta

`result` es un objeto page que contiene `totalItems`, `pageSize`, `currentPage` y una matriz `items` de [objetos fragment](#fragment-object). Los elementos no incluyen `data`.

```json
{
  "success": true,
  "requestId": "f9cc#1900ab1504a",
  "result": {
    "totalItems": 1,
    "pageSize": 20,
    "currentPage": 0,
    "items": [
      {
        "id": "699d6a06ee4ffd32f6a3604a",
        "name": "Test Fragment - 1",
        "description": "Test fragment",
        "appType": "marketo",
        "metadata": {
          "createdBy": "defaultUser",
          "createdAt": "2026-02-24T09:06:14Z+0000",
          "createdById": "apiuser@example.com",
          "createdByAepId": "defaultUser",
          "modifiedBy": "defaultUser",
          "modifiedAt": "2026-02-24T09:06:14Z+0000",
          "modifiedById": "apiuser@example.com",
          "modifiedByAepId": "defaultUser"
        },
        "settings": {
          "fragmentType": "visual",
          "supportedChannels": [
            "email"
          ]
        },
        "status": "draft",
        "state": "draft",
        "virtualId": "699d6a06ee4ffd32f6a36049",
        "associatedStates": [
          {
            "contentId": "699d6a06ee4ffd32f6a3604a",
            "externalId": "1",
            "state": "draft"
          }
        ],
        "appData": {
          "workspaceId": "1",
          "folderId": "1364"
        },
        "externalId": "1",
        "scriptEngine": "VELOCITY"
      }
    ]
  }
}
```

## Crear

Para crear un fragmento, envíe una carga útil JSON. Se requieren `name`, `appData` y `settings`. `appData` debe incluir al menos uno de `folderId` o `workspaceId`, y `settings` debe incluir `fragmentType` y `supportedChannels`.

### Creación de campos

La solicitud acepta los campos siguientes:

| Campo | Tipo | Descripción |
| --- | --- | --- |
| `name` | cadena | Requerido. Nombre del fragmento. |
| `description` | cadena | Descripción del fragmento. |
| `appData` | objeto | Requerido. Dónde se almacena el fragmento y cómo se edita: `editorType`, `folderId`, `workspaceId`. |
| `settings` | objeto | Requerido. `fragmentType` (obligatorio) identifica la categoría del fragmento. `fragmentSubType` define aún más el formato de fragmento. `supportedChannels` (obligatorio) enumera los canales en los que se puede utilizar el fragmento. |
| `data` | objeto | Contenido del fragmento: `html.body`, `text.body`, `text.syncFromHtml`. |
| `editorContext` | objeto | Contexto del editor: `dynamicContent`. |

### Solicitud

```http
POST /rest/asset/v2/fragment
Content-Type: application/json
x-app-type: marketo
```

```json
{
  "name": "Test Fragment - 1",
  "description": "Test fragment",
  "appData": {
    "workspaceId": "1",
    "folderId": "1364"
  },
  "settings": {
    "fragmentType": "visual",
    "supportedChannels": [
      "email"
    ]
  },
  "data": {
    "html": {
      "body": "<div><h1>Fragment content</h1></div>"
    }
  }
}
```

### Respuesta

Devuelve el fragmento creado como [objeto de fragmento](#fragment-object), con el mismo formato que [Por identificador](#by-id).

## Actualización

Para actualizar un fragmento, especifique su ID de recurso y envíe los campos que desee cambiar. Todas las propiedades son opcionales y no se requiere ningún campo `settings`. La solicitud acepta los campos siguientes, tal como se describe en [Crear](#create):

* `name`
* `description`
* `data`
* `editorContext`
* `settings`

### Solicitud

```http
POST /rest/asset/v2/fragment/{id}/update
Content-Type: application/json
x-app-type: marketo
```

```json
{
  "name": "Test Fragment - 1 v2",
  "description": "Updated test fragment",
  "data": {
    "html": {
      "body": "<div><h1>Updated fragment content</h1></div>"
    }
  }
}
```

### Respuesta

Devuelve el fragmento actualizado como [objeto de fragmento](#fragment-object), con el mismo formato que [Por identificador](#by-id).

## Administrar estado

Los fragmentos utilizan un ciclo de vida en borrador y aprobado. Para cambiar el estado de aprobación de un fragmento, utilice el punto final de transición de estado. Se requieren `contentId` y `action`.

Los valores válidos de `action` son:

* `approve`
* `unapprove`
* `discard`
* `create_draft`

### Solicitud

```http
POST /rest/asset/v2/fragment/state/transition
Content-Type: application/json
x-app-type: marketo
```

```json
{
  "contentId": "699d6a06ee4ffd32f6a3604a",
  "action": "approve"
}
```

### Respuesta

Devuelve el fragmento después de la transición como [objeto de fragmento](#fragment-object), con el mismo formato que [Por identificador](#by-id).

## Clonar

Para crear una copia de un fragmento existente, utilice el punto de conexión de clonación. Se requieren `assetId`, `newAsset.name` y `newAsset.appData`. `newAsset.description` es opcional.

`newAsset.appData` identifica la carpeta o área de trabajo de destino. Debe incluir al menos uno de `folderId` o `workspaceId`. Cuando se proporcionan ambos, `workspaceId` debe coincidir con el área de trabajo de la carpeta.

### Solicitud

```http
POST /rest/asset/v2/fragment/clone
Content-Type: application/json
x-app-type: marketo
```

```json
{
  "assetId": "699d6a06ee4ffd32f6a3604a",
  "newAsset": {
    "name": "Test Fragment - 1 copy",
    "description": "Cloned fragment",
    "appData": {
      "workspaceId": "1",
      "folderId": "1364"
    }
  }
}
```

### Respuesta

Devuelve el nuevo fragmento como [objeto de fragmento](#fragment-object), con el mismo formato que [Por identificador](#by-id).

## Eliminar

Para eliminar un fragmento, especifique su ID de recurso.

### Solicitud

```http
POST /rest/asset/v2/fragment/{id}/delete
Content-Type: application/json
x-app-type: marketo
```

Este extremo toma el ID de fragmento en la ruta y no define un cuerpo de solicitud.

### Respuesta

```json
{
  "success": true,
  "requestId": "2e6b#1900ab15112"
}
```

### Eliminación masiva

Elimina varios fragmentos por ID en una sola solicitud. Se requiere `assetIds`. Cada solicitud acepta un máximo de 20 recursos.

Para eliminar recursos aunque otros recursos hagan referencia a ellos, establezca `ignoreUsedBy` en `true`.

#### Solicitud

```http
POST /rest/asset/v2/fragment/bulk/delete
Content-Type: application/json
x-app-type: marketo
```

```json
{
  "assetIds": [
    "699d6a06ee4ffd32f6a3604a",
    "699d6a06ee4ffd32f6a36050"
  ],
  "ignoreUsedBy": false
}
```

#### Respuesta

```json
{
  "success": true,
  "requestId": "4f8d#1900ab15123"
}
```

## Utilizado por

Para recuperar recursos que hacen referencia a un fragmento, utilice el extremo `usedby`. Se requiere `assetId`. `pageIndex`, `pageSize` y `type` son opcionales.

### Solicitud

```http
POST /rest/asset/v2/fragment/usedby
Content-Type: application/json
x-app-type: marketo
```

```json
{
  "assetId": "699d6a06ee4ffd32f6a3604a",
  "pageIndex": 0,
  "pageSize": 20,
  "type": "all"
}
```

### Respuesta

`result` es una matriz de recursos que hacen referencia. Cada entrada contiene los siguientes campos:

* `id`
* `name`
* `appData`, que contiene `editorType`, `folderId` y `workspaceId`
* `channel`
* `contentType`
* `externalId`

`pageDetails` contiene `totalItems`, `pageSize` y `currentPage`.

```json
{
  "success": true,
  "requestId": "6a1c#1900ab15134",
  "result": [
    {
      "id": "6a3d138255aab02cd7ace5fc",
      "name": "Test email",
      "appData": {
        "workspaceId": "1",
        "folderId": "11715"
      },
      "channel": "email",
      "contentType": "email",
      "externalId": "146"
    }
  ],
  "pageDetails": {
    "totalItems": 1,
    "pageSize": 20,
    "currentPage": 0
  }
}
```

### Uso masivo por

Devuelve si se usa cada fragmento especificado y el número de lugares en que se usa (`count`). No devuelve los propios recursos de referencia. Se requiere `assetIds`. Cada solicitud acepta un máximo de 50 recursos.

#### Solicitud

```http
POST /rest/asset/v2/fragment/bulk/usedby
Content-Type: application/json
x-app-type: marketo
```

```json
{
  "assetIds": [
    "699d6a06ee4ffd32f6a3604a",
    "699d6a06ee4ffd32f6a36050"
  ]
}
```

#### Respuesta

```json
{
  "success": true,
  "requestId": "8c3e#1900ab15145",
  "result": [
    {
      "id": "699d6a06ee4ffd32f6a3604a",
      "name": "Test Fragment - 1",
      "count": 1,
      "used": true
    },
    {
      "id": "699d6a06ee4ffd32f6a36050",
      "name": "Test Fragment - 2",
      "count": 0,
      "used": false
    }
  ]
}
```

## Notas

* La obtención y la eliminación en lote aceptan un máximo de 20 recursos por solicitud. El lote utilizado por acepta un máximo de 50.
* El extremo de filtro `pageSize` tiene un valor máximo de 50.
* Use la [referencia de extremo](https://developer.adobe.com/marketo-apis/api/asset#tag/Fragments-(New)) para el esquema completo de los campos disponibles.
