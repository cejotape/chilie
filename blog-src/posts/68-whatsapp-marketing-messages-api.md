title: Campañas de WhatsApp en 2027: el cambio de API que debes revisar antes de las rebajas
cat: chat
author: Carlos
excerpt: Meta saca los mensajes de marketing de la Cloud API de WhatsApp: las cuentas nuevas desde abril y todas en octubre de 2027. Qué cambia, a quién afecta y qué preguntar a tu proveedor.
seo: Marketing Messages API de WhatsApp: qué cambia en 2027
date: 2026-12-29
---
Muchos negocios preparan estos días los mensajes de WhatsApp de enero: el aviso de rebajas, el recordatorio de la revisión anual o el "te echamos de menos" para clientes que no han vuelto. Si los envías a través de la API de WhatsApp, con un proveedor o con un sistema propio, hay un cambio que conviene apuntar en el calendario. Meta anunció en octubre que la **Cloud API dejará de enviar mensajes de marketing** y que esos mensajes tendrán que pasar por otra API, la **Marketing Messages API for WhatsApp**. No es urgente para esta semana, pero sí es buen momento para revisarlo: la planificación de campañas de 2027 se hace ahora.

## Qué ha anunciado Meta

Según la documentación oficial de Meta para desarrolladores, hay dos fechas:

- **13 de abril de 2027.** Las cuentas de mensajería de WhatsApp que se creen a partir de ese día **no podrán enviar marketing por la Cloud API**. Tendrán que usar la nueva API desde la primera campaña.
- **13 de octubre de 2027.** La Cloud API deja de admitir mensajes de marketing para **todas las cuentas**. A partir de ese día, enviar una plantilla de marketing por la Cloud API devolverá un error.

Lo demás no cambia. Los mensajes de **servicio** (las respuestas dentro de una conversación abierta por el cliente), de **utilidad** (confirmaciones, avisos de pedido, recordatorios de cita) y de **autenticación** (códigos de verificación) siguen en la Cloud API. La Marketing Messages API funciona junto a ella, sobre el mismo número, y Meta indica que usa el mismo modelo de facturación por mensaje.

> Tu chatbot puede seguir funcionando igual. Lo que cambia es por dónde salen las campañas.

## ¿Me afecta?

Depende de cómo uses WhatsApp:

- **Solo la app de WhatsApp Business en el móvil.** Este cambio es de la API, así que no te afecta.
- **Un proveedor o una herramienta de campañas** conectada a la API oficial. Te afecta, pero el trabajo técnico lo tiene que hacer tu proveedor. Tu tarea es preguntarle y comprobar que lo tiene previsto.
- **Una integración propia** con la Cloud API (por ejemplo, un CRM o un chatbot hecho a medida que también lanza campañas). Te afecta de lleno: alguien tiene que hacer la migración. Meta calcula que la mayoría de integraciones tardan **unas dos semanas** en quedar operativas en la nueva API.
- **Solo atención al cliente**, sin campañas. Si tu asistente se limita a responder a quien escribe y a enviar confirmaciones, en principio sigues como estás. Pero lee el siguiente apartado.

## La trampa: las plantillas que cambian de categoría

Cada plantilla de WhatsApp tiene una categoría: marketing, utilidad o autenticación. Y Meta puede **cambiarla después de aprobarla**. Sus normas dicen que una plantilla de utilidad tiene que ser no promocional y sin intención persuasiva. Si mezclas contenidos, por ejemplo un aviso de "tu pedido ha salido" con un código de descuento para la próxima compra, la plantilla pasa a ser de **marketing**.

Cuando Meta detecta una plantilla de utilidad que debería ser de marketing, avisa con un día de antelación por correo, en el administrador de WhatsApp y por webhook, y la recategoriza. La plantilla sigue aprobada, pero desde ese momento cuenta como marketing. Y la documentación de la nueva API es clara: **las plantillas de utilidad recategorizadas como marketing también tienen que enviarse por la Marketing Messages API**. Si no lo están, el día de la fecha límite ese recordatorio de cita con promoción dejará de llegar.

