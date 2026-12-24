# Configuration inventory / Inventario de configuración

**Historical recovery template, not a deployable configuration. / Plantilla de recuperación histórica, no configuración ejecutable.**

## Known starting point / Punto de partida conocido

| Field / Campo | Value / Valor |
| --- | --- |
| Institution / Institución | IUT de La Victoria |
| Historical role / Función | RIU central node / Nodo central de RIU |
| Period / Período | 2000–2001 |
| Source / Fuente | S1, PDF p. 5 ([bibliography](../publications/references.md)) |
| Public IPv4 / IPv4 pública | Public addresses at this node, according to T1 / Direcciones públicas en este nodo, según T1 |
| Carrier, circuits, hardware specific to this site, exact IP plan and routing / Operador, circuitos, equipos específicos de esta sede, direccionamiento exacto y enrutamiento | Not yet documented / Pendiente de documentar |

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
| Cisco 4500 (historical router) | Principal links / Enlaces principales (T1) | Exact variants, locations, modules, exact IOS release, interfaces, routing and circuit rates. / Variantes, ubicaciones, módulos, versión IOS exacta, interfaces, enrutamiento y capacidades. |
| Cisco MC3810 multiservice access concentrator | Institutional nodes with VoIP and FXS/FXO; PBX integration achieved at four institutions, with restricted calls (T1). / Nodos institucionales con VoIP y FXS/FXO; integración de centrales lograda en cuatro instituciones, con llamadas restringidas (T1). | Sites, module/port counts, DSP, exact IOS release, codecs, signaling, dial plan, QoS and specific PBX interconnection. / Sedes, módulos y puertos, DSP, versión IOS exacta, códecs, señalización, plan de numeración, QoS y conexión específica a PBX. |

Manufacturer references: M1–M3 in the [bibliography](../publications/references.md). / Referencias técnicas del fabricante: M1–M3 en la bibliografía.

## Project-level routing record / Registro de enrutamiento a nivel del proyecto

| Method / Método | Reported status / Estado relatado | Pending / Pendiente |
| --- | --- | --- |
| RIP | Operational use recalled (T1); configured in two recovered files (S5) / Uso operativo relatado (T1); configurado en dos archivos recuperados (S5) | Version, interfaces, networks, timers, redistribution and dates / Versión, interfaces, redes, temporizadores, redistribución y fechas |
| IGRP | Configured in two recovered files (S5) / Configurado en dos archivos recuperados (S5) | Dates, operational status and relationship to RIP / Fechas, estado operativo y relación con RIP |
| Static routing / Enrutamiento estático | Operational use / Uso operativo (T1) | Prefixes, next hops, default routing and administrative distances / Prefijos, saltos siguientes, rutas por defecto y distancias administrativas |
| BGP | Tests only; no verified production deployment / Pruebas; sin despliegue operativo verificado (T1) | Test topology, BGP version, ASN, peer roles, policies, objective, observations and dates / Topología de prueba, versión, ASN, vecinos, políticas, objetivo, observaciones y fechas |

See [routing model](routing.md). Per-node configurations remain unverified. / Ver [modelo de enrutamiento](routing.md). Las configuraciones por nodo siguen sin verificar.

## Project-level addressing and IOS record / Registro de direccionamiento e IOS a nivel del proyecto

| Field / Campo | Reported value / Valor relatado | Pending / Pendiente |
| --- | --- | --- |
| Cisco software / Software Cisco | IOS 12 (T1); IOS 12.1 declared in four recovered files (S5) / IOS 12 (T1); IOS 12.1 declarado en cuatro archivos recuperados (S5) | Exact release/train and per-device assignment / Versión y rama exactas y asignación por equipo |
| Institutional private IPv4 / IPv4 privada institucional | Separate address groups from 10.0.0.0, within RFC 1918 10.0.0.0/8 (T1, R5) / Grupos separados procedentes de 10.0.0.0, dentro del bloque privado RFC 1918 | Subnet lengths, actual allocations, interface and WAN transit addressing / Longitudes de subred, asignaciones reales, direcciones de interfaces y tránsito WAN |
| Public IPv4 / IPv4 pública | FUNDANDINA Caracas, FUNDANDINA San Cristóbal, IUT de La Victoria (T1) | Dates, assigned prefixes, provider and exact border configuration / Fechas, prefijos asignados, proveedor y configuración de borde |
| Internet egress / Salida a Internet | Local Squid and, in some nodes, Microsoft Proxy Server on Windows NT; central NAT (T1) / Squid y, en algunos nodos, Microsoft Proxy Server sobre Windows NT; NAT central (T1) | Squid OS, exact software versions, configuration and NAT mode; exact rules and dates / SO de Squid, versiones específicas, configuración y modalidad NAT; reglas exactas y fechas |

