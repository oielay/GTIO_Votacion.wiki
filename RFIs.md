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