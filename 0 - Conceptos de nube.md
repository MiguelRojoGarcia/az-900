#### Conceptos de nube

> Este bloque vale un **25-30 %** del examen.

#### Qué es la computación en la nube

Es la **entrega de servicios informáticos por Internet**: servidores, almacenamiento, bases de datos, redes, software, inteligencia artificial...
En lugar de comprar y mantener tu propio hardware, **usas el de un proveedor** (como Microsoft) y **pagas por lo que consumes**.

#### Modelo de responsabilidad compartida

La seguridad y la gestión se **reparten** entre el proveedor y el cliente. El reparto depende del **tipo de servicio**.

| Responsabilidad | On-premises | IaaS | PaaS | SaaS |
|---|---|---|---|---|
| **Datos e información** | Cliente | Cliente | Cliente | Cliente |
| **Dispositivos** (móviles y PC) | Cliente | Cliente | Cliente | Cliente |
| **Cuentas e identidades** | Cliente | Cliente | Cliente | Cliente |
| **Identidad e infraestructura de directorio** | Cliente | Cliente | Compartida | Compartida |
| **Aplicaciones** | Cliente | Cliente | Compartida | Microsoft |
| **Controles de red** | Cliente | Cliente | Compartida | Microsoft |
| **Sistema operativo** | Cliente | Cliente | Microsoft | Microsoft |
| **Hosts físicos** | Cliente | Microsoft | Microsoft | Microsoft |
| **Red física** | Cliente | Microsoft | Microsoft | Microsoft |
| **Centro de datos físico** | Cliente | Microsoft | Microsoft | Microsoft |

- El **cliente siempre** es responsable de sus **datos, dispositivos, cuentas e identidades**.
- **Microsoft siempre** es responsable de la **parte física** en la nube.
- Cuanto más se avanza de **IaaS → PaaS → SaaS**, **menos** gestiona el cliente.

#### Modelos de nube

| Modelo | Qué es | Ventajas | Inconvenientes |
|---|---|---|---|
| **Pública** | Infraestructura de un proveedor, compartida entre muchos clientes (aislados entre sí) | Sin inversión inicial, escala rápida, pago por uso | Menos control |
| **Privada** | Infraestructura **dedicada a una sola organización**, en su centro de datos o alojada por un tercero | Máximo control y personalización | Más cara, la organización la gestiona |
| **Híbrida** | **Combina** pública y privada, conectadas entre sí | Flexibilidad: cada carga donde convenga | Más compleja de gestionar |

**Multinube** = usar **varios proveedores** de nube pública (ej. Azure y AWS). **Azure Arc** ayuda a gestionarlo (apartado 8.7).

#### Cuándo usar cada modelo

| Escenario | Modelo |
|---|---|
| Una startup que quiere lanzar una web sin comprar servidores | **Pública** |
| Un organismo que exige control total y datos aislados por normativa | **Privada** |
| Una empresa que mantiene datos sensibles en local y usa la nube para la web | **Híbrida** |
| Ampliar capacidad en la nube solo en los picos (*cloud bursting*) | **Híbrida** |

#### Modelo basado en consumo

Se paga **solo por lo que se usa**.

| | **CapEx** (gasto de capital) | **OpEx** (gasto operativo) |
|---|---|---|
| Qué es | **Inversión inicial** en infraestructura física | **Gasto continuo** por servicios usados |
| Ejemplo | Comprar servidores | Pagar una VM por horas |
| Típico de | On-premises | **La nube** |

Ventajas del modelo de consumo:

- **Sin costes iniciales**.
- No hay que **adivinar la capacidad** que se necesitará.
- Se pueden **añadir o quitar** recursos en cualquier momento.
- Se **deja de pagar** por lo que se deja de usar.

#### Modelos de precios en la nube

| Modelo | En qué consiste | Cuándo |
|---|---|---|
| **Pago por uso** (*pay-as-you-go*) | Sin compromiso | Cargas variables o nuevas |
| **Reservas** | Compromiso de **1 o 3 años** con descuento | Cargas estables |
| **Plan de ahorro** | Compromiso de **gasto por hora** durante 1 o 3 años | Uso estable pero cambiante |
| **Spot** | Capacidad sobrante muy barata que se puede **perder** | Tareas interrumpibles |

