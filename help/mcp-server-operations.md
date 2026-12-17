---
title: Operaciones de MCP de Marketo Engage y ejemplos de indicadores
description: Aprenda a descubrir las herramientas de MCP de Marketo Engage y a adaptar los ejemplos rápidos para programas, campañas, audiencias, formularios e informes de marketing con un asistente de IA.
autotag-review: '2026-06-02T13:31:42.084Z'
TQID: 'https://experienceleague.adobe.com/qvrWbHOCsCCHctduNDxMhkE8JAKxZk8FCYfKvzxfcYA'
product_v2:
  - id: b27e5950-9033-45ac-9f86-eb22e567f615
    internal-label: Marketo Engage
feature_v2:
  - id: a7170d27-32ab-462b-a333-269abc654483
    internal-label: Smart Campaigns
  - id: b0bb9048-d951-48d8-8232-45cf248a7e27
    internal-label: Forms
  - id: dca84292-69e9-4116-a575-667d31fa060d
    internal-label: APIs
  - id: e64968b2-4ee5-47f9-8cae-0588f184b9eb
    internal-label: Programs
role_v2:
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
topic_v2:
  - id: bbbea26f-9621-49eb-9ab8-e06fb3bbce8c
    internal-label: Artificial intelligence
source-git-commit: e8c0d5ecda58ff6636cd630f50fc88aa1276f119
workflow-type: tm+mt
source-wordcount: '2242'
ht-degree: 0%
---

# [!DNL Marketo Engage] operaciones de MCP y ejemplos de mensajes

Descubra [!DNL Marketo Engage] operaciones de MCP y adapte estas indicaciones a su instancia.

Para obtener información de configuración, consulte [Servidor MCP](mcp-server.md).

## Descubra las operaciones disponibles {#supported-operations}

Pida al asistente conectado que descubra las herramientas actuales:

* &quot;Utilice la herramienta Marketo MCP `list_tool_categories` para enumerar las categorías de operación disponibles&quot;.
* &quot;Utilice la herramienta Marketo MCP `search_tools` para buscar operaciones para administrar campañas inteligentes&quot;.

Sustituya la segunda tarea según sea necesario. Si las herramientas de detección no están disponibles, pídale al asistente que enumere sus [!DNL Marketo] herramientas de MCP.

Los resultados dependen de los permisos, las funciones de instancia y las restricciones del cliente. No son una referencia completa de la API de REST.

Para conexiones que usan credenciales de cliente [!DNL Marketo], no se admiten las siguientes capacidades:

* Herramientas de SMS
* Herramientas de notificación push
* Mensaje en la aplicación y herramientas de programa en la aplicación
* Programando campañas inteligentes con `schedule_smart_campaign`
* Herramientas de administración de usuarios

La operación `schedule_campaign` admitida programa campañas por lotes en programas, no en campañas de déclencheur. Los cambios pueden requerir confirmación y permisos adicionales.

## Utilice los ejemplos de mensajes

