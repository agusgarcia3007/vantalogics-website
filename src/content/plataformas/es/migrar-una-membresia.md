---
title: "Cómo migrar una membresía a otra plataforma: tarjetas, renovaciones y accesos"
seoTitle: "Cómo migrar una membresía a otra plataforma | Vantalogics"
description: "Qué pasa con las tarjetas y las suscripciones activas al cambiar de plataforma, qué miembros tienen que volver a suscribirse y cómo evitar el doble cobro."
answer: "Para migrar una membresía a otra plataforma, lo primero es saber quién guarda las tarjetas. Si los cobros entran a tu propia cuenta de Stripe u otro procesador, las suscripciones se pueden conservar o trasladar sin que el miembro haga nada. Si la plataforma cobra por vos, como Hotmart o Patreon, cada miembro tiene que volver a suscribirse. En los dos casos se importa a cada persona con la fecha hasta la que ya pagó, y se corta el cobro viejo antes de que empiece el nuevo."
nav: "Migrar una membresía"
order: 6
serviceType: "Migración de membresías y suscripciones a una plataforma propia"
updated: 2026-12-21
cases:
  - apoyo-escolar-rv
faq:
  - question: "¿Los miembros tienen que volver a cargar la tarjeta?"
    answer: "Depende de quién la guarda. Si cobrás con tu propia cuenta de Stripe, la tarjeta ya está en tu cuenta y se puede seguir usando. Si cambiás de procesador, los dos pueden trasladar las tarjetas entre ellos con un proceso cifrado, siempre que cumplan la norma PCI. Si la que cobra es la plataforma, como en Hotmart o Patreon, el miembro tiene que suscribirse otra vez."
  - question: "¿Cómo evito cobrarle dos veces a un miembro durante la migración?"
    answer: "Un solo sistema puede tener programado el próximo cobro de cada persona. La suscripción nueva se crea con fecha de inicio posterior al último período cobrado en la vieja, y la vieja se cancela antes de su siguiente cobro. Conviene mudar por grupos según la fecha de renovación y revisar el primer ciclo completo, miembro por miembro."
  - question: "¿Cuánto tarda en trasladarse una base de tarjetas?"
    answer: "Según la documentación de Stripe, el procesador anterior puede tardar desde unos días hasta varios meses en entregar los datos, y la importación suele completarse dentro de los 10 días hábiles posteriores a recibirlos. Hay que pedirlo antes de fijar la fecha de la mudanza. Mientras tanto se puede seguir cobrando en el procesador anterior."
  - question: "¿Qué hago con los miembros que cancelaron pero todavía tienen tiempo pago?"
    answer: "Se importan igual, con acceso hasta la fecha que pagaron y sin renovación programada. Son los que más se olvidan, porque en el export figuran como cancelados. También son los que más reclaman, y con razón."
  - question: "¿Puedo pausar las suscripciones mientras hago la mudanza?"
    answer: "Por poco tiempo. En Mercado Pago, una suscripción pausada durante 90 días se cancela sola y ya no se puede reactivar, y la pausa no frena un cobro que ya estaba en curso. Si la mudanza se estira, es más seguro dejar activa la suscripción vieja y mover a cada miembro después de su cobro."
  - question: "¿Se puede tener una membresía sin cobro automático?"
    answer: "Sí. El miembro compra un plan con una duración fija y lo renueva cuando está por vencer. Así funciona Apoyo Escolar RV: el plan se puede renovar desde 15 días antes y, pagando con Mercado Pago, el período nuevo empieza cuando termina el actual. Una membresía así es más simple de migrar, porque no hay ninguna tarjeta que trasladar."
---

Mudar un curso que se vendió una sola vez es mover una compra. Mudar una membresía es mover un cobro que tiene fecha para repetirse. Si algo sale mal, el miembro paga dos veces, o no paga y nadie se entera hasta el mes siguiente.

Esta guía trata la parte recurrente: tarjetas, renovaciones y accesos por tiempo. Lo que tienen en común todas las mudanzas, como los exports, los emails repetidos y el ensayo previo, está en [cómo migrar una academia online](/plataformas-educativas/migracion/).

## Quién guarda la tarjeta decide casi todo

Antes de comparar plataformas, entrá al lugar donde ves la plata de tus cobros. ¿Es una cuenta de un procesador a tu nombre o es el panel de la plataforma?

