# Fuentes y notas de actualización / Sources and update notes

**Fuente principal / Primary source.** Nicolás Nahuel Fontana, *Exploración y Evaluación de Plataformas IoT para el Monitoreo y Gestión de Datos en Tiempo Real*. Laboratorio de Telecomunicaciones, Ingeniería Electrónica, UTN Facultad Regional Paraná. Dirección del Ing. Roberto Daniel Giannini Álvarez.

| Páginas del informe / Report pages | Tema / Topic |
|---|---|
| 5–12 | Objetivo, límites del estudio, capas y protocolos / Objective, scope, layers and protocols |
| 13–36 | Servicios de The Things Stack, despliegue e integraciones / Stack services, deployment and integrations |
| 37–55 | Comparación de proveedores / Provider comparison |
| 56–65 | Casos de uso, tendencias y límites de aplicación / Use cases, trends and applicability |
| 66 y siguientes / onward | Bibliografía original / Original bibliography |

## Notas editoriales / Editorial notes

- **Azure.** El informe denomina «Azure LoRaWAN Server» al conjunto. En esta síntesis, el LNS termina la red LoRaWAN e IoT Hub recibe los eventos de aplicación. El starter kit de referencia se archivó el 22 de diciembre de 2025 y se describía como ejemplo sin soporte de producto. / The report groups these functions under “Azure LoRaWAN Server.” This study identifies the LNS and the downstream IoT Hub separately. The reference starter kit was archived on 22 December 2025 and described itself as an unsupported sample. [Starter kit](https://github.com/Azure/iotedge-lorawan-starterkit) · [IoT Hub](https://learn.microsoft.com/en-us/azure/iot-hub/)
- **AWS.** Integrar un LNS externo con AWS IoT Core y contratar el LNS administrado de AWS son dos arquitecturas distintas. La fila comparativa corresponde a la segunda. / Routing an external LNS into AWS IoT Core and using the managed AWS LNS are distinct architectures. The comparison covers the latter. [AWS IoT Wireless](https://docs.aws.amazon.com/iot-wireless/latest/developerguide/what-is-iot-lorawan.html)
- **TTN / TTI.** La experiencia del laboratorio corresponde a la red comunitaria. Las ediciones comerciales se estudian como opciones de despliegue. / The laboratory used the community network. Commercial editions appear as deployment options. [Componentes / Components](https://www.thethingsindustries.com/docs/concepts/architecture/) · [Despliegues / Deployments](https://www.thethingsindustries.com/docs/enterprise/)
- **Actility.** Netmore anunció la adquisición de Actility el 26 de enero de 2026, después del período comercial del informe. / Netmore announced its acquisition of Actility on 26 January 2026, after the commercial period covered in the report. [Comunicado / Announcement](https://netmoregroup.com/news/netmore-acquires-actility-to-lead-global-massive-iot-transformation/)
- **Senet.** Se conserva el nombre del informe con la atribución a Netmore tras su adquisición. / Senet retains its report name with its subsequent ownership identified. [Netmore](https://netmoregroup.com/news/netmore-group-expands-into-north-america-with-the-acquisition-of-lorawan-network-operator-senet-inc/)
- **Costos / Costs.** Las tablas del informe incluyen condiciones comerciales de noviembre de 2025. Se conservaron los factores de costo y se omitieron importes, cuotas gratuitas y garantías sujetas al contrato. / The report includes November 2025 commercial terms. The synthesis retains cost drivers and omits historical prices, free allowances and contract-specific guarantees. [AWS pricing](https://aws.amazon.com/iot-core/pricing/) · [Azure pricing](https://azure.microsoft.com/en-us/pricing/details/iot-hub/)

## Bibliografía seleccionada / Selected bibliography

- Greengard, S. (2015). *The Internet of Things*. MIT Press.
- Jacques, E. et al. (2024). *Heliyon*, 10(8), e27850. [DOI](https://doi.org/10.1016/j.heliyon.2024.e27850)
- ChirpStack. Arquitectura de despliegue e interfaces de integración / Deployment architecture and integration interfaces. [Architecture](https://www.chirpstack.io/docs/architecture.html) · [gRPC API](https://www.chirpstack.io/docs/chirpstack/api/grpc.html)
- Plataformas adicionales citadas en el informe / Additional platforms cited in the report. [Actility](https://www.actility.com/) · [Helium](https://www.helium.com/) · [LORIOT](https://loriot.io/)
