#### Arquitectura y servicios

Visión general de cómo se organiza Azure, de lo físico a lo lógico:

    FÍSICO (dónde se ejecutan las cosas)
    Geografía → Región → Zona de disponibilidad → Centro de datos

    LÓGICO (cómo organizamos y gobernamos lo que creamos)
    Tenant (Entra ID) → Grupo de administración → Suscripción → Grupo de recursos → Recurso


---

### Regiones

Ubicación geográfica específica para alojar recursos. Cada región es un conjunto de centros de datos conectados por una red de baja latencia. Esto nos permite disponer de las siguientes ventajas:

    - Alta disponibilidad
    - Baja latencia
    - Cumplimiento de regulaciones gubernamentales

¿Cómo elegir una región para nuestra aplicación?

    - Latencia para nuestros clientes (cuanto más cerca, mejor)
    - Cumplimiento de requisitos legales y gobernanza de datos
    - Servicios disponibles de Azure (no todos los servicios están en todas las regiones)
    - Precios: varían dependiendo de la región

Tipos de regiones:

    - Regiones emparejadas:

        Son regiones emparejadas entre sí dentro de una misma **geografía** (mismo límite geopolítico) para proporcionar resistencia en caso de catástrofe. Esto permite resiliencia, disponibilidad, continuidad de negocio y recuperación ante desastres.

        Están separadas físicamente (al menos ~480 km / 300 millas cuando es posible), por lo que son menos propensas a verse afectadas a la vez por una catástrofe natural.

        Ventajas del emparejamiento:

            - Las actualizaciones de la plataforma se despliegan **región por región, nunca en las dos a la vez**
            - En una caída grave, se **prioriza la recuperación** de una región de cada par
            - Algunos servicios replican datos en el par (ej. almacenamiento GRS)
            - Los datos siguen dentro de la misma geografía (residencia de datos)

        Ejemplos:

        West Europe (Países Bajos) <-> North Europe (Irlanda)
        France Central (París) <-> France South (Marsella)

        Notas:
            - **Algunas regiones nuevas no tienen par.**
            - La replicación de nuestros propios recursos (VMs, etc.) **la configuramos nosotros**, no es automática.

    - Regiones soberanas:

        Son instancias de Azure aisladas del resto, diseñadas específicamente para cumplir una serie de reglamentos y gobernanza de datos. No tienen por qué ser administradas por Microsoft y pueden estar restringidas a determinados tipos de clientes. Suelen usarse para garantizar la soberanía de los datos y la privacidad y satisfacer necesidades reglamentarias locales.

        Ejemplos:

        Azure Government -> EEUU (solo para agencias gubernamentales de EEUU y sus socios)
        Azure China -> Norte y Este de China (operada por un socio local, 21Vianet)

### Geografías

Una **geografía** es un área del mercado (ej. Europa, EEUU, Asia-Pacífico) que contiene una o más regiones y que respeta los límites de **residencia de datos y cumplimiento normativo**. Los datos de nuestros servicios se quedan dentro de su geografía salvo que nosotros configuremos lo contrario.

    Geografía (Europa) → Regiones (West Europe, North Europe, France Central...) → Zonas de disponibilidad


---

### Zonas de disponibilidad (AZ)

Son ubicaciones físicamente separadas dentro de una región; cada zona está formada por **uno o más centros de datos**, con su propia alimentación eléctrica, refrigeración y red. Las regiones con zonas tienen **un mínimo de 3**, y **no todas las regiones tienen zonas**. Entre zonas hay una red de latencia muy baja (por debajo de ~2 ms), lo que permite replicar datos de forma síncrona.

Esto permite la alta disponibilidad dentro de una región: si por alguna razón cae un centro de datos, el resto de zonas sigue funcionando.

Por ejemplo, si tenemos dentro de una región X las zonas X1, X2 y X3 conectadas entre sí, y cae la X2, la región seguirá operativa.

Tipos de servicios según su uso de las zonas:

| Tipo | Qué significa | Ejemplos |
|---|---|---|
| **Zonales** (zonal) | Nosotros **elegimos en qué zona** se despliega el recurso. Si queremos redundancia, debemos desplegar copias en varias zonas | VMs, discos administrados, IPs públicas |
| **Con redundancia de zona** (zone-redundant) | Azure **replica automáticamente** entre zonas. No tenemos que hacer nada | Almacenamiento ZRS, SQL Database (zone-redundant), Load Balancer Standard |
| **No regionales** (non-regional) | Servicios **globales** siempre disponibles, resistentes a la caída de una región entera | Microsoft Entra ID, Azure DNS, Traffic Manager, Front Door |

