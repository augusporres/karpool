# Producto y alcance del MVP

## Problema y propuesta

Personas que van al trabajo o a la universidad pueden tener recorridos y horarios compatibles, pero necesitan coordinar el encuentro, los lugares disponibles y los gastos.

Karpool permite que un conductor publique un viaje que ya necesita hacer. Un pasajero encuentra una propuesta compatible, solicita sumarse y espera la aceptación del conductor. Se utilizan puntos de encuentro explícitos y desvíos acotados.

La hipótesis del piloto es que una comunidad por invitación puede completar viajes compartidos de manera recurrente con este mecanismo. La comunidad y zona concretas todavía deben elegirse.

## Alcance acordado

- Viajes programados para trabajo y universidad.
- Sin incorporación de nuevos pasajeros una vez iniciado el viaje.
- Horarios y rangos de espera configurables; parámetros y responsables de configurarlos pendientes de precisión.
- Máximo de minutos de desvío configurable por el conductor.
- Preferencia de caminata configurable por el pasajero, con alternativas cercanas que pueden excederla.
- Puntos explícitos de subida y bajada conocidos antes de solicitar sumarse.
- Solicitud del pasajero y aceptación o rechazo del conductor.
- Una solicitud por persona, cupo fijo por viaje y sin reutilización de asientos entre tramos.
- Gastos compartidos, pagados por los pasajeros al conductor.
- Cancelación explícita y notificación; nueva aceptación ante cambios que afecten un acuerdo confirmado.
- Acceso por invitación, identificación de conductor y vehículo, reportes y visibilidad limitada de ubicaciones personales.

## Experiencia principal

1. El conductor publica origen, destino, horario, vehículo, cupos y máximo de desvío.
2. El pasajero indica origen, destino, disponibilidad horaria y preferencia de caminata.
3. La aplicación encuentra propuestas con puntos de encuentro, horarios estimados y caminatas informadas. Distingue las que exceden la preferencia del pasajero.
4. El pasajero solicita una propuesta concreta.
5. El conductor acepta o rechaza. Antes de confirmar, el sistema comprueba que la propuesta sigue siendo viable.
6. Ambos consultan su acuerdo. Una cancelación se notifica y un cambio que lo afecte requiere nueva aceptación.
7. El conductor inicia el viaje; desde ese momento no se incorporan pasajeros nuevos.
8. Se completa el viaje y los pasajeros pagan su parte al conductor según la modalidad que se defina.

El importe o la regla de cálculo y el mecanismo de pago requieren definición antes de cerrar el flujo económico.

## Exclusiones acordadas

- Incorporar nuevos pasajeros después del inicio.
- Solicitudes grupales o con acompañantes en una misma solicitud.
- Reutilizar un asiento liberado durante el recorrido para otro pasajero.

## Exclusiones propuestas para mantener el MVP acotado

Todavía no son decisiones cerradas:

- Generación automática de viajes recurrentes.
- Seguimiento continuo de ubicación en segundo plano.
- Navegación propia y chat completo dentro de la aplicación.
- Billetera, cobro integrado y reparto automático de pagos.

## Indicadores propuestos para el piloto

- Búsquedas con al menos una propuesta y motivos de falta de coincidencia.
- Solicitudes aceptadas frente a solicitudes enviadas.
- Viajes compartidos completados, cancelaciones y ausencias.
- Personas que vuelven a conducir o a viajar como pasajeras.
- Aceptación de alternativas que exceden la preferencia de caminata.

Estos indicadores son una propuesta de evaluación, no requisitos de instrumentación ya acordados.
