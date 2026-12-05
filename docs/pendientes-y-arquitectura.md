# Pendientes y arquitectura preliminar

## Definiciones pendientes

| Tema | Preguntas a resolver antes de implementar el comportamiento |
| --- | --- |
| Piloto | ¿Qué comunidad, zona y volumen inicial? ¿Quién entrega y administra invitaciones? |
| Horarios | ¿Se configura salida, llegada límite o ambas? ¿Quién define las ventanas? ¿Cuánto puede esperar cada persona en el punto de encuentro? |
| Caminata | ¿Límite independiente para subir y bajar o total? ¿Cómo se calcula el rango adicional? ¿Se configura en metros, minutos o cuadras? |
| Puntos de encuentro | ¿Los propone el sistema, se eligen de un catálogo o los define el conductor? ¿Cómo se valida que permitan caminar y detenerse? |
| Desvío | ¿Incluye espera y tiempo de detención? ¿Cuándo se recalcula? ¿Qué pasa si las estimaciones cambian después de confirmar? |
| Gastos | ¿Cómo se reparte combustible y peajes? ¿El conductor paga una parte? ¿Se pondera por tramo? ¿Cuándo queda fijado el importe? |
| Pago | ¿Cómo se paga al conductor? ¿La app registra pago o deuda? ¿Qué ocurre con cancelaciones y desacuerdos? |
| Solicitudes | ¿Cuándo vencen? ¿Retienen cupo? ¿Se puede solicitar a varios conductores para el mismo traslado? |
| Cambios | ¿Quién reconfirma y en cuánto tiempo? ¿Se conserva el acuerdo anterior mientras se espera? ¿Qué ocurre ante rechazo o silencio? |
| Cancelaciones y ausencias | ¿Se libera el cupo antes de salir? ¿Cómo se registra que alguien no apareció? ¿Qué consecuencias tiene? |
| Identificación | ¿Qué datos de persona y vehículo se exigen? ¿Qué se verifica y quién lo hace? |
| Privacidad | ¿Qué ve cada rol antes y después de confirmar? ¿Cuánto tiempo se guardan las ubicaciones? |
| Reportes | ¿Quién recibe, revisa y resuelve un reporte? ¿Se necesita bloqueo de usuarios en el MVP? |
| Operación del piloto | ¿Quién da soporte y administra usuarios, viajes problemáticos e invitaciones? |

Prioridad propuesta: resolver horarios, caminata, puntos de encuentro y gastos antes de diseñar el algoritmo de compatibilidad y el contrato de reserva. Resolver privacidad y operación antes de abrir el piloto.

## Responsabilidades lógicas propuestas

Esta separación sirve para diseñar el código; no exige servicios independientes.

| Área | Responsabilidad |
| --- | --- |
| Identidad y confianza | Usuarios, invitaciones, identificación, vehículos y reportes. |
| Viajes e itinerarios | Publicación, ruta base, paradas, horarios, cupos y ciclo de vida del viaje. |
| Compatibilidad | Buscar candidatos y validar inserciones con caminata, horarios y desvío. |
| Reservas | Solicitudes, aceptación, ocupación de cupos, condiciones acordadas y reconfirmaciones. |
| Gastos compartidos | Cálculo y registro de participaciones, una vez definida la regla económica. |
| Notificaciones | Comunicar confirmaciones, rechazos, cambios y cancelaciones. |

## Principios técnicos propuestos

- Separar la búsqueda aproximada de candidatos de la validación definitiva de una reserva.
- Mantener una única fuente de verdad para cupos, reservas e itinerario y actualizarlos consistentemente.
- Versionar las condiciones acordadas para detectar propuestas desactualizadas y cambios que requieren aceptación.
- Procesar comandos de confirmación e inicio de forma idempotente para soportar reintentos.
- Permitir reintentar notificaciones sin duplicar reservas ni revertir acuerdos ya registrados.
- Encapsular cálculo de rutas, distancias y tiempos para poder elegir un proveedor sin mezclarlo con las reglas de negocio.
- Aplicar permisos de visibilidad en el servidor; ocultar datos en una pantalla no basta para limitar el acceso.

## Decisiones técnicas todavía no tomadas

No se eligieron framework, base de datos, proveedor de mapas, autenticación, notificaciones, infraestructura ni mecanismo de pago. El nombre del directorio del proyecto no se toma como una decisión técnica confirmada.

Tampoco se fijaron microservicios, procesos de fondo, protocolos en tiempo real ni requisitos de seguimiento continuo. La arquitectura concreta debe dimensionarse con las reglas pendientes y las necesidades reales del piloto.

## Siguiente entregable propuesto

Una vez resueltas las definiciones prioritarias: modelo de datos, máquinas de estados, contrato de la operación de confirmación, estrategia de búsqueda y validación de compatibilidad, selección de stack y backlog de implementación por flujo completo.
