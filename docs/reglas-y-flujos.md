# Reglas y flujos

Este documento desarrolla las [decisiones acordadas](./decisiones.md). Los estados y mecanismos técnicos sugeridos se presentan como propuestas.

## Compatibilidad de una incorporación

Una incorporación debe poder insertar la subida antes de la bajada en el itinerario, cumplir las restricciones horarias configuradas, disponer de cupo y respetar el máximo de desvío del conductor.

La caminata preferida es una condición flexible para ofrecer resultados. El rango adicional permitido todavía debe definirse. Superar la preferencia no permite exceder las demás restricciones.

Cada incorporación se evalúa con las reservas ya confirmadas. Dos pasajeros compatibles por separado pueden ser incompatibles juntos. Una nueva aceptación no debe alterar silenciosamente un acuerdo anterior.

## Solicitud y confirmación

1. El sistema calcula una propuesta y muestra los puntos de encuentro, estimaciones y caminata.
2. El pasajero solicita esas condiciones.
3. El conductor acepta o rechaza.
4. Al aceptar, el sistema verifica nuevamente que el viaje no comenzó, que hay cupo y que el itinerario sigue siendo viable.
5. Si puede confirmar, registra la reserva, su ocupación de cupo y el itinerario correspondiente de forma consistente.
6. Si no puede confirmar bajo las condiciones solicitadas, informa el resultado; no sustituye la propuesta por otra sin aceptación.
7. Se comunica la confirmación o el rechazo.

Propuesta técnica: guardar una versión de las condiciones solicitadas y confirmar mediante una operación atómica e idempotente. Así, una solicitud repetida no crea dos reservas y dos aceptaciones simultáneas no ocupan el mismo último cupo.

## Inicio del viaje

- Iniciar el viaje cierra la posibilidad de nuevas incorporaciones.
- Se siguen realizando las recogidas de reservas previamente confirmadas.
- La confirmación de una reserva y el inicio del viaje deben coordinarse para evitar confirmaciones posteriores al cierre.
- Está pendiente decidir si las solicitudes aún abiertas expiran automáticamente al iniciar.

## Cambios y cancelaciones

- Una cancelación identifica qué viaje o reserva se cancela y notifica a las personas afectadas.
- Un cambio de horario, parada, recorrido o condiciones económicas que afecte un acuerdo confirmado requiere nueva aceptación.
- Si incorporar a otra persona afecta acuerdos existentes, la aceptación del nuevo pasajero por sí sola no autoriza esos cambios.
- No están definidos todavía el vencimiento de una reconfirmación ni los efectos sobre los cupos mientras se resuelve.

## Estados propuestos

No constituyen aún una máquina de estados cerrada:

| Objeto | Estados sugeridos |
| --- | --- |
| Viaje | Borrador, publicado, iniciado, finalizado, cancelado. |
| Solicitud de incorporación | Pendiente, aceptada, rechazada, retirada, vencida. |
| Reserva | Confirmada, pendiente de reconfirmación, cancelada, completada. |

Antes de implementar, definir transiciones, permisos, vencimientos y el registro de ausencias. Una solicitud solo pasa a aceptada si la reserva se confirma satisfactoriamente.

## Escenarios de aceptación derivados de las decisiones

1. **Caminata flexible:** con preferencia de 4 cuadras, se puede mostrar una propuesta de 6 si entra en el rango admitido, informando la caminata excedente antes de solicitar.
2. **Desvío acumulado:** si cada pasajero por separado cabe dentro del máximo pero juntos lo superan, no se confirma la combinación.
3. **Último cupo:** ante dos aceptaciones concurrentes para un único cupo, se confirma como máximo una reserva.
4. **Viaje iniciado:** no se confirma una incorporación nueva después del inicio, aunque la propuesta se haya calculado antes.
5. **Recogida posterior al inicio:** un pasajero confirmado antes de salir puede subir en una parada posterior.
6. **Sin reutilización:** una bajada durante el recorrido no habilita una nueva incorporación.
7. **Cambio de acuerdo:** modificar una parada confirmada no reemplaza silenciosamente el acuerdo original; exige nueva aceptación.
8. **Cancelación:** la persona afectada recibe una notificación y puede consultar el estado cancelado.

Son criterios para futuras pruebas; no hay implementación ni tests ejecutables en esta etapa.
