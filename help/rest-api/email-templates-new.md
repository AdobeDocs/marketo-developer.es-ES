---
title: Plantillas de correo electrónico
feature: REST API
description: Utilice la API de REST de Marketo Asset para recuperar plantillas de correo electrónico, administrar su contenido y estado de aprobación e inspeccionar dependencias.
exl-id: 50bb0047-d6ea-4c94-a900-18c37b17a147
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
source-git-commit: 741b289cb5f7ee7fb3d3fe73730b56b86cd0d955
workflow-type: tm+mt
source-wordcount: '1435'
ht-degree: 7%
---
# Plantillas de correo electrónico

Las plantillas de correo electrónico definen la estructura y el diseño reutilizables utilizados al crear correos electrónicos.

Consulte la [referencia de extremo de plantilla de correo electrónico](https://developer.adobe.com/marketo-apis/api/asset#tag/Email-Templates-(New)) para ver el esquema de API completo.

Las plantillas de correo electrónico creadas con el nuevo diseñador de correo electrónico aparecen en las respuestas de extremo de plantillas de correo electrónico de la versión 1, como [Obtener plantillas de correo electrónico](https://developer.adobe.com/marketo-apis/api/asset#operation/getEmailTemplatesUsingGET) (`GET /rest/asset/v1/emailTemplates.json`). Algunos campos son nulos o están incompletos. Para obtener información detallada del recurso, utilice los puntos finales de este artículo. Para enumerar las plantillas de correo electrónico, use el [extremo de filtro](#filter) (`GET /rest/asset/v2/emailtemplate/filter`).

Su recurso `id` (por ejemplo, `699d693f27db741b95231274`) identifica las plantillas de correo electrónico. Utilice este ID en la ruta y en los campos siguientes:

* `contentId`
* `assetId`
* `assetIds`

Se devuelve el Marketo ID de la plantilla en `externalId`.

## Encabezados de solicitud

Para autenticar solicitudes, envíe un token de acceso en el encabezado `Authorization`. Consulte [Autenticación](authentication.md) para obtener más información. Las solicitudes también requieren el encabezado `x-app-type`, establecido en `marketo`:

Las plantillas de correo electrónico se identifican por su recurso `id` (por ejemplo, `699d693f27db741b95231274`). Utilice este ID en la ruta y en los campos siguientes:

* `contentId`
* `assetId`
* `assetIds`

Se devuelve el Marketo ID de la plantilla en `externalId`.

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
| [Obtener plantilla de correo electrónico por identificador](https://developer.adobe.com/marketo-apis/api/asset#operation/getContentUsingGET_emailtemplate) | Assets de solo lectura o Assets de lectura-escritura en el espacio de trabajo de la plantilla |
| [Plantillas de correo electrónico de obtención masiva](https://developer.adobe.com/marketo-apis/api/asset#operation/bulkGetUsingPOST_emailtemplate) | Assets de solo lectura o Assets de lectura-escritura en el espacio de trabajo de cada plantilla |
| [Enumerar plantillas De Correo Electrónico](https://developer.adobe.com/marketo-apis/api/asset#operation/filterContentUsingGET_emailtemplate) | Assets de solo lectura o Assets de lectura-escritura en el área de trabajo solicitada (o en el área de trabajo de `folderId`) |
| [Crear plantilla de correo electrónico](https://developer.adobe.com/marketo-apis/api/asset#operation/createContentUsingPOST_emailtemplate) | Assets de lectura-escritura en el espacio de trabajo de destino |
| [Actualizar plantilla de correo electrónico](https://developer.adobe.com/marketo-apis/api/asset#operation/updateContentUsingPOST_emailtemplate) | Assets de lectura-escritura en el espacio de trabajo de la plantilla |
| [Clonar plantilla de correo electrónico](https://developer.adobe.com/marketo-apis/api/asset#operation/cloneContentUsingPOST_emailtemplate) | Assets de lectura y escritura tanto en el espacio de trabajo de la plantilla de origen como en el de destino |
| [Actualizar estado de plantilla de correo electrónico](https://developer.adobe.com/marketo-apis/api/asset#operation/stateTransitionUsingPOST_emailtemplate) | Assets de lectura-escritura en el espacio de trabajo de la plantilla |
| [Eliminar plantilla de correo electrónico](https://developer.adobe.com/marketo-apis/api/asset#operation/deleteContentUsingPOST_emailtemplate) | Assets de lectura-escritura en el espacio de trabajo de la plantilla |
| [Eliminar plantillas de correo electrónico en lotes](https://developer.adobe.com/marketo-apis/api/asset#operation/bulkDeleteUsingPOST_emailtemplate) | Assets de lectura y escritura en el espacio de trabajo de cada plantilla |
| [Obtener plantilla de correo electrónico usada por](https://developer.adobe.com/marketo-apis/api/asset#operation/getContentUsedByUsingPOST_emailtemplate) | Assets de solo lectura o Assets de lectura-escritura |
| [Plantillas De Correo Electrónico De Obtención Masiva Utilizadas Por](https://developer.adobe.com/marketo-apis/api/asset#operation/bulkUsedByUsingPOST_emailtemplate) | Assets de solo lectura o Assets de lectura-escritura |

Cuando una solicitud suministra `workspaceId` junto con un `folderId`, el `workspaceId` debe coincidir con el área de trabajo de esa carpeta.

## Respuestas

Las respuestas correctas contienen `success`, `requestId` y, para la mayoría de los extremos, un `result`. La mayoría de los extremos devuelven `result` como una matriz de [objetos de plantilla de correo electrónico](#email-template-object). El extremo del filtro devuelve un [objeto de página](#filter) en su lugar, y los extremos de eliminación devuelven el `result`.

### Objeto de plantilla de correo electrónico

Los objetos de plantilla de correo electrónico contienen los campos siguientes:

| Campo | Tipo | Descripción |
| --- | --- | --- |
| `id` | cadena | ID de recurso de la plantilla de correo electrónico. |
| `name` | cadena | Nombre de plantilla de correo electrónico. |
| `description` | cadena | Descripción de plantilla de correo electrónico. |
| `appType` | cadena | Tipo de aplicación del recurso. |
| `metadata` | objeto | Información de auditoría del recurso. Ver [Metadatos](#metadata). |
| `status` | cadena | Estado de la plantilla de correo electrónico. |
| `state` | cadena | Estado de esta versión de la plantilla de correo electrónico. |
| `virtualId` | cadena | Identificador compartido por todas las versiones de la plantilla de correo electrónico. |
| `associatedStates` | matriz | Versiones/estados del recurso (por ejemplo, borrador o aprobado). Cada entrada contiene `contentId`, `externalId` y `state`. |
| `version` | entero | Número de versión de la plantilla de correo electrónico. |
| `appData` | objeto | Ubicación de la plantilla de correo electrónico. Contiene `editorType`, `folderId` y `workspaceId`. |
| `externalId` | cadena | ID de Marketo de la plantilla de correo electrónico. |
| `scriptEngine` | cadena | Motor de scripts utilizado para la plantilla de correo electrónico. |
| `data` | objeto | Contenido de plantilla de correo electrónico. Contiene `html.body` (cadena), `text.body` (cadena) y `text.syncFromHtml` (booleano). Devuelto por:<ul><li>Obtener por identificador</li><li>Obtención masiva</li><li>Crear</li><li>Actualización</li><li>Clonar</li><li>Actualizar estado de plantilla de correo electrónico</li></ul>No devuelto por el filtro. |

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

Puede recuperar los metadatos de las plantillas de correo electrónico por ID de recurso, por una lista de ID o con el punto final del filtro.

### Por identificador

Devuelve una sola plantilla de correo electrónico, incluido su contenido.

#### Solicitud

```http
GET /rest/asset/v2/emailtemplate/{id}
x-app-type: marketo
```

#### Respuesta

```json
{
  "success": true,
  "requestId": "14f9e#1900ab14001",
  "result": [
    {
      "id": "699d693f27db741b95231274",
      "name": "Cloned Email Template - 1",
      "description": "Clone of original",
      "appType": "marketo",
      "metadata": {
        "createdBy": "defaultUser",
        "createdAt": "2026-02-24T09:02:55Z+0000",
        "createdById": "apiuser@example.com",
        "createdByAepId": "defaultUser",
        "modifiedBy": "defaultUser",
        "modifiedAt": "2026-02-24T09:02:55Z+0000",
        "modifiedById": "apiuser@example.com",
        "modifiedByAepId": "defaultUser"
      },
      "status": "draft",
      "state": "draft",
      "virtualId": "699d693f27db741b95231273",
      "associatedStates": [
        {
          "contentId": "699d693f27db741b95231274",
          "externalId": "1038",
          "state": "draft"
        }
      ],
      "version": 0,
      "appData": {
        "workspaceId": "1",
        "folderId": "1360"
      },
      "externalId": "1038",
      "scriptEngine": "VELOCITY",
      "data": {
        "html": {
          "body": "<html><body><table><tr><td>Template content</td></tr></table></body></html>"
        },
        "text": {
          "body": "Template content",
          "syncFromHtml": true
        }
      }
    }
  ]
}
```

### Obtención masiva

Recupera varias plantillas de correo electrónico por ID en una sola solicitud, incluido su contenido. Se requiere `assetIds`. Cada solicitud acepta un máximo de 20 recursos.

#### Solicitud

```http
POST /rest/asset/v2/emailtemplate/bulk/get
Content-Type: application/json
x-app-type: marketo
```

```json
{
  "assetIds": [
    "699d693f27db741b95231274",
    "699d693f27db741b95231280"
  ]
}
```

#### Respuesta

La respuesta tiene el mismo formato que [By ID](#by-id), con un [objeto de plantilla de correo electrónico](#email-template-object) por recurso en `result`.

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
| `name` | cadena | Filtra los resultados por nombre de plantilla de correo electrónico. |
| `sortKey` | cadena | Selecciona el campo utilizado para ordenar los resultados. |
| `sortOrder` | cadena | Establece la dirección de ordenación: `ASC` o `DESC`. |
| `isCreatedByMe` | boolean | Limita los resultados a los recursos creados por el usuario actual. |
| `isModifiedByMe` | boolean | Limita los resultados a los recursos modificados por última vez por el usuario actual. |
| `scriptEngine` | cadena | Filtra los resultados por la configuración del motor de secuencias de comandos. |
| `isValueNonNullable` | cadena | Filtra en función de si el valor no admite valores NULL. |
| `includeArchived` | boolean | Incluye recursos archivados en los resultados. |

Para buscar una plantilla por su nombre, utilice el parámetro `name`.

#### Solicitud

```http
GET /rest/asset/v2/emailtemplate/filter?workspaceId=1&folderId=1360&folderType=Folder&pageIndex=0&pageSize=20
x-app-type: marketo
```

#### Respuesta

`result` es un objeto de página que contiene `totalItems`, `pageSize`, `currentPage` y una matriz `items` de [objetos de plantilla de correo electrónico](#email-template-object). Los elementos no incluyen `data`.

```json
{
  "success": true,
  "requestId": "33c4#1900ab1402f",
  "result": {
    "totalItems": 1,
    "pageSize": 20,
    "currentPage": 0,
    "items": [
      {
        "id": "699d693f27db741b95231274",
        "name": "Cloned Email Template - 1",
        "description": "Clone of original",
        "appType": "marketo",
        "metadata": {
          "createdBy": "defaultUser",
          "createdAt": "2026-02-24T09:02:55Z+0000",
          "createdById": "apiuser@example.com",
          "createdByAepId": "defaultUser",
          "modifiedBy": "defaultUser",
          "modifiedAt": "2026-02-24T09:02:55Z+0000",
          "modifiedById": "apiuser@example.com",
          "modifiedByAepId": "defaultUser"
        },
        "status": "draft",
        "state": "draft",
        "virtualId": "699d693f27db741b95231273",
        "associatedStates": [
          {
            "contentId": "699d693f27db741b95231274",
            "externalId": "1038",
            "state": "draft"
          }
        ],
        "version": 0,
        "appData": {
          "workspaceId": "1",
          "folderId": "1360"
        },
        "externalId": "1038",
        "scriptEngine": "VELOCITY"
      }
    ]
  }
}
```

## Crear

Para crear una plantilla de correo electrónico, envíe una carga útil JSON. Se requieren `name` y `appData`. `appData` debe incluir al menos uno de `folderId` o `workspaceId`.

### Creación de campos

La solicitud acepta los campos siguientes:

| Campo | Tipo | Descripción |
| --- | --- | --- |
| `name` | cadena | Requerido. Nombre de plantilla de correo electrónico. |
| `description` | cadena | Descripción de plantilla de correo electrónico. |
| `appData` | objeto | Requerido. Dónde se almacena la plantilla y cómo se edita: `editorType`, `folderId`, `workspaceId`. |
| `data` | objeto | Contenido de plantilla de correo electrónico: `html.body`, `text.body`, `text.syncFromHtml`. |
| `editorContext` | objeto | Contexto del editor: `dynamicContent`. |

### Solicitud

```http
POST /rest/asset/v2/emailtemplate
Content-Type: application/json
x-app-type: marketo
```

```json
{
  "name": "Newsletter Template",
  "description": "Core responsive template",
  "appData": {
    "workspaceId": "1",
    "folderId": "1360"
  },
  "data": {
    "html": {
      "body": "<html><body><table><tr><td>Template content</td></tr></table></body></html>"
    },
    "text": {
      "syncFromHtml": true
    }
  }
}
```

### Respuesta

Devuelve la plantilla de correo electrónico creada como [objeto de plantilla de correo electrónico](#email-template-object), con el mismo formato que [Por identificador](#by-id).

## Actualización

Para actualizar una plantilla, especifique su ID de recurso y envíe los campos que desee cambiar. Todas las propiedades son opcionales. La solicitud acepta los campos siguientes, tal como se describe en [Crear](#create):

* `name`
* `description`
* `data`
* `editorContext`

### Solicitud

```http
POST /rest/asset/v2/emailtemplate/{id}/update
Content-Type: application/json
x-app-type: marketo
```

```json
{
  "name": "Newsletter Template v2",
  "description": "Updated responsive template"
}
```

### Respuesta

Devuelve la plantilla de correo electrónico actualizada como [objeto de plantilla de correo electrónico](#email-template-object), con el mismo formato que [Por identificador](#by-id).

## Administrar estado

Las plantillas de correo electrónico utilizan un ciclo vital de borrador y aprobado. Para cambiar el estado de aprobación de una plantilla, utilice el punto final de transición de estado. Se requieren `contentId` y `action`.

Los valores válidos de `action` son:

* `approve`
* `unapprove`
* `discard`
* `create_draft`

### Solicitud

```http
POST /rest/asset/v2/emailtemplate/state/transition
Content-Type: application/json
x-app-type: marketo
```

```json
{
  "contentId": "699d693f27db741b95231274",
  "action": "approve"
}
```

### Respuesta

Devuelve la plantilla de correo electrónico después de la transición como un [objeto de plantilla de correo electrónico](#email-template-object), con el mismo formato que [Por identificador](#by-id).

## Clonar

Para crear una copia de una plantilla existente, utilice el punto de conexión de clonación. Se requieren `assetId`, `newAsset.name` y `newAsset.appData`. `newAsset.description` es opcional.

`newAsset.appData` identifica la carpeta o área de trabajo de destino. Debe incluir al menos uno de `folderId` o `workspaceId`. Cuando se proporcionan ambos, `workspaceId` debe coincidir con el área de trabajo de la carpeta.

### Solicitud

```http
POST /rest/asset/v2/emailtemplate/clone
Content-Type: application/json
x-app-type: marketo
```

```json
{
  "assetId": "699d693f27db741b95231274",
  "newAsset": {
    "name": "Cloned Email Template - 2",
    "description": "Clone of original",
    "appData": {
      "workspaceId": "1",
      "folderId": "1360"
    }
  }
}
```

### Respuesta

Devuelve la nueva plantilla de correo electrónico como [objeto de plantilla de correo electrónico](#email-template-object), con el mismo formato que [Por identificador](#by-id).

## Eliminar

Para eliminar una plantilla, especifique su ID de recurso.

### Solicitud

```http
POST /rest/asset/v2/emailtemplate/{id}/delete
Content-Type: application/json
x-app-type: marketo
```

Este extremo toma el ID de plantilla en la ruta y no define un cuerpo de solicitud.

### Respuesta

```json
{
  "success": true,
  "requestId": "5b2e#1900ab140d1"
}
```

### Eliminación masiva

Elimina varias plantillas de correo electrónico por ID en una sola solicitud. Se requiere `assetIds`. Cada solicitud acepta un máximo de 20 recursos.

Para eliminar recursos aunque otros recursos hagan referencia a ellos, establezca `ignoreUsedBy` en `true`.

#### Solicitud

```http
POST /rest/asset/v2/emailtemplate/bulk/delete
Content-Type: application/json
x-app-type: marketo
```

```json
{
  "assetIds": [
    "699d693f27db741b95231274",
    "699d693f27db741b95231280"
  ],
  "ignoreUsedBy": false
}
```

#### Respuesta

```json
{
  "success": true,
  "requestId": "7a3c#1900ab140e2"
}
```

## Utilizado por

Para recuperar recursos que hacen referencia a una plantilla, utilice el extremo `usedby`. Se requiere `assetId`. `pageIndex`, `pageSize` y `type` son opcionales.

### Solicitud

```http
POST /rest/asset/v2/emailtemplate/usedby
Content-Type: application/json
x-app-type: marketo
```

```json
{
  "assetId": "699d693f27db741b95231274",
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
  "requestId": "9d4f#1900ab140f3",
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

Devuelve si se utiliza cada plantilla de correo electrónico especificada y el número de lugares en los que se utiliza (`count`). No devuelve los propios recursos de referencia. Se requiere `assetIds`. Cada solicitud acepta un máximo de 50 recursos.

#### Solicitud

```http
POST /rest/asset/v2/emailtemplate/bulk/usedby
Content-Type: application/json
x-app-type: marketo
```

```json
{
  "assetIds": [
    "699d693f27db741b95231274",
    "699d693f27db741b95231280"
  ]
}
```

#### Respuesta

```json
{
  "success": true,
  "requestId": "b15e#1900ab14104",
  "result": [
    {
      "id": "699d693f27db741b95231274",
      "name": "Cloned Email Template - 1",
      "count": 1,
      "used": true
    },
    {
      "id": "699d693f27db741b95231280",
      "name": "Cloned Email Template - 2",
      "count": 0,
      "used": false
    }
  ]
}
```

## Notas

* La obtención y la eliminación en lote aceptan un máximo de 20 recursos por solicitud. El lote utilizado por acepta un máximo de 50.
* El extremo de filtro `pageSize` tiene un valor máximo de 50.
* Use la [referencia de extremo](https://developer.adobe.com/marketo-apis/api/asset#tag/Email-Templates-(New)) para el esquema completo de los campos disponibles.
