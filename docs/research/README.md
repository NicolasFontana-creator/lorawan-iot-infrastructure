# Investigación: Evaluación Comparativa de Plataformas IoT y LoRaWAN

[Español](README.md) · [English](README.en.md)

*Exploración y Evaluación de Plataformas IoT para el Monitoreo y Gestión de Datos en Tiempo Real*

Nicolás Nahuel Fontana · Laboratorio de Telecomunicaciones, UTN Facultad Regional Paraná. Dirección del Ing. Roberto Daniel Giannini Álvarez.

¿Quién opera la red cuando un piloto de monitoreo crece? A partir de la red de nueve nodos del laboratorio, el informe compara las responsabilidades que asumen el proveedor y el equipo local. La evaluación es documental: examina arquitecturas, interfaces y condiciones de operación. Las conclusiones se refieren a esas características, sin ensayos comparativos de rendimiento.

### De la medición a la aplicación

**Percepción:** un sensor convierte una magnitud física en una lectura. **Red:** uno o más gateways reciben la transmisión LoRa y reenvían la trama al servidor de red LoRaWAN (LNS). **Procesamiento:** una integración MQTT entrega eventos por suscripción, o un webhook los entrega mediante HTTPS, para decodificarlos y almacenarlos. **Aplicación:** un tablero, una alerta o un reporte convierte la serie en información para el operador.

### The Things Stack

En The Things Stack, el **Gateway Server** mantiene la conexión con los gateways y programa transmisiones descendentes. El **Network Server** elimina duplicados, procesa comandos MAC y gestiona ADR (tasa de datos adaptativa). El **Application Server** maneja la carga útil y la entrega a las integraciones. En una activación OTAA, el **Join Server** autentica el alta y deriva claves de sesión. El **Identity Server** administra los registros de usuarios, dispositivos y aplicaciones y sus permisos.

The Things Network (TTN) es la red comunitaria utilizada en el laboratorio. The Things Industries (TTI) ofrece The Things Stack como servicio cloud gestionado y en edición Enterprise autogestionada. El informe describe despliegues propios en AWS, Kubernetes o Docker. En estos últimos, el equipo decide dónde residen los datos y se ocupa de actualizaciones, copias y recuperación.

### Comparación de plataformas

| Alternativa | Operación y seguridad | Escala, integración y costos |
|---|---|---|
| The Things Stack (TTI) | Cloud delega la operación del LNS. Enterprise permite alojarlo en infraestructura propia. El Join Server gestiona la activación y el Identity Server controla el acceso. | MQTT y webhooks facilitan cambiar de aplicación. En Cloud pesan el plan y el soporte. En Enterprise se suman infraestructura y personal para ampliar capacidad. |
| ChirpStack | LNS abierto autogestionado. El operador configura credenciales, permisos y seguridad del broker MQTT, y mantiene bases y copias. | MQTT y la API gRPC facilitan integraciones propias. El crecimiento exige dimensionar broker, servidores y almacenamiento. El software abierto reduce licencias, pero requiere horas de operación. |
| AWS IoT Core for LoRaWAN | AWS opera el LNS. El cliente registra equipos, gestiona certificados de gateway y permisos IAM. | Los destinos enlazan la telemetría con reglas de AWS IoT. Reduce el mantenimiento del LNS. Al crecer el tráfico deben revisarse cuotas, mensajería y cargos de los servicios de destino. |
| LNS integrado con Azure IoT Hub | El operador o un proveedor administra el LNS y las claves LoRaWAN. Microsoft opera IoT Hub. El integrador configura identidades y permisos del lado cloud. | IoT Hub enruta datos a otros servicios Azure. Se dimensionan por separado LNS y capacidad de mensajería. Se suman ambos costos y el mantenimiento de la integración. |

Los planes y ejemplos comerciales del informe corresponden a 2025. La tabla compara factores de costo y responsabilidades. Las notas bibliográficas explican la precisión sobre Azure y el contexto de Senet.

### Otros operadores y plataformas

| Alternativa del informe | Qué verificar antes de seleccionarla |
|---|---|
| Actility ThingPark | Operación privada o con operador. Revisar soporte multisede y alcance contractual. |
| Senet (Netmore) | Servicios de red del operador. Contrastar cobertura en los emplazamientos y opciones de ampliación. |
| Helium | Cobertura aportada por hotspots distribuidos. Evaluar disponibilidad en el recorrido concreto del activo. |
| LORIOT | Gestión de redes públicas, privadas o híbridas. Revisar aislamiento entre clientes, alojamiento y soporte. |

### Aplicaciones estudiadas

En ciudades inteligentes, la ocupación de plazas orienta el estacionamiento. En Industria 4.0, la telemetría de máquinas ayuda a planificar inspecciones. En agricultura, la humedad del suelo orienta el riego. En logística, los eventos de posición permiten seguir activos. En cadena de frío interesa el historial de temperatura y sus excursiones. En edificios, ocupación y calidad del aire sirven de entrada a decisiones de ventilación.

### Criterios de selección

Para elegir, partí de los mensajes por dispositivo y del crecimiento esperado. Identificá quién debe custodiar las claves y dónde pueden residir los datos. Compará el costo conjunto de infraestructura, soporte y operación con el presupuesto. Por último, comprobá que las interfaces entreguen los datos a las herramientas existentes y que el equipo pueda sostener la solución elegida.

[Bibliografía y notas de actualización](references.md)
