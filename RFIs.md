# Requests For Information

En esta página se van a encontrar todos los RFI solicitados por la empresa Bermejo inc.

***

## RFI I. Proyecto Votación - Metodologías de Gestión

El RFI completo se puede encontrar en el [aquí](https://github.com/jbraz95/UPNA-GTIO/blob/main/2025/RFI/RFI-I.md). En concreto, se pueden encontrar el contexto y objetivo de este RFI.

Sin embargo, para entender de forma resumida que se logra obtener con este RFI, se han de contestar de forma justificada a las preguntas que se encuentran en la sección a continuación.

### Preguntas del RFI
La empresa proveedora deberá dar respuesta justificada a los siguientes puntos:
* ¿Cómo se plantea la arquitectura del programa? Se requiere un acercamiento inicial a la arquitectura del sistema, aunque se profundizará en el RFI II.
    > * Se ha elegido una arquitectura de microservicios que internamente empleará una arquitectura en capas para organizar el código en el caso del backend y un único frontend que internamente emplea una arquitectura de componentes. 
    > * Para el backend se va a emplear ASP.NET Core.
    > * Para el frontend se va a emplear el framework Astro.
    > * Para la base de datos se va a emplear SQL Server.
    * Para entender las justificaciones de la decisiones tomadas, véase [Arquitectura del Programa](https://github.com/oielay/GTIO_Votacion/wiki/ADRs#1-arquitectura-del-programa).

* ¿Cómo es la organización de un equipo de desarrollo, mantenimiento y operaciones del proyecto votación?
    > * Como estructura de la organización se ha elegido la estructura horizontal (plana).
    > * Como metodología se ha elegido Kanban.
    * Para entender las justificaciones de la decisiones tomadas, véase [Organización](https://github.com/oielay/GTIO_Votacion/wiki/ADRs#2-organización).

* ¿Quiénes son los miembros del equipo y cuáles son sus roles?
    * Backend
        * Oier Alduncin
        * Javier Pernaut
        * Alex Sarango
    * Frontend 
        * Urki Aristu
        * Oier Layana
    * DevOps
        * Oier Alduncin
        * Urki Aristu
        * Oier Layana
        * Javier Pernaut
        * Alex Sarango
    * Para entender la justificación de la decisión tomada, véase [Miembros y Roles](https://github.com/oielay/GTIO_Votacion/wiki/ADRs#3-miembros-y-roles).

* ¿Cuáles son las herramientas de gestión del proyecto?
    > * Se ha elegido utilizar GitHub Projects (Kanban).
    * Para entender la justificación de la decisión tomada, véase [Herramientas de Gestión de Proyectos](https://github.com/oielay/GTIO_Votacion/wiki/ADRs#4-herramientas-de-gestión-de-proyectos).

* ¿Cuáles son las herramientas de gestión de la configuración del proyecto?
    > * Se ha elegido utilizar GitHub como herramienta de gestión de configuración.
    > * Se ha definido una forma concreta de realizar los commits.
    > * Se ha definido una forma concreta de realizar las pull requests.
    * Para entender las justificaciones de la decisiones tomadas, véase [Herramientas de Gestión de Configuración](https://github.com/oielay/GTIO_Votacion/wiki/ADRs#5-herramientas-de-gestión-de-configuración).

* ¿Cómo se despliega el sistema en un entorno de test local? No se requiere un sistema automatizado, pero si una pequeña guía de explicación de como levantar el programa.
    > * Se ha elegido desplegar el sistema en un entorno de test local manualmente con npm; en un futuro, tras dockerizar el proyecto, se empleará Docker.
    * Para entender la justificación de la decisión tomada, véase [Despliegue en Entorno Local](https://github.com/oielay/GTIO_Votacion/wiki/ADRs#6-despliegue-en-entorno-local).

***

## RFI II. Proyecto Votación - Arquitectura Basada en Microservicios

El RFI completo se puede encontrar en el [aquí](https://github.com/jbraz95/UPNA-GTIO/blob/main/2025/RFI/RFI-II.md). En concreto, se pueden encontrar el contexto y objetivo de este RFI.

Sin embargo, para entender de forma resumida que se logra obtener con este RFI, se han de contestar de forma justificada a las preguntas que se encuentran en la sección a continuación.

### Preguntas del RFI
La empresa proveedora deberá dar respuesta justificada a los siguientes puntos:
* ¿Cómo es la metodología y buenas prácticas utilizadas en el desarrollo de un proyecto votación?
    > * Para la metodología, veáse el contenido del [ADR024](https://github.com/oielay/GTIO_Votacion/blob/main/ADRs/ADR024_Metodologia.md). Es extensa y relevante, difícil de resumir.
    > * Para la buenas prácticas, hemos automatizado un sistema de linting de código para asegurar que seguimos las convenciones de buenas prácticas en el desarrollo de la aplicación. Este proceso de linting está integrado en el [CI](https://github.com/oielay/GTIO_Votacion/actions) del proyecto. Para el backend, usamos StyleCop y para el frontend ESLint.
    * Para entender las justificaciones de la decisiones tomadas, véase [Metodología y Buenas Prácticas](https://github.com/oielay/GTIO_Votacion/wiki/ADRs#7-metodología-y-buenas-prácticas).

* ¿Cuáles son los microservicios de los que consiste el sistema votación?
    > * Microservicio de candidatos
    > * Microservicios de usuarios
    > * Microservicio de autenticacion/autorizacion
    * Para entender las justificaciones de la decisiones tomadas, véase [Microservicios](https://github.com/oielay/GTIO_Votacion/wiki/ADRs#8-microservicios).

* ¿Cuál es la funcionalidad de cada uno de los microservicios?
    > * Microservicio de candidatos: Se gestiona toda la información relacionada con los participantes.
    > * Microservicios de usuarios: Se gestiona el registro y login de los usuarios. 
    > * Microservicio de autenticacion/autorizacion: Se gestiona el acceso a los endpoints de la API de candidatos. 
    * Para entender la justificación de la decisión tomada, véase [Funcionalidades de los Microservicios](https://github.com/oielay/GTIO_Votacion/wiki/ADRs#9-funcionalidades-de-los-microservicios).

* ¿Cuál es la arquitectura de la solución?
    > * Contamos con una arquitectura basada en contenedores. Permite añadir nuevas utilidades y microservicios de forma muy sencilla una vez el sistema está en marcha.
    * Para entender la justificación de la decisión tomada, véase [Arquitectura de la Solución](https://github.com/oielay/GTIO_Votacion/wiki/ADRs#10-arquitectura-de-la-solución).

* ¿Cómo es la comunicación entre microservicios?
    > * La comunicación entre microservicios se hace con docker-compose. Docker-compose maneja automáticamente la comunicación entre contenedores a través de redes internas y simplifica la orquestación de servicios definidos en el archivo docker-compose.yml.
    * Para entender las justificaciones de la decisiones tomadas, véase [Comunicación entre Microservicios](https://github.com/oielay/GTIO_Votacion/wiki/ADRs#11-comunicación-entre-microservicios).

* ¿Cómo se despliega el sistema en un entorno de test local? Continuación del anterior RFI.
    > * En el [README](https://github.com/oielay/GTIO_Votacion/blob/main/README.md) del repositorio se encuentra una guía de instalación y desplique para que el usuario pueda seguirla de forma sencilla y concisa. Pero en resumen, el despliegue del sistema se realiza con comandos de docker-compose.
    * Para entender la justificación de la decisión tomada, véase [Despliegue en Entorno Local](https://github.com/oielay/GTIO_Votacion/wiki/ADRs#12-despliegue-en-entorno-local-continuación-rfi-i).

* ¿Cómo se prueba la funcionalidad del sistema en un entorno de test local?
    > * Para ello se han realizado test de las distintas funcionalidades que se encuentran tanto en el frontend como en el backend.
    * Para entender la justificación de la decisión tomada, véase [Prueba de Funcionalidades](https://github.com/oielay/GTIO_Votacion/wiki/ADRs#13-prueba-de-funcionalidades).

* ¿Cómo se lleva a cabo la autenticación, autorización y auditoria del sistema?
    > * Se ha elegido JWT para la autenticación y autorización debido a su sencillez, felxibilidad y seguridad.
    * Para entender la justificación de la decisión tomada, véase [Autenticación, Autorización y Auditoría](https://github.com/oielay/GTIO_Votacion/wiki/ADRs#14-autenticación-autorización-y-auditoría).

* ¿Por qué es escalable y elástica la solución?
    > * Debido a la arquitectura organizada en contenedores de Docker, la aplicación puede escalar con facilidad de forma horizontal, garantizando también la elasticidad de la misma.
    * Para entender la justificación de la decisión tomada, véase [Escalabilidad y Elasticidad](https://github.com/oielay/GTIO_Votacion/wiki/ADRs#15-escalabilidad-y-elasticidad).

***

## RFI III. Proyecto Votación - CI/CD & Arquitectura Cloud

El RFI completo se puede encontrar en el [aquí](https://github.com/jbraz95/UPNA-GTIO/blob/main/2025/RFI/RFI-III.md). En concreto, se pueden encontrar el contexto y objetivo de este RFI.

Sin embargo, para entender de forma resumida que se logra obtener con este RFI, se han de contestar de forma justificada a las preguntas que se encuentran en la sección a continuación.

### Preguntas del RFI
* ¿Cuáles son los procesos de CI?
    > * Los procesos de CI en el proyecto son linting y testeo tanto del frontend como del backend.
    * Para entender la justificación de la decisión tomada, véase [Integración Continua (CI)](https://github.com/oielay/GTIO_Votacion/wiki/ADRs#16-integración-continua).

* ¿Cuáles son las herramientas CI?
    > * La herramienta empleada para el CI, dada su integración con el propio repositorio, es [GitHub Actions](https://github.com/oielay/GTIO_Votacion/actions).
    * Para entender la justificación de la decisión tomada, véase [Integración Continua (CI)](https://github.com/oielay/GTIO_Votacion/wiki/ADRs#16-integración-continua).

* ¿Cuál es la arquitectura en AWS de la solución?
    > * Se ha optado por una arquitectura de microservicios con API Gateway de AWS en lugar de Kong, debido a su integración nativa con AWS, escalabilidad automática y no requerir imágenes Docker. Para la observabilidad, se ha elegido Grafana por su fácil integración con CloudWatch, interfaz personalizable y costos más bajos en ciertas configuraciones, aunque requiere gestión propia de infraestructura. Además, se ha reemplazado el contenedor de SQL Server por Amazon RDS, debido a su integración con AWS, facilidad de configuración y capacidad de escalar y gestionar bases de datos de manera sencilla.
    * Para entender la justificación de la decisión tomada, véase [Arquitectura en AWS](https://github.com/oielay/GTIO_Votacion/wiki/ADRs#17-arquitectura-en-aws).

* ¿Qué servicios de AWS requiere el sistema?
    > * VPC (Virtual Private Cloud)
    > * ECR (Elastic Container Registry)
    > * RDS (Relational Database Service)
    > * ECS (Elastic Container Service)
    > * Clúster de ECS
    > * Definición de tarea (Task Definition)
    > * Tarea (Task)
    > * EC2 (Elastic Compute Cloud)
    > * Grupo de seguridad (Security Group)
    > * ELB (Elastic Load Balancing)
    > * API Gateway
    > * CloudWatch
    * Para entender la justificación de la decisión tomada, véase [Servicios de AWS](https://github.com/oielay/GTIO_Votacion/wiki/ADRs#18-servicios-de-aws).

* ¿Cuál es el plan de despliegue?
    > * Véase los pasos a seguir para desplegar nuestro proyecto en el [README](https://github.com/oielay/GTIO_Votacion/blob/main/README.md) del proyecto.
    * Para entender la justificación de la decisión tomada, véase [Despliegue Continuo (CD)](https://github.com/oielay/GTIO_Votacion/wiki/ADRs#19-despliegue-continuo).

* ¿Teneis alguna prueba del sistema funcionando?
    > * El sistema funcionando se puede hallar en el siguiente enlace: [Proyecto Votación](http://balanceador-candidatos-1237790035.us-east-1.elb.amazonaws.com:3000/).
    * Además, se cuenta (o se ha contado) con la demo realizada el día 7 de mayo en la presentación del RFI.

* ¿Por qué es escalable y elástica la solución?
    > * Escalabilidad horizontal: ECS ajusta automáticamente los servicios según el uso de CPU o memoria, ideal para aplicaciones con cargas variables.
    > * Elasticidad en tiempo real: La infraestructura se adapta dinámicamente al tráfico, gestionando contenedores automáticamente.
    > * Desacoplamiento con S3: Almacena grandes volúmenes de datos sin afectar el rendimiento del backend, usándose como almacenamiento para archivos como el .env.
    > * Automatización con Terraform: La infraestructura como código garantiza despliegues consistentes, controlados y auditables.
    > * Entregas rápidas con ECR y CI/CD: ECR facilita el acceso y almacenamiento rápido de imágenes de contenedor, optimizando la integración continua.
    * Para entender la justificación de la decisión tomada, véase [Escalabilidad y Elasticidad](https://github.com/oielay/GTIO_Votacion/wiki/ADRs#20-escalabilidad-y-elasticidad-continuación-rfi-ii).

* ¿Cuáles serán los costes de la solución? (Actualizado para RFP)
    * Para entender la justificación de la decisión tomada, véase [Costes de la Solución](https://github.com/oielay/GTIO_Votacion/wiki/ADRs#21-costes-de-la-solución).

| Servicio           | Cantidad | Tipo                          | Coste estimado |
| ------------------ | -------- | ----------------------------- | -------------- |
| EC2                | 4        | t2.micro                      | \~34 €/mes     |
| RDS                | 1        | db.t3.micro + 20GB            | \~18 €/mes     |
| ELB                | 1        | ALB                           | \~16 €/mes     |
| ECR                | 2        | 1 GB cada uno (estimado)      | \~0.20 €/mes   |
| API Gateway        | 1        | Básica (\~<1M peticiones/mes) | variable (\~3.5 €/1M requests) |
| CloudWatch         | —        | Logs, métricas                | variable (\~0.55 €/GB) |
| Secrets Manager    | 2        | 2 secretos                    | \~0.80 €/mes   |
| **Total estimado** | —        | —                             | **\~69 €/mes** |

***

## RFP. Proyecto Votación

El RFP completo se puede encontrar en el [aquí](https://github.com/jbraz95/UPNA-GTIO/blob/main/2025/RFI/RFP.md). En concreto, se pueden encontrar el contexto y objetivo de este RFP.

Sin embargo, para entender de forma resumida que se logra obtener con este RFI, se han de contestar de forma justificada a las preguntas que se encuentran en la sección a continuación.

### Preguntas del RFP

* Todas las preguntas anunciadas en los RFI anteriores.
    > * Se pueden encontrar los enlaces a los ADR más arriba.

* ¿Cómo se despliega el sistema en AWS?
    > * El sistema se despliega tal como se hacía en el RFI III. Véase los pasos a seguir para desplegar nuestro proyecto en el [README](https://github.com/oielay/GTIO_Votacion/blob/main/README.md) del proyecto.
    * Para entender la justificación de la decisión tomada, véase [Despliegue Continuo (CD)](https://github.com/oielay/GTIO_Votacion/wiki/ADRs#19-despliegue-continuo).

* ¿Cuáles son las métricas/logs para evaluar el funcionamiento del sistema?
    > * Las métricas/logs para evaluar el funcionamiento del sistema son las métricas a las que CloudWatch tiene acceso de los siguientes servicios:<br>
&emsp;&emsp;&emsp; ECS
&emsp;&emsp;&emsp; EC2
&emsp;&emsp;&emsp; RDS
&emsp;&emsp;&emsp; ELB
&emsp;&emsp;&emsp; API Gateway
&emsp;&emsp;&emsp; CloudWatch Logs
    * Para entender la justificación de la decisión tomada, véase [Métricas](https://github.com/oielay/GTIO_Votacion/wiki/ADRs#22-métricas).

* ¿Cuál es la arquitectura del sistema de métricas/logs?
    > * Dashboards en CloudWatch la observabilidad para métricas y logs y Grafana para la observabilidad de la base de datos. El CloudWatch es un servicio por defecto de AWS y para Grafana tenemos una imagen docker la cual se sirve mediante un servicio ECS (al igual que el frontend y api).
    * Para entender la justificación de la decisión tomada, véase [Observabilidad](https://github.com/oielay/GTIO_Votacion/wiki/ADRs#23-observabilidad).

* ¿Cómo se visualizan esas métricas/logs?
    > * Las métricas se visualizan en Cloudwatch. Por otro lado, tenemos en Grafana un dashboard con información de los votos de los candidatos.
    * Para entender la justificación de la decisión tomada, véase [Observabilidad](https://github.com/oielay/GTIO_Votacion/wiki/ADRs#23-observabilidad).