# Historical WAN architecture / Arquitectura WAN histórica

## Documented baseline / Base documental

| Element / Elemento | Status / Estado |
| --- | --- |
| National educational WAN / WAN educativa nacional | 25 institutions in the coordinator's CV (S3); 25 institutional budget entries in 2001 and 28 named institutions in the 2008 proposal (S4). Neither count establishes simultaneous operational links. / 25 instituciones en el CV (S3); 25 entradas presupuestarias institucionales en 2001 y 28 instituciones enumeradas en la propuesta de 2008 (S4). Ninguna cifra acredita enlaces operativos simultáneos. |
| Central RIU node / Nodo central de RIU | IUT de La Victoria, 2000–2001 (S1, PDF p. 5). |
| Institutional connectivity / Conectividad institucional | Historical survey describes uneven Internet and local network availability across institutions (S1, PDF pp. 4–7). / El diagnóstico histórico muestra disponibilidad desigual. |
| Proposed services / Servicios propuestos | Voice, video, data and institutional information integration (S1, PDF pp. 9, 15). / Voz, video, datos e integración de información institucional: objetivos de la propuesta, no prueba de despliegue. |

See [sources](../publications/references.md). / Ver [fuentes](../publications/references.md).

## Connectivity evolution / Evolución de la conectividad

Based on Peña Arcila's first-person technical account (T1), RIDESO used a heterogeneous WAN to interconnect institutes and university colleges (IUT and CU). The technologies discussed in his account include VSAT, Frame Relay, dedicated circuits and dial-up access; the precise medium installed at each institution, link capacity and dates are still to be recovered.

Según el testimonio técnico de primera mano de Peña Arcila (T1), RIDESO utilizó una WAN heterogénea para interconectar los IUT y CU. Su relato se refiere a una combinación de tecnologías que comprende VSAT, Frame Relay, líneas dedicadas y conexiones mediante módem; está pendiente precisar el medio instalado en cada institución, las capacidades y las fechas.

| Aspect / Aspecto | Initial stage / Etapa inicial | Later stage / Etapa posterior |
| --- | --- | --- |
| Internet access / Acceso a Internet | VSAT in collaboration with Dr. Dumar Ramírez / VSAT junto al Dr. Dumar Ramírez | CANTV Internet link / Enlace a Internet de CANTV |
| Institutional WAN / WAN institucional | Mixed telecommunications technologies / Tecnologías de telecomunicaciones combinadas | Individual link evolution not yet documented / Evolución de enlaces individuales pendiente |
| Dates / Fechas | Pending / Pendientes | Pending / Pendientes |

Source: T1 ([references](../publications/references.md)). No claim is made that all institutions used every technology, that the CANTV Internet connection used any specific medium, or that the Internet transition coincided with the institutional transition to RIU.

Fuente: T1. No se afirma que todas las instituciones utilizaran todas las tecnologías, que el enlace a Internet de CANTV empleara un medio específico, ni que el cambio de acceso a Internet coincidiera con la transformación institucional hacia RIU.

## Network equipment and telephony / Equipamiento e integración telefónica

According to the first-person technical account (T1), principal network links used Cisco 4500 routers. Institutional nodes used Cisco MC3810 multiservice access concentrators equipped with FXS/FXO interfaces, supporting VoIP and institutional telephone exchange (PBX) integration; actual PBX integration was achieved at only four institutions (T1). Peña Arcila recalls Cisco IOS 12; exact per-device releases, hardware locations, quantities, port counts and circuit configurations remain pending.

Según el testimonio técnico (T1), los enlaces principales empleaban routers Cisco 4500. Los nodos institucionales utilizaban concentradores multiservicio Cisco MC3810, con interfaces FXS/FXO para VoIP y capacidad de integración con centrales telefónicas (PBX); la integración efectiva de centrales se logró solamente en cuatro instituciones (T1). Peña Arcila recuerda Cisco IOS 12; quedan pendientes las versiones específicas por equipo, ubicaciones, cantidades, número de puertos y configuraciones de circuitos.

Cisco's historical product documentation (M1–M3) corroborates the equipment's technical capabilities, not the specific RIDESO installation. / La documentación histórica del fabricante (M1–M3) respalda las capacidades técnicas de los equipos, no su instalación específica en RIDESO.

