---
title: Servidor MCP de Marketo Engage
description: Obtenga información sobre cómo conectar un asistente de IA al servidor de MCP de Marketo Engage y configurar las credenciales del cliente.
exl-id: ab446e56-6250-4af5-b03e-162991d09a5c
autotag-review: '2026-06-02T13:31:15.329Z'
TQID: 'https://experienceleague.adobe.com/PJJm7yv8HmbwMB2fsnfDCXs8zprDJK5Q5z2uiiCJRZI'
product_v2:
  - id: b27e5950-9033-45ac-9f86-eb22e567f615
    internal-label: Marketo Engage
feature_v2:
  - id: a7170d27-32ab-462b-a333-269abc654483
    internal-label: Smart Campaigns
  - id: b0bb9048-d951-48d8-8232-45cf248a7e27
    internal-label: Forms
  - id: b13bd2ad-8e65-49e5-9691-2a0d31067b35
    internal-label: Integrations
  - id: b3b8a63f-51fc-40f6-a7d2-a31c5d49fb45
    internal-label: Configuration
  - id: c2dbad80-0f5c-4d96-a798-2a65f93b8721
    internal-label: Assets
  - id: dca84292-69e9-4116-a575-667d31fa060d
    internal-label: APIs
  - id: e2290edd-b061-4880-9d79-dee306cf5aa9
    internal-label: Implementation
  - id: e64968b2-4ee5-47f9-8cae-0588f184b9eb
    internal-label: Programs
  - id: f82558ea-6af5-44eb-a424-5b3389abb0a3
    internal-label: Templates
role_v2:
  - id: ff6a42d2-313e-452e-93a6-792e4fad9ff8
    internal-label: Developer
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
topic_v2:
  - id: bbbea26f-9621-49eb-9ab8-e06fb3bbce8c
    internal-label: Artificial intelligence
source-git-commit: 65731bff35cc3480b29193e745d0d38096696787
workflow-type: tm+mt
source-wordcount: '2622'
ht-degree: 1%
---

# Servidor MCP [!DNL Marketo Engage]

El Protocolo de contexto de modelo (MCP) es un estándar abierto que conecta las herramientas de IA con servicios externos. El servidor MCP [!DNL Marketo Engage] conecta su asistente de IA a [!DNL Marketo]. Utilice esta página para configurar y verificar la conexión. Para obtener ejemplos de detección de herramientas, requisitos de disponibilidad y peticiones de datos de marketing, consulte [operaciones de MCP y ejemplos de peticiones de datos](mcp-server-operations.md).

Cuando la herramienta de IA llama al servidor MCP, el servidor utiliza las credenciales de esa solicitud para ejecutar la llamada de API de REST correspondiente. No es necesario instalar, implementar ni ejecutar software del lado del servidor.

>[!IMPORTANT]
>
>El Modelo de Protocolo de Contexto (MCP, por sus siglas en inglés) es un estándar de código abierto emergente y presenta riesgos de seguridad o confiabilidad. Las integraciones del servidor de Adobe MCP y la documentación relacionada se proporcionan &quot;tal cual&quot;, sin garantías de ningún tipo.
>La conexión de clientes o servidores MCP a los productos de Adobe es una configuración elegida por el cliente, y los clientes son responsables de evaluar la seguridad y la idoneidad de cualquier integración MCP. Adobe no se responsabiliza de los problemas que se deriven de una configuración incorrecta, un uso incorrecto del MCP, vulnerabilidades en implementaciones de terceros o acciones no deseadas realizadas a través de flujos de trabajo habilitados para MCP.
>Para reducir el riesgo, Adobe recomienda probar las integraciones en un entorno de zona protegida antes de usarlas de forma productiva y revisar y validar cuidadosamente todas las acciones y respuestas iniciadas por MCP antes de confirmarlas o depender de ellas.

## Casos de uso

