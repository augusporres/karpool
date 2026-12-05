# Lenguaje de dominio

Los siguientes conceptos fueron aceptados como base del modelo. Los nombres técnicos son sugerencias para mantener consistencia al desarrollar.

| Concepto | Nombre técnico sugerido | Definición |
| --- | --- | --- |
| Usuario | `User` | Persona que utiliza la aplicación; puede conducir en un viaje y ser pasajera en otro. |
| Conductor | `Driver` | Rol del usuario que publica y realiza su propio viaje. |
| Pasajero | `Passenger` | Rol del usuario que solicita compartir parte de un viaje. |
| Vehículo | `Vehicle` | Vehículo identificado con el que se realiza el viaje. |
| Viaje | `Trip` | Salida publicada por el conductor con origen, destino, horario, vehículo y cupos. |
| Ruta base | `BaseRoute` | Recorrido previsto sin pasajeros, usado como referencia para medir el desvío. |
| Solicitud de traslado | `RideRequest` | Necesidad del pasajero: origen, destino, disponibilidad horaria y preferencia de caminata. No es todavía un acuerdo con un conductor. |
| Propuesta de encuentro | `MatchProposal` | Alternativa concreta que vincula una necesidad con un viaje, puntos de subida y bajada y horarios estimados. Puede exceder la preferencia de caminata si está dentro del rango de alternativas admitido. |
| Solicitud de incorporación | `JoinRequest` | Acción del pasajero de pedir sumarse mediante una propuesta concreta. El conductor la acepta o rechaza. |
| Reserva | `Booking` | Acuerdo confirmado entre pasajero y conductor que ocupa un cupo del viaje. |
| Parada | `Stop` | Punto de subida o bajada de un pasajero dentro del itinerario. |
| Punto de encuentro | `MeetingPoint` | Ubicación explícita acordada para subir o bajar. No equivale necesariamente al domicilio u origen exacto del pasajero. |
| Itinerario | `Itinerary` | Secuencia ordenada de paradas que realizará el conductor. |
| Tramo compartido | `SharedLeg` | Parte del itinerario entre la subida y la bajada de un pasajero. |
| Desvío | `Detour` | Tiempo adicional del itinerario respecto de la ruta base. El conductor configura el máximo permitido. |
| Preferencia de caminata | `WalkingPreference` | Distancia que el pasajero prefiere no superar. Es flexible para mostrar alternativas, pero superarla debe ser visible antes de solicitar. |
| Rango de alternativas | `WalkingSuggestionRange` | Límite de búsqueda que admite propuestas por encima de la preferencia de caminata. Su fórmula está pendiente. |
| Participación en gastos | `CostShare` | Parte de los gastos del viaje que corresponde a un pasajero y que paga al conductor. Su cálculo está pendiente. |

`JoinRequest` explicita el paso entre ver una propuesta y tener una reserva; su nombre técnico es una propuesta de modelado.

## Distinciones importantes

- Una búsqueda o solicitud de traslado no ocupa un asiento.
- Una propuesta es una alternativa calculada; no garantiza disponibilidad futura.
- Una solicitud de incorporación pendiente todavía no es una reserva confirmada. La política de retención temporal de cupos está pendiente.
- Una reserva representa un acuerdo concreto; no debe cambiar silenciosamente cuando cambia el itinerario.
- El tramo del pasajero no tiene que evaluarse solamente por longitud: importan la dirección, el orden de las paradas, los horarios, el desvío y la capacidad.
- La caminata excedente es una alternativa que el pasajero elige; nunca debe convertirse automáticamente en una reserva.

## Relaciones conceptuales

- Un conductor publica un viaje asociado a un vehículo.
- Un viaje tiene una ruta base, un itinerario y cupos disponibles.
- Una solicitud de traslado puede producir propuestas para distintos viajes.
- Una propuesta puede originar una solicitud de incorporación.
- Una solicitud aceptada da lugar a una reserva confirmada, si la validación final resulta satisfactoria.
- Una reserva vincula un pasajero, un viaje y sus puntos de subida y bajada.

Estas relaciones no fijan todavía el esquema de tablas ni obligan a persistir cada concepto como una entidad independiente.