Más detalle en los apartados 3.1 y 9.1.

#### Serverless (sin servidor)

El proveedor **gestiona los servidores** por completo: los aprovisiona, escala y mantiene. El cliente solo aporta el **código o el flujo**.

- Los servidores **existen**, pero **no los gestionas**.
- **Escala automáticamente**, incluso **a cero**.
- Normalmente se paga **solo cuando se ejecuta**.
- Ejemplos: **Azure Functions** (código), **Logic Apps** (flujos visuales), **Container Apps**.

#### Ventajas de la nube

| Ventaja | Qué significa | Ejemplo en Azure |
|---|---|---|
| **Alta disponibilidad** | El servicio sigue funcionando **aunque haya fallos**; se garantiza con un **SLA** | Zonas de disponibilidad |
| **Escalabilidad** | **Ajustar los recursos** a la demanda | Scale Sets |
| **Fiabilidad** (*reliability*) | Capacidad de **recuperarse de fallos** y seguir operando | Desplegar en varias regiones |
| **Previsibilidad** (*predictability*) | Poder **anticipar rendimiento y coste** | Autoescalado, Pricing Calculator |
| **Seguridad** | Herramientas para **proteger** datos y recursos | Defender for Cloud, Entra ID |
| **Gobernanza** | **Cumplir normas** de la empresa y legales | Azure Policy, bloqueos |
| **Capacidad de administración** (*manageability*) | Facilidad para **gestionar** los recursos | Portal, CLI, plantillas |

##### Escalabilidad vertical y horizontal

- **Vertical** (*scale up / down*): **más o menos potencia** a una máquina (CPU, RAM).
- **Horizontal** (*scale out / in*): **más o menos instancias**.
- **Elasticidad**: escalar **automáticamente** según la demanda.

##### Administración «de la nube» y «en la nube»

- **Administración de la nube** (*management of the cloud*): **qué** se puede gestionar: autoescalado, despliegue con plantillas, supervisión, sustitución automática de recursos que fallan y alertas.
- **Administración en la nube** (*management in the cloud*): **cómo** se gestiona: **portal, línea de comandos, API o PowerShell**.

#### Tipos de servicio

| Tipo | Qué ofrece | Tú gestionas | Ejemplos |
|---|---|---|---|
| **IaaS** (infraestructura) | Máquinas, redes y almacenamiento | SO, aplicaciones y datos | **Azure VM**, discos, VNet |
| **PaaS** (plataforma) | Entorno listo para desplegar aplicaciones | Aplicaciones y datos | **App Service**, **Azure SQL Database** |
| **SaaS** (software) | Aplicación terminada | Datos, usuarios y configuración | **Microsoft 365**, Dynamics 365 |

- **IaaS** = **máximo control** y máxima responsabilidad.
- **PaaS** = te centras en **desarrollar**.
- **SaaS** = solo **usas** la aplicación.

##### Cuándo usar cada uno

| Tipo | Casos de uso |
|---|---|
| **IaaS** | **Lift-and-shift**, entornos de desarrollo y pruebas, software que necesita control del SO |
| **PaaS** | Desarrollo de aplicaciones y APIs, bases de datos gestionadas, analítica |
| **SaaS** | Correo, ofimática, CRM, mensajería |

#### Para el examen

- **Nube** = servicios informáticos por Internet, pagando por lo usado.
- El cliente **siempre** responde de sus **datos, dispositivos, cuentas e identidades**.
- **Híbrida** = pública + privada.
- **CapEx** = inversión inicial; **OpEx** = pago continuo (nube).
- **IaaS** → VM; **PaaS** → App Service; **SaaS** → Microsoft 365.
- **Vertical** = más potencia; **horizontal** = más instancias.
- **Serverless** = sin gestionar servidores, escala automática y pago por ejecución.