Para encontrar una solicitud para su rol, vea [Ejemplos de solicitudes de persona](mcp-server-operations.md#prompt-examples).

El servidor proporciona acceso a [!DNL Marketo] datos y operaciones. El asistente de IA utiliza los datos devueltos para analizar los resultados o coordinar un flujo de trabajo. Algunos ejemplos son:

| Función | Objetivo | Ejemplo de flujo de trabajo |
| ---- | ---- | ---------------- |
| Usuario de marketing | Comprender la instancia | Inspeccione programas, carpetas, canales y las actividades grabadas de un posible cliente. |
| Usuario de marketing | Analizar rendimiento | Compare la participación por correo electrónico en una ventana de informes definida y prepare un informe descargable. |
| Usuario de marketing | Preparación de recursos de marketing | Cree un programa, cree una audiencia o prepare un formulario de registro para su revisión. |
| Administrador | Gestionar recursos compartidos | Revise las etiquetas de los programas, las copias de los programas regionales y las listas inteligentes utilizadas por varias campañas antes de cambiarlas. |
| Desarrollador | Actualizar configuración de campaña | Inspeccione las reglas de la lista inteligente o la configuración de flujo de campaña y aplique un cambio aprobado. |
| Administrador o desarrollador | Combinación de datos entre sistemas | Compare la actividad de marketing con los resultados de CRM o prepare un resumen de posibles clientes para un destino de [!DNL Slack] aprobado. |

El acceso a CRM, la mensajería [!DNL Slack] y la generación de archivos requieren herramientas y permisos independientes en su asistente de IA. No son funcionalidades proporcionadas por el servidor MCP [!DNL Marketo]. Descubra las herramientas disponibles antes de intentar un flujo de trabajo y revise los cambios y los destinos de uso compartido de datos antes de aprobarlos.

## Qué hace y no hace [!DNL Marketo Engage] MCP

Comprender el ámbito de MCP ayuda a establecer expectativas antes de conectar la herramienta de IA.

**MCP no:**

* Proporcionar acceso a los datos y las capacidades de [!DNL Marketo] mediante las API de REST estándar
* Ejecutar llamadas de API en su nombre mediante las credenciales que proporciona con cada solicitud
* Admitir varios usuarios simultáneos, cada uno conectado con sus propias credenciales
* Controlar la actualización del token de OAuth automáticamente. No es necesario administrar la caducidad del token
* Opere dentro de entornos aislados del inquilino para que los datos nunca se intersecten con la sesión de otro usuario

**MCP no:**

* Utilice, aloje o ejecute cualquier modelo de IA o aprendizaje automático. Su herramienta de IA realiza todo el procesamiento de IA, no el MCP
* Capacite o aprenda de cualquier dato, incluidos los datos de sus clientes
* Generar predicciones, recomendaciones o decisiones. La toma de decisiones es responsabilidad de la herramienta de IA descendente o del usuario
* Almacenar o conservar credenciales, datos de solicitud o estados de sesión entre solicitudes
* Requerir que instale, implemente o administre cualquier software del lado del servidor

Las solicitudes y respuestas de MCP pueden incluir datos de nivel de cliente potencial e información personal. Solicite únicamente los campos necesarios para la tarea y siga las directivas de su organización antes de exportar datos o compartirlos con otro servicio.

## Prerrequisitos

* Una instancia de [!DNL Marketo] con acceso a la API de REST habilitado
* Acceso a MCP habilitado para su ID de cuenta de Munchkin
* Acceso de administrador para crear credenciales de API en [!DNL Marketo] LaunchPoint
* Un cliente de IA compatible con MCP que admite encabezados de solicitud personalizados y HTTP transmisibles
* Acceso de red a la URL del servidor MCP: `https://marketo-mcp.adobe.io/mcp`

## Obtener credenciales de Marketo

Necesita los siguientes valores de su instancia de [!DNL Marketo]:

* **ID de cliente**
* **Secreto de cliente**
* **ID de cuenta de Munchkin**

Si ya los tiene, vaya a [Configurar la herramienta de IA](#configure-your-ai-tool).

### ID de cliente y secreto de cliente

1. Vaya a **[!UICONTROL Administración]** > **[!UICONTROL LaunchPoint]**.
1. Select su servicio API. Si no tiene uno, seleccione **[!UICONTROL Nuevo]** > **[!UICONTROL Nuevo servicio]**, elija **[!UICONTROL Personalizado]** como tipo de servicio y asigne un usuario de API dedicado.
1. Select **[!UICONTROL Ver detalles]** y copiar los valores de **[!UICONTROL ID de cliente]** y **[!UICONTROL Secreto de cliente]**.

### ID de cuenta de Munchkin

1. Vaya a **[!UICONTROL Administración]** > **[!UICONTROL Munchkin]**.
1. Copie la **[!UICONTROL cuenta de Munchkin]**. El formato es `XXX-XXX-XXX` y coincide con el prefijo de la dirección URL de la instancia.

## Configuración de la herramienta IA

Las configuraciones difieren ligeramente según la herramienta. Esta sección proporciona ejemplos de conexión para herramientas comunes.

>[!TIP]
>
>Para conectarse a varias instancias de [!DNL Marketo], agregue entradas independientes en la configuración de MCP con nombres únicos: `marketo-prod` y `marketo-staging`, cada uno con las credenciales correspondientes.

>[!BEGINTABS]

>[!TAB Escritorio Claude]

### Claude Desktop/Web {#claude-desktop}

Claude se conecta directamente al servidor MCP alojado. No es necesario que instale Node.js, descargue un puente o edite `claude_desktop_config.json`.

1. Vaya a **[!UICONTROL Personalizar]** > **[!UICONTROL Conectores]**.
1. Select **[!UICONTROL Agregar]** > **[!UICONTROL Agregar conector personalizado]**.
1. Escriba `https://marketo-mcp.adobe.io/mcp` y, a continuación, seleccione **[!UICONTROL Continuar]**.
1. Escriba un nombre de conector y seleccione **[!UICONTROL Sin inicio de sesión]** para el método de inicio de sesión.
1. En **[!UICONTROL Otras opciones]**, seleccione **[!UICONTROL Agregar encabezado adicional]**, desplácese hasta Encabezado personalizado... y agregue cada encabezado necesario:

   | Encabezado | Valor |
   | ------ | ----- |
   | `X-Marketo-Client-Id` | Su ID de cliente |
   | `X-Marketo-Client-Secret` | Secreto de cliente |
   | `X-Marketo-Munchkin-Id` | Su ID de cuenta de Munchkin |

1. Select **[!UICONTROL Add]**.

Para los planes de equipo y empresa, un propietario o administrador autorizado debe agregar el conector en **[!UICONTROL Configuración de la organización]** > **[!UICONTROL Conectores]** para que los miembros puedan conectarse a él. Si Claude no aprueba un nombre de encabezado personalizado, póngase en contacto con el servicio de asistencia técnica de Anthropic para solicitar la aprobación.

Después de agregar el conector, actívelo desde el compositor de chat para cada conversación en la que desee utilizarlo. Consulte la ayuda del [conector MCP remoto de Claude](https://support.claude.com/en/articles/11175166-get-started-with-custom-connectors-using-remote-mcp){target="_blank"}.

>[!TAB Cursor]

### Cursor {#cursor}

Agregue la entrada `marketo` bajo `mcpServers` en `~/.cursor/mcp.json` para su cuenta de usuario o `.cursor/mcp.json` en el directorio del proyecto. Conservar los servidores existentes y reemplazar los marcadores de posición de credenciales con sus valores:

```json
{
  "mcpServers": {
    "marketo": {
      "url": "https://marketo-mcp.adobe.io/mcp",
      "headers": {
        "X-Marketo-Client-Id": "YOUR-CLIENT-ID",
        "X-Marketo-Client-Secret": "YOUR-CLIENT-SECRET",
        "X-Marketo-Munchkin-Id": "YOUR-MUNCHKIN-ID"
      }
    }
  }
}
```

Confirme que el servidor está activado en la configuración de MCP del cliente. Ver [Ayuda de MCP del cursor](https://docs.grok.com/build/agents-window/mcp){target="_blank"}.

>[!TAB CLI de código Claude]

### Código Claude (CLI) {#claude-code}

Ejecute el siguiente comando en el terminal, sustituyendo las credenciales:

```bash
claude mcp add --transport http marketo \
  https://marketo-mcp.adobe.io/mcp \
  --header "X-Marketo-Client-Id: YOUR-CLIENT-ID" \
  --header "X-Marketo-Client-Secret: YOUR-CLIENT-SECRET" \
  --header "X-Marketo-Munchkin-Id: YOUR-MUNCHKIN-ID"
```

El comando agrega el servidor para el proyecto actual y su cuenta de usuario. Para que esté disponible entre proyectos, agregue `--scope user`. Para comprobar la conexión en el código Claude, ejecute `/mcp`. Ver [Ayuda de MCP de Claude Code](https://code.claude.com/docs/en/mcp){target="_blank"}.

El comando almacena los valores de encabezado proporcionados en la configuración del cliente.

>[!TAB Códice OpenAI]

### Códice OpenAI {#codex}

Agregue lo siguiente a `~/.codex/config.toml`, conservando cualquier configuración existente:

```toml
[mcp_servers.marketo]
url = "https://marketo-mcp.adobe.io/mcp"

[mcp_servers.marketo.env_http_headers]
X-Marketo-Client-Id = "MARKETO_CLIENT_ID"
X-Marketo-Client-Secret = "MARKETO_CLIENT_SECRET"
X-Marketo-Munchkin-Id = "MARKETO_MUNCHKIN_ID"
```

Establezca `MARKETO_CLIENT_ID`, `MARKETO_CLIENT_SECRET` y `MARKETO_MUNCHKIN_ID` en el entorno del proceso que ejecuta Codex. Los valores de `env_http_headers` son nombres de variables de entorno, no credenciales.

Inicie una nueva sesión del Codex y ejecute `/mcp` para comprobar la conexión. Consulte la [ayuda del MCP del códice de OpenAI](https://learn.chatgpt.com/docs/extend/mcp?surface=cli){target="_blank"}.

>[!TAB CLI de Gemini]

### CLI de Gemini

Para agregar el servidor MCP [!DNL Marketo Engage] a la configuración de usuario, establezca `MARKETO_CLIENT_ID`, `MARKETO_CLIENT_SECRET` y `MARKETO_MUNCHKIN_ID` en el entorno de shell. A continuación, ejecute el siguiente comando:

```bash
gemini mcp add --transport http -s user marketo https://marketo-mcp.adobe.io/mcp \
  -H "X-Marketo-Client-Id: $MARKETO_CLIENT_ID" \
  -H "X-Marketo-Client-Secret: $MARKETO_CLIENT_SECRET" \
  -H "X-Marketo-Munchkin-Id: $MARKETO_MUNCHKIN_ID"
```

Los valores de encabezado guardados son credenciales, no referencias de variables de entorno. Proteja el archivo de configuración y no lo comprometa con el control de versiones.

Para agregar el servidor a un proyecto, omita `-s user` y ejecute el comando desde el directorio del proyecto. Para configurar el servidor manualmente, agregue los mismos valores de servidor y encabezado bajo `mcpServers` en `.gemini/settings.json` o `~/.gemini/settings.json`.

Reinicie la sesión y ejecute `/mcp` para comprobar la conexión. Ver [Ayuda MCP de Gemini CLI](https://geminicli.com/docs/tools/mcp-server/){target="_blank"}.

>[!TAB Código VS con el copiloto de GitHub]

### Código VS con el copiloto de GitHub {#vscode}

Para añadir el servidor al Copiloto con la configuración guiada:

1. En una sesión de chat de Copilot, seleccione la interfaz de Copilot.
1. Ejecute **[!UICONTROL Chat: Abrir personalizaciones]** y, a continuación, seleccione **[!UICONTROL Servidores MCP]** > **[!UICONTROL Agregar servidor]**.
1. Escriba un nombre de servidor y `https://marketo-mcp.adobe.io/mcp`.
1. Select **[!UICONTROL HTTP]** y elija **[!UICONTROL Global]** > **[!UICONTROL Copilot Global]**.
1. Añada los tres encabezados necesarios:

   | Encabezado | Valor |
   | ------ | ----- |
   | `X-Marketo-Client-Id` | `${MARKETO_CLIENT_ID}` |
   | `X-Marketo-Client-Secret` | `${MARKETO_CLIENT_SECRET}` |
   | `X-Marketo-Munchkin-Id` | `${MARKETO_MUNCHKIN_ID}` |

1. Establezca las tres variables de entorno en el entorno que ejecuta el código VS o el host remoto.
1. Guarde la configuración e inicie una nueva sesión de Copilot.

Revise las solicitudes de confianza del servidor. Luego pídale al copiloto que enumere los canales disponibles de [!DNL Marketo] para verificar la conexión.

Para configurar el servidor sin la configuración guiada, agregue esta entrada a `mcpServers` en `~/.copilot/mcp-config.json` o en `$COPILOT_HOME/mcp-config.json` si establece `COPILOT_HOME`. Conservar los servidores existentes:

```json
{
  "mcpServers": {
    "marketo": {
      "type": "http",
      "url": "https://marketo-mcp.adobe.io/mcp",
      "tools": ["*"],
      "headers": {
        "X-Marketo-Client-Id": "${MARKETO_CLIENT_ID}",
        "X-Marketo-Client-Secret": "${MARKETO_CLIENT_SECRET}",
        "X-Marketo-Munchkin-Id": "${MARKETO_MUNCHKIN_ID}"
      }
    }
  }
}
```

La configuración del copiloto nativo utiliza referencias de `mcpServers` y `${MARKETO_CLIENT_ID}`. Los archivos administrados por el editor como `.vscode/mcp.json` utilizan el formato independiente `servers` y las referencias `${env:MARKETO_CLIENT_ID}`. La configuración de Copilot no lee estos archivos directamente; solo se pueden reenviar las definiciones aptas. No mezcle los dos formatos. Consulte la [ayuda de configuración de MCP del código VS](https://code.visualstudio.com/docs/agents/reference/mcp-configuration){target="_blank"}.

>[!TAB Copilot Studio]

### Copilot Studio

Active la orquestación generativa para su agente antes de agregar herramientas de MCP. Use un conector personalizado para definir los tres encabezados [!DNL Marketo] necesarios. El encabezado de clave de API única del asistente de incorporación de MCP no proporciona los tres valores.

En la página de **[!UICONTROL Herramientas]** del agente, seleccione **[!UICONTROL Agregar una herramienta]** > **[!UICONTROL Nueva herramienta]** > **[!UICONTROL Conector personalizado]**. En Power Apps, crea un conector personalizado y usa el **[!UICONTROL editor Swagger]** para escribir la siguiente definición:

```yaml
swagger: '2.0'
info:
  title: Marketo MCP Server
  description: Connect to the Marketo MCP server.
  version: 1.0.0
host: marketo-mcp.adobe.io
basePath: /
schemes:
  - https
paths:
  /mcp:
    post:
      summary: Marketo MCP Server
      description: Invoke the Marketo MCP server.
      operationId: InvokeServer
      x-ms-agentic-protocol: mcp-streamable-1.0
      parameters:
        - name: X-Marketo-Client-Id
          in: header
          description: Client ID.
          type: string
          required: true
        - name: X-Marketo-Client-Secret
          in: header
          description: Client secret.
          type: string
          required: true
        - name: X-Marketo-Munchkin-Id
          in: header
          description: Munchkin ID.
          type: string
          required: true
      responses:
        '200':
          description: Immediate Response
securityDefinitions: {}
security: []
```

Guarde o actualice el conector y vuelva a Copilot Studio. Agregue el conector a su agente y abra la sección **[!UICONTROL Entradas]** del conector. Agregue cada encabezado como entrada y proporcione su valor desde la conexión o una expresión de Power Fx controlada. No incluya credenciales en la definición de OpenAPI ni en las instrucciones del agente.

Si actualiza la definición de OpenAPI de un conector existente, elimine y vuelva a añadir el conector en cada agente que lo utilice. El agente debe actualizar sus entradas de conector antes de que los cambios estén disponibles.

>[!IMPORTANT]
>
>La compatibilidad con el encabezado personalizado de Copilot Studio ha tenido problemas al reenviar nombres de encabezado que comienzan por `X-`. Compruebe que los tres nombres de encabezado de Marketo exactos llegan al servidor. Si no se reenvía un encabezado, póngase en contacto con el soporte técnico de Microsoft; no le cambie el nombre porque el servidor MCP de Marketo requiere estos nombres.

Consulte la ayuda de [Microsoft para conectar un agente a un servidor MCP existente](https://learn.microsoft.com/en-us/microsoft-copilot-studio/mcp-add-existing-server-to-agent){target="_blank"} y [agregar encabezados personalizados a los conectores MCP en Copilot Studio](https://microsoft.github.io/mcscatblog/posts/mcp-custom-headers/){target="_blank"}.

>[!TAB Glean]

### Espigar {#glean}

Para agregar `https://marketo-mcp.adobe.io/mcp`, siga la [ayuda de configuración del servidor MCP de Glean](https://docs.glean.com/administration/tools/connect-remote-mcp-servers-to-glean){target="_blank"}. Compruebe primero el catálogo **[!UICONTROL Connectors]**. Para un servidor personalizado o no enumerado, use **[!UICONTROL Admin Console]** > **[!UICONTROL Platform]** > **[!UICONTROL Tools]** > **[!UICONTROL Import tools from MCP server]**.

El equipo de soporte técnico de [Glean debe configurar los encabezados personalizados](https://docs.glean.com/administration/tools/mcp-custom-headers){target="_blank"} siguientes. Incluya el nombre del servidor, la dirección URL y los nombres de encabezado necesarios en la solicitud de asistencia y coordine la administración segura de los valores de credenciales. Una conexión de clave de API estándar por sí sola no proporciona los tres encabezados.

| Encabezado | Valor |
| ------ | ----- |
| `X-Marketo-Client-Id` | Su ID de cliente |
| `X-Marketo-Client-Secret` | Secreto de cliente |
| `X-Marketo-Munchkin-Id` | Su ID de cuenta de Munchkin |

Después de que Glean confirme que los encabezados están activos, pruebe la conexión con una solicitud de solo lectura antes de poner las herramientas a disposición de otros usuarios.

>[!TAB Otras herramientas]

### Otras herramientas {#other-tools}

Adobe aloja el servidor MCP [!DNL Marketo] y lo expone en una dirección URL pública. Cualquier cliente MCP que admita servidores remotos a través de transporte HTTP transmisible se conecta a él.
Los clientes que admiten conexiones HTTP remotas directas no necesitan un puente ni software de servidor instalado localmente. Si la herramienta no aparece en la lista anterior, utilice los detalles de conexión siguientes para configurarla manualmente.

**Detalles de conexión:**

| Configuración | Valor |
| ------- | ----- |
| Transporte | HTTP (HTTP transmisible) |
| URL del servidor | `https://marketo-mcp.adobe.io/mcp` |

**Encabezados de autenticación:**

Envíe los tres encabezados con cada solicitud. El lugar donde se introduce la URL del servidor y los encabezados dependen de la herramienta, por lo que consulte su documentación de MCP.

| Encabezado | Valor |
| ------ | ----- |
| `X-Marketo-Client-Id` | Su ID de cliente |
| `X-Marketo-Client-Secret` | Secreto de cliente |
| `X-Marketo-Munchkin-Id` | Su ID de cuenta de Munchkin |

Si su herramienta acepta una configuración JSON, comience con los ejemplos de [Cursor](#cursor) o [Código VS](#vscode), y ajuste las claves y la sintaxis de las variables de entorno para que coincidan con el esquema de la herramienta.

>[!ENDTABS]

Después de conectarse, pídale al asistente de IA que use el servidor MCP [!DNL Marketo] para enumerar los canales disponibles sin cambiar ningún dato. Inspeccione la llamada de herramienta y su respuesta para confirmar que la solicitud utiliza el servidor deseado y devuelve datos sin un error de conexión o autenticación.

## Operaciones disponibles {#available-operations}

Utilice el asistente conectado para descubrir las herramientas actuales en lugar de depender de una lista de comandos fija. Consulte [Detectar operaciones disponibles](mcp-server-operations.md#supported-operations) para ver solicitudes de detección y restricciones de credenciales de cliente.

Para ver ejemplos orientados a tareas que cubren programas, campañas, audiencias, formularios e informes, consulte [Ejemplos de mensajes](mcp-server-operations.md#prompt-examples).

## Resolución de problemas

| Error | Causa | Corregir |
| ------- | ------- | ----- |
| &quot;No se han proporcionado las credenciales de Marketo&quot; | Falta uno o más de `X-Marketo-Client-Id`, `X-Marketo-Client-Secret` o `X-Marketo-Munchkin-Id`. | Compruebe que todos los encabezados de credenciales del cliente de Marketo estén presentes en la configuración. |
| &quot;401 No autorizado&quot; | Faltan las credenciales, no son válidas o han caducado. Con las credenciales del cliente de Marketo, el ID o el secreto del cliente son incorrectos. Con un token de IMS, el token no es válido o ha caducado. | Compruebe las credenciales del método de autenticación. Para obtener las credenciales de cliente, vuelva a comprobar **[!UICONTROL el ID de cliente]** y **[!UICONTROL el secreto de cliente]** en **[!UICONTROL Admin]** > **[!UICONTROL LaunchPoint]**. Para un token de IMS, genere un nuevo token y actualice el encabezado `Authorization`. |
| &quot;403 Prohibido&quot; | Sus credenciales son válidas, pero la instancia de [!DNL Marketo] no está habilitada para el acceso a MCP. | Póngase en contacto con su administrador de MCP [!DNL Marketo] para habilitar el acceso de MCP a su ID de cuenta de Munchkin. |
| &quot;Demasiadas solicitudes&quot; (límite de tasa) | Ha enviado demasiadas solicitudes en un breve período o demasiadas solicitudes al mismo tiempo y ha alcanzado los límites de API de su instancia de [!DNL Marketo]. | Reduzca la frecuencia y la cantidad de solicitudes que envía a la vez y espere un poco antes de volver a intentarlo. Use un usuario de API dedicado para rastrear y administrar su cuota. |
| Tiempo de espera de conexión o rechazado | No se puede acceder al servidor MCP desde la red. | Confirme que puede acceder a la URL del servidor desde su entorno. Compruebe los requisitos de VPN si corresponde. |
| Las llamadas a herramientas devuelven resultados vacíos | El usuario de la API carece de permisos para el tipo de recurso solicitado. | Pida al administrador de [!DNL Marketo] que revise la función de usuario y los permisos de la API. |

## Consideraciones de seguridad

>[!IMPORTANT]
>
>Use un usuario de API dedicado en [!DNL Marketo] con solo los permisos necesarios para su trabajo. No reutilice las credenciales de administrador para el acceso a la API.

* **Credenciales por solicitud.** El ID del cliente, el Secreto del cliente y el ID de Munchkin se transmiten en encabezados HTTP con cada solicitud. El servidor no conserva las credenciales del cliente.
* **Aislamiento de varios inquilinos.** Cada solicitud utiliza su propio conjunto de credenciales. Los datos no se cruzan con la sesión de ningún otro usuario.
* **lista de permitidos de Munchkin ID.** El servidor solo acepta solicitudes para instancias de [!DNL Marketo] aprobadas. Las solicitudes que utilizan un ID de Munchkin no autorizado se rechazan con un error 403.
* **límites de tasa de API.** El servidor MCP hereda los límites de tasa de API de su instancia [!DNL Marketo]. Utilice un usuario de API dedicado para rastrear y administrar el consumo de cuotas.
* **Mantener credenciales fuera del control de versiones.** Utilice la administración de secretos admitida por el cliente o la sintaxis de variables de entorno. La sintaxis difiere según el cliente, y la expansión del shell en un comando setup puede guardar credenciales literales en un archivo de configuración. Proteja los archivos de configuración personal y los archivos del repositorio.

## Gobernanza y retención de datos

### Administración de credenciales

* El servicio no mantiene las credenciales del cliente y el cliente las proporciona por solicitud, lo que ayuda a limitar la exposición de las credenciales dentro del servicio.

### Modelo de interacción de API

* Uso del agente: los agentes utilizan el servidor MCP para invocar las API de Marketo admitidas.
* Alineación del modelo de autenticación: El servicio utiliza el mismo modelo de autenticación de API externa documentado para las API de Marketo.

### Autenticación y autorización

* Privilegio Least: los permisos efectivos se heredan del usuario solo de la API de Marketo asignado al servicio LaunchPoint del cliente, lo que permite una administración de menos privilegios dentro de la configuración de Marketo del cliente.
* Sin persistencia de tokens del lado del servidor: El servicio sigue evitando el almacenamiento del lado del servidor de credenciales de cliente o tokens.  

### Registro y monitorización

* Registro de seguridad: los registros JSON estructurados se enrutan a través de Bit fluido a Splunk, con enmascaramiento de datos confidenciales y filtrado adicional para admitir requisitos de cumplimiento.
* Soporte de auditoría: estos controles admiten la monitorización continua de la disponibilidad del servicio, los eventos relevantes para la seguridad y la calidad operativa.
* Sin almacenamiento secreto del lado del servidor: la implementación de MCP no almacena las credenciales de los clientes y los clientes deben proporcionarlas por solicitud.
* Administración de tokens: los tokens de acceso son de corta duración, las respuestas de tokens se marcan como sin almacenamiento y los tokens se aceptan a través de mecanismos de autorización estándar en lugar de transmisión de cadena de consulta.
* Acceso operativo basado en funciones: el acceso de implementación administrativa se rige por las funciones de infraestructura de Adobe y los controles basados en grupos, mientras que los permisos del plano de datos se heredan de la configuración de usuario de la API de Marketo del cliente.
* Auditoría y observabilidad: el registro, el enmascaramiento, la monitorización y las alertas de seguridad están habilitados para admitir la investigación, el seguimiento del estado del servicio y la supervisión operativa.
