# Decisiones de producto

Estado de todas las decisiones de esta sección: **acordado para el MVP** el 3 de diciembre de 2026. Las precisiones abiertas se indican explícitamente.

## D-01 — Viaje propio del conductor

El conductor realiza un viaje que ya necesita hacer. Los pasajeros se incorporan si sus necesidades son compatibles. El foco inicial es trabajo y universidad, con puntos de encuentro explícitos y desvíos acotados.

## D-02 — Viajes programados y cierre al iniciar

Los viajes se programan. Una vez que el conductor inicia el viaje no puede sumarse nadie nuevo. Esto no impide recoger durante el recorrido a pasajeros cuya reserva ya estaba confirmada.

Pendiente: anticipación mínima, cierre previo opcional y tratamiento de solicitudes pendientes al iniciar.

## D-03 — Horarios y espera configurables

Los límites horarios y rangos de espera deben ser configurables.

Pendiente: parámetros concretos, valores por defecto, quién configura cada uno y cómo se resuelven configuraciones incompatibles. No se fija todavía una tolerancia numérica.

## D-04 — Desvío máximo en minutos

El conductor configura el máximo de minutos adicionales para el viaje completo, considerando el conjunto de pasajeros. La referencia es la ruta base sin pasajeros.

Pendiente: cómo incorporar esperas y detenciones al cálculo y cuándo actualizar las estimaciones.

## D-05 — Caminata preferida y alternativas

El pasajero configura cuánto está dispuesto a caminar. La aplicación puede ofrecer alternativas que superen esa preferencia dentro de un rango adicional.

Ejemplo de comportamiento esperado: si indica 4 cuadras, puede recibir una alternativa que requiere caminar 6 cuadras. Ese ejemplo no define un margen universal de 2 cuadras ni del 50 %.

La distancia real propuesta y el exceso respecto de la preferencia deben ser claros antes de solicitar sumarse.

Pendiente: rango adicional, configuración por extremo o total y unidad de medida. No se presupone una longitud fija para una cuadra.

## D-06 — Solicitud del pasajero y decisión del conductor

El pasajero ve una propuesta y solicita sumarse. El conductor acepta o rechaza. La aceptación confirma las condiciones solicitadas; si se alteran condiciones que afectan el acuerdo, se necesita nueva aceptación.

## D-07 — Cupos conservadores

Cada solicitud corresponde a una persona. Cada viaje ofrece un cupo fijo de pasajeros y no reutiliza asientos entre tramos.

Ejemplo: un viaje con 3 cupos admite hasta 3 pasajeros confirmados aunque uno baje antes que los demás. No se admite un cuarto pasajero aprovechando esa bajada.

Pendiente: política de retención durante solicitudes pendientes y liberación de cupos ante cancelaciones previas al inicio.

## D-08 — Gastos compartidos

Los pasajeros pagan al conductor una parte de los gastos, como combustible y peajes.

No se acordaron todavía fórmula, inclusión de la parte del conductor, gastos admitidos, momento de fijación del importe, medio de pago, registro del pago ni tratamiento de cancelaciones. Compartir gastos no implica haber decidido integrar pagos en la aplicación.

## D-09 — Cancelaciones y cambios explícitos

Las cancelaciones deben ser explícitas y notificarse. Un cambio que afecte un acuerdo confirmado requiere nueva aceptación.

Pendiente: quién debe reconfirmar según el cambio, plazo de respuesta, estado del acuerdo mientras espera y tratamiento del rechazo o silencio.

## D-10 — Confianza y privacidad en el piloto

El piloto funciona por invitación. Debe identificar al conductor y su vehículo, permitir reportes y limitar la visibilidad de ubicaciones personales.

Pendiente: datos exigidos, nivel de verificación, permisos de acceso, retención de ubicaciones y operación de reportes. Identificación no equivale a una verificación documental ya definida.
