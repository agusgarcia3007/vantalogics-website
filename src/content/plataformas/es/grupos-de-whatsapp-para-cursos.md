---
title: "Grupos de WhatsApp para cursos online: cómo dar y quitar el acceso"
seoTitle: "Grupos de WhatsApp para cursos online | Vantalogics"
description: "Cómo dar y quitar el acceso al grupo de WhatsApp de un curso pago, por qué la API oficial no alcanza (8 personas por grupo) y qué conviene dejar en tu plataforma."
answer: "Para manejar el grupo de WhatsApp de un curso pago, la lista de quién puede estar tiene que salir de las compras vigentes, no del grupo. La plataforma manda el enlace por email cuando se acredita el pago, un administrador aprueba a quien entra y, al vencer el acceso, se revisa si la persona renovó antes de sacarla. La API oficial de grupos de WhatsApp admite 8 participantes por grupo, así que no sirve para un curso entero."
nav: "Grupos de WhatsApp"
order: 5
serviceType: "Plataformas educativas con grupos y comunidad por curso"
updated: 2026-12-17
cases:
  - apoyo-escolar-rv
faq:
  - question: "¿Se puede agregar a los alumnos automáticamente a un grupo de WhatsApp cuando compran?"
    answer: "Lo que conviene automatizar es la invitación: cuando se acredita el pago, la plataforma le manda al alumno el enlace del grupo por email y él decide entrar. La API oficial de WhatsApp tampoco permite agregar personas directamente, solo invitarlas con un enlace, y admite 8 participantes por grupo."
  - question: "¿Cuántas personas entran en un grupo de WhatsApp?"
    answer: "Hasta 1.024 en un grupo creado desde la aplicación. En los grupos creados con la API oficial para empresas el máximo es 8. Si el curso supera los 1.024 alumnos hacen falta varios grupos, o llevar la conversación a la plataforma."
  - question: "¿Cómo evito que entre alguien que no compró?"
    answer: "El enlace de un grupo se puede reenviar, así que solo no alcanza. Activá la opción Aprobar nuevos miembros, que viene apagada, y aprobá únicamente los teléfonos que figuran en una compra vigente. Si el enlace se filtró, restablecelo: el anterior deja de funcionar."
  - question: "¿Cómo saco del grupo a los alumnos cuando se les vence el curso?"
    answer: "La plataforma sabe qué día vence cada compra, así que puede preparar la lista de bajas. Antes de sacar a alguien hay que comprobar que no haya renovado y que no tenga otra compra vigente que incluya el mismo grupo. La cuenta que hace la baja tiene que ser administradora del grupo, o la baja falla."
  - question: "¿WhatsApp puede bloquear el número del curso?"
    answer: "Sí. WhatsApp dice que sus productos no están pensados para la mensajería automática o masiva y que usarlos así infringe sus condiciones. Por eso el número de los grupos no debería ser el mismo con el que vendés, y ningún material ni acceso debería existir solo dentro del grupo."
  - question: "¿Conviene un grupo de WhatsApp o un chat dentro de la plataforma?"
    answer: "Cumplen funciones distintas. WhatsApp tiene la ventaja de que el alumno ya lo usa, y sirve para avisos y para el contacto del día a día. El chat y el foro de la plataforma siguen el acceso de cada alumno sin que nadie lo actualice, y las respuestas quedan ordenadas por curso y por clase. En Apoyo Escolar RV conviven."
---

El grupo de WhatsApp es lo primero que arma casi cualquier academia y lo último que alguien ordena. Al principio, quien enseña agrega a cada alumno a mano. Con cien alumnos por curso aparecen los problemas: gente que pagó y nunca recibió el enlace, gente que entró con un enlace reenviado y gente a la que se le venció el curso hace meses y sigue adentro.

Esta guía sale de [Apoyo Escolar RV](/casos/apoyo-escolar-rv/), una plataforma que construimos y que tiene grupos de consulta por curso. Cuenta qué se puede automatizar, qué no y qué conviene sacar de WhatsApp.

## Cuatro formas de tener un grupo para tu curso

