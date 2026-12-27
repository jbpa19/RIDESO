# RIDESO — Historical Network Architecture & Technical Documentation

[Español](README.es.md)

**Venezuela | 1995–2017: documented leadership and advisory period**

RIDESO was a Venezuelan higher education networking initiative. Historical sources identify it as *Red de Institutos de Educación Superior Oficiales*. This independent historical archive preserves its development, reconstructs the WAN architecture and documents its evolution toward the Red de Información Universitaria (RIU).

## Historical leadership

José Bernardo Peña Arcila was National Coordinator of RIDESO (17 September 1995–31 December 2001). According to his reconciled professional chronology, he subsequently collaborated as a founding member and technical advisor of RIU on a non-periodic basis (2002–2017). Dr. Dumar Ramírez contributed to the construction and development of RIDESO. His historical account identifies Roberto Saettone as national coordinator of RIU.

## Connectivity evolution

The project combined telecommunications technologies to interconnect institutes and university colleges. According to Peña Arcila's technical account, Internet access initially used VSAT with Dr. Dumar Ramírez and later a CANTV connection. Dates and specific circuit details remain pending. His account identifies Cisco 4500 routers for the principal links and Cisco MC3810 multiservice concentrators at institutional nodes, with VoIP capability and FXS/FXO interfaces; actual integration with existing PBXs was achieved at only four institutions, with restricted calls. RIP and static routing were used; BGP was tested according to participant testimony, not established as production routing. The Cisco IOS 12 family is recalled, along with institution-specific private address groups from 10.0.0.0 and public IPv4 addresses only at FUNDANDINA Caracas, FUNDANDINA San Cristóbal and IUT de La Victoria. Local institutional proxies used Squid and, in some nodes, Microsoft Proxy Server on Windows NT. NAT at central nodes completed the reported Internet access model. Web services used Apache HTTP Server and Microsoft IIS, electronic mail used Sendmail and Microsoft Exchange, and FTP was provided at some nodes according to the participant's account. The Linux server distribution was Debian GNU/Linux, according to the participant's account. BIND was used for DNS according to the participant. MRTG is recalled for network traffic monitoring (the participant's spelling “MRGT” interpreted as MRTG). Exact allocations and configuration details are not yet recovered.

The author's Caracas 2008 UPEL conference paper identifies 28 institutions in its proposed scope, with 25 institutional budget entries in 2001. The recovered institutional list and campus names are documented separately from verified network deployments.

## Historical and technical archive

| Section | Contents |
| --- | --- |
| [Contributions and results](history/contributions-and-results.md) | Reported achievements, estimated laboratory reach and evidence limits |
| [History](history/historical-timeline.md) | Dated milestones and unresolved questions |
| [Leadership](leadership/founders.md) | Founders and contributors |
| [WAN architecture](network-architecture/README.md) | Documented baseline and conceptual diagram |
| [Voice and PBX integration](network-architecture/voice-integration.md) | Cisco equipment and functional telephony model |
| [Routing architecture](network-architecture/routing.md) | RIP, IGRP, recalled static routing and BGP testing |
| [IPv4 addressing](network-architecture/ip-addressing.md) | Private institutional addressing, public-IP central nodes, local proxy and central NAT |
| [Network services](network-architecture/network-services.md) | Web, email, FTP, DNS (BIND), proxy, NAT, VoIP and MRTG monitoring |
| [Institutional inventory](network-architecture/institutional-inventory.md) | 28 historical institutions and their named campuses, with 2001 budget and 2003 diagnostic context |
| [Recovered configuration evidence](network-architecture/recovered-configurations.md) | Four Cisco IOS 12.1 files: Frame Relay, ANSI LMI, multipoint subinterfaces, RIP and IGRP; sanitized findings |
| [Configuration inventory](network-architecture/configuration-inventory.md) | Template for recovering actual historical configurations |
| [Publications and references](publications/references.md) | Academic sources, professional records and participant testimony |

## Project status

Historical reconstruction in progress, not an operational network. The dates refer to the documented and recalled leadership period, not a claim of uninterrupted operations. Technical claims distinguish historical observations, proposals and testimony; exact topology and per-site equipment configurations remain subject to evidence. Sensitive configurations and credentials will not be published. Rights to historical materials must be respected.
