# Historical WAN architecture / Arquitectura WAN histórica

## Documented baseline / Base documental

| Element / Elemento | Status / Estado |
| --- | --- |
| National educational WAN / WAN educativa nacional | Project scope reported for 25 institutions in the coordinator's CV (S3). / Alcance del proyecto registrado en su CV (S3). |
| Central RIU node / Nodo central de RIU | IUT de La Victoria, 2000–2001 (S1, PDF p. 5). |
| Institutional connectivity / Conectividad institucional | Historical survey describes uneven Internet and local network availability across institutions (S1, PDF pp. 4–7). / El diagnóstico histórico muestra disponibilidad desigual. |
| Proposed services / Servicios propuestos | Voice, video, data and institutional information integration (S1, PDF pp. 9, 15). / Voz, video, datos e integración de información institucional: objetivos de la propuesta, no prueba de despliegue. |

See [sources](../publications/references.md). / Ver [fuentes](../publications/references.md).

## Conceptual reconstruction / Reconstrucción conceptual

The following diagram groups documented components and the intended scope. Dotted lines are conceptual relationships, not confirmed physical circuits, routing paths or a star topology.

El siguiente diagrama agrupa componentes y alcance previsto. Las líneas punteadas representan relaciones conceptuales, no enlaces físicos, rutas verificadas ni una topología en estrella.

```mermaid
flowchart LR
    subgraph PROJECT["RIDESO / RIU — historical scope"]
        W["WAN initiative / Iniciativa WAN"]
        L["IUT La Victoria<br/>RIU central node / Nodo central<br/>2000–2001"]
        I["25 institutions<br/>Planning scope / Alcance planificado"]
        W -.-> L
        W -.-> I
    end
    S["Institutional information and connectivity<br/>Información y conectividad institucional"]
    W -.-> S
```

## Technical recovery / Recuperación técnica

Use the [configuration inventory](configuration-inventory.md) to record dated evidence for actual links, equipment and services. The final architecture should show separate views for each historical period, rather than combine different deployments into one inferred topology.

Utilizar el [inventario de configuración](configuration-inventory.md) para registrar evidencias fechadas sobre enlaces, equipos y servicios. La arquitectura final distinguirá períodos históricos sin mezclar despliegues diferentes.
