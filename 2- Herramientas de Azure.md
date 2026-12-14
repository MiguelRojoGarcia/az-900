#### Herramientas de Azure

Mapa rápido de las herramientas para administrar, automatizar y supervisar Azure:

    ADMINISTRAR        Portal, CLI, PowerShell, Cloud Shell, app móvil, SDKs / API REST
    AUTOMATIZAR (IaC)  Plantillas ARM, Bicep (y Terraform, de terceros)
    HÍBRIDO            Azure Arc
    RECOMENDACIONES    Azure Advisor
    SUPERVISAR         Azure Monitor, Azure Service Health

> **Idea clave:** todas las herramientas de administración acaban hablando con la misma capa,
> **Azure Resource Manager (ARM)**. Por eso el resultado es el mismo con el portal, la CLI o una plantilla.

---

### Azure Resource Manager (ARM)

Es el **servicio de implementación y administración** de Azure: la capa que recibe todas las peticiones de creación, actualización o borrado de recursos, sin importar con qué herramienta las hagamos.

    Portal / CLI / PowerShell / SDK / API REST / Plantillas  ──►  Azure Resource Manager  ──►  Recursos

- **Resultado consistente**: da igual la herramienta, se aplica el mismo control.
- Aplica el **control de acceso (RBAC)**, las **políticas**, los **bloqueos** y las **etiquetas** a todo lo que se crea.
- Gestiona las **dependencias** entre recursos y los despliega en el orden correcto (y en paralelo cuando puede).
- Los recursos se organizan en **grupos de recursos**, y se pueden desplegar, actualizar o borrar juntos.

---

### Azure Portal

Portal web desde el cual podemos gestionar nuestros recursos de Azure.

- **Interfaz gráfica**: ideal para aprender, explorar y hacer tareas puntuales.
- Permite crear **paneles (dashboards)** personalizados.
- Accesible desde cualquier navegador, sin instalar nada.
- Inconveniente: no es repetible ni automatizable (cada vez hay que hacer los clics a mano).

### Aplicación móvil de Azure (Azure mobile app)

Aplicación para iOS y Android para **supervisar y hacer tareas básicas** desde el móvil: ver el estado de los recursos, recibir alertas, reiniciar una VM, abrir Cloud Shell...

### Azure CLI

Herramienta de línea de comandos que nos permite gestionar los recursos de Azure. Permite la creación de scripts para automatizar procesos y tareas de Azure, facilitando la gestión de recursos de Azure.

- Comandos con el prefijo `az`: `az vm create`, `az group delete`...
- Multiplataforma (Windows, Linux y macOS). Se usa desde Bash, cmd, PowerShell...
- Los comandos son **imperativos**: le decimos *qué pasos* ejecutar.

### Azure PowerShell

Herramienta de línea de comandos similar a Azure CLI, basada en cmdlets de PowerShell. Es **multiplataforma** (Windows, Linux y macOS).

- Cmdlets con formato Verbo-Nombre: `New-AzVM`, `Get-AzResourceGroup`, `Remove-AzVM`...
- Se instala como el **módulo Az** de PowerShell.
- Trabaja con **objetos** (no con texto), lo que facilita encadenar comandos con `|`.

#### Azure CLI vs Azure PowerShell

| | Azure CLI | Azure PowerShell |
|---|---|---|
| Comandos | `az vm create` | `New-AzVM` |
| Basado en | Comandos con parámetros (texto/JSON) | Cmdlets de PowerShell (objetos) |
| Plataformas | Windows, Linux, macOS | Windows, Linux, macOS |
| Qué hace | Lo mismo: administrar y automatizar Azure | Lo mismo |

> **Para el examen:** ambas hacen lo mismo y ambas son multiplataforma. Se elige según la preferencia o los conocimientos
> del equipo (administradores con experiencia en PowerShell suelen elegir Azure PowerShell).

### Azure Cloud Shell

Línea de comandos integrada en el portal. Ofrece **Bash** (con Azure CLI) y **PowerShell**, ya autenticados, y permite subir/descargar ficheros.

- Se abre desde el portal, desde `shell.azure.com`, desde la app móvil o desde VS Code.
- **No hay que instalar nada**: ya trae las herramientas habituales (CLI, PowerShell, git, editores, kubectl, Terraform...).
- Para conservar ficheros entre sesiones se ha de configurar un dispositivo de almacenamiento (una **cuenta de almacenamiento con un recurso compartido de Azure Files**, que se monta automáticamente).
- La sesión se cierra tras un tiempo de inactividad (unos 20 minutos).

### SDKs y API REST

Todo lo que hace Azure se puede hacer por **API REST**. Los **SDKs** (.NET, Java, Python, JavaScript, Go...) son librerías que usan esa API desde el código de nuestras aplicaciones.

---

### Infraestructura como código (IaC)

Consiste en **definir la infraestructura en ficheros de código** en lugar de crearla a mano. Ventajas:

    - **Repetible y consistente**: se despliega igual en DEV, PRE y PRO
    - **Versionable** en Git y revisable como cualquier código
    - **Rápida**: se crea o destruye un entorno completo en minutos
    - Reduce los errores humanos de la configuración manual

Dos enfoques:

| | Imperativo | Declarativo |
|---|---|---|
| Describimos... | Los **pasos** a ejecutar | El **estado final** deseado |
| Ejemplos | Scripts con CLI o PowerShell | Plantillas ARM, Bicep, Terraform |
| Si se ejecuta dos veces | Puede fallar o duplicar | Es **idempotente**: el resultado es el mismo |