See the [voice integration and equipment model](voice-integration.md) for a functional diagram and recovery checklist. / Consultar el [modelo de equipos e integración de voz](voice-integration.md) para ver el diagrama funcional y datos pendientes.

## Routing architecture / Arquitectura de enrutamiento

According to the project participant's technical account (T1), RIDESO used RIP and static routing and conducted BGP tests. BGP remains classified as experimental rather than a verified production routing protocol; RIP version, per-node configuration, static routes, BGP peers and test dates remain unknown.

Según el testimonio técnico (T1), RIDESO empleó RIP y enrutamiento estático y realizó pruebas con BGP. BGP se clasifica como experimental, no como protocolo de producción verificado. Se desconocen las versiones de RIP, configuraciones por nodo, rutas estáticas, vecinos BGP y fechas de pruebas.

See the [routing model](routing.md) for the evidence and configuration recovery record. / Consultar el [modelo de enrutamiento](routing.md) para las evidencias y la ficha de recuperación de configuraciones.

## IPv4 addressing and central nodes / Direccionamiento IPv4 y nodos centrales

According to T1, the institutional address plan distributed separate private address groups from the 10.0.0.0 range to each institution, within the RFC 1918 10.0.0.0/8 private block. Public IPv4 addresses were confined to the central nodes at FUNDANDINA Caracas, FUNDANDINA San Cristóbal and IUT de La Victoria. Local institutional nodes used Squid and, in some cases, Microsoft Proxy Server on Windows NT; central nodes used NAT (T1). Exact subnet allocations, prefix lengths, public prefixes, proxy implementation, NAT mode and dates remain undocumented.

Según T1, el direccionamiento institucional distribuyó grupos de direcciones privadas del rango 10.0.0.0 a cada institución, dentro del bloque privado 10.0.0.0/8 de RFC 1918. Las direcciones IPv4 públicas se limitaban a los nodos centrales de FUNDANDINA Caracas, FUNDANDINA San Cristóbal y el IUT de La Victoria. Los nodos locales institucionales empleaban Squid y, en algunos casos, Microsoft Proxy Server sobre Windows NT; los nodos centrales realizaban NAT (T1). Las subredes exactas, longitudes de prefijo, fechas, bloques públicos, implementación del proxy y modalidad de NAT permanecen pendientes de documentación.

See [addressing model](ip-addressing.md) for institutional address pools, central nodes, and the conceptual proxy-to-NAT Internet access flow. / Consultar [modelo de direccionamiento](ip-addressing.md) para distinguir los grupos institucionales, nodos centrales y el flujo conceptual proxy-NAT de acceso a Internet.

## Institutional network services / Servicios de red institucionales

The participant's account (T1) identifies Apache HTTP Server and Microsoft IIS for web services, Sendmail and Microsoft Exchange for electronic mail, and FTP at some nodes in addition to the previously described proxy, NAT and VoIP infrastructure. Specific site distribution, host platforms, versions, FTP software and dates are not yet established; the qualified scope for FTP is some nodes, not the entire network.

El testimonio del participante (T1) identifica Apache HTTP Server y Microsoft IIS para servicios web, Sendmail y Microsoft Exchange para correo electrónico, y FTP en algunos nodos, además de la infraestructura de proxy, NAT y VoIP anteriormente descrita. Quedan pendientes la distribución por sede, plataformas anfitrionas, versiones, software de FTP y fechas; FTP se documenta únicamente para algunos nodos y no toda la red.

Debian GNU/Linux is the server Linux distribution recalled by Peña Arcila (T1); Windows NT is documented for Microsoft Proxy Server at some local nodes. Exact releases and service-to-server assignments remain unknown. / Debian GNU/Linux es la distribución Linux para servidores recordada por Peña Arcila (T1); Windows NT está documentado para Microsoft Proxy Server en algunos nodos locales. Las versiones y la asignación de servicios por servidor siguen pendientes.

BIND is identified as the project's DNS software (T1); its historical domain and zone architecture, server locations, roles and versions remain pending. / BIND se identifica como software DNS del proyecto (T1); quedan pendientes la arquitectura histórica de dominios y zonas, las ubicaciones de servidores, funciones y versiones.

