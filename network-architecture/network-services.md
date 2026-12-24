# Institutional network services / Servicios de red institucionales

[Architecture / Arquitectura](README.md) · [Addressing / Direccionamiento](ip-addressing.md) · [Voice / Voz](voice-integration.md) · [Inventory / Inventario](configuration-inventory.md) · [References / Referencias](../publications/references.md)

## Historical service catalog / Catálogo histórico de servicios

José Bernardo Peña Arcila identifies Apache HTTP Server and Microsoft Internet Information Services (IIS) for web services, Sendmail and Microsoft Exchange for electronic mail, and FTP at some nodes, in addition to the previously documented network infrastructure and voice integration (T1). This catalog distinguishes service types from specific installations: it does not assert that all institutions maintained their own web or email server. / José Bernardo Peña Arcila identifica Apache HTTP Server y Microsoft Internet Information Services (IIS) para servicios web, Sendmail y Microsoft Exchange para correo electrónico, y FTP en algunos nodos, además de la infraestructura de conectividad e integración de voz documentada previamente (T1). El catálogo distingue tipos de servicio de instalaciones concretas: no afirma que todas las instituciones mantuvieran su propio servidor web o de correo.

| Service / Servicio | Reported implementation / Implementación relatada | General function / Función general |
| --- | --- | --- |
| Web servers / Servidores web | Apache HTTP Server and Microsoft IIS; site distribution and versions unknown (T1) / Apache HTTP Server y Microsoft IIS; distribución por sede y versiones pendientes (T1) | Hosting and delivery of web content / Alojamiento y publicación de contenidos web |
| Electronic mail / Correo electrónico | Sendmail and Microsoft Exchange; site distribution, versions and hosting unknown (T1) / Sendmail y Microsoft Exchange; distribución por sede, versiones y alojamiento pendientes (T1) | Electronic communication / Comunicación electrónica |
| FTP | Reported at some nodes only / Relatado solo en algunos nodos | File transfer / Transferencia de archivos |
| Proxy | Squid; Microsoft Proxy Server on Windows NT in some local nodes / Squid; Microsoft Proxy Server sobre Windows NT en algunos nodos locales | Proxy for Internet access / Intermediación de acceso a Internet |
| NAT | Central nodes / Nodos centrales | IP address translation / Traducción de direcciones IP |
| Voice / Voz | Cisco MC3810 with FXS/FXO, VoIP; PBX integration achieved at four institutions, restricted calls (T1) / Cisco MC3810 con FXS/FXO, VoIP; integración de centrales en cuatro instituciones, llamadas restringidas (T1) | Telephony integration / Integración telefónica |
| DNS | BIND (T1) | Name resolution / Resolución de nombres |
| Monitoring / Monitoreo | MRTG (T1; interpreted from the participant's spelling “MRGT”) / MRTG (T1; interpretación de la grafía «MRGT») | Traffic-load graphs for network links / Gráficos de carga de tráfico en enlaces |

## Domain Name System (DNS) / Sistema de nombres de dominio (DNS)

Peña Arcila confirms BIND as the DNS software used in RIDESO (T1). Historical versions, hosting sites, authoritative versus recursive roles, institutional zones, delegation arrangements and the national domain name remain to be recovered. / Peña Arcila confirma BIND como software DNS utilizado en RIDESO (T1). Quedan por recuperar las versiones, sedes de alojamiento, funciones de autoridad o recursión, zonas institucionales, delegaciones y el nombre de dominio nacional.

## Server operating systems / Sistemas operativos de servidores

Debian GNU/Linux is identified by Peña Arcila as the Linux distribution used for RIDESO servers (T1). Windows NT is also recalled as the host platform for Microsoft Proxy Server in some local nodes. The archive does not yet establish which Debian or Windows NT release was installed at each site or which services were hosted on each system beyond that specific Proxy Server association.

Peña Arcila identifica Debian GNU/Linux como la distribución Linux utilizada en los servidores de RIDESO (T1). También recuerda Windows NT como plataforma anfitriona de Microsoft Proxy Server en algunos nodos locales. Aún no se han determinado las versiones de Debian o Windows NT por sede ni la asignación de servicios a cada sistema, salvo la asociación indicada de Proxy Server.

### Introduction of Linux / Introducción de Linux

Peña Arcila remembers this period as the beginning of Linux adoption as an alternative to the Novell and Microsoft Windows environments in use at the time. He recalls Windows NT and tentatively Windows 3.11; the exact Novell product, deployments and chronology are not established (T1). The preceding server inventory identifies Debian and Windows NT without asserting a wholesale migration or assigning Windows 3.11 to server roles. / Peña Arcila recuerda esta etapa como el inicio de la adopción de Linux como alternativa a los entornos Novell y Microsoft Windows utilizados en esa época. Recuerda Windows NT y, con incertidumbre, Windows 3.11; el producto Novell exacto, despliegues y cronología no están establecidos (T1). El inventario anterior identifica Debian y Windows NT sin afirmar una migración completa ni atribuir a Windows 3.11 funciones de servidor.

## Network monitoring / Monitoreo de red

Peña Arcila recalls MRTG (Multi Router Traffic Grapher) as the monitoring tool (T1; name interpreted from “MRGT”). The [MRTG project documentation](https://oss.oetiker.ch/mrtg/) describes network-interface traffic monitoring and graphical reporting using SNMP-capable devices (M7). This describes product capability, not evidence of the actual RIDESO polling protocol or configuration. Historical versions, monitored interfaces, deployment sites, polling intervals and configuration files remain unknown.

Peña Arcila recuerda MRTG (Multi Router Traffic Grapher) como herramienta de monitoreo (T1; nombre interpretado de «MRGT»). La documentación del proyecto MRTG describe el monitoreo del tráfico de interfaces y la generación de gráficos mediante dispositivos compatibles con SNMP (M7). Estas son capacidades del producto, no pruebas del protocolo de consulta ni de la configuración real de RIDESO. Se desconocen las versiones históricas, interfaces monitoreadas, sedes, intervalos de consulta y archivos de configuración.

## Functional services view / Vista funcional de servicios

```mermaid
flowchart LR
    W["RIDESO — private WAN / WAN privada"]
    W -.-> A["Web / Servidores web<br/>Apache · Microsoft IIS"]
    W -.-> B["Email / Correo<br/>Sendmail · Microsoft Exchange"]
    W -.-> C["FTP — some nodes / algunos nodos"]
    W -.-> D["Internet access / Proxy + NAT"]
    W -.-> E["VoIP / PBX integration"]
    W -.-> F["MRTG — traffic monitoring / monitoreo de tráfico"]
    W -.-> G["DNS — BIND"]
```

This diagram is a catalog of reported functions. It is not a site-specific topology, deployment map or exact connectivity path. / El diagrama es un catálogo de funciones relatadas. No es una topología por sede, mapa de despliegue ni ruta de conectividad exacta.

## Evidence distinction / Distinción de evidencias

The 2010 publication (S1) reports institutional variation and describes further proposed projects and integration services. Proposed services, including broader voice, video, and information integration goals, must not be mistaken for verified deployment. Although BIND is now identified at project level (T1), its site-specific deployment, as well as library systems and video-conferencing implementation, should be separately confirmed for particular periods or institutions. / La publicación de 2010 (S1) describe diferencias institucionales y proyectos posteriores de integración. Las propuestas, incluidos objetivos más amplios de voz, video e integración de información, no deben confundirse con despliegues verificados. Aunque BIND ya está identificado a nivel del proyecto (T1), su despliegue por sede, así como la implantación de sistemas bibliotecarios y videoconferencias, deben confirmarse por separado para cada período o institución.

## Service inventory template / Plantilla de inventario por servicio

| Field / Campo | Data to recover / Datos a recuperar |
| --- | --- |
| Service and node / Servicio y nodo | Institution or central facility, role, date / Institución o centro, función y fecha |
| Host platform / Plataforma anfitriona | Hardware, operating system, software version / Hardware, sistema operativo, versión de software |
| Access and architecture / Acceso y arquitectura | Internal or external access, domain names if publishable, dependencies / Acceso interno o externo, dominios si son publicables, dependencias |
| Operational evidence / Evidencia operativa | Dated document, configuration record, testimony / Documento fechado, registro de configuración, testimonio |
| Publication permission / Permiso de publicación | Sanitization and rights confirmed / Depuración y derechos confirmados |

No original server configurations, passwords or specific hostnames are asserted or disclosed. / No se afirman ni se publican configuraciones originales de servidores, contraseñas ni nombres específicos de equipos.