| Forma | Cuántas personas | Cómo entra el alumno | Qué hay que cuidar |
| --- | --- | --- | --- |
| Grupo creado en la aplicación | [Hasta 1.024](https://faq.whatsapp.com/3242937609289432) | Con un enlace o agregado por un administrador | Las altas y las bajas las hace una persona |
| API oficial de grupos | [Hasta 8 por grupo](https://developers.facebook.com/documentation/business-messaging/whatsapp/groups/) | Solo con un enlace | Pide una cuenta de empresa oficial. Sirve para tutorías chicas, no para un curso entero |
| Herramienta no oficial conectada a un número | Las del grupo común | Según la herramienta | WhatsApp puede bloquear el número |
| Chat o foro en tu plataforma | Las que definas | Con su cuenta, mientras tenga el curso | El alumno tiene que entrar a la plataforma |

La API oficial parece la respuesta obvia para manejar grupos de alumnos, pero la documentación de Meta fija un máximo de 8 participantes. Con esa vía, un curso de 200 alumnos necesitaría 25 grupos.

Sobre la tercera, WhatsApp es explícito: sus productos [no están pensados para la mensajería automática o masiva](https://faq.whatsapp.com/5957850900902049), y usarlos así infringe sus condiciones. Si igual elegís ese camino, hacelo sabiendo que el número se puede perder.

## El alta: mandar el enlace, no agregar a la persona

En Apoyo Escolar RV la plataforma no agrega a nadie a un grupo. Cuando se acredita una compra cuyo plan incluye consultas con la docente, la plataforma le manda al alumno un email con el enlace del grupo de su curso. Si el plan no incluye consultas, el email no sale.

Invitar en vez de agregar tiene dos ventajas. El alumno decide si entra con su número, que van a ver los demás miembros. Y la academia no suma de golpe a decenas de personas que no la tienen agendada, algo que pueden reportar como spam.

También tiene una consecuencia que conviene conocer: **la plataforma sabe a quién invitó, no quién está en el grupo**. Cuando revisamos 10.709 registros de altas, 10.184 decían solamente que el enlace se había enviado por email. Si la persona lo tocó o no, la base de datos no lo sabía. Por eso un reporte de "alumnos en el grupo" armado con las invitaciones enviadas da un número falso.

### El enlace se reenvía

Un enlace de grupo es el mismo para todos, y cualquiera lo puede compartir. Tres medidas lo compensan:

- **Aprobar nuevos miembros.** Es una opción de los permisos del grupo y [viene desactivada](https://faq.whatsapp.com/1110600769849613). Con ella, quien abre el enlace queda en espera hasta que un administrador lo acepta.
- **Comparar el teléfono con las compras.** Quien aprueba necesita una lista de teléfonos con acceso vigente a ese curso. Para que coincidan, la plataforma guarda todos los números en el mismo formato, con código de país.
- **Un grupo por curso.** Si dos cursos comparten grupo, sacar a alguien porque venció uno lo deja sin el otro, que quizás sigue pago.

## La baja: revisar antes de sacar

El vencimiento es el dato que ordena todo. En la plataforma, cada compra programa su propio vencimiento el día que se acredita, y una revisión cada hora busca las que hayan quedado sin procesar. Así, si la tarea programada se pierde, el acceso se corta igual.

Con el grupo hay que hacer un paso más, porque sacar por error a un alumno que pagó es peor que dejar un día más a uno que venció:

1. **¿Renovó?** Se busca otra compra vigente del mismo curso. Si existe, no se toca nada. Una renovación anticipada cambia la fecha, así que se mira la actual y no la que se programó al comprar.
2. **¿Está en el grupo?** Puede que nunca haya entrado o que se haya ido solo. Eso cuenta como baja hecha, no como error.
3. **¿La cuenta que saca es administradora?** Si no lo es, WhatsApp rechaza la baja. El rechazo tiene que generar un aviso, porque desde afuera parece que todo funcionó.
4. **¿Quedó registrado?** Quién salió, de qué curso, cuándo y por qué. Es lo que permite contestar cuando alguien escribe "me sacaron del grupo".

Y una condición previa: la página de venta tiene que decir cuánto dura el grupo. Quien compró sin saberlo va a sentir la baja como un cambio de reglas.

## Cuando el grupo se pierde

Un grupo puede quedar bloqueado o inservible de un día para el otro. Si era el único lugar donde estaban los alumnos, la academia no tiene a quién avisarle. En agosto de 2026 preparamos a Apoyo Escolar RV para mudar un grupo completo, y estas son las decisiones que quedaron:

- **La lista sale de las compras.** Se invita a quienes tienen derecho a estar, con compra acreditada, vigente y con consultas incluidas. No se intenta reconstruir quién estaba.
- **Una persona, un email.** Quien renovó tiene dos compras del mismo curso y recibe un solo aviso.
- **Primero se simula.** El botón de envío no se habilita hasta que se corre una simulación con esa misma lista. Si la lista cambia, hay que simular de nuevo.
- **Sale despacio.** 30 emails por minuto. Para 5.000 alumnos son unas tres horas, y nadie pierde una clase por recibir el enlace más tarde.
- **Apretar dos veces no manda dos veces.** Cada envío tiene un identificador fijo por grupo y por alumno.

Lo mismo vale para las acciones que quedan en espera cuando el número no responde. Desde octubre de 2026, antes de ejecutar una acción atrasada la plataforma vuelve a mirar la compra: no invita a quien ya no tiene acceso ni saca a quien renovó mientras tanto.

## Qué va en WhatsApp y qué va en la plataforma

El grupo funciona bien para lo inmediato. Lo que tiene que durar, o depende de quién pagó, anda mejor en un lugar que conozca las compras.

| Qué | Dónde conviene | Por qué |
| --- | --- | --- |
| Avisos del día, cambios de horario, ánimo antes del parcial | WhatsApp | El alumno lo ve sin entrar a ningún lado |
| Preguntas sobre una clase | Foro de la plataforma | La duda queda junto a su clase y le sirve al próximo alumno |
| Conversación entre compañeros | Cualquiera de los dos | En la plataforma nadie muestra su teléfono |
| PDFs, videos y enlaces a clases | Plataforma | Lo que se sube a un grupo se puede reenviar y no vence |
| Grabaciones y material de consultas | Plataforma | El que entra después también lo necesita |

En Apoyo Escolar RV, cada curso tiene un chat para quienes tienen la compra vigente y un foro de dudas para los planes con consultas, donde cada pregunta muestra de qué clase viene. Cuando vence la compra, el alumno deja de entrar a los dos. No hay una lista que actualizar, porque el permiso es la compra misma.

El material es el punto más delicado. Un PDF enviado al grupo ya salió de tu control, aunque después saques a todos. Cómo cuidarlo está en [cómo proteger los videos y PDFs](/plataformas-educativas/proteccion-de-contenido/).

## Siete cosas para revisar hoy en tus grupos

1. Elegí diez miembros al azar de un grupo y buscá su compra. Es la forma más rápida de saber qué tan desordenado está.
2. Buscá a tres alumnos con el curso vencido. Si siguen adentro, las bajas no están funcionando.
3. Activá la opción Aprobar nuevos miembros.
4. Restablecé el enlace si alguna vez lo publicaste en una red social o en una página abierta.
5. Verificá que haya al menos dos administradores, con dos teléfonos distintos.
6. Confirmá que el número de los grupos no sea el mismo con el que atendés ventas.
7. Guardá fuera de WhatsApp la lista de alumnos con su email. Si el grupo desaparece mañana, es lo único que te permite volver a reunirlos.

## Cómo lo encaramos

Empezamos por el dato del que depende lo demás: qué compra da derecho a qué grupo y hasta cuándo. Con eso resuelto, la invitación sale sola cuando [se acredita el pago](/plataformas-educativas/cobros-y-acceso/) y la lista de bajas se arma todos los días. Después evaluamos qué parte de la conversación conviene traer a la [plataforma propia](/plataformas-educativas/), curso por curso, sin cerrar los grupos que ya funcionan.

Si hoy tus alumnos están en otra plataforma y en varios grupos, el orden es primero mudar las compras y después los grupos: está en [cómo migrar una academia](/plataformas-educativas/migracion/).