> **Regla:** rack → conjunto de disponibilidad. Datacenter → zona de disponibilidad. Región completa → par de regiones.
> (Ver los SLA según la configuración en `3.1- Computación - Azure VM.md`.)


---

### Puntos de presencia (POP) y red global de Microsoft

Son nodos distribuidos globalmente (también llamados *edge locations*) que ayudan a reducir la latencia y acelerar la entrega de contenido. En la mayoría de los casos hay muchos más puntos de presencia que zonas de disponibilidad o regiones.

- Están conectados a las regiones mediante la **red troncal global de Microsoft** (WAN privada), no por Internet público.
- Los usan servicios como **Azure Front Door/CDN** (cachear contenido cerca del usuario) y **ExpressRoute** (puntos de conexión).
- El tráfico entra a la red de Microsoft en el POP más cercano al usuario y viaja por la red troncal hasta la región.


---

### Recursos y grupos de recursos

Un **recurso** es cualquier elemento que creamos y gestionamos en Azure (la "instancia" de un servicio):

    - Una máquina virtual
    - Una Azure Function
    - Una zona de Azure DNS
    - Un App Service
    - Una cuenta de almacenamiento, una red virtual, una base de datos...

Luego los **grupos de recursos** son contenedores lógicos de recursos relacionados con una solución de Azure (el mismo **ciclo de vida**). Por ejemplo una API con su BBDD y un broker de mensajería. Los grupos de recursos almacenan metadatos acerca de los recursos.

Los grupos de recursos tienen asociada una región (donde se guardan sus metadatos).

Reglas de los grupos de recursos (caen en el examen):

    - Todo recurso **debe** estar en un grupo de recursos
    - Un recurso pertenece a **un solo** grupo de recursos (aunque se puede mover a otro)
    - Los grupos de recursos **no se pueden anidar**
    - **Borrar el grupo borra todos los recursos** que contiene
    - Un recurso puede estar en una región distinta a la de su grupo (el grupo solo guarda ahí sus metadatos)
    - Los recursos de un grupo pueden interactuar con recursos de otros grupos
    - Se puede aplicar **RBAC, políticas y bloqueos** a nivel de grupo y se heredan a sus recursos

#### Etiquetas (tags)

Pares nombre/valor de metadatos (ej. `entorno=PRO`, `departamento=Data`) que nos ayudan a clasificar recursos y a repartir costes (ej. filtrar la factura por etiqueta).

    - No son recursos
    - **No se heredan** del grupo de recursos por defecto (se puede forzar con Azure Policy)
    - Se pueden aplicar a recursos, grupos de recursos y suscripciones


---

### Tenant, cuentas y suscripciones

Tres conceptos que se suelen confundir:

| Concepto | Qué es |
|---|---|
| **Tenant** (directorio) | Instancia dedicada de **Microsoft Entra ID** de una organización. Contiene usuarios, grupos y aplicaciones. Es el que autentica |
| **Cuenta de Azure** | Identidad (usuario) con la que accedemos. No es "algo que se paga" por sí solo |
| **Suscripción** | Acuerdo de facturación y límite de acceso donde se crean y pagan los recursos |

    - Una suscripción **confía en un solo tenant**; un tenant puede tener **muchas suscripciones**
    - La suscripción es un **límite de facturación** (cada una genera su propia factura) y un **límite de control de acceso** (RBAC)
    - Cada suscripción tiene **cuotas y límites** por servicio y región (ej. nº de vCPU); se amplían con una solicitud de soporte

Nos permiten controlar los gastos del servicio de Azure. Cuando creamos una cuenta de Azure, por defecto tenemos una sola suscripción. Un ejemplo sería crear suscripciones por entornos (DEV, PRE, PRO) o por departamentos (BACK, FRONT, DATA).

La idea es asociar un recurso o grupo de recursos a una suscripción para controlar el gasto. Ojo: por defecto **no hay un tope duro** de gasto. Los *budgets* (presupuestos) de Cost Management solo **envían alertas**. Solo existe un límite de gasto real en cuentas gratuitas o con créditos.

Tipos habituales de suscripción: **cuenta gratuita** (crédito inicial limitado en el tiempo, más algunos servicios gratis siempre), **pago por uso** (*pay-as-you-go*), **Enterprise Agreement / contrato de empresa**, **CSP** (a través de un partner) y **Visual Studio** (crédito mensual para desarrolladores).

Motivos para tener varias suscripciones:

    - Separar **entornos** (DEV / PRE / PRO)
    - Separar **departamentos o proyectos** y repartir la facturación
    - Respetar los **límites y cuotas** de una suscripción
    - Aislar la **seguridad** y el acceso