| Cómo cobrás hoy | Qué se puede mudar | Qué tiene que hacer el miembro |
| --- | --- | --- |
| Con tu propia cuenta de Stripe, conectada a la plataforma | Tarjetas y suscripciones ya están en tu cuenta. La plataforma nueva puede usarlas | Nada, si la conexión anterior lo permite (ver abajo) |
| Con tu cuenta en un procesador, y querés pasar a otro | Las tarjetas, [entre procesadores que cumplen PCI](https://docs.stripe.com/get-started/data-migrations/pan-export). Las suscripciones se crean de nuevo | Nada, salvo que su medio de pago no se pueda trasladar |
| Con PayPal Standard dentro de WooCommerce | El historial y las fechas. La suscripción [no se puede importar](https://woocommerce.com/document/subscriptions/migrating-subscribers-woocommerce-subscriptions/) | Suscribirse otra vez |
| La plataforma cobra por vos y te liquida, como Hotmart o Patreon | La lista de miembros. En Patreon [no hay un camino directo](https://docs.ghost.org/migration/patreon) para llevarse las suscripciones pagas | Suscribirse otra vez |
| Planes de duración fija que el miembro renueva a mano | Todo: solo hay que importar hasta cuándo pagó | Nada |

El segundo caso sorprende a muchos. La tarjeta no viaja en un archivo que vos descargás: un procesador se la entrega cifrada al otro. Stripe lo hace [en los dos sentidos](https://docs.stripe.com/get-started/data-migrations/pan-import), y avisa que el procesador anterior puede tardar desde unos días hasta varios meses en preparar los datos. Ese plazo define la fecha de la mudanza mucho más que el desarrollo.

### Si usás tu Stripe, preguntá qué pasa al desconectar

Que la cuenta sea tuya no alcanza. Importa cómo creó la plataforma cada suscripción. [Stripe documenta](https://docs.stripe.com/connect/subscriptions) que al desconectar una plataforma las suscripciones no se cancelan solas, y que lo que sigue depende del tipo de cobro:

- Con cobros directos, siguen corriendo en tu cuenta. Si tenían una comisión para la plataforma, **esa comisión se sigue cobrando** hasta que la saques.
- En los otros esquemas, las facturas se siguen generando, pero pueden quedar sin cobrar o cobrarse sin que la plata te llegue.

Por eso no conviene desconectar nada el primer día. Primero se revisa una suscripción real en el panel de Stripe y después se decide.

### Si cobrás con Mercado Pago

La suscripción vive en Mercado Pago y se maneja por su API. [Tres reglas de su documentación](https://www.mercadopago.com.ar/developers/es/docs/subscriptions/subscription-management) importan en una mudanza:

- **Cancelar es definitivo.** Una suscripción cancelada no se reactiva: hay que crear otra, y el miembro la tiene que autorizar.
- **La pausa tiene límite.** A los 90 días en pausa se cancela sola.
- **La pausa no frena un cobro en curso.** Tampoco sus reintentos.

Antes de cancelar nada, confirmá con la plataforma actual con qué cuenta se crearon las suscripciones y si se pueden administrar desde otra aplicación.

## El dato que no puede faltar: hasta cuándo pagó cada miembro

En una membresía, "activo" no alcanza. Hace falta una fecha por persona. El archivo que se importa lleva, como mínimo: email, plan, estado, fecha del último cobro, fecha del próximo, miembro desde, identificador del cliente en el procesador y las condiciones especiales, como un descuento o un precio viejo que le prometiste mantener.

Con eso, cada estado tiene un destino:

| Estado en la plataforma vieja | Cómo entra en la nueva | Error común |
| --- | --- | --- |
| Activo | Acceso hasta el próximo cobro, más unos días de margen | Darle un mes desde el día de la importación |
| En prueba | Acceso hasta el fin de la prueba, con el primer cobro ese día | Cobrarle el día de la mudanza |
| Con un pago rechazado | Se resuelve en la plataforma vieja antes de mudarlo | Importarlo como activo y perder ese cobro |
| Pausado | Sin acceso, con la fecha en que pensaba volver | Reactivarlo sin querer |
| Cancelado, con tiempo pago | Acceso hasta la fecha que pagó, sin renovación | Dejarlo afuera porque dice "cancelado" |
| Cancelado y vencido | Sin acceso. Sirve como contacto, no como miembro | Mandarle el email de bienvenida |

Un ejemplo con fechas. Una persona paga el día 14 de cada mes y la mudanza es el 1 de marzo. Entra a la plataforma nueva con acceso hasta el 14 de marzo. Si va a volver a suscribirse, su plan nuevo empieza el 14, no el 1. Si paga el 5, sigue empezando el 14. Pagar antes no le puede costar días.

## Mudar los cobros en seis pasos

1. **Cerrar las altas en la plataforma vieja.** Los miembros nuevos entran directo a la nueva. Desde ese día, la lista que hay que mudar solo se achica.
2. **Importar a todos con su fecha.** Todavía sin tocar ningún cobro. Cada miembro ya puede entrar a la plataforma nueva mientras la vieja le sigue cobrando.
3. **Ensayar con un grupo chico.** Diez miembros con situaciones distintas: uno mensual, uno anual, uno con descuento, uno cancelado con tiempo pago. Se sigue a cada uno hasta que pase su renovación.
4. **Mover por fecha de renovación.** Cada miembro se muda justo después de que la plataforma vieja le cobró. Así tenés casi un período entero para resolver un problema antes del próximo cobro.
5. **Crear la nueva y cancelar la vieja, en ese orden y con las fechas separadas.** La nueva empieza cuando termina lo ya pagado. La vieja se cancela antes de su próximo cobro. Stripe recomienda [programar el inicio después del último cobro anterior](https://docs.stripe.com/billing/subscriptions/import-subscriptions-toolkit) justamente para no cobrar dos veces.
6. **Mirar el primer ciclo completo.** Por cada miembro tiene que haber un cobro, en un solo sistema, en la fecha correcta. Los anuales tardan un año en dar la vuelta: anotá esa revisión ahora.

Los emails automáticos de la plataforma vieja se apagan en el paso 5. Un miembro que recibe "tu suscripción fue cancelada" sin contexto escribe a soporte, o cree que lo echaste.

## Cuando el miembro tiene que volver a suscribirse

No hay forma de evitar que algunos se pierdan en este paso, y conviene desconfiar de quien prometa un porcentaje. Sí se puede hacer que volver sea fácil:

- **Que no pierda nada por moverse.** Mismo precio, misma antigüedad y los días que ya pagó.
- **Un enlace personal.** Lo abre, ve su plan ya elegido y solo carga el medio de pago.
- **Avisar cerca de su renovación, no a todos el mismo día.** Quien pagó ayer no tiene motivo para actuar hoy.
- **Darle una fecha concreta.** "Tu acceso actual llega hasta el 14 de marzo" se entiende mejor que "estamos migrando".
- **Dejar la vieja activa hasta que se mude.** Mientras siga pagando ahí, tiene que seguir teniendo acceso en la nueva.

Medilo como un embudo: cuántos recibieron el aviso, cuántos abrieron su enlace y cuántos quedaron con la suscripción nueva. Si la caída está en el último paso, el problema suele ser el medio de pago y no el email.

## Lo que ya hicimos y lo que no

[Apoyo Escolar RV](/casos/apoyo-escolar-rv/) vende acceso por tiempo, pero no cobra en forma automática: cada plan dura una cantidad de meses y el alumno lo renueva. De ahí sale lo que contamos sobre fechas y accesos. Lo que decimos sobre trasladar tarjetas y suscripciones viene de la documentación de cada procesador, enlazada en cada punto.

De esa migración quedaron cuatro reglas que sirven para cualquier membresía:

- **El acceso importado cuenta desde la compra original.** Cada compra que venía de Tiendup o WooCommerce entró con vencimiento a 12 meses de su fecha original, no de la importación.
- **Renovar antes no quita días.** El plan se puede renovar desde 15 días antes. Hasta noviembre de 2026 el período nuevo contaba desde el pago, y quien renovaba con diez días de anticipación los perdía. Con Mercado Pago ahora arranca cuando vence el actual.
- **El vencimiento tiene dos controles.** Cada compra programa su propio cierre, y una revisión por hora busca las que hayan quedado abiertas.
- **El acceso no se calcula leyendo los pagos.** Es un permiso con fecha propia. Por eso se puede importar a alguien que nunca pagó en la plataforma nueva sin inventarle una orden. El detalle está en [cobros y acceso automático](/plataformas-educativas/cobros-y-acceso/).

## Cómo proteger el contenido de una membresía

Una membresía tiene un riesgo que un curso suelto no tiene: alguien paga un mes, descarga todo y cancela. Tres decisiones lo achican, y la mudanza es buen momento para tomarlas:

- **El acceso termina con el período pago**, también a los archivos. Un enlace de descarga que no vence sigue funcionando después de la baja.
- **El archivo de contenido viejo se abre de a poco.** Quien entra hoy no necesita tres años de clases el primer día. Se puede habilitar por mes o por módulo.
- **Los PDFs llevan el email de quien los bajó.** Si uno circula, se sabe de qué cuenta salió.

Qué frena cada medida y qué no está en [cómo proteger los videos y PDFs](/plataformas-educativas/proteccion-de-contenido/). Si la membresía incluye un grupo, la baja también tiene que llegar ahí: lo explicamos en [grupos de WhatsApp para cursos](/plataformas-educativas/grupos-de-whatsapp-para-cursos/).

## Seis pruebas antes de mover al primer grupo

1. Un miembro mensual cobrado ayer: ¿ve la fecha correcta de su próximo cobro?
2. Un cancelado con tiempo pago: ¿entra hoy y deja de entrar el día que corresponde?
3. Alguien que se vuelve a suscribir diez días antes: ¿conserva esos diez días?
4. Un pago rechazado en la plataforma nueva: ¿el miembro recibe un aviso y tiene margen antes de perder el acceso?
5. Un miembro con precio viejo: ¿lo conserva en la segunda renovación, y no solo en la primera?
6. El listado de próximos cobros de los dos sistemas, cruzado por email: ¿hay alguien en los dos?

La sexta es la más importante. Se repite cada día mientras dure la mudanza.

## Cómo lo encaramos

Empezamos por mirar dónde están las tarjetas y armar la lista con estado y fecha de cada miembro. Con eso se sabe cuántos se mudan sin enterarse y cuántos tienen que volver a suscribirse, antes de comprometer una fecha. Después se construyen el cobro y el acceso, se ensaya con un grupo chico y se mueve por fecha de renovación.

Si tu membresía recién empieza, el orden es el mismo con menos pasos: conviene cobrar desde el primer día con una cuenta tuya, para que la próxima mudanza no dependa de nadie. Lo que incluye una plataforma completa está en [desarrollo de plataformas educativas a medida](/plataformas-educativas/).
