# Research: Comparative Evaluation of IoT and LoRaWAN Platforms

[Español](README.md) · [English](README.en.md)

*Exploración y Evaluación de Plataformas IoT para el Monitoreo y Gestión de Datos en Tiempo Real*

Nicolás Nahuel Fontana · Telecommunications Laboratory, UTN Facultad Regional Paraná. Supervised by Ing. Roberto Daniel Giannini Álvarez.

Who operates the network when a monitoring pilot grows? Taking the laboratory’s nine-node network as its starting point, the report compares the responsibilities of the provider and the local team. This desk study examines architectures, interfaces and operating conditions. Its conclusions describe those characteristics without comparative performance tests.

### From measurement to application

**Perception:** a sensor converts a physical quantity into a reading. **Network:** one or more gateways receive the LoRa transmission and forward the frame to the LoRaWAN network server (LNS). **Processing:** an MQTT subscription or HTTPS webhook delivers application events for decoding and storage. **Application:** a dashboard, alert or report turns the time series into information for an operator.

### The Things Stack

In The Things Stack, the **Gateway Server** maintains gateway connections and schedules downlinks. The **Network Server** removes duplicate receptions, processes MAC commands and manages adaptive data rate (ADR). The **Application Server** handles application payloads and delivers them to integrations. During over-the-air activation (OTAA), the **Join Server** authenticates the join and derives session keys. The **Identity Server** manages user, device and application registries and access rights.

The Things Network (TTN) is the community network used by the laboratory. The Things Industries (TTI) offers The Things Stack as a managed cloud service and as a self-hosted Enterprise edition. The report describes self-hosting on AWS, Kubernetes or Docker. In those deployments the team controls data placement and handles upgrades, backups and recovery.

### Platform comparison

| Alternative | Operations and security | Scaling, integration and costs |
|---|---|---|
| The Things Stack (TTI) | Cloud delegates LNS operations to TTI. Enterprise supports self-hosting. The Join Server handles activation and the Identity Server controls access. | MQTT and webhooks allow applications to be replaced. Cloud costs depend on the plan and support. Scaling Enterprise also requires infrastructure and staff. |
| ChirpStack | Self-hosted, open-source LNS. The operator configures credentials, permissions and MQTT broker security and maintains databases and backups. | MQTT and the gRPC API support custom integrations. Growth requires sizing the broker, servers and storage. Open source reduces licensing costs but takes staff time to operate. |
| AWS IoT Core for LoRaWAN | AWS operates the LNS. The customer registers devices and manages gateway certificates and IAM permissions. | Destinations connect telemetry to AWS IoT rules, reducing LNS maintenance. As traffic grows, account for quotas, messaging and charges for downstream services. |
| LNS integrated with Azure IoT Hub | The operator or a provider manages the LNS and LoRaWAN keys. Microsoft operates IoT Hub. The integrator configures cloud identities and access. | IoT Hub routes data to other Azure services. Size the LNS and messaging capacity separately. Budget for both layers and maintenance of the integration. |

Commercial examples and plans in the report date from 2025. The table compares cost drivers and responsibilities. The source notes explain the Azure terminology and the context for Senet.

### Other operators and platforms

| Alternative in the report | What to check before selection |
|---|---|
| Actility ThingPark | Private or carrier-operated networks. Check multisite support and contractual scope. |
| Senet (Netmore) | Operator network services. Check coverage at the actual sites and expansion options. |
| Helium | Coverage comes from distributed hotspots. Assess availability along the asset’s route. |
| LORIOT | Public, private or hybrid network management. Review tenant isolation, hosting and support. |

### Applications studied

In smart cities, bay occupancy guides parking. In Industry 4.0, machine telemetry informs inspections. In agriculture, soil moisture informs irrigation. In logistics, position updates support asset tracking. Cold-chain monitoring depends on temperature history and excursions. In smart buildings, occupancy and air quality inform ventilation decisions.

### Selection criteria

Start with the messages per device and expected growth. Identify who must hold the keys and where data may reside. Compare infrastructure, support and staffing costs against the budget. Finally, check that the interfaces deliver data to existing tools and that the team can operate the chosen solution.

[Bibliography and update notes](references.md)