MRTG (Multi Router Traffic Grapher) is recalled as the network monitoring tool (T1; name interpreted from “MRGT”). Its interface traffic graphs are documented by the product project (M7); actual RIDESO monitoring configuration remains pending. / Se recuerda MRTG (Multi Router Traffic Grapher) como herramienta de monitoreo (T1; grafía «MRGT» interpretada). Sus gráficos de tráfico de interfaces están documentados por el proyecto del producto (M7); la configuración de monitoreo de RIDESO permanece pendiente.

See [institutional network services](network-services.md) for the historical service catalog. / Consultar [servicios de red institucionales](network-services.md) para el catálogo histórico de servicios.

## Conceptual reconstruction / Reconstrucción conceptual

The following diagram groups documented components and the intended scope. Dotted lines are conceptual relationships, not confirmed physical circuits, routing paths or a star topology.

El siguiente diagrama agrupa componentes y alcance previsto. Las líneas punteadas representan relaciones conceptuales, no enlaces físicos, rutas verificadas ni una topología en estrella.

```mermaid
flowchart LR
    subgraph PROJECT["RIDESO / RIU — historical scope"]
        W["WAN initiative / Iniciativa WAN"]
        L["IUT La Victoria<br/>RIU central node / Nodo central<br/>2000–2001"]
        I["25 institutional budget entries / 2001<br/>28 institutions in proposal / 2008"]
        W -.-> L
        W -.-> I
    end
    S["Institutional information and connectivity<br/>Información y conectividad institucional"]
    W -.-> S
```

### Internet access evolution / Evolución del acceso a Internet

Sequence reported by a participant; this is not a physical topology. / Secuencia relatada por un participante; no representa una topología física.

```mermaid
flowchart LR
    A["Initial Internet access / Acceso inicial<br/>VSAT — Dr. Dumar Ramírez"] -->|Later / Posteriormente| B["Internet access / Acceso a Internet<br/>CANTV"]
    C["Institutional WAN / WAN institucional<br/>Mixed access technologies"] -.->|Distinct function / Función distinta| A
    C -.-> B
```

## Institutional inventory / Inventario institucional

The recovered 2008 Caracas conference paper identifies the 28 institutions and multiple campuses in its scope. See the [historical institutional inventory](institutional-inventory.md) for the list and the distinction between the 2001 budget, 2003 diagnostic and 2008 proposal. / La ponencia recuperada de Caracas de 2008 nombra las 28 instituciones y varias sedes de su ámbito. Consultar el [inventario institucional histórico](institutional-inventory.md) para el listado y la distinción entre el presupuesto de 2001, el diagnóstico de 2003 y la propuesta de 2008.

## Recovered router configuration evidence / Evidencia de configuraciones recuperadas

Four participant-supplied files (S5) declare IOS 12.1. Maracay2008.TXT and Merida2008.TXT contain Frame Relay encapsulation, ANSI LMI, multipoint subinterfaces with two DLCI statements each and RIP. maracay10.txt and merida12.txt contain IGRP, without an explicit Frame Relay command in the supplied text. See [sanitized findings](recovered-configurations.md). Operational status, exact sites and chronology remain to be established. / Cuatro archivos aportados por el participante (S5) declaran IOS 12.1. Maracay2008.TXT y Merida2008.TXT contienen encapsulamiento Frame Relay, LMI ANSI, subinterfaces multipunto con dos declaraciones DLCI por archivo y RIP. maracay10.txt y merida12.txt contienen IGRP, sin comando explícito Frame Relay en el texto aportado. Consultar [hallazgos depurados](recovered-configurations.md). Quedan pendientes el estado operativo, las sedes exactas y fechas.

## Technical recovery / Recuperación técnica

Use the [configuration inventory](configuration-inventory.md) to record dated evidence for actual links, equipment and services. The final architecture should show separate views for each historical period, rather than combine different deployments into one inferred topology.

Utilizar el [inventario de configuración](configuration-inventory.md) para registrar evidencias fechadas sobre enlaces, equipos y servicios. La arquitectura final distinguirá períodos históricos sin mezclar despliegues diferentes.
