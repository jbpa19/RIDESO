# IPv4 addressing / Direccionamiento IPv4

[Architecture / Arquitectura](README.md) · [Routing / Enrutamiento](routing.md) · [Inventory / Inventario](configuration-inventory.md) · [References / Referencias](../publications/references.md)

## Historical account / Testimonio histórico

Peña Arcila recalls that the Cisco routers used IOS 12 and each institution received a separate private IP address group drawn from 10.0.0.0. Public addresses were limited to FUNDANDINA's central nodes in Caracas and San Cristóbal, and the IUT de La Victoria node (T1).

Peña Arcila recuerda que los routers Cisco empleaban IOS 12 y cada institución recibía un grupo de direcciones privadas proveniente de 10.0.0.0. Las direcciones públicas se limitaban a los nodos centrales de FUNDANDINA Caracas y San Cristóbal y al nodo del IUT de La Victoria (T1).

RFC 1918 (R5) describes 10.0.0.0/8 as a private IPv4 address block. This denotes the reserved parent block; the exact historical subnet masks and allocated ranges of RIDESO remain unknown. / RFC 1918 (R5) define 10.0.0.0/8 como bloque IPv4 privado. Esto identifica el bloque reservado de referencia; no determina las máscaras ni los rangos históricos asignados en RIDESO.

## Functional addressing model / Modelo funcional de direccionamiento

```mermaid
flowchart TB
    subgraph PUBLIC["Reported central nodes with public addresses / Nodos centrales con IP pública"]
        C["FUNDANDINA Caracas"]
        S["FUNDANDINA San Cristóbal"]
        V["IUT de La Victoria"]
    end
    W["RIDESO — institutional WAN"]
    subgraph PRIVATE["Private institutional groups / Grupos privados institucionales"]
        A["Institution / Institución A"]
        B["Institution / Institución B"]
        N["Other IUT/CU / Otros IUT y CU"]
    end
    C -.-> W
    S -.-> W
    V -.-> W
    W -.-> A
    W -.-> B
    W -.-> N
```

The diagram groups addressing roles only. Dotted lines are conceptual, not confirmed circuits or routes. The nodes are not necessarily shown operating simultaneously; exact periods are pending. A and B are anonymous illustrative institution labels, not actual subnet assignments. / El diagrama agrupa funciones de direccionamiento. Las conexiones punteadas son conceptuales, no circuitos ni rutas verificadas. No presupone operación simultánea de todos los nodos; las fechas siguen pendientes. A y B son etiquetas ilustrativas anónimas, no asignaciones reales.

## Internet access architecture / Arquitectura de acceso a Internet

According to T1, local institutional nodes deployed proxy servers, while the central nodes used network address translation (NAT). This separates the local application intermediary from the central IP address translation role. T1 identifies Squid and, at some local nodes, Microsoft Proxy Server on Windows NT. The OS used for individual Squid installations, software versions, proxy configuration, NAT mode (static/dynamic/PAT), exact mappings and operational dates are not yet established.

Según T1, los nodos locales institucionales disponían de servidores proxy, mientras que los nodos centrales realizaban traducción de direcciones de red (NAT). Se distingue el intermediario de aplicaciones en el nodo local de la traducción de direcciones IP en el central. T1 identifica Squid y, en algunos nodos locales, Microsoft Proxy Server sobre Windows NT. No se han establecido el sistema operativo de cada instalación de Squid, las versiones de software, la configuración de proxy, la modalidad de NAT (estático/dinámico/PAT), las asignaciones exactas ni las fechas de operación.

```mermaid
flowchart LR
    U["Institutional clients / Clientes privados"]
    P["Local proxy / Proxy local<br/>Squid or Microsoft Proxy Server (Windows NT)"]
    W["RIDESO private WAN / WAN privada"]
    N["Central nodes — NAT / Nodos centrales"]
    I["Internet — VSAT, later CANTV / VSAT, luego CANTV"]
    U --> P --> W --> N --> I
```

Illustrative flow for requests using the local proxy; not a confirmed physical path or a claim that every protocol traversed the proxy. / Flujo ilustrativo para solicitudes que utilizan el proxy local; no es una ruta física confirmada ni implica que todos los protocolos pasaran por el proxy.

References R6 and R7 establish historical NAT and HTTP proxy concepts; M4–M6 document the proxy products. They do not establish the exact RIDESO configuration. / Las referencias R6 y R7 documentan los conceptos históricos de NAT y proxy HTTP; M4–M6 documentan los productos proxy. No demuestran la configuración concreta de RIDESO.

## Address plan inventory / Inventario del plan de direcciones

| Category / Categoría | Reported / Relatado | Pending / Pendiente |
| --- | --- | --- |
| Reserved private parent block / Bloque privado de referencia | 10.0.0.0/8 (RFC 1918) | Actual RIDESO allocated ranges and hierarchy / Rangos y jerarquía reales asignados por RIDESO |
| Institutional subnets / Subredes institucionales | Separate private groups for each institution (T1) / Grupos privados separados por institución (T1) | Per-institution network, mask and capacity / Red, máscara y capacidad por institución |
| Public nodes / Nodos públicos | Three central nodes named above (T1) / Los tres nodos centrales citados (T1) | Prefixes, assigned dates, provider, routing arrangements / Prefijos, fechas, proveedor, enrutamiento |
| Internet access / Acceso a Internet | VSAT and subsequently CANTV (T1) / VSAT y posteriormente CANTV (T1) | Exact Internet access circuits and dates / Circuitos exactos y fechas de acceso a Internet |
| Internet egress / Salida a Internet | Local Squid or Microsoft Proxy Server on Windows NT; central NAT (T1) / Squid o Microsoft Proxy Server sobre Windows NT en nodos locales; NAT central (T1) | OS for Squid, software versions, authentication, caching, NAT mode and sanitized rules / SO de Squid, versiones de software, autenticación, caché, modalidad NAT y reglas depuradas |
| Router software / Software de routers | Cisco IOS 12 (T1) | Exact per-node version, feature set and date / Versión exacta por nodo, conjunto de funciones y fecha |

No public IPs, real institutional subnets, interface addresses or operating configurations are invented or published. / No se inventan ni publican IP públicas, subredes institucionales reales, direcciones de interfaz ni configuraciones operativas.