See [IP addressing model](ip-addressing.md). No actual public IPv4 values are published. / Ver [modelo de direccionamiento IP](ip-addressing.md). No se publican valores reales de IPv4 pública.

## Project-level service record / Registro de servicios a nivel del proyecto

| Service / Servicio | Reported scope / Alcance relatado | Pending / Pendiente |
| --- | --- | --- |
| Server operating systems / Sistemas operativos de servidores | Debian GNU/Linux; Windows NT for Microsoft Proxy Server at some local nodes (T1) / Debian GNU/Linux; Windows NT para Microsoft Proxy Server en algunos nodos locales (T1) | Versions, server inventory, site and service assignments, deployment dates / Versiones, inventario de servidores, sedes, asignación de servicios y fechas |
| Web servers / Servidores web | Apache HTTP Server and Microsoft IIS (T1) / Apache HTTP Server y Microsoft IIS (T1) | Sites, versions, OS, hosting and dates / Sedes, versiones, SO, alojamiento y fechas |
| Electronic mail / Correo electrónico | Sendmail and Microsoft Exchange (T1) / Sendmail y Microsoft Exchange (T1) | Sites, versions, OS, domain arrangements and dates / Sedes, versiones, SO, dominios y fechas |
| FTP | Some nodes only (T1) / Solo algunos nodos (T1) | Sites, software, account/access policy, dates / Sedes, software, política de acceso y fechas |
| DNS | BIND (T1) | Version, server sites, zones, recursion and authority roles, delegation, dates / Versión, sedes de servidores, zonas, funciones recursivas y autoritativas, delegaciones y fechas |
| Network monitoring / Monitoreo de red | MRTG (T1; “MRGT” interpreted as MRTG) / MRTG (T1; «MRGT» interpretado como MRTG) | Versions, polling protocol, interfaces, intervals, host OS, location and dates / Versiones, protocolo de consulta, interfaces, intervalos, SO, ubicación y fechas |

For more detail, see the [services catalog](network-services.md). / Para más información, consultar el [catálogo de servicios](network-services.md).

## Recovered files / Archivos recuperados

See [sanitized configuration findings](recovered-configurations.md) (S5) for the four recovered files and evidence of Frame Relay, ANSI LMI, multipoint DLCIs, RIP and IGRP. / Ver [hallazgos de configuración depurados](recovered-configurations.md) (S5) para los cuatro archivos recuperados y evidencia de Frame Relay, LMI ANSI, DLCI multipunto, RIP e IGRP.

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
| Local proxy or central NAT, if applicable / Proxy local o NAT central, según corresponda | Exact software, host, mode and policies pending / Software, equipo, modalidad y políticas específicas pendientes |
| Voice interfaces, PBX integration and telephone signaling / Interfaces de voz, integración PBX y señalización telefónica | Unknown / Pendiente |
| Dial plan, codec and QoS / Plan de numeración, códec y QoS | Unknown / Pendiente |
| Original document or participant account / Documento original o testimonio | Unknown / Pendiente |
| Verification and publication permission / Verificación y permiso de publicación | Unknown / Pendiente |

## Evidence handling / Manejo de evidencias

Keep the original date and source for each configuration. Publish only sanitized historical information with permission. Never publish credentials, private keys, access secrets, or operationally sensitive details. / Conservar fecha y procedencia; publicar únicamente datos históricos depurados y autorizados. No publicar credenciales, llaves privadas, secretos de acceso ni detalles operativos sensibles.
