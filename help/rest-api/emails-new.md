---
title: Correos electrónicos
feature: REST API
description: Utilice la API de REST de Marketo Asset para recuperar correos electrónicos, administrar su contenido y estado de aprobación e inspeccionar dependencias.
exl-id: b41a3ae5-2b25-4103-84b4-320fc2c44bd6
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
source-wordcount: '1631'
ht-degree: 10%
---
# Correos electrónicos

Los correos electrónicos son registros de recursos que definen los metadatos de los mensajes y la configuración de contenido. También definen la configuración y el estado de aprobación.

Consulte la [referencia de extremo de correo electrónico](https://developer.adobe.com/marketo-apis/api/asset#tag/Emails-(New)) para ver el esquema de API completo.

Los correos electrónicos creados con el nuevo diseñador de correo electrónico pueden aparecer en las respuestas de extremo de correo electrónico de la versión 1, como [Obtener correos electrónicos](https://developer.adobe.com/marketo-apis/api/asset#operation/getEmailUsingGET) (`GET /rest/asset/v1/emails.json`). Algunos campos pueden ser nulos o estar incompletos. Para obtener información detallada del recurso, utilice los puntos finales de este artículo. Para enumerar correos electrónicos, use el [extremo de filtro](#filter) (`GET /rest/asset/v2/email/filter`).

Los mensajes de correo electrónico se identifican con su ID de correo electrónico de Marketo (por ejemplo, `146`). Utilice este ID en la ruta y en los campos siguientes:

* `contentId`
* `assetId`
* `assetIds`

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
| [Obtener correo electrónico por identificador](https://developer.adobe.com/marketo-apis/api/asset#operation/getContentUsingGET_email) | Assets de solo lectura o Assets de lectura-escritura en el espacio de trabajo del correo electrónico |
| [Correos electrónicos de obtención masiva](https://developer.adobe.com/marketo-apis/api/asset#operation/bulkGetUsingPOST_email) | Assets de solo lectura o Assets de lectura-escritura en el espacio de trabajo de cada correo electrónico |
| [Enumerar correos electrónicos](https://developer.adobe.com/marketo-apis/api/asset#operation/filterContentUsingGET_email) | Assets de solo lectura o Assets de lectura-escritura en el área de trabajo solicitada (o en el área de trabajo de `folderId`) |
| [Crear correo electrónico](https://developer.adobe.com/marketo-apis/api/asset#operation/createContentUsingPOST_email) | Assets de lectura-escritura en el espacio de trabajo de destino |
| [Actualizar correo electrónico](https://developer.adobe.com/marketo-apis/api/asset#operation/updateContentUsingPOST_email) | Assets de lectura-escritura en el espacio de trabajo del correo electrónico |
| [Clonar correo electrónico](https://developer.adobe.com/marketo-apis/api/asset#operation/cloneContentUsingPOST_email) | Assets de lectura y escritura tanto en el espacio de trabajo del correo electrónico de origen como en el de destino |
| [Actualizar estado del correo electrónico](https://developer.adobe.com/marketo-apis/api/asset#operation/stateTransitionUsingPOST_email) | Assets de lectura-escritura en el espacio de trabajo del correo electrónico |
| [Eliminar correo electrónico](https://developer.adobe.com/marketo-apis/api/asset#operation/deleteContentUsingPOST_email) | Assets de lectura-escritura en el espacio de trabajo del correo electrónico |
| [Correos electrónicos de eliminación en lotes](https://developer.adobe.com/marketo-apis/api/asset#operation/bulkDeleteUsingPOST_email) | Assets de lectura-escritura en el espacio de trabajo de cada correo electrónico |
| [Obtener correo electrónico utilizado por](https://developer.adobe.com/marketo-apis/api/asset#operation/getContentUsedByUsingPOST_email) | Assets de solo lectura o Assets de lectura-escritura |
| [Correos Electrónicos De Obtención En Bloque Utilizados Por](https://developer.adobe.com/marketo-apis/api/asset#operation/bulkUsedByUsingPOST_email) | Assets de solo lectura o Assets de lectura-escritura |

Cuando una solicitud proporciona `workspaceId` junto con `folderId` o `programId`, `workspaceId` debe coincidir con el área de trabajo de esa carpeta o programa.

## Respuestas

Las respuestas correctas contienen `success`, `requestId` y, para la mayoría de los extremos, un `result`. La mayoría de los extremos devuelven `result` como una matriz de [objetos de correo electrónico](#email-object). El extremo del filtro devuelve un [objeto de página](#filter) en su lugar, y los extremos de eliminación devuelven el `result`.

### Objeto Email

Los objetos de correo electrónico contienen los campos siguientes:

| Campo | Tipo | Descripción |
| --- | --- | --- |
| `id` | cadena | ID de Marketo del correo electrónico. |
| `name` | cadena | Nombre del correo electrónico. |
| `description` | cadena | Descripción del correo electrónico. |
| `appType` | cadena | Tipo de aplicación del recurso. |
| `headers` | objeto | Encabezados de mensajes. Consulte [Encabezados](#headers). |
| `metadata` | objeto | Información de auditoría del recurso. Ver [Metadatos](#metadata). |
| `settings` | objeto | Configuración de correo electrónico. Ver [Configuración](#settings). |
| `status` | cadena | Estado del correo electrónico. |
| `state` | cadena | Estado de esta versión del correo electrónico. |
| `virtualId` | cadena | Identificador compartido por todas las versiones del correo electrónico. |
| `associatedStates` | matriz | Versiones/estados del recurso (por ejemplo, borrador o aprobado). Cada entrada contiene `contentId`, `externalId` y `state`. |
| `appData` | objeto | Ubicación y contexto del programa del correo electrónico. Ver [datos de la aplicación](#app-data). |
| `templateId` | cadena | ID de la plantilla de correo electrónico en la que se basa el correo electrónico. |
| `externalId` | cadena | Identificador externo del correo electrónico. |
| `editorContext` | objeto | Contexto del editor. Contiene `dynamicContent` (objeto). |
| `scriptEngine` | cadena | Motor de scripts utilizado para el correo electrónico. |
| `data` | objeto | Contenido de correo electrónico. Contiene `html.body` (cadena), `text.body` (cadena) y `text.syncFromHtml` (booleano). Devuelto por:<ul><li>Obtener por identificador</li><li>Obtención masiva</li><li>Crear</li><li>Actualización</li><li>Clonar</li><li>Actualizar estado del correo electrónico</li></ul>No devuelto por el filtro. |

#### Encabezados

Los encabezados de los mensajes contienen los campos siguientes:

| Campo | Tipo | Descripción |
| --- | --- | --- |
| `subject` | cadena | Asunto del correo electrónico. Necesario al crear. |
| `fromName` | cadena | Nombre del remitente. |
| `fromEmail` | cadena | Dirección de correo electrónico del remitente |
| `replyEmail` | cadena | Dirección de correo electrónico de respuesta. |
| `preheader` | cadena | Texto de preencabezado. |
| `ccEmails` | matriz de cadenas | Destinatarios de CC. |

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

#### Configuración

La siguiente tabla muestra qué configuración se acepta en las solicitudes y se devuelve en las respuestas:

| Campo | Tipo | Solicitud | Respuesta |
| --- | --- | --- | --- |
| `isOperational` | booleano | Sí | Sí |
| `isTextOnly` | booleano | Sí | Sí |
| `isWebPageView` | booleano | Sí | Sí |
| `enableUrlTracking` | booleano | Sí | Sí |
| `brandedDomain` | cadena | Sí | Sí |
| `dedicatedIp` | cadena | Sí | No |
| `disableOpenTracking` | boolean | No | Sí |

#### Datos de aplicación

Los datos de la aplicación describen la ubicación y el contexto del programa del correo electrónico:

| Campo | Tipo | Solicitud | Respuesta | Descripción |
| --- | --- | --- | --- | --- |
| `editorType` | cadena | Sí | Sí | Tipo de editor. |
| `workspaceId` | cadena | Sí | Sí | ID de Workspace. |
| `folderId` | cadena | Sí | Sí | ID de carpeta. |
| `programId` | cadena | Sí | Sí | ID de programa. En las respuestas, solo está presente cuando el correo electrónico se encuentra en un programa. |
| `programName` | cadena | No | Sí | Nombre del programa. Solo está presente cuando el correo electrónico se encuentra en un programa. |
| `programType` | cadena | No | Sí | Tipo de programa. Solo está presente cuando el correo electrónico se encuentra en un programa. |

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

Recupere metadatos de correo electrónico por ID de correo electrónico de Marketo, por una lista de ID o con el punto final del filtro.

### Por identificador

Devuelve un solo correo electrónico, incluido su contenido.

#### Solicitud

```http
GET /rest/asset/v2/email/{id}
x-app-type: marketo
```

#### Respuesta

```json
{
  "success": true,
  "requestId": "7b3c#1900ab12cd3",
  "result": [
    {
      "id": "146",
      "name": "Test email",
      "appType": "marketo",
      "headers": {
        "subject": "Test email",
        "fromEmail": "sender@example.com",
        "fromName": "Example Sender",
        "replyEmail": "sender@example.com"
      },
      "metadata": {
        "createdBy": "Example User",
        "createdAt": "2026-06-25T11:39:46Z+0000",
        "createdById": "3f1c9a2e-5b7d-4e8a-9c0f-1a2b3c4d5e6f@adobe.com",
        "createdByAepId": "0A1B2C3D4E5F6A7B8C9D0E1F@1a2b3c4d5e6f7a8b9c0d1e.e",
        "modifiedBy": "Example User",
        "modifiedAt": "2026-08-07T09:42:08Z+0000",
        "modifiedById": "3f1c9a2e-5b7d-4e8a-9c0f-1a2b3c4d5e6f@adobe.com",
        "modifiedByAepId": "0A1B2C3D4E5F6A7B8C9D0E1F@1a2b3c4d5e6f7a8b9c0d1e.e"
      },
      "settings": {
        "isOperational": false,
        "isWebPageView": false,
        "isTextOnly": false,
        "disableOpenTracking": false,
        "enableUrlTracking": false,
        "brandedDomain": "www.example.com"
      },
      "status": "draft",
      "state": "draft",
      "virtualId": "6a3d138255aab02cd7ace5fb",
      "associatedStates": [
        {
          "contentId": "146",
          "externalId": "146",
          "state": "draft"
        }
      ],
      "appData": {
        "workspaceId": "1",
        "folderId": "11715"
      },
      "templateId": "BodeaNewsletter",
      "externalId": "146",
      "editorContext": {
        "dynamicContent": {}
      },
      "scriptEngine": "VELOCITY",
      "data": {
        "html": {
          "body": "<html><body><h1>Test email</h1></body></html>"
        },
        "text": {
          "body": "Test email",
          "syncFromHtml": true
        }
      }
    }
  ]
}
```

### Obtención masiva

Recupera varios correos electrónicos por ID en una sola solicitud, incluido su contenido. Se requiere `assetIds`. Cada solicitud acepta un máximo de 20 recursos.

#### Solicitud

```http
POST /rest/asset/v2/email/bulk/get
Content-Type: application/json
x-app-type: marketo
```

```json
{
  "assetIds": [
    "146",
    "147"
  ]
}
```

#### Respuesta

La respuesta tiene el mismo formato que [By ID](#by-id), con un [objeto de correo electrónico](#email-object) por recurso en `result`.

### Filtro

El extremo de filtro busca dentro de un espacio de trabajo y admite parámetros de consulta adicionales. Se requiere `workspaceId`.

| Parámetro | Tipo | Descripción |
| --- | --- | --- |
| `workspaceId` | cadena | Requerido. Identificador de Workspace utilizado para filtrar la solicitud de filtrado. |
| `folderId` | cadena | Filtra los resultados a una sola carpeta o programa. |
| `folderType` | cadena | Tipo de `folderId`: `Folder` o `Program`. |
| `status` | matriz de cadenas | Parámetro repetido que filtra por uno o más estados de correo electrónico. |
| `pageIndex` | entero | Índice de página basado en cero para resultados paginados. |
| `pageSize` | entero | Número máximo de resultados por página. El valor máximo es 50. |
| `createdAtStart` | cadena | Devuelve los recursos creados en esta marca de tiempo o después de ella. |
| `createdAtEnd` | cadena | Devuelve los recursos creados en esta marca de tiempo o antes de ella. |
| `modifiedAtStart` | cadena | Devuelve recursos modificados en esta marca de tiempo o posteriormente. |
| `modifiedAtEnd` | cadena | Devuelve recursos modificados en esta marca de tiempo o antes. |
| `name` | cadena | Filtra los resultados por nombre de correo electrónico. |
| `sortKey` | cadena | Selecciona el campo utilizado para ordenar los resultados. |
| `sortOrder` | cadena | Establece la dirección de ordenación: `ASC` o `DESC`. |
| `isCreatedByMe` | boolean | Limita los resultados a los recursos creados por el usuario actual. |
| `isModifiedByMe` | boolean | Limita los resultados a los recursos modificados por última vez por el usuario actual. |
| `templateId` | cadena | Filtra los resultados por identificador de plantilla. |
| `scriptEngine` | cadena | Filtra los resultados por la configuración del motor de secuencias de comandos. |
| `isValueNonNullable` | cadena | Filtra en función de si el valor no admite valores NULL. |
| `includeArchived` | boolean | Incluye recursos archivados en los resultados. |

Para buscar un correo electrónico por su nombre, utilice el parámetro `name`.

#### Solicitud

```http
GET /rest/asset/v2/email/filter?workspaceId=1&folderId=11715&folderType=Folder&status=draft&pageIndex=0&pageSize=20
x-app-type: marketo
```

#### Respuesta

`result` es un objeto de página que contiene `totalItems`, `pageSize`, `currentPage` y una matriz `items` de [objetos de correo electrónico](#email-object). Los elementos no incluyen `data`.

El recuento `totalItems` incluye variantes de prueba A/B. Sin embargo, los propios correos electrónicos de la variante de prueba A/B no se devuelven en `items`.

```json
{
  "success": true,
  "requestId": "5dd1#1900ab13011",
  "result": {
    "totalItems": 1,
    "pageSize": 20,
    "currentPage": 0,
    "items": [
      {
        "id": "146",
        "name": "Test email",
        "appType": "marketo",
        "headers": {
          "subject": "Test email",
          "fromEmail": "sender@example.com",
          "fromName": "Example Sender",
          "replyEmail": "sender@example.com"
        },
        "metadata": {
          "createdBy": "Example User",
          "createdAt": "2026-06-25T11:39:46Z+0000",
          "createdById": "3f1c9a2e-5b7d-4e8a-9c0f-1a2b3c4d5e6f@adobe.com",
          "createdByAepId": "0A1B2C3D4E5F6A7B8C9D0E1F@1a2b3c4d5e6f7a8b9c0d1e.e",
          "modifiedBy": "Example User",
          "modifiedAt": "2026-08-07T09:42:08Z+0000",
          "modifiedById": "3f1c9a2e-5b7d-4e8a-9c0f-1a2b3c4d5e6f@adobe.com",
          "modifiedByAepId": "0A1B2C3D4E5F6A7B8C9D0E1F@1a2b3c4d5e6f7a8b9c0d1e.e"
        },
        "settings": {
          "isOperational": false,
          "isWebPageView": false,
          "isTextOnly": false,
          "disableOpenTracking": false,
          "enableUrlTracking": false,
          "brandedDomain": "www.example.com"
        },
        "status": "draft",
        "state": "draft",
        "virtualId": "6a3d138255aab02cd7ace5fb",
        "associatedStates": [
          {
            "contentId": "146",
            "externalId": "146",
            "state": "draft"
          }
        ],
        "appData": {
          "workspaceId": "1",
          "folderId": "11715"
        },
        "templateId": "BodeaNewsletter",
        "externalId": "146",
        "editorContext": {
          "dynamicContent": {}
        },
        "scriptEngine": "VELOCITY"
      }
    ]
  }
}
```

## Crear

Para crear un correo electrónico, envíe una carga útil JSON. Se requieren `name`, `appData` y `headers`. `headers.subject` es obligatorio y `appData` debe incluir al menos uno de `folderId`, `workspaceId` o `programId`.

### Creación de campos

La solicitud acepta los campos siguientes:

| Campo | Tipo | Descripción |
| --- | --- | --- |
| `name` | cadena | Requerido. Nombre del correo electrónico. |
| `description` | cadena | Descripción del correo electrónico. |
| `appData` | objeto | Requerido. Dónde se crea el correo electrónico y cómo se edita. Consulte [Datos de la aplicación](#app-data) para ver los campos de solicitud. |
| `headers` | objeto | Requerido. Encabezados de mensajes. Se requiere `subject`. Consulte [Encabezados](#headers) para ver los campos. |
| `settings` | objeto | Configuración de correo electrónico. Consulte [Configuración](#settings) para ver los campos de solicitud. |
| `data` | objeto | Contenido de correo electrónico: `html.body`, `text.body`, `text.syncFromHtml`. |
| `editorContext` | objeto | Contexto del editor: `dynamicContent`. |
| `templateId` | cadena | ID de la plantilla de correo electrónico desde la que se crea el correo electrónico. Cuando se proporciona, el contenido de la plantilla sobrescribe cualquier `data` enviado en la solicitud. |

### Solicitud

```http
POST /rest/asset/v2/email
Content-Type: application/json
x-app-type: marketo
```

```json
{
  "name": "Test email",
  "appData": {
    "workspaceId": "1",
    "folderId": "11715"
  },
  "headers": {
    "subject": "Test email",
    "fromName": "Example Sender",
    "fromEmail": "sender@example.com",
    "replyEmail": "sender@example.com"
  },
  "settings": {
    "isOperational": false,
    "isTextOnly": false,
    "isWebPageView": false,
    "enableUrlTracking": false
  },
  "templateId": "BodeaNewsletter"
}
```

### Respuesta

Devuelve el correo electrónico creado como [objeto de correo electrónico](#email-object), con el mismo formato que [Por identificador](#by-id).

## Actualización

Para actualizar un correo electrónico, especifique su ID de correo electrónico de Marketo y envíe los campos que desee cambiar. Todas las propiedades son opcionales y no se requiere ningún campo de encabezado. La solicitud acepta los campos siguientes, tal como se describe en [Crear](#create):

* `name`
* `description`
* `headers`
* `settings`
* `data`
* `editorContext`
* `templateId`

Cuando se proporciona `templateId`, el contenido de la plantilla sobrescribe tanto el contenido existente del correo electrónico como cualquier `data` enviado en la solicitud.

### Solicitud

```http
POST /rest/asset/v2/email/{id}/update
Content-Type: application/json
x-app-type: marketo
```

```json
{
  "description": "Updated test email",
  "headers": {
    "subject": "Test email - updated",
    "preheader": "Read the latest release notes"
  },
  "settings": {
    "enableUrlTracking": true
  }
}
```

### Respuesta

Devuelve el correo electrónico actualizado como [objeto de correo electrónico](#email-object), con el mismo formato que [Por identificador](#by-id).

## Administrar estado

Los correos electrónicos utilizan un borrador y un ciclo de vida aprobado. Para cambiar el estado de aprobación de un correo electrónico, utilice el punto final de transición de estado. Se requieren `contentId` y `action`.

Los valores válidos de `action` son:

* `approve`
* `unapprove`
* `discard`
* `create_draft`

### Solicitud

```http
POST /rest/asset/v2/email/state/transition
Content-Type: application/json
x-app-type: marketo
```

```json
{
  "contentId": "146",
  "action": "approve"
}
```

### Respuesta

Devuelve el correo electrónico después de la transición como un [objeto de correo electrónico](#email-object), con el mismo formato que [Por identificador](#by-id).

## Clonar

Para crear una copia de un correo electrónico existente, utilice el punto de conexión clonado. Se requieren `assetId`, `newAsset.name` y `newAsset.appData`. `newAsset.description` es opcional.

`newAsset.appData` identifica la carpeta, programa o área de trabajo de destino. Debe incluir al menos uno de `folderId`, `workspaceId` o `programId`. Cuando se proporciona `workspaceId` junto con `folderId` o `programId`, debe coincidir con el área de trabajo de esa carpeta o programa.

### Solicitud

```http
POST /rest/asset/v2/email/clone
Content-Type: application/json
x-app-type: marketo
```

```json
{
  "assetId": "146",
  "newAsset": {
    "name": "Test email - copy",
    "description": "Cloned from Test email",
    "appData": {
      "workspaceId": "1",
      "folderId": "11715"
    }
  }
}
```

### Respuesta

Devuelve el nuevo correo electrónico como [objeto de correo electrónico](#email-object), con el mismo formato que [Por identificador](#by-id).

## Eliminar

Para eliminar un correo electrónico, especifique su ID de correo electrónico de Marketo.

### Solicitud

```http
POST /rest/asset/v2/email/{id}/delete
Content-Type: application/json
x-app-type: marketo
```

Este extremo toma el recurso `id` en la ruta y no define un cuerpo de solicitud.

### Respuesta

```json
{
  "success": true,
  "requestId": "4c1a#1900ab13a02"
}
```

### Eliminación masiva

Elimina varios correos electrónicos por ID en una sola solicitud. Se requiere `assetIds`. Cada solicitud acepta un máximo de 20 recursos.

Para eliminar recursos aunque otros recursos hagan referencia a ellos, establezca `ignoreUsedBy` en `true`.

#### Solicitud

```http
POST /rest/asset/v2/email/bulk/delete
Content-Type: application/json
x-app-type: marketo
```

```json
{
  "assetIds": [
    "146",
    "147"
  ],
  "ignoreUsedBy": false
}
```

#### Respuesta

```json
{
  "success": true,
  "requestId": "8e2d#1900ab13b44"
}
```

## Utilizado por

Para recuperar recursos que hagan referencia a un correo electrónico, use el extremo `usedby`. Se requiere `assetId`. `pageIndex`, `pageSize` y `type` son opcionales.

### Solicitud

```http
POST /rest/asset/v2/email/usedby
Content-Type: application/json
x-app-type: marketo
```

```json
{
  "assetId": "146",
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

La siguiente respuesta es para un correo electrónico al que no hace referencia ningún otro recurso:

```json
{
  "success": true,
  "requestId": "a71f#1900ab13c55",
  "result": [],
  "pageDetails": {
    "totalItems": 0,
    "pageSize": 20,
    "currentPage": 0
  }
}
```

### Uso masivo por

Devuelve si se usa cada correo electrónico especificado y el número de lugares en los que se usa (`count`). No devuelve los propios recursos de referencia. Se requiere `assetIds`. Cada solicitud acepta un máximo de 50 recursos.

#### Solicitud

```http
POST /rest/asset/v2/email/bulk/usedby
Content-Type: application/json
x-app-type: marketo
```

```json
{
  "assetIds": [
    "146",
    "147"
  ]
}
```

#### Respuesta

```json
{
  "success": true,
  "requestId": "c93b#1900ab13d66",
  "result": [
    {
      "id": "146",
      "name": "Test email",
      "count": 0,
      "used": false
    },
    {
      "id": "147",
      "name": "Test email 2",
      "count": 0,
      "used": false
    }
  ]
}
```

## Notas

* La obtención y la eliminación en lote aceptan un máximo de 20 recursos por solicitud. El lote utilizado por acepta un máximo de 50.
* El extremo de filtro `pageSize` tiene un valor máximo de 50.
* Use la [referencia de extremo](https://developer.adobe.com/marketo-apis/api/asset#tag/Emails-(New)) para el esquema completo de los campos disponibles.
