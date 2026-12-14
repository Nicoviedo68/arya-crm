# Arquitectura de Arya

Cómo está armado el producto, con lo que Cortech publica del CRM, del panel de supervisión y de la demo. No describe servidores, rutas internas ni credenciales.

Código fuente privado · Showcase

## Piezas

Arya son dos aplicaciones que comparten la operación:

1. **CRM Arya.** Bandeja del asesor, agenda y gestión comercial. La demo está en [cortechcol.com/Arya/demo.php](https://cortechcol.com/Arya/demo.php).
2. **OCP Arya.** Panel de supervisión: KPIs, speech analytics y monitoreo de agentes en tiempo real. La demo está en [cortechcol.com/ocp_arya/demo.php](https://cortechcol.com/ocp_arya/demo.php).

El ingreso separa asesores y supervisores. El acceso puede pedir un segundo factor por SMS o por reconocimiento facial.

## Recorrido de un mensaje

WhatsApp, Messenger e Instagram llegan por webhooks de Meta al backend PHP. El CRM deja la conversación en la bandeja: se asigna, se transfiere, se responde con plantillas o mensajes rápidos, y puede pasar de bot a asesor.

```mermaid
%%{init: {"theme": "base", "themeVariables": {"background": "#07111f", "primaryColor": "#0c2340", "primaryTextColor": "#e7f7ff", "primaryBorderColor": "#22d3ee", "secondaryColor": "#1a1433", "secondaryTextColor": "#f5f3ff", "secondaryBorderColor": "#a78bfa", "tertiaryColor": "#102033", "tertiaryTextColor": "#e7f7ff", "lineColor": "#67e8f9", "textColor": "#e7f7ff", "actorTextColor": "#e7f7ff", "actorBkg": "#0c2340", "actorBorder": "#22d3ee", "signalColor": "#67e8f9", "signalTextColor": "#e7f7ff", "noteBkgColor": "#1a1433", "noteTextColor": "#f5f3ff", "labelBoxBkgColor": "#0c2340", "labelTextColor": "#e7f7ff"}}}%%
sequenceDiagram
  actor Cliente
  participant Meta as Meta
  participant CRM as CRM Arya
  participant DB as MySQL
  actor Asesor
  Cliente->>Meta: WhatsApp, Messenger o Instagram
  Meta->>CRM: Webhook
  CRM->>DB: Conversación y cliente
  CRM->>Asesor: Bandeja omnicanal
  Asesor->>CRM: Respuesta
  Note over Asesor,CRM: OpenAI puede sugerir o mejorar la redacción
  CRM->>Meta: Respuesta por el mismo canal
```

La agenda vive en el mismo CRM: citas, reprogramaciones y recordatorios por correo y SMS. La gestión comercial cubre clientes, cotizaciones imprimibles, oportunidades, proyectos, tareas, soporte y reportes. También hay lead scoring y encuestas.

## Dónde entra n8n

n8n no reemplaza la bandeja. En Arya, los agentes de IA en n8n atienden conversaciones de Instagram y esas conversaciones se registran en el CRM.

```mermaid
%%{init: {"theme": "base", "themeVariables": {"background": "#07111f", "primaryColor": "#1a1433", "primaryTextColor": "#f5f3ff", "primaryBorderColor": "#a78bfa", "lineColor": "#c4b5fd", "textColor": "#f5f3ff", "actorTextColor": "#f5f3ff", "actorBkg": "#1a1433", "actorBorder": "#a78bfa", "signalColor": "#c4b5fd", "signalTextColor": "#f5f3ff"}}}%%
sequenceDiagram
  participant IG as Instagram
  participant N8N as n8n
  participant CRM as CRM Arya
  IG->>N8N: Conversación del agente de IA
  N8N->>CRM: Registro de la conversación
```

## Voz

El canal de voz del CRM es telefonía WebRTC con JsSIP, en el puesto del asesor. El portafolio de Arya lo nombra junto a WhatsApp y las redes: la conversación de voz queda en la misma operación.

## Panel de supervisión

OCP lee la operación que el CRM guarda. En la demo pública el menú muestra:

- Indicadores KPI y productividad de asesores
- Omnicanalidad: dashboard, conversaciones, reportes, WhatsApp, colas, horarios, plantillas, mensaje de bienvenida y menú del bot
- Inbound, outbound y grabaciones
- Speech analytics
- Supervisión de agentes
- PQRS
- Una vista en vivo de la operación (ventas, pedidos, embudo, canales digitales y asesores)

Esa demo avisa en pantalla que los datos son ficticios y que los cambios están desactivados.

## Stack que publica el producto

PHP · MySQL (procedimientos almacenados) · JavaScript / jQuery con AJAX · Bootstrap / AdminLTE · Chart.js · Python · Meta Graph API · n8n · OpenAI · JsSIP

Python figura en el stack publicado del CRM. Este documento no le asigna un módulo que el producto no describe.

## Qué no está en este repositorio

El código de producción, las claves, los datos de clientes y la configuración de los servidores no se publican aquí. Para ver el producto, use las demos enlazadas arriba.

[Volver al README](../README.md)