Por eso conviene revisar ya qué plantillas usas en cada automatización y si alguna "de servicio" lleva un empujón comercial. Tienes 60 días desde el cambio para pedir una revisión si crees que Meta se ha equivocado.

## Qué trae la nueva API

Meta presenta la Marketing Messages API como una mejora y no solo como una obligación. Según su documentación, ofrece:

- **Entrega optimizada**, que prioriza a las personas con más probabilidad de encontrar útil el mensaje. Algunas de estas funciones tienen restricciones geográficas.
- **Métricas y comparativas** con negocios similares, con recomendaciones.
- **Caducidad del mensaje**, para que una oferta de "solo hoy" no llegue dos días después.
- **Precio máximo por mensaje**, que permite fijar un tope por envío.
- **Más formatos**, como GIF.

Para una pyme, lo más útil suele ser la caducidad y el tope de precio: evitan que una campaña con fecha llegue tarde o cueste más de lo previsto. Repasamos cómo cobra Meta los mensajes en [cuánto cuesta un chatbot de WhatsApp y web](/blog/precio-chatbot).

## Qué hacer, paso a paso

1. **Haz inventario.** Lista todas las plantillas que envías y en qué automatización se usan: campaña de rebajas, recordatorio de cita, encuesta de satisfacción, recuperación de carrito...
2. **Marca su categoría real.** Comprueba en el administrador de WhatsApp qué categoría tiene cada una hoy, no la que tenía cuando se aprobó.
3. **Separa servicio y venta.** Si un recordatorio lleva una promoción, valora quitarla y mandar la oferta aparte. Así el aviso sigue siendo de utilidad.
4. **Pregunta a tu proveedor** tres cosas: si ya está dado de alta en la Marketing Messages API, cómo enruta los mensajes según la categoría y cómo te va a mostrar las métricas de las dos APIs juntas.
5. **Si la integración es propia**, reserva las dos semanas que estima Meta antes del verano, no en septiembre. Y si vas a abrir un número o una cuenta nueva a partir de abril, móntala ya con la nueva API.
6. **Revisa el consentimiento.** Para enviar marketing por WhatsApp necesitas que el cliente haya aceptado recibirlo. Es buen momento para comprobar dónde y cómo lo recoges.

Si estás preparando la campaña de enero, aprovecha también para ordenar cómo atiendes las respuestas: en rebajas llegan muchas preguntas de cambios y devoluciones, como contamos en [cómo automatizar los cambios de los regalos](/blog/rebajas-cambios-devoluciones). Y si quieres ver cómo conversa un asistente conectado a un catálogo, prueba la [demo de tienda online](/demos#ecom).

## Nuestra lectura

No es un cambio para alarmarse, pero sí de los que se olvidan hasta que algo deja de funcionar. Lo peligroso no son las campañas, que cualquiera revisa antes de lanzarlas, sino los mensajes automáticos que nadie mira porque "siempre han funcionado". Las fechas las ha puesto Meta y podría ajustarlas, así que conviene consultar su documentación antes de cada paso.

Si no tienes claro qué plantillas usas o quién debe hacer la migración, [escríbenos](/contacto). Te respondemos en menos de 24 horas y, si hace falta, te enviamos una propuesta por escrito con plazo y presupuesto cerrado.

## Fuentes

- [Meta for Developers: Marketing Messages API for WhatsApp](https://developers.facebook.com/documentation/business-messaging/whatsapp/marketing-messages/overview)
- [Meta for Developers: Pricing on the WhatsApp Business Platform](https://developers.facebook.com/documentation/business-messaging/whatsapp/pricing)
- [Meta for Developers: Template categorization](https://developers.facebook.com/documentation/business-messaging/whatsapp/templates/template-categorization)
- [AnuraCode: WhatsApp marketing messages are leaving the Cloud API](https://anuracode.com/blog/whatsapp-marketing-messages-cloud-api-sunset/)
- [Mywa: WhatsApp Business 2027, every confirmed API change and date](https://mywa.net/blog/whatsapp-business-api-changes-2027)
