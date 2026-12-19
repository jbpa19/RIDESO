# Voice integration and equipment / Integración de voz y equipamiento

[Architecture / Arquitectura](README.md) · [Inventory / Inventario](configuration-inventory.md) · [Sources / Fuentes](../publications/references.md)

## Historical account / Testimonio histórico

José Bernardo Peña Arcila recalls that RIDESO's principal links used Cisco 4500 routers and institutional nodes used Cisco MC3810 equipment with FXS and FXO ports for VoIP and integration with institutional PBXs (T1).

José Bernardo Peña Arcila recuerda que los enlaces principales de RIDESO utilizaban routers Cisco 4500 y los nodos institucionales equipos Cisco MC3810 con puertos FXS y FXO para VoIP e integración con centrales telefónicas institucionales (T1).

## Functional model / Modelo funcional

The diagram represents equipment roles, not verified physical paths, site assignments or exact wiring. / El diagrama representa funciones de equipos, no trayectos físicos, asignaciones por sede ni cableado verificado.

```mermaid
flowchart TB
    W["Principal WAN links / Enlaces principales<br/>Cisco 4500"]
    M["Institutional node / Nodo institucional<br/>Cisco MC3810"]
    P["Existing institutional PBX / Central telefónica institucional"]
    D["Institutional data network / Red de datos institucional"]
    W -.->|"WAN • logical relationship"| M
    M ---|"Compatible FXS / FXO analog interfaces"| P
    M -.->|"Data / Datos"| D
```

## Interface roles / Funciones de las interfaces

- **FXS:** supplies the analog subscriber-line interface to a compatible FXO endpoint. / Proporciona interfaz de línea analógica a un extremo FXO compatible.
- **FXO:** connects to a compatible FXS telephone line or PBX analog station interface. / Se conecta a una línea telefónica FXS o interfaz de extensión analógica compatible de una PBX.
- **VoIP:** carries packetized voice over the IP network. / Transporta voz digitalizada mediante la red IP.

Exact PBX wiring is unknown. An FXO port on the voice gateway can connect to an FXS station port on a compatible PBX; a gateway FXS port can connect to a compatible PBX FXO trunk. These are possible interface pairings only, not assertions of RIDESO's wiring. / Se desconoce el cableado exacto. Un puerto FXO del gateway puede conectarse a una extensión FXS de una PBX compatible; un puerto FXS del gateway puede conectarse a una troncal FXO compatible de la PBX. Son ejemplos funcionales, no afirmaciones sobre el cableado de RIDESO.

## Manufacturer documentation / Documentación del fabricante

Cisco introduced the historic Cisco 4500 modular WAN router in 1994 (M1). The MC3810 platform's multiservice and analog voice capabilities are documented by Cisco (M2, M3). These sources support feasibility; the actual deployment is attributed to T1. / Cisco presentó el router WAN modular histórico Cisco 4500 en 1994 (M1). Las capacidades multiservicio y de voz analógica del MC3810 están documentadas por Cisco (M2, M3). Estas fuentes respaldan la viabilidad técnica; el despliegue real se atribuye a T1.

The recalled software family is Cisco IOS 12 (T1); the precise MC3810 release and voice feature set remain unverified. / La familia de software recordada es Cisco IOS 12 (T1); quedan sin verificar la versión específica del MC3810 y el conjunto de funciones de voz.

## Configuration details to recover / Datos de configuración pendientes

- Sites, model variants, interface modules and circuit capacities. / Sedes, variantes, módulos y capacidades.
- PBX manufacturer, analog port assignments, signaling and dialing plan. / Fabricante de PBX, asignación de puertos analógicos, señalización y plan de numeración.
- Exact IOS 12 release, voice codecs, DSPs, routing and QoS parameters. / Versión exacta de IOS 12, códecs, DSP, enrutamiento y parámetros QoS.
- Original configuration records and permission to publish sanitized excerpts. / Registros originales y autorización para publicar extractos depurados.

No deployable configuration is asserted here. / No se presenta una configuración ejecutable.
