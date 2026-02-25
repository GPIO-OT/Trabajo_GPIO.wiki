# ADR-0002: Metodología de trabajo del equipo

## Índice
- [Estado](#Estado)
- [Contexto](#Contexto)
- [Decisión](#Decisión)
- [Planificación](#Planificación)
- [Desarrollo](#Desarrollo)
- [Pruebas](#Pruebas)
- [Despliegue](#Despliegue)
- [Mantenimiento](#Mantenimiento)
- [Consecuencias](#Consecuencias)
- [Alternativas consideradas](#Alternativas-consideradas)

## Estado
* Estado: Aceptado
* Fecha: 2026-02-17
* Responsables de la decisión: Equipo de desarrollo

## Contexto

El proyecto será desarrollado por un equipo de 4 personas que realizarán el análisis, desarrollo, pruebas, despliegue y mantenimiento del sistema.

Se requiere una metodología que permita:

* Coordinar trabajo paralelo

* Mantener trazabilidad de tareas

* Garantizar calidad del software

* Permitir entregas frecuentes

Como el equipo posee un tamaño reducido, las metodologías basadas en documentación extensa ralentizarían el progreso. Sin embargo, la ausencia de documentación puede provocar desorganización y deuda técnica.

## Decisión
Se adopta una metodología ágil inspirada en Scrum. Se realizan reuniones retrospectivas, planificación de sprints, reuniones semanales en vez de diarias, pero no hay rol de Scrum Master ni de Product Owner. 

Los 4 integrantes son full stack. Cada uno puede tener tareas de diversos tipos. Esto hace que los integrantes del equipo tengan libertad para realizar cualquier tipo de tareas. Los integrantes pueden hacer uso de herramientas de IA para acelerar el trabajo, con ciertas restricciones que se verán más adelante.

El proceso de planificación que se va a seguir es el siguiente:

## Planificación
* Backlog gestionado mediante Issues
* Priorización y asignación de tareas realizada por todos los miembros del equipo. Si es necesario, se pueden crear y asignar nuevas tareas a mitad del sprint. Al crear una tarea, es necesario indicar a qué sprint pertenece, el encargado de realizarla, su prioridad y cuántas horas son necesarias dedicarle.
* Sprints de 2 semanas
* Reuniones semanales para analizar el progreso del proyecto
* Reuniones retrospectivas para analizar qué ha ido bien y posibles mejoras

### Priorización de tareas
Cada tarea tendrá asignada una prioridad:
* P0: Máxima prioridad. Es necesaria para la entrega, necesaria para que el programa funcione y puede afectar al resto de tareas.
* P1: Es necesaria para la entrega, pero afecta poco al funcionamiento del programa (por ejemplo, documentación).
* P2: Se realiza si se dispone de tiempo suficiente para realizar las tareas de mayor prioridad. Es un "nice to have".

## Desarrollo
* Trabajo en ramas: main (producción), desarrollo (para las pruebas) y ramas personales para implementar código
* Integración mediante Pull Requests
* Commits pequeños y descriptivos
* Utilización de herramientas de IA para el desarrollo de código y documentación

### Utilización de la IA y restricciones
El uso de la IA en este proyecto busca proporcionar una mayor velocidad para cumplir con los objetivos establecidos en los sprints, gracias a la generación asistida de código, elaboración de plantillas y documentación. Hemos usado los siguientes asistentes de inteligencia artificial:
* Github Copilot
* Cursor
* ChatGPT

Sin embargo, su uso tiene ciertas restricciones para asegurar la calidad del producto y su mantenimiento:
* Todo el código generado debe ser revisado por dos integrantes del equipo antes de integrarse. Los desarrolles deben entender el código generado para que sea posible añadir futuras funcionalidades y arreglar errores
* Las decisiones técnicas nunca se deben delegar a la IA
* No se introducirán datos sensibles, credenciales ni información privada en los asistentes
* Los Pull Requests deben poder explicarse sin depender de la IA

## Pruebas
* Pruebas de integración al finalizar cada funcionalidad
* Pruebas de aceptación al final del sprint

## Despliegue
* Entorno local reproducible mediante contenedores
* Posibilidad de despliegue continuo en el futuro

## Mantenimiento
* Correcciones gestionadas como Issues

## Consecuencias
### Positivas
* Entregas frecuentes y funcionales
* Mejora de calidad mediante revisiones de código
* Visibilidad del progreso del proyecto
* Reducción de riesgos técnicos
* Más libertad e importancia en el proyecto para todos los miembros del equipo
* Aumento en productividad en desarrollar código y documentar, gracias a las herramientas de IA

### Negativas
* Requiere disciplina constante del equipo
* Esta metodología adaptada es menos restrictiva que el Scrum original y, sumado a que no hay una persona encargada de gestionar el proyecto, la desorganización puede ser mayor

## Alternativas consideradas

1. Modelo en cascada
* Rechazado por baja adaptabilidad a cambios

2. Desarrollo sin metodología definida
* Rechazado por alto riesgo de desorganización