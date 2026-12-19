# Routing architecture / Arquitectura de enrutamiento

[Architecture / Arquitectura](README.md) · [Configuration inventory / Inventario de configuración](configuration-inventory.md) · [References / Referencias](../publications/references.md)

## Historical evidence / Evidencia histórica

José Bernardo Peña Arcila reports that RIDESO used RIP and static routing and conducted BGP tests (T1). These details are participant testimony; original configuration records are not yet available. The same testimony identifies Cisco IOS 12 and institution-specific private address groups from 10.0.0.0; exact releases and subnet masks remain unknown. / José Bernardo Peña Arcila relata que RIDESO utilizó RIP y enrutamiento estático y realizó pruebas con BGP (T1). Estos detalles proceden del testimonio del participante; aún no se dispone de archivos de configuración originales. El mismo testimonio identifica Cisco IOS 12 y grupos privados por institución procedentes de 10.0.0.0; siguen pendientes versiones exactas y máscaras.

| Technology / Tecnología | Reported status / Estado relatado | General technical role / Función técnica general |
| --- | --- | --- |
| RIP | Used / Utilizado | Exchange of routing information within a routed network / Intercambio de información de rutas dentro de una red enrutada |
| Static routing / Enrutamiento estático | Used / Utilizado | Manually configured paths / Rutas definidas manualmente |
| BGP | Tested; production use not established / Probado; uso operativo no establecido | Inter-autonomous-system routing, or testing of BGP mechanisms / Enrutamiento entre sistemas autónomos o pruebas de los mecanismos de BGP |

Technical references R1–R4 describe the protocols and general configuration concepts. They do not identify the exact historical configuration or RIP/BGP version. / Las referencias R1–R4 describen los protocolos y conceptos generales de configuración, no identifican configuraciones históricas ni versiones exactas.

See also [IP addressing](ip-addressing.md). / Ver también [direccionamiento IP](ip-addressing.md).

## Functional classification / Clasificación funcional

```mermaid
flowchart TB
    W["RIDESO WAN — routing / Enrutamiento"]
    W --> D["RIP — used / utilizado"]
    W --> S["Static routes / Rutas estáticas — usadas"]
    W -.-> T["BGP — tested / pruebas"]
```

The diagram classifies status only; it is not a topology, peer map or configuration. / El diagrama clasifica estados: no es una topología, mapa de vecinos ni configuración.

## Configuration evidence recovery / Recuperación de configuraciones

| Item / Elemento | Required historical record / Registro histórico requerido |
| --- | --- |
| Router and location / Router y ubicación | Model, site, exact IOS 12 release and date / Modelo, sede, versión exacta de IOS 12 y fecha |
| RIP | Version, announced networks, interfaces, route filters, timers / Versión, redes anunciadas, interfaces, filtros, temporizadores |
| Static routes / Rutas estáticas | Purpose, destination prefixes, next hop and distance / Propósito, prefijos de destino, siguiente salto y distancia |
| BGP tests / Pruebas BGP | Test environment, objective, BGP version, peer role, ASN, policy, dates, result and whether ever deployed / Entorno, objetivo, versión, función del vecino, ASN, políticas, fechas, resultados y eventual uso operativo |
| Integration / Integración | Redistribution, default route, failover and policy, if present / Redistribución, ruta por defecto, respaldo y políticas, si existían |

The placement of each routing method on Cisco 4500 or MC3810 devices and the relationship of the BGP tests to the Internet links are not yet established. No actual or executable router configuration is provided. / No está determinada la asignación de protocolos a cada Cisco 4500 o MC3810 ni la relación de las pruebas BGP con los enlaces a Internet. No se presenta una configuración real ni ejecutable.

Only publish permitted, sanitized historical values; preserve private configuration records separately. / Publicar únicamente valores históricos depurados y autorizados; conservar los registros privados por separado.
