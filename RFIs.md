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
    > * 
    * Para entender las justificaciones de la decisiones tomadas, véase [Metodología y Buenas Prácticas](https://github.com/oielay/GTIO_Votacion/wiki/ADRs#7-metodología-y-buenas-prácticas).

* ¿Cuáles son los microservicios de los que consiste el sistema votación?
    > * 
    * Para entender las justificaciones de la decisiones tomadas, véase [Microservicios](https://github.com/oielay/GTIO_Votacion/wiki/ADRs#8-microservicios).

* ¿Cuál es la funcionalidad de cada uno de los microservicios?
    > * 
    * Para entender la justificación de la decisión tomada, véase [Funcionalidades de los Microservicios](https://github.com/oielay/GTIO_Votacion/wiki/ADRs#9-funcionalidades-de-los-microservicios).

* ¿Cuál es la arquitectura de la solución?
    > * 
    * Para entender la justificación de la decisión tomada, véase [Arquitectura de la Solución](https://github.com/oielay/GTIO_Votacion/wiki/ADRs#10-arquitectura-de-la-solución).

* ¿Cómo es la comunicación entre microservicios?
    > * 
    * Para entender las justificaciones de la decisiones tomadas, véase [Comunicación entre Microservicios](https://github.com/oielay/GTIO_Votacion/wiki/ADRs#11-comunicación-entre-microservicios).

* ¿Cómo se despliega el sistema en un entorno de test local? Continuación del anterior RFI.
    > * 
    * Para entender la justificación de la decisión tomada, véase [Despliegue en Entorno Local](https://github.com/oielay/GTIO_Votacion/wiki/ADRs#12-despliegue-en-entorno-local-continuación-rfi-i).

* ¿Cómo se prueba la funcionalidad del sistema en un entorno de test local?
    > * 
    * Para entender la justificación de la decisión tomada, véase [Prueba de Funcionalidades](https://github.com/oielay/GTIO_Votacion/wiki/ADRs#13-prueba-de-funcionalidades).

* ¿Cómo se lleva a cabo la autenticación, autorización y auditoria del sistema?
    > * 
    * Para entender la justificación de la decisión tomada, véase [Autenticación, Autorización y Auditoría](https://github.com/oielay/GTIO_Votacion/wiki/ADRs#14-autenticación-autorización-y-auditoría).

* ¿Por qué es escalable y elástica la solución?
    > * 
    * Para entender la justificación de la decisión tomada, véase [Escalabilidad y Elasticidad](https://github.com/oielay/GTIO_Votacion/wiki/ADRs#15-escalabilidad-y-elasticidad).

***