#### Arquitectura y servicios


### Regiones

Ubicacion geofráfica específica para alojar recursos. Esto nos permite disponer de las siguientes ventajas:

    - Alta disponibilidad
    - Baja latencia
    - Cumplimiento de regulaciones gubernamentales

¿Como elegir una region para nuestra aplicacion?

    - Latencia para nuestros clientes
    - Cumplimiento de requisitos legales y gibernanza de datos
    - Servicios disponibles de Azure
    - Precios, varian dependiendo de la región

Tipos de regiones:

    - Regiones emparejadas: 
    
        Son regiones emparejadas entre sí con un mismi límite geopolítico para proporcionar resistencia en caso de catástrofe. Esto permite resiliencia y disponibilidad y continuidad de negocio y recuperacion ante desastres.

        Otra de sus ventajas es que al estar separadas fisicamente, son menos propensas ante catastrofes naturales.Disponen de actualizaciones secuenciales y replica de datos.

        Ejemplos:

        West-europe -> Irlanda
        París -> Marsella
        
    - Regiones soberanas:

        Son centros de datos diseñados específicamente para cumplir una seria de reglamentos y gobernanza de datos.No tienen porque ser administradas por Microsoft y pueden estar restringida a determinados tipos de clientes. Suelen usarse para garantizar la soberanía de los datos y la privacidad y satisfacer necesidades reglamentarias locales

        Ejemplo:

        Azure Government -> EEUU
        Azure Alemania
        Azure China -> Norte y Este de china


### Zonas de disponibilidad AZ

Son los centros de datos que componen una region. Pueden ser multiples o uno solo. Esto permite la alta disponibilidad dentro de una region. Cada AZ tiene sus propios recursos (alimentacion,red), esto permite que en caso de catastrofe siga habiendo disponibilidad.

Por ejemplo si tenemos dentro de una region X las zonas X1,X2 y X3 y estas están conectadas entre sí, si por alguna razón cae la X2, la región seguirá operativa.


### Puntos de presencia POP

Son nodos distribuidos globalmente que ayudan a reducir la latencia y acelerar la entrega de contenido. En la mayoría de los casos hay muchos mas puntos de presencia que AZ

### Recursos y grupos de recursos

Definiremos como recursos a todos lo servicios que ofrece Azure:

    - Azure virtual machines
    - Azure functions
    - Azure DNS
    - App Service

Luego los grupos de recursos son simplemente contenedores de recursos relacionados con una solucion de azure. Por ejemplo una api con su BBDD y un broker de mensajería. Los grupos de recursos almacenan metadatos acerca de los recursos

Los grupos de recursos tienen asociados una region. Adicionalmente podemos asociarle etiquetas (que a su vez son también recursos) que nos ayuden a clasificar nuestros grupos de recursos.


### Suscripciones

Nos permiten controlar los gastos del servicio de Azure. Cuando creamos una cuenta de azure, por defecto tenemos una sola suscripcion. Un ejemplo sería crear suscripciones por entornos (DEV,PRE,PRO) o por departamentos (BACK,FRONT,DATA).

La idea es asociar un recurso o grupo de recursos a una suscripcion para controlar el gasto. Adicionalmente podemos limitar el gasto de una suscripcion.

### Grupos de administración

Es una estructura gerarquica que nos permite gestionar multiples suscripciones, es decir nos permite aplicar políticas a las diferentes suscripciones a las que pertenece. Nos permite añadir roles para control de acceso.

Nota: Los recursos que aplicacion a un grupo de administracion son Azure Policy y RBAC por ejemplo.

Ejemplos de uso:

Disponemos de un departamento de Desarrollo que tiene un grupo de administracion, luego ese grupo de administracion tiene sus suscripciones para cada entorno, DEV y PRO.

Las politicas o reglas implementadas dentro del Grupo de Administración 


### Servicios globales y servicios regionales

Servicios globales:

    Los servicios globales suelen tener mayor disponibilidad y redundancia. Por ejemplo IAM o Azure Traffic Manager (DNS)

Servicios regionales:

    Estos servicios unicamente están disponibles por region (a no ser que implementemos replica entre regiones). Por ejemplo si levantamos una maquina virtual o bbdd en una región, los datos únicamente van a estar disponibles en dicha region.

    Ejemplo:

        - Máquinas virtuales
        - App services
        - Azure functions... 



### Resumen:

- Regiones: zonas geograficas en donde se encuentras los centros de datos de Azure

    - Emparejadas
    - Soberanas

- Zonas de disponibilidad AZ: Centros de datos separados fisicamente dentro de una región para evitar caida de una región por completo en caso de catástrofe.

- Puntos de presencia POP: Permiten el acceso rápido a la infraestructura de Azure y la entrega rápida de contenido.

- Recursos: Servicios que ofrece Azure (Maquinas virtuales, bbdd...)

- Grupos de recursos: Contenedores logicos de recursos

- Suscripciones: Permiten controlar acceso, costos y facturación. Por ejemplo podemos tener diferentes suscripciones por entorno.

- Grupos de administracion: Es una estructura jerarquica que nos permite organizar suscripciones y aplicar politicas 





