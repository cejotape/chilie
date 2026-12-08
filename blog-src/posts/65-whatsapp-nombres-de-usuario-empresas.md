title: Nombres de usuario en WhatsApp: qué pasa con tu chatbot y tu CRM si el cliente oculta su número
cat: chat
author: Carlos
excerpt: WhatsApp prepara que la gente escriba con un alias y sin enseñar su teléfono. Si tu bot o tu CRM identifican al cliente por el número, esto te afecta. Qué ha cambiado ya y qué revisar.
seo: Nombres de usuario de WhatsApp: qué cambia para empresas
date: 2026-12-08
---
Durante años, en WhatsApp Business el número de teléfono ha sido el DNI del cliente: con él se abre la ficha en el CRM, se busca el pedido o se reconoce a quien ya te ha escrito. Eso está cambiando. WhatsApp está desplegando por países los **nombres de usuario**, y en noviembre se ha visto en las versiones de prueba un ajuste para que quien use un alias **oculte su número por defecto**. Meta no ha dado fecha para España, pero la parte técnica para empresas ya está en marcha desde abril. Si tienes un chatbot o una automatización conectada a WhatsApp, este es buen momento para revisarlo, antes de que la campaña de Navidad y las rebajas llenen la bandeja.

## Qué ha cambiado ya (y qué todavía no)

Conviene separar lo que está en la documentación oficial de Meta de lo que solo se ha visto en versiones beta.

**Ya está en marcha para empresas que usan la API de WhatsApp:**

- Desde **principios de abril de 2026**, cada mensaje que recibe tu sistema incluye un identificador nuevo, el **BSUID** (*business-scoped user ID*). Es un código ligado a la pareja cliente-empresa: la misma persona tiene un BSUID distinto con cada negocio, y solo cambia si cambia de número.
- Desde **julio de 2026** la API permite **enviar mensajes al BSUID**, no solo al número.
- Desde el **29 de junio de 2026** las empresas pueden **reservar su propio nombre de usuario** desde WhatsApp Manager o Meta Business Suite.

**Todavía no es general:** los nombres de usuario para personas se activan de forma gradual por países y Meta dice que el calendario puede cambiar. El ajuste que oculta el número con la opción "Nadie" por defecto se ha detectado en betas de Android en noviembre, pero no está anunciado oficialmente. Lo prudente es prepararse sin dar por hecho ninguna fecha.

## Cuándo dejarás de ver el número del cliente

Según la documentación de Meta, si una persona activa su nombre de usuario, su número **no aparecerá** en los mensajes que te lleguen, salvo en tres casos:

1. Le has escrito o llamado desde ese número de empresa en los **últimos 30 días**.
2. Te ha escrito o llamado ella en los **últimos 30 días**.
3. Está en tu **libreta de contactos de empresa**, una función de Meta que guarda la pareja número-BSUID de cada interacción, pero **solo desde que se activó**: lo anterior a abril no cuenta.

Es decir: tus clientes habituales seguirán llegando con número. El problema aparece con **el cliente nuevo** o con el que vuelve después de meses sin hablar contigo. Justo los que más interesa reconocer bien.

> Si tu sistema da por hecho que cada mensaje trae un número de teléfono, el primer cliente con alias puede quedarse sin ficha, sin historial o sin respuesta.

## Qué se puede romper en una pyme

No hace falta tener un desarrollo complejo para notarlo. Estos son los puntos que revisaríamos primero:

- **El CRM o la hoja de clientes.** Si el teléfono es el campo que identifica a cada persona, un mensaje sin número puede crear un contacto duplicado o vacío.
- **El chatbot que consulta datos.** Un asistente que busca "pedidos de este teléfono" o "citas de este teléfono" no encontrará nada si solo le llega el BSUID.
- **Automatizaciones en Zapier, Make o n8n.** Muchos flujos pasan el número de un paso a otro y fallan en silencio si llega vacío o con otro formato.
- **Los códigos de verificación.** Las plantillas de autenticación de un toque, sin toque y de copiar código **siguen necesitando el número**; no se pueden enviar a un BSUID.
- **Los informes.** Si cuentas clientes únicos por teléfono, las cifras dejarán de cuadrar.

