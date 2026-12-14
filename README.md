<p align="center">
  <img src="assets/banner.svg" alt="Arya — CRM omnicanal con IA y panel de supervisión" width="960">
</p>

<p align="center">
  <img src="assets/badge-estado.svg" alt="Estado: En producción">
  <a href="https://cortechcol.com/Arya/demo.php"><img src="assets/badge-demo.svg" alt="Demo en vivo"></a>
  <img src="assets/badge-php.svg" alt="PHP">
  <img src="assets/badge-mysql.svg" alt="MySQL">
  <img src="assets/badge-js.svg" alt="JavaScript">
  <img src="assets/badge-n8n.svg" alt="n8n">
  <img src="assets/badge-openai.svg" alt="OpenAI">
  <img src="assets/badge-meta.svg" alt="Meta">
</p>

<p align="center">
  <strong>CRM y contact center omnicanal con IA</strong> para equipos de ventas y de servicio al cliente.<br>
  WhatsApp, redes sociales y voz en una sola bandeja, con panel de supervisión.
</p>

> **Código fuente privado · Showcase.** Este repositorio presenta el producto. El código de producción no se publica: vive en un servidor privado y no está en este repositorio.

## Qué es

Arya es la plataforma de gestión comercial y el contact center omnicanal de [Cortech](https://cortechcol.com). Reúne la conversación con el cliente, la gestión comercial y la supervisión del equipo.

Tiene dos piezas, las dos con demo pública y datos ficticios:

| Pieza | Qué hace | Demo |
| --- | --- | --- |
| **CRM Arya** | Bandeja omnicanal, agenda, gestión comercial y asistencia de IA | [Abrir demo](https://cortechcol.com/Arya/demo.php) |
| **Panel de supervisión (OCP Arya)** | KPIs, speech analytics y monitoreo de agentes en tiempo real | [Abrir demo](https://cortechcol.com/ocp_arya/demo.php) |

El ingreso distingue **asesores** y **supervisores**. También está el acceso con doble factor por SMS o por reconocimiento facial.

## Problema que resuelve

Un equipo de ventas o de servicio atiende al mismo tiempo por WhatsApp, Messenger, Instagram y teléfono. Si cada canal queda en su propia aplicación, la conversación se parte, el seguimiento comercial se atrasa y quien supervisa no ve la operación completa.

Arya junta esa operación en un solo lugar: la bandeja, el cliente, la agenda y el panel de quien coordina al equipo.

## Funcionalidades clave

### CRM

- Bandeja omnicanal sobre webhooks de Meta: **WhatsApp, Messenger e Instagram**, con asignación y transferencia de conversaciones, plantillas, mensajes rápidos y paso entre bot y asesor.
- **Voz** con telefonía WebRTC (JsSIP).
- Agenda y calendario: citas, reprogramaciones y recordatorios por correo y SMS.
- Gestión comercial: clientes, cotizaciones imprimibles, oportunidades, proyectos, tareas, soporte y reportes.
- IA aplicada: sugerencia y mejora de redacción de respuestas con OpenAI.
- Conversaciones de Instagram registradas desde agentes de IA en n8n.
- Lead scoring y encuestas.

### Panel de supervisión

- Indicadores KPI, productividad de asesores y supervisión de agentes en tiempo real.
- Speech analytics.
- Omnicanalidad: dashboard, consulta de conversaciones, reportes, reporte de WhatsApp, colas, horarios de atención, plantillas, mensaje de bienvenida y menú del bot.
- Inbound, outbound y grabaciones.
- Gestión de PQRS.
- Vista en vivo de la operación. En la demo pública se ve el tablero de ventas, pedidos, embudo, canales digitales y asesores, con datos ficticios y cambios desactivados.

## Cómo funciona

Los canales de Meta entran por webhooks al backend PHP del CRM. La voz entra por WebRTC con JsSIP. OpenAI apoya la redacción de respuestas. n8n registra en el CRM las conversaciones de Instagram que atienden los agentes de IA. MySQL guarda la operación y el panel de supervisión la lee.

```mermaid
%%{init: {"theme": "base", "themeVariables": {"background": "#07111f", "primaryColor": "#0c2340", "primaryTextColor": "#e7f7ff", "primaryBorderColor": "#22d3ee", "lineColor": "#67e8f9", "textColor": "#e7f7ff", "mainBkg": "#0c2340", "nodeTextColor": "#e7f7ff"}}}%%
flowchart TB
  WA["WhatsApp"] --> META["Meta Graph API y webhooks"]
  ME["Messenger"] --> META
  IG["Instagram"] --> META
  IG --> N8N["n8n · agentes de IA"]
  VOZ["Voz WebRTC · JsSIP"] --> PHP["CRM Arya · PHP"]
  META --> PHP
  N8N --> PHP
  PHP --> OAI["OpenAI · redacción"]
  PHP --> DB[("MySQL")]
  PHP --> OCP["Panel OCP"]
  DB --> OCP
```

El detalle del recorrido está en [docs/arquitectura.md](docs/arquitectura.md).

## Stack

Publicado con el producto:

| Capa | Tecnología |
| --- | --- |
| Aplicación | PHP, JavaScript / jQuery (AJAX), Bootstrap / AdminLTE, Python |
| Datos | MySQL, con procedimientos almacenados |
| Canales | Meta Graph API, webhooks de Meta, telefonía WebRTC con JsSIP |
| IA y automatización | OpenAI para sugerir y mejorar respuestas; n8n para registrar conversaciones de Instagram atendidas por agentes de IA |
| Gráficas del CRM | Chart.js |
| Panel | Indicadores, speech analytics y monitoreo en tiempo real |

La demo pública corre como aplicación PHP. Los cambios de esa demo están desactivados y los datos son ficticios.

## Demo en vivo

No pide registro. Muestra datos ficticios.

- [Demo del CRM](https://cortechcol.com/Arya/demo.php)
- [Demo del panel de supervisión](https://cortechcol.com/ocp_arya/demo.php)
- [Ingreso al CRM](https://cortechcol.com/Arya/)
- [Ingreso al panel](https://cortechcol.com/ocp_arya/)
- [Video narrado en el portafolio](https://cortechcol.com/) — recorrido de 88 segundos (1:28), CRM y panel de supervisión

El video está en el sitio: [arya.mp4](https://cortechcol.com/_assets/videos/arya.mp4).

## Capturas

<p align="center">
  <img src="assets/demo.gif" alt="Demo pública de Arya: ficha comercial, scoring y chat de WhatsApp" width="380">
</p>

<p align="center">
  <em>Demo pública del CRM en el celular. Personas, teléfonos y empresas del GIF son datos ficticios.</em>
</p>

## Autor

**Nicolás Cortes Oviedo** · Cortech

- Sitio: [cortechcol.com](https://cortechcol.com)
- LinkedIn: [nicolas-cortes-oviedo](https://www.linkedin.com/in/nicolas-cortes-oviedo)
- Correo: [nicolasoviedo@cortechcol.com](mailto:nicolasoviedo@cortechcol.com)
- GitHub: [github.com/Nicoviedo68](https://github.com/Nicoviedo68)

Arya es un producto de Cortech. Más proyectos en el perfil [github.com/Nicoviedo68](https://github.com/Nicoviedo68).

---

Código fuente privado · Showcase
