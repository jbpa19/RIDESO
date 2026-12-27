# RIDESO — Arquitectura de red histórica y documentación técnica

[English](README.md)

**Venezuela | 1995–2017: período de coordinación y asesoría**

RIDESO fue una iniciativa venezolana de conectividad para la educación superior, identificada en fuentes históricas como *Red de Institutos de Educación Superior Oficiales*. Este archivo histórico independiente preserva su desarrollo, reconstruye su arquitectura WAN y documenta su evolución hacia la Red de Información Universitaria (RIU).

## Liderazgo histórico

José Bernardo Peña Arcila fue coordinador nacional de RIDESO (17 de septiembre de 1995–31 de diciembre de 2001). Según su cronología profesional conciliada, colaboró posteriormente como miembro fundador y asesor técnico de RIU de manera no periódica (2002–2017). El Dr. Dumar Ramírez colaboró en la construcción y desarrollo de RIDESO. Su relato histórico identifica a Roberto Saettone como coordinador nacional de RIU.

## Evolución de la conectividad

La red combinó tecnologías de telecomunicaciones para interconectar los institutos y colegios universitarios. Según el testimonio técnico de Peña Arcila, el acceso a Internet comenzó mediante VSAT junto al Dr. Dumar Ramírez y pasó posteriormente a un enlace de CANTV. Las fechas y los detalles específicos de los enlaces permanecen pendientes de documentar. Su testimonio identifica routers Cisco 4500 en los enlaces principales y concentradores multiservicio Cisco MC3810 en los nodos institucionales, con capacidad VoIP e interfaces FXS/FXO; la integración efectiva de centrales telefónicas se logró solamente en cuatro instituciones, con llamadas restringidas. Se utilizó RIP y enrutamiento estático, y se realizaron pruebas con BGP según su testimonio, sin establecer un despliegue operativo de BGP. Su testimonio identifica Cisco IOS 12, grupos privados provenientes de 10.0.0.0 por institución y direcciones públicas únicamente en FUNDANDINA Caracas, FUNDANDINA San Cristóbal y el IUT de La Victoria. El modelo de acceso a Internet incorporaba Squid y, en algunos nodos locales, Microsoft Proxy Server sobre Windows NT, con NAT en los nodos centrales. El testimonio también identifica Apache HTTP Server y Microsoft IIS para servicios web, Sendmail y Microsoft Exchange para correo electrónico, y FTP en algunos nodos. La distribución Linux utilizada en los servidores fue Debian GNU/Linux, según el testimonio. Se utilizó BIND como software DNS según el testimonio. Se recuerda MRTG para el monitoreo del tráfico de red (interpretación de la grafía «MRGT»). Las asignaciones y configuraciones exactas aún deben recuperarse.

La ponencia del autor presentada en el Congreso de Investigación en Educación de la UPEL, Caracas (2008), identifica 28 instituciones en el alcance de la propuesta y 25 entradas institucionales en el presupuesto de 2001. El listado recuperado y sus sedes se distinguen de los enlaces operativos verificados.

## Archivo histórico y técnico

| Sección | Contenido |
| --- | --- |
| [Aportes y resultados](history/contributions-and-results.md) | Logros relatados, estimación de laboratorios y límites de las evidencias |
| [Cronología](history/historical-timeline.md) | Hitos fechados y preguntas pendientes |
| [Liderazgo](leadership/founders.md) | Fundadores y colaboradores |
| [Arquitectura WAN](network-architecture/README.md) | Base documental y diagrama conceptual |
| [Integración de voz y centrales telefónicas](network-architecture/voice-integration.md) | Equipos Cisco y modelo funcional de telefonía |
| [Arquitectura de enrutamiento](network-architecture/routing.md) | RIP, IGRP, rutas estáticas relatadas y pruebas con BGP |
| [Direccionamiento IPv4](network-architecture/ip-addressing.md) | Grupos privados institucionales, nodos centrales con IP pública, proxy local y NAT central |
| [Servicios de red](network-architecture/network-services.md) | Catálogo de web, correo, FTP, DNS (BIND), proxy, NAT, VoIP y monitoreo MRTG |
| [Inventario institucional](network-architecture/institutional-inventory.md) | 28 instituciones históricas y sus sedes, con contexto del presupuesto de 2001 y diagnóstico de 2003 |
| [Evidencia de configuraciones recuperadas](network-architecture/recovered-configurations.md) | Cuatro archivos Cisco IOS 12.1: Frame Relay, LMI ANSI, subinterfaces multipunto, RIP e IGRP; hallazgos depurados |
| [Inventario de configuración](network-architecture/configuration-inventory.md) | Plantilla para recuperar las configuraciones históricas reales |
| [Publicaciones y referencias](publications/references.md) | Fuentes académicas, registros profesionales y testimonios |

## Estado del proyecto

Reconstrucción documental en curso, no una red operativa. El período señalado corresponde a las responsabilidades de coordinación y asesoría, no a una afirmación de operación ininterrumpida. Se diferencian observaciones históricas, propuestas y testimonios; la topología exacta y las configuraciones de equipos por sede están pendientes de recuperación. No se publicarán credenciales ni configuraciones sensibles. Se respetarán los derechos de los documentos históricos.
