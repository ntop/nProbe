---
title: "Versions Comparison Table"
description: "The comparison table below shows feature and capacity of nProbe by version. nProbe is extensible and includes several plugins which are also unlocked..."
outline: [2, 3]
---
# Versions Comparison Table {#versions-comparison-table}

The comparison table below shows feature and capacity of nProbe by version.
nProbe is extensible and includes several plugins which are also unlocked based on the license version.
For instance nProbe Enterprise S includes HTTP, DNS and a few more. Please refer to the comparison table
below to check the compatibility, or check the nProbe Plugins section to learn more about all plugins and
what they provide.

**Features by Model**

| Feature | Pro | Enterprise S | Enterprise M | Enterprise L | Enterprise XL |
|---|---|---|---|---|---|
| nDPI Traffic Inspection | ✓ | ✓ | ✓ | ✓ | ✓ |
| Flow Collection | ✓ | ✓ | ✓ | ✓ | ✓ |
| PF_RING Acceleration | ✓ | ✓ | ✓ | ✓ | ✓ |
| HTTP Plugin |  | ✓ | ✓ | ✓ | ✓ |
| DNS Plugin |  | ✓ | ✓ | ✓ | ✓ |
| DHCP Plugin |  |  | ✓ | ✓ | ✓ |
| Diameter Plugin |  |  | ✓ | ✓ | ✓ |
| Elastic/JSON/Kafka Plugin |  |  | ✓ | ✓ | ✓ |
| FTP Plugin |  |  | ✓ | ✓ | ✓ |
| IMAP/SMTP/POP Plugin |  |  | ✓ | ✓ | ✓ |
| NetFlow-Lite Plugin |  | ✓ | ✓ | ✓ | ✓ |
| SIP/RTP Plugin |  |  | ✓ | ✓ | ✓ |
| GTP V0/V1/V2 Plugins |  |  |  | ✓ | ✓ |
| Modbus/Profinet/S7 Plugin |  |  | ✓ | ✓ | ✓ |
| Radius Plugin |  |  | ✓ | ✓ | ✓ |
| SSDP Plugin |  | ✓ | ✓ | ✓ | ✓ |
| Elastic/Kafka Plugin |  | ✓ | ✓ | ✓ | ✓ |
| IPv4 Packet Deduplication | ✓ | ✓ | ✓ | ✓ | ✓ |
| Flow Collection Deduplication |  |  | ✓ | ✓ | ✓ |
| Agent Mode |  |  | ✓ | ✓ | ✓ |
| Native nTap Support |  |  | ✓ | ✓ | ✓ |
| Max Number of Monitored Hosts | Unlimited* | Unlimited* | Unlimited* | Unlimited* | Unlimited* |
| Max Number of Instances per Host (simultaneously, same machine) | 1 | 2 | 2 | 4 | 8 |
| Max Flow Collection Devices†† | 4 | 8 | 16 | 128 | 512 |
| Max number of ZMQ exporters (–zmq) | 4 | 8 | 16 | 32 | 64 |
| BGP/BMP Support |  |  | ✓ | ✓ | ✓ |

\* limited by available CPU/memory

††This is the number of flow devices (e.g. a NetFlow router or sFlow switch) from which a single nProbe instance can collect flows from. Multiple nProbe instances can run simultaneously on the same host with a single license, up to the maximum number of instances shown in the table.

†Enterprise XL is the same as Enterprise L, with 64 ZMQ exporters and up to 512 flow collection devices. Customised maximums are available on request.

Found a problem or want to request a feature? [Report an issue on GitHub](https://github.com/ntop/nProbe/issues).