Lo explicamos con más detalle en nuestra guía de [chatbot en WhatsApp Business](/blog/chatbot-whatsapp): el bot vale tanto como los datos a los que puede llegar. Y lo mismo pasa con el recorrido [del formulario web al CRM](/blog/formulario-web-crm) cuando el contacto entra por WhatsApp.

## Qué hacer, paso a paso

1. **Pregunta a tu proveedor** de WhatsApp (o a quien te montó el bot) si ya guarda el BSUID. Los grandes proveedores de la API lo llevan meses anunciando; si la respuesta es "¿el qué?", tienes trabajo pendiente.
2. **Añade el BSUID a la ficha del cliente**, junto al teléfono, no en su lugar. Y deja que el campo de teléfono pueda estar vacío sin que nada falle.
3. **Cambia la forma de buscar al cliente**: primero por BSUID, luego por número. Si llega uno conocido, lo enlazas con su ficha de siempre.
4. **Pide el número cuando lo necesites de verdad.** Meta ofrece un botón para solicitar los datos de contacto, dentro de la conversación o en plantillas de utilidad y marketing. Si el cliente lo pulsa, comparte su número y queda guardado en tu libreta. Úsalo para lo que lo justifique: una reserva, un envío, una cita.
5. **Mantén el número en altas y reservas.** Si trabajas con códigos de verificación o confirmaciones por llamada, el teléfono sigue siendo imprescindible. Pídelo en el formulario o en el primer paso del bot, explicando para qué.
6. **Reserva el nombre de usuario de tu empresa.** Tiene entre 3 y 35 caracteres (letras sin tildes, números, puntos y guiones bajos) y se asigna por orden de llegada. Ojo: según Meta, el alias de empresa **no oculta tu número**; sirve para que te encuentren y te reconozcan.
7. **Haz una prueba.** Simula un mensaje sin número y comprueba qué hace el bot, qué se crea en el CRM y qué ve tu equipo.

## Y la protección de datos

El cambio va en la línea de lo que pide el RGPD: tratar solo los datos necesarios. Que un cliente pueda hablar contigo sin darte el móvil no es un problema, es una opción que conviene respetar. Si le pides el número, di para qué lo usarás. Repasamos el resto de obligaciones en [RGPD y asistentes de IA](/blog/rgpd-asistentes-ia).

## Nuestra lectura

No es motivo de alarma, pero sí de revisión. Un sistema bien hecho identifica al cliente por un identificador interno y trata el teléfono como un dato más; los que se montaron deprisa suelen usar el número para todo. Si quieres ver cómo un asistente reconoce al cliente y recoge solo los datos que necesita, prueba la [demo de tienda online](/demos#ecom).

Si no sabes si tu bot o tus automatizaciones aguantan este cambio, [escríbenos](/contacto). Te respondemos en menos de 24 horas y, si hay que adaptarlo, te enviamos una propuesta por escrito con plazo y presupuesto cerrado.

## Fuentes

- [Meta for Developers: Business-scoped user IDs (WhatsApp Business Platform)](https://developers.facebook.com/documentation/business-messaging/whatsapp/business-scoped-user-ids)
- [Infobip: WhatsApp usernames and business-scoped user IDs](https://www.infobip.com/docs/whatsapp/manage-integration/usernames-and-user-ids)
- [Twilio: WhatsApp usernames, nuevo campo Business Scoped User ID (BSUID)](https://www.twilio.com/en-us/changelog/whatsapp-usernames--new-business-scoped-user-id--bsuid--field-re)
- [WABetaInfo: WhatsApp is testing new phone number privacy for usernames](https://wabetainfo.com/whatsapp-is-testing-new-phone-number-privacy-for-usernames/)
- [Infobae: WhatsApp ocultará por defecto el número de teléfono y cada usuario escogerá quién lo puede ver](https://www.infobae.com/tecno/2026/11/08/whatsapp-ocultara-por-defecto-el-numero-de-telefono-y-cada-usuario-escogera-quien-lo-puede-ver/)