---

### Grupos de administración

Es una estructura jerárquica que nos permite gestionar múltiples suscripciones, es decir, nos permite aplicar políticas a las diferentes suscripciones que contiene. Nos permite añadir roles para control de acceso.

Nota: lo que se aplica en un grupo de administración son principalmente **Azure Policy** y **RBAC**, y se **heredan hacia abajo** (a las suscripciones y a sus recursos).

Características:

    - Todos los tenants tienen un **grupo de administración raíz** (Tenant Root Group) del que cuelga todo
    - Hasta **6 niveles de profundidad** (sin contar el grupo raíz ni el nivel de suscripción)
    - Cada grupo de administración y cada suscripción tiene **un solo padre**
    - Un grupo de administración puede contener suscripciones y otros grupos de administración

Ejemplo de uso:

    Tenant Root Group
    ├── Desarrollo (grupo de administración)
    │   ├── Suscripción DEV
    │   │   └── Grupo de recursos: rg-api-dev → recursos
    │   └── Suscripción PRO
    │       └── Grupo de recursos: rg-api-pro → recursos
    └── Finanzas (grupo de administración)
        └── Suscripción Finanzas

Las políticas o reglas implementadas en el grupo de administración de Desarrollo se aplican automáticamente a las suscripciones DEV y PRO y a todos sus recursos.

> **Herencia:** lo que se aplica en un nivel (política, RBAC, bloqueo) **se hereda hacia abajo** hasta los recursos. No se hereda hacia arriba.


---

### Servicios globales, regionales y no regionales

Servicios globales (no regionales):

    Los servicios globales suelen tener mayor disponibilidad y redundancia. Por ejemplo Microsoft Entra ID (identidad), Azure Traffic Manager (DNS), Azure Front Door o Azure DNS.

Servicios regionales:

    Estos servicios únicamente están disponibles por región (a no ser que implementemos réplica entre regiones). Por ejemplo, si levantamos una máquina virtual o una BBDD en una región, los datos únicamente van a estar disponibles en dicha región.

    Ejemplo:

        - Máquinas virtuales
        - App Services
        - Azure Functions
        - Redes virtuales (VNet)
        - Cuentas de almacenamiento


---

### Preguntas típicas del examen

| Si la pregunta dice... | Respuesta |
|---|---|
| Proteger frente a la caída de **un datacenter** dentro de una región | **Zonas de disponibilidad** |
| Proteger frente a la caída de **una región completa** | **Pares de regiones** (con replicación configurada) |
| Cumplir normativa estricta de un gobierno (ej. EEUU) | **Región soberana** (Azure Government) |
| Aplicar la misma política a **varias suscripciones** | **Grupo de administración** |
| Separar la **facturación** de dos departamentos | **Suscripciones distintas** |
| Agrupar los recursos de una app para **borrarlos de una vez** | **Grupo de recursos** |
| Repartir costes por proyecto o departamento | **Etiquetas (tags)** |
| ¿Puede un grupo de recursos contener a otro grupo? | **No**, no se anidan |
| ¿Puede un recurso estar en dos grupos de recursos? | **No**, solo en uno |
| Servir contenido estático cerca del usuario | **POP / CDN / Front Door** |


---

### Resumen

- **Regiones**: zonas geográficas donde se encuentran los centros de datos de Azure
    - Emparejadas (misma geografía, actualizaciones secuenciales, recuperación priorizada)
    - Soberanas (Azure Government, Azure China)

- **Geografías**: áreas de mercado que respetan la residencia de datos

- **Zonas de disponibilidad (AZ)**: centros de datos separados físicamente dentro de una región (mínimo 3) para evitar que la caída de uno afecte a toda la región. Servicios zonales, con redundancia de zona y no regionales

- **Puntos de presencia (POP)**: permiten el acceso rápido a la infraestructura de Azure y la entrega rápida de contenido

- **Recursos**: instancias de los servicios que ofrece Azure (máquinas virtuales, BBDD...)

- **Grupos de recursos**: contenedores lógicos de recursos con el mismo ciclo de vida. Sin anidar, un recurso en un solo grupo

- **Etiquetas**: metadatos nombre/valor para clasificar y repartir costes; no se heredan por defecto

- **Suscripciones**: límite de facturación y de acceso, con cuotas. Una suscripción confía en un solo tenant

- **Grupos de administración**: estructura jerárquica (hasta 6 niveles) para aplicar políticas y RBAC a varias suscripciones, con herencia hacia abajo