Reemplace los marcadores de posición entre corchetes por sus valores. Para análisis, incluya las [definiciones de informes](#reporting-definitions-and-limits) relevantes. La disponibilidad de herramientas varía.

Inicie cada tarea con esta instrucción compartida:

&quot;Use Marketo MCP. Descubra las herramientas y los esquemas necesarios, resuelva nombres en ID y pregunte por coincidencias ambiguas. Mostrar cambios y esperar la aprobación, luego volver a leer la configuración guardada. Requerir autorización por separado para activar, aprobar recursos, programar, enviar o compartir datos externamente. Informar de errores y acciones no admitidas sin sustituir otra acción&quot;.

* Realizar pruebas en un espacio de trabajo de prueba siempre que sea posible. Los indicadores no reemplazan los permisos ni los controles de aprobación del cliente.
* Compruebe los tipos de objetos y los ID. Las ID de los distintos tipos de objeto no son intercambiables.
* Mantener informes de solo lectura. Recupere todas las páginas, deduplique por ID estables y revele resultados incompletos.
* Solicite solo los campos necesarios. Mantenga las exportaciones de posibles clientes en ubicaciones aprobadas y comparta los agregados de forma predeterminada.
* Los archivos y paneles requieren herramientas independientes, al igual que las integraciones de CRM y [!DNL Slack].

## Solicitar ejemplos por persona {#prompt-examples}

Elija una tarea y anteponga la instrucción compartida.

| Persona | Ejemplos de indicaciones |
| ------- | --------------- |
| Usuario de marketing | [Crear un programa de seminario web](#create-a-webinar-program)<br>[Crear una audiencia comprometida](#build-an-engaged-audience)<br>[Informar sobre la adquisición de posibles clientes](#report-on-lead-acquisition)<br>[Comparar el rendimiento de los correos electrónicos](#compare-email-performance)<br>[Investigar un recorrido de posibles clientes](#investigate-a-lead-journey) |
| Administrador | [Clonar un programa regional](#clone-a-regional-program)<br>[Actualizar metadatos de campaña](#update-campaign-metadata)<br>[Auditar una audiencia de renovación de participación](#audit-a-re-engagement-audience)<br>[Investigar un recorrido de posibles clientes](#investigate-a-lead-journey) |
| Desarrollador | [Cambiar un paso de espera de campaña](#change-a-campaign-wait-step)<br>[Informar sobre la adquisición de posibles clientes](#report-on-lead-acquisition)<br>[Preparar una revisión de formulario](#prepare-a-form-revision) |

### Creación de un programa de seminario web

&quot;Prepare un programa de seminario web denominado [nombre del programa] en [carpeta de marketing principal] en [espacio de trabajo] para [fecha y hora del seminario web, incluida la zona horaria].

1. Compruebe los tipos compatibles, los canales y las etiquetas necesarias. Utilice Event o EventWithWebinar solo con un canal y una integración compatibles.
1. Compruebe que el elemento principal tiene `folderType='Marketing Folder'`, `isSystem=false` y un elemento principal que no sea nulo. Compruebe si hay nombres de programas duplicados.
1. Proponer la configuración y las etiquetas del programa para [region], [product] y [owner]. Después de la aprobación, cree el shell y devuelva su ID, la configuración guardada y la URL, si está disponible.
1. Enumerar la configuración y las comprobaciones de calidad restantes. No describa el shell como un seminario web configurado&quot;.

### Clonar un programa regional

&quot;Prepare una copia regional de [programa de plantilla] como [nuevo nombre de programa] en [carpeta de destino], [espacio de trabajo].

1. Inspeccione los recursos de origen y secundarios, incluidos los tokens. Compruebe los canales válidos, las etiquetas requeridas y los duplicados de destino.
1. Proponer etiquetas para [region], [product] y [owner]. Marque los vínculos heredados y los detalles del remitente, además de las campañas activas o programadas.
1. Después de la aprobación, clonar una vez. Compruebe el destino antes de volver a intentar resultados inciertos. Crear [nombre, valor y tipo de token] solo si están ausentes; no suponga que `create_token` actualiza los tokens.
1. Devuelven el ID de programa, el inventario de recursos y los cambios regionales restantes. Comprobar estados de campaña heredados. No iniciar&quot;.

### Actualización de metadatos de campaña

&quot;Inspeccione [nombre o ID de campaña] en [espacio de trabajo], incluido su programa principal, la lista inteligente de propiedad de la campaña con reglas configuradas, el flujo y las ejecuciones programadas.

1. Nombre de propuesta [nuevo nombre], descripción [nueva descripción] y `dedupByEmail` [verdadero o falso]. Explique cómo afecta la deduplicación a los registros que comparten un correo electrónico.
1. Después de la aprobación, actualice solo los metadatos. Preserve la audiencia y el flujo y verifique los valores guardados.
1. Evaluar una ejecución por separado en [fecha, hora y zona horaria] solo para una campaña por lotes en un programa. Compruebe la idoneidad de la audiencia, la preparación del recurso y las ejecuciones duplicadas. Devuelve el recuento correspondiente, los bloqueadores, los horarios existentes y la hora UTC propuesta.
1. Requerir aprobación de programación por separado y comprobar la ejecución guardada. La programación por lotes no se aplica a las campañas de déclencheur&quot;.

### Cambiar un paso de espera de campaña

&quot;Cambie solamente la opción predeterminada de [Paso de espera o posición] en la campaña [ID de campaña], [espacio de trabajo], a [duración y unidad].

1. Identifique el paso y los ID de opción predeterminados. Compruebe la configuración admitida y las restricciones de duración. Utilice ID de restricción de nivel de tipo, no ID de atributo de instancia, y la codificación de valor requerida.
1. Mostrar la comparación de diferencias. Si está activo o programado, acuerde primero un enfoque de mantenimiento. No suponga que se admite la desactivación o que esto reprograma a las personas que ya están esperando.
1. Después de la aprobación, actualice la opción predeterminada y compruebe su duración y unidad. Confirme que las ramas, las condiciones y otros pasos no han cambiado.&quot;

### Creación de una audiencia comprometida

&quot;Prepare el nombre de la lista inteligente [list] en [carpeta o programa principal], [espacio de trabajo], para las personas comercializables de [país o región] que hicieron clic en un vínculo en [ID de correo electrónico del producto] o que rellenaron [ID de formulario del producto] en los 90 días que finalizan a las [fecha y hora, incluida la zona horaria].

1. Resuelva filtros e ID de recursos. Aplicar [directiva de consentimiento o campo]; una dirección de correo electrónico por sí sola no establece consentimiento.
1. Proponer reglas de idoneidad con supresiones no válidas de correo electrónico, marketing suspendido y canceladas de suscripción. Usar elegibilidad `AND` (correo electrónico, clic en `OR` para rellenar el formulario). Defina el control nulo.
1. Después de la aprobación, configure todas las reglas y la lógica personalizada con la ventana UTC exacta, reemplazando las restricciones de fecha predeterminadas.
1. Compruebe las reglas y fechas guardadas antes de devolver el recuento correspondiente. No utilice una lista vacía o no verificada como audiencia&quot;.

### Auditoría de una audiencia de renovación de participación

&quot;Auditar la lista inteligente [Id. de lista inteligente] en [espacio de trabajo] para las personas elegibles de [región] que se crearon antes de la ventana de 90 días y finalizaron a las [fecha y hora, incluida la zona horaria] y que no hicieron clic en un correo electrónico de marketing ni rellenaron un formulario de marketing durante esa ventana.

1. Inspeccione reglas, fechas y dependencias. Comparar consentimiento y supresiones con [directiva de consentimiento]. Revelar consumidores desconocidos.
1. Lógica de propuesta: `AND` elegible creado antes de que la ventana `AND NOT` hiciera clic en la ventana `AND NOT` y que rellenara un formulario en la ventana. Esto no excluye otras participaciones.
1. Conservar criterios no relacionados. Para listas compartidas o activas, pregunta si clonar en [destino aprobado] o editar en contexto.
1. Después de la aprobación, aplique los cambios, verifique la configuración y compare los recuentos. Informar de dependencias sin resolver. No vuelva a enviar campañas ni mensajes&quot;.

### Informe sobre adquisición de posibles clientes

&quot;Genere un informe de participación y adquisición de posibles clientes de solo lectura para [espacio de trabajo o ámbito] durante los 90 días que finalizan a las [fechas y horas, incluida la zona horaria]. Usar [zona horaria de informe] para grupos semanales.

1. Confirme los campos, los tipos de actividades y el ámbito. Notificar restricciones de ámbito no admitidas en lugar de incluir datos no relacionados.
1. Extraer posibles clientes por tiempo de creación en fragmentos de como máximo 31 días. Ponga en cola y sondee los trabajos con retroceso enlazado y, a continuación, recupere los archivos. Deduplique por ID de posible cliente y aplique la ventana UTC.
1. Mostrar adquisición semanal y [campo de origen, región o producto] grupos. Incluya las tasas de campo que faltan y la calificación actual usando [definición de calificación].
1. Recupere actividades de clic y rellenado de cohorte. Separe los recuentos de eventos de las personas únicas y calcule la cuota de participación. No generalice a toda la base de datos.
1. Devolver tablas, asignaciones de campos, cobertura y tres conclusiones. Incluya un CSV si hay herramientas de archivo disponibles.&quot;

### Comparar rendimiento de correo electrónico

&quot;Analice el [ámbito de correo electrónico o programa] durante los 90 días que finalizan a las [fechas y horas, incluida la zona horaria], con tendencias semanales en [zona horaria de informes]. No cambie recursos ni registros de posibles clientes.

1. Resuelva los ID de correo electrónico y los tipos de actividad. Recupere todas las páginas para envíos, envíos, aperturas, clics, devoluciones y cancelaciones de suscripción dentro de la ventana UTC y el ámbito del recurso.
1. Notificar recuentos de eventos y distintas personas por correo electrónico. Separe los abridores y los pulsadores sin procesar de las tasas de cohorte de destinatario definidas a continuación.
1. Clasificar correos electrónicos que cumplan [número mínimo de envíos]. Devuelva el correo electrónico y las tablas semanales, un CSV si está disponible y tres recomendaciones.
1. Revelar los límites de seguimiento y atribución. Filtre bots o atributos que cada individuo envíe solo con campos fiables. No declare la paridad con el informe de rendimiento de correo electrónico nativo.&quot;

### Investigar un recorrido de posible cliente

&quot;Cree una descripción general de interacción de solo lectura de 90 días para [correo electrónico de posible cliente o ID], que termine a las [fechas y horas, incluida la zona horaria], limitada opcionalmente a [ámbito del programa].

1. Resuelva el ID de posible cliente y los tipos de actividades disponibles. Pregunte a qué persona inspeccionar si el correo electrónico coincide con varios ID.
1. Recupere las interacciones registradas, incluidas las actividades de programa y lista. Incluir cambios de ciclo vital o de puntuación solo cuando estén disponibles.
1. Cree una cronología en [zona horaria de informes] y resuelva los ID de recursos. Resumir los recuentos y la primera y última participación observada, con los campos actuales relevantes.
1. Distinguir el historial registrado del estado actual y revelar lagunas. Devolver un CSV de resumen y de cronología si está disponible. Omitir información personal no relacionada. No inscriba, puntee ni contacte con el posible cliente&quot;.

### Preparar una revisión de formulario

&quot;Prepare una copia revisada de [nombre o ID] del formulario de origen como [nombre de formulario nuevo] en [carpeta o programa de destino], [espacio de trabajo], sin publicarlo.

1. Inspeccione la configuración y las dependencias. Resuelva los campos Correo electrónico y API de la empresa y compruebe los duplicados de destino.
1. Proponga el correo electrónico, la compañía opcional y las etiquetas requeridos arriba de las entradas con [etiquetas aprobadas por privacidad y texto de ayuda]. Conservar el resto de configuraciones, incluido el consentimiento y el comportamiento de agradecimiento.
1. Después de la aprobación, clone y aplica los cambios acordados. Compruebe con el origen y devuelva el ID del formulario, la URL si está disponible y cualquier hueco en la verificación.
1. Enumere las comprobaciones de envío manual para la validación de campos, el estado del visitante y el consentimiento. Incluya valores ocultos y navegación de agradecimiento. Deje pendiente la publicación y el reemplazo de incrustación; las lecturas de configuración no verifican los envíos&quot;.

## Ejemplos de flujo de trabajo adicionales

Utilice estas indicaciones con la instrucción compartida.

| Tarea | Mensaje de ejemplo |
| ---- | -------------- |
| Inspeccione la instancia | &quot;En [espacio de trabajo], resuma las carpetas, tipos de programas, canales y etiquetas disponibles que sean relevantes para [la tarea de marketing]. No cambie los datos&quot;. |
| Creación de un programa y una campaña | &quot;Proponer el programa [nombre de programa] con [tipo de programa y canal] en [espacio de trabajo y carpeta], y la campaña inteligente [nombre de campaña] dentro de él. Descubra cómo configurar la campaña como ejecutable y hacer referencia a [nombre o ID de lista inteligente]. Mostrar pasos y bloqueadores admitidos y luego esperar a que se apruebe. No lo ejecute ni lo programe&quot;. |
| Actualizar listas inteligentes compartidas | &quot;Encuentre las listas inteligentes utilizadas por [programas] y proponga agregar [filtros]. Informar sobre los consumidores conocidos y las lagunas de detección. Mostrar cada regla y lógica para diferenciar y proponer clones para listas compartidas activas. Espere a que se apruebe antes de realizar los cambios&quot;. |
| Mover una lista estática | &quot;En el Workspace predeterminado, inspeccione la lista estática Directores de marketing de NA en el programa de nutrición de NA en Programas de marketing activo. Proponer trasladarlo al Programa de Nutrición de los Estados Unidos. Compruebe las dependencias y los conflictos de destino, confirme que existe una operación de movimiento y espere a que se apruebe. No reemplace copiar o eliminar&quot;. |
| Importación de una lista estática | &quot;Inspeccione el archivo adjunto para importarlo en la lista estática NA Directores de marketing en el Programa de nutrición de EE. UU., Workspace predeterminado. Proponer asignaciones de campos, administración de duplicados, creación de listas obligatorias y actualizaciones de suscripciones. Espere a que se apruebe antes de importar. Si la carga o importación de archivos no está disponible, notifique los pasos manuales&quot;. |
| Crear un formulario | &quot;Proponga un formulario llamado Invitar a posibles clientes técnicos en un programa de nutrición en Programas de marketing activo. Resuelva los nombres de API de campo para Nombre, Apellidos, Empresa, Dirección de correo electrónico y Puesto de trabajo. Confirme conmigo los campos obligatorios y los requisitos de consentimiento. Espere a que se apruebe antes de crear y deje el formulario sin publicar&quot;. |
| Comparar resultados de CRM | &quot;Usando las conexiones aprobadas de Marketo y CRM, compare [programas] por [métrica de rendimiento y ventana de fecha]. Proponer claves de unión y explicar los límites de atribución. Informar de los resultados de conversión acumulados y los registros no coincidentes. No afirme que una interacción de marketing haya causado una venta.&quot; |
| Preparar una entrega de posibles clientes | &quot;Busque posibles clientes en [ámbito aprobado] con puntuaciones por encima del [umbral] que se crearon hace más de [edad en días]. Devolver solamente [campos aprobados] y un resumen de cobertura. Si las herramientas Slack y de archivos aprobados están conectadas, prepare una hoja de cálculo en [ubicación aprobada] y un borrador de mensaje para [destinatario o canal]. Compruebe el destinatario y espere a que se apruebe por separado antes de compartir&quot;. |

## Definiciones y límites de informes

Incluya estas definiciones en las solicitudes de Analytics.

### Ventanas temporales y cobertura

Una ventana de 90 días es 90 veces 24 horas, no tres meses del calendario. Incluya el inicio y excluya el final. Notificar los límites UTC y la zona horaria de agrupación semanal.

Usar `createdAt` para la adquisición; `updatedAt` mide la modificación, no la participación. Los extractos de posibles clientes no son exportaciones de actividad.

Compruebe los límites de recuperación, recupere todas las páginas y anule la duplicación por ID de actividad. Informar de la cobertura y el ámbito reales, con campos faltantes y límites de recuperación. Etiquetar resultados incompletos como parciales.

### Métricas de correo electrónico

Mida personas únicas por correo electrónico dentro de la ventana, no envíos individuales:

* **Destinatarios enviados:** ID de posibles clientes distintos con un envío en ventana para el correo electrónico.
* **Destinatarios entregados:** Destinatarios enviados que también tienen un envío en ventana para ese correo electrónico.
* **Aperturas:** Entregaron destinatarios con una ventana abierta para ese correo electrónico.
* **Clickers:** Entregaron destinatarios con un clic en la ventana para ese correo electrónico.

| Métrica | Definición |
| ------ | ---------- |
| Tasa de entrega única observada | Destinatarios enviados divididos por destinatarios enviados, expresados como porcentaje. |
| Tasa de apertura única | Aperturas divididas por destinatarios enviados, expresadas como porcentaje. |
| Tasa de clics únicos | Clickers divididos por destinatarios enviados, expresados como porcentaje. |
| Tasa única de clics para abrir | Personas en los grupos de apertura y de clic divididas por abridores, expresadas como porcentaje. |

Utilice N/A para denominadores cero. Incluya recuentos distintos sin procesar y recuentos de eventos. No calcule las entregas restando devoluciones de los envíos.

Notificar eventos no coincidentes y el límite de respuesta; los envíos y las respuestas pueden caer en lados opuestos de la ventana. Revelar los envíos que faltan y los límites de seguimiento de los proxies, analizadores o envíos repetidos.

### Estado actual e historial

Los campos actuales y los recuentos de listas inteligentes no establecen el estado anterior. Utilice las actividades retenidas para el historial. Los eventos de lista estática no establecen el historial de pertenencia a listas inteligentes y los eventos que faltan no prueban que no se haya producido nunca una interacción.

Para obtener información sobre cómo se administran los datos con [!DNL Marketo] IA y el servidor MCP [!DNL Marketo Engage], consulte [Información de datos](https://experienceleague.adobe.com/es/docs/marketo/using/product-docs/marketo-ai/data-information).