### Plantillas ARM (IaC)

Plantillas declarativas que nos permiten gestionar los recursos de Azure. Están en formato **JSON** y facilitan la creación y eliminación de recursos de Azure. Del mismo modo permiten etiquetar y organizar los recursos para una mejor gestión.

Estructura principal: `parameters` (valores de entrada), `variables`, `resources` (lo que se despliega) y `outputs` (valores de salida).

- **Declarativas** e **idempotentes**: desplegarlas varias veces da el mismo resultado.
- ARM calcula el orden de despliegue según las dependencias.

### Bicep

Lenguaje **declarativo** más sencillo y legible que el JSON de las plantillas ARM, creado por Microsoft.

- Se **compila a una plantilla ARM** (JSON) al desplegarse: es una capa por encima de ARM, no un sustituto.
- Sintaxis más corta y fácil de leer y mantener.
- Es el lenguaje **recomendado** de IaC nativo de Azure.

> **Terraform** (de HashiCorp) es una herramienta de IaC **de terceros** que también funciona con Azure y con otras nubes.

---

### Azure Arc

Extiende la administración de Azure a recursos que **no están en Azure**: servidores on-premises, otras nubes (AWS, GCP) y el edge.

- Permite administrar desde un solo punto (**el portal de Azure**) servidores, clústeres de Kubernetes y bases de datos (SQL Server) **que están fuera de Azure**.
- Les aplica las mismas herramientas de Azure: **Azure Policy, RBAC, Azure Monitor, Microsoft Defender for Cloud, etiquetas**...
- Es la herramienta de la **nube híbrida y multinube**.

> **Para el examen:** *"Administrar con las herramientas de Azure servidores que están on-premises o en otra nube"* → **Azure Arc**.

---

### Azure Advisor

Gestor interno de Azure que analiza la configuración y el uso de **tus** recursos y da **recomendaciones personalizadas** para mejorarlos. Es **gratuito**.

Las recomendaciones se agrupan en **5 categorías**:

| Categoría | Ejemplo |
|---|---|
| **Confiabilidad** (reliability) | Usar zonas de disponibilidad, añadir una segunda VM |
| **Seguridad** | Activar MFA, cerrar puertos expuestos |
| **Rendimiento** (performance) | Cambiar el tamaño de un recurso saturado |
| **Optimización de costes** | Apagar o redimensionar VMs infrautilizadas, comprar reservas |
| **Excelencia operativa** | Buenas prácticas de gestión y despliegue |

- Muestra el **impacto** (alto, medio, bajo) de cada recomendación.
- Solo **recomienda**: no aplica los cambios por sí solo.
- Se pueden configurar **alertas** para recibir avisos de nuevas recomendaciones.

---

### Azure Monitor

Plataforma para **recopilar, analizar y actuar** sobre los datos de telemetría de Azure y de entornos on-premises.

- **Métricas**: valores numéricos en tiempo casi real (ej. % de CPU de una VM).
- **Registros (logs) y Log Analytics**: almacenan y permiten consultar eventos con el lenguaje **KQL**.
- **Alertas**: avisan (correo, SMS, webhook...) cuando se cumple una condición, mediante **grupos de acciones**.
- **Application Insights**: monitoriza el **rendimiento y la disponibilidad de las aplicaciones** (tiempos de respuesta, errores, dependencias).
- **Paneles y libros (workbooks)**: visualizaciones personalizadas.

### Azure Service Health

Informa de los **problemas de la propia plataforma de Azure** que pueden afectar a nuestros servicios. Se compone de tres partes:

| Servicio | Qué muestra |
|---|---|
| **Azure Status** | Estado **global** de Azure, página pública para todos los usuarios |
| **Service Health** | Incidencias, mantenimientos planificados y avisos que afectan a **mis servicios, regiones y suscripciones** |
| **Resource Health** | El estado de **un recurso concreto** (ej. una VM), y si el problema es del recurso o de Azure |

---

### ¿Qué herramienta uso?

| Necesito... | Herramienta |
|---|---|
| Crear un recurso puntual con interfaz gráfica | **Azure Portal** |
| Revisar el estado o reiniciar una VM desde el móvil | **App móvil de Azure** |
| Automatizar tareas con scripts | **Azure CLI** o **Azure PowerShell** |
| Una consola sin instalar nada | **Cloud Shell** |
| Desplegar la misma infraestructura de forma repetible | **Plantillas ARM / Bicep** |
| Administrar servidores on-premises o de otra nube con Azure | **Azure Arc** |
| Recomendaciones para reducir costes o mejorar seguridad y rendimiento | **Azure Advisor** |
| Ver métricas, logs y alertas de mis recursos | **Azure Monitor** |
| Saber si un problema es de Azure y no mío | **Azure Service Health** |
| Rendimiento y errores de una aplicación | **Application Insights** (Azure Monitor) |

### Advisor vs Monitor vs Service Health

| | Pregunta que responde |
|---|---|
| **Azure Advisor** | ¿Cómo puedo **mejorar** mis recursos? (recomendaciones) |
| **Azure Monitor** | ¿Cómo se **están comportando** mis recursos? (telemetría y alertas) |
| **Azure Service Health** | ¿Hay un **problema en Azure** que me afecta? (incidencias de la plataforma) |
