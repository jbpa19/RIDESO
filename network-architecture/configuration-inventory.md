# Configuration inventory / Inventario de configuración

**Historical recovery template, not a deployable configuration. / Plantilla de recuperación histórica, no configuración ejecutable.**

## Known starting point / Punto de partida conocido

| Field / Campo | Value / Valor |
| --- | --- |
| Institution / Institución | IUT de La Victoria |
| Historical role / Función | RIU central node / Nodo central de RIU |
| Period / Período | 2000–2001 |
| Source / Fuente | S1, PDF p. 5 ([bibliography](../publications/references.md)) |
| Carrier, circuits, hardware specific to this site, IP plan and routing / Operador, circuitos, equipos específicos de esta sede, direccionamiento y enrutamiento | Not yet documented / Pendiente de documentar |

## Project-level connectivity record / Registro de conectividad a nivel del proyecto

| Record / Registro | Recollection / Testimonio | Pending / Pendiente |
| --- | --- | --- |
| WAN between IUT and CU / WAN entre IUT y CU | Combination of telecommunications technologies, with references to VSAT, Frame Relay, dedicated lines and modem access (T1). / Combinación de tecnologías con referencia a VSAT, Frame Relay, líneas dedicadas y acceso por módem (T1). | Exact technology for each campus and interconnection, capabilities and dates. / Tecnología exacta por sede y enlace, capacidades y fechas. |
| Initial Internet uplink / Enlace inicial a Internet | VSAT with Dr. Dumar Ramírez (T1). / VSAT junto al Dr. Dumar Ramírez (T1). | Provider, site, capacity, equipment and dates. / Proveedor, ubicación, capacidad, equipos y fechas. |
| Subsequent Internet uplink / Enlace posterior a Internet | CANTV (T1). | Physical medium, connection site, capacity and transition date. / Medio físico, ubicación, capacidad y fecha de transición. |

Project-level recollections must not be copied into the node-specific record unless supported for that particular institution. / No trasladar los recuerdos del proyecto a fichas de nodos individuales sin respaldo específico para cada institución.

## Project-level equipment record / Registro de equipos a nivel del proyecto

| Equipment / Equipo | Reported role / Función relatada | Pending / Pendiente |
| --- | --- | --- |
| Cisco 4500 (historical router) | Principal links / Enlaces principales (T1) | Exact variants, locations, modules, IOS, interfaces, routing and circuit rates. / Variantes, ubicaciones, módulos, IOS, interfaces, enrutamiento y capacidades. |
| Cisco MC3810 multiservice access concentrator | Institutional nodes, VoIP and connection with existing PBXs using FXS/FXO (T1). / Nodos institucionales, VoIP y conexión con centrales telefónicas mediante FXS/FXO (T1). | Sites, module/port counts, DSP, IOS, codecs, signaling, dial plan, QoS and specific PBX interconnection. / Sedes, módulos y puertos, DSP, IOS, códecs, señalización, plan de numeración, QoS y conexión específica a PBX. |

Manufacturer references: M1–M3 in the [bibliography](../publications/references.md). / Referencias técnicas del fabricante: M1–M3 en la bibliografía.

## Project-level routing record / Registro de enrutamiento a nivel del proyecto

| Method / Método | Reported status / Estado relatado | Pending / Pendiente |
| --- | --- | --- |
| RIP | Operational use / Uso operativo (T1) | Version, interfaces, networks, timers, redistribution and dates / Versión, interfaces, redes, temporizadores, redistribución y fechas |
| Static routing / Enrutamiento estático | Operational use / Uso operativo (T1) | Prefixes, next hops, default routing and administrative distances / Prefijos, saltos siguientes, rutas por defecto y distancias administrativas |
| BGP | Tests only; no verified production deployment / Pruebas; sin despliegue operativo verificado (T1) | Test topology, BGP version, ASN, peer roles, policies, objective, observations and dates / Topología de prueba, versión, ASN, vecinos, políticas, objetivo, observaciones y fechas |

See [routing model](routing.md). Per-node configurations remain unverified. / Ver [modelo de enrutamiento](routing.md). Las configuraciones por nodo siguen sin verificar.

## Per-node record / Ficha por nodo

Copy this template for each dated node or campus. / Copiar esta ficha para cada nodo o sede con fecha.

| Field / Campo | Record / Registro |
| --- | --- |
| Institution and site / Institución y sede | Unknown / Pendiente |
| Period and operational status / Período y estado operativo | Unknown / Pendiente |
| Upstream provider and connection medium / Proveedor y medio de conexión | Unknown / Pendiente |
| Link capacity / Capacidad del enlace | Unknown / Pendiente |
| Router, switch, server and OS / Router, switch, servidor y SO | Unknown / Pendiente |
| Routing, addressing and interfaces / Enrutamiento, direccionamiento e interfaces | Unknown / Pendiente |
| Services and management / Servicios y administración | Unknown / Pendiente |
| Voice interfaces, PBX integration and telephone signaling / Interfaces de voz, integración PBX y señalización telefónica | Unknown / Pendiente |
| Dial plan, codec and QoS / Plan de numeración, códec y QoS | Unknown / Pendiente |
| Original document or participant account / Documento original o testimonio | Unknown / Pendiente |
| Verification and publication permission / Verificación y permiso de publicación | Unknown / Pendiente |

## Evidence handling / Manejo de evidencias

Keep the original date and source for each configuration. Publish only sanitized historical information with permission. Never publish credentials, private keys, access secrets, or operationally sensitive details. / Conservar fecha y procedencia; publicar únicamente datos históricos depurados y autorizados. No publicar credenciales, llaves privadas, secretos de acceso ni detalles operativos sensibles.
