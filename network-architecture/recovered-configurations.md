# Recovered router configuration evidence / Evidencia de configuraciones de routers recuperadas

[Architecture / Arquitectura](README.md) · [Routing / Enrutamiento](routing.md) · [Configuration inventory / Inventario](configuration-inventory.md) · [References / Referencias](../publications/references.md)

Four configuration text files supplied by José Bernardo Peña Arcila on December 23, 2026 (S5) provide direct configuration evidence. The source files are preserved separately and are not published here. Their filenames suggest Maracay and Mérida; filenames alone do not independently establish the exact device, production status, location or configuration date. / Cuatro archivos de texto de configuración aportados por José Bernardo Peña Arcila el 23 de diciembre de 2026 (S5) proporcionan evidencia directa de configuración. Los originales se conservan por separado y no se publican aquí. Sus nombres sugieren Maracay y Mérida; por sí solos no acreditan dispositivo exacto, estado operativo, ubicación ni fecha de configuración.

## Findings by file / Hallazgos por archivo

Line numbers refer to the original supplied text, including terminal pagination characters. / Los números de línea corresponden al texto original, incluidos los caracteres de paginación de terminal.

| File / Archivo | IOS version declaration / Versión IOS declarada | Frame Relay evidence / Evidencia Frame Relay | Routing declaration / Declaración de enrutamiento |
| --- | --- | --- | --- |
| Maracay2008.TXT | 12.1 (line / línea 7) | Serial0 (67–68), Serial1 (73–74): Frame Relay encapsulation and ANSI LMI. Serial1.1 multipoint (76) with two interface-DLCI statements (78–79). / Encapsulamiento y LMI ANSI; subinterfaz multipunto y dos declaraciones DLCI. | RIP (94) |
| Merida2008.TXT | 12.1 (7) | Serial1 (65–66): Frame Relay encapsulation and ANSI LMI. Serial1.1 multipoint (68) with two interface-DLCI statements (71–72). / Encapsulamiento y LMI ANSI; subinterfaz multipunto y dos declaraciones DLCI. | RIP (80) |
| maracay10.txt | 12.1 (1) | No explicit Frame Relay command in supplied text. / No contiene comando explícito Frame Relay. | IGRP (26) |
| merida12.txt | 12.1 (1) | No explicit Frame Relay command in supplied text. / No contiene comando explícito Frame Relay. | IGRP (24) |

## Selected non-sensitive commands / Comandos seleccionados sin datos sensibles

The following are individual command strings found in the files, not a complete configuration. / Los siguientes son comandos individuales localizados en los archivos, no una configuración completa.

```text
version 12.1
encapsulation frame-relay
frame-relay lmi-type ansi
interface Serial1.1 multipoint
```

Each of the two Frame Relay files contains two `frame-relay interface-dlci` statements in its multipoint subinterface. The numeric values are omitted. The Maracay2008 Serial1 encapsulation line contains a `--More--` terminal pagination artifact. / Cada archivo Frame Relay contiene dos declaraciones `frame-relay interface-dlci` en su subinterfaz multipunto. Se omiten los valores numéricos. La línea de encapsulamiento de Serial1 en Maracay2008 contiene un artefacto de paginación de terminal `--More--`.

## What the evidence does and does not establish / Alcance y límites de la evidencia

- The four files declare Cisco IOS 12.1; two explicitly configure Frame Relay, ANSI LMI, multipoint serial subinterfaces and RIP. Two others declare IGRP. / Los cuatro archivos declaran Cisco IOS 12.1; dos configuran explícitamente Frame Relay, LMI ANSI, subinterfaces seriales multipunto y RIP. Los otros dos declaran IGRP.
- Lack of a Frame Relay command in a supplied excerpt does not identify the actual encapsulation or rule out a different configuration outside the excerpt. / La ausencia del comando Frame Relay en un fragmento no identifica la encapsulación real ni descarta otra configuración fuera del fragmento.
- These are recorded configuration settings, not measurements of operational PVC availability or link capacity; they do not prove dates, topology, bandwidth, actual traffic or that the named protocols operated simultaneously. / Son configuraciones registradas, no mediciones de disponibilidad de PVC ni capacidad del enlace; no prueban fecha, topología, ancho de banda, tráfico real ni operación simultánea de protocolos.
- No actual IP addresses, DLCI numbers, credentials, complete configurations or other sensitive values are reproduced. / No se reproducen direcciones IP reales, números DLCI, credenciales, configuraciones completas ni otros valores sensibles.
