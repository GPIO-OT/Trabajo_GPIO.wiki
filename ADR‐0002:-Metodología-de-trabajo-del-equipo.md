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
Se adopta una metodología ágil basada en Scrum, adaptada a un equipo pequeño. Se mantienen las reuniones retrospectivas, planificación de sprints, se harán reuniones semanales en vez de diarias, no hay roles de Scrum Master y Product Owner. 

Los 4 integrantes son full stack, por lo que cada uno puede tener tareas de frontend, backend y relacionada con la base de datos. Esto hace que los integrantes del equipo tengan libertad para realizar cualquier tipo de tareas.

El proceso de planificación que se va a seguir es el siguiente:

## Planificación
* Backlog gestionado mediante Issues
* Priorización y asignación de tareas realizada por todos los miembros del equipo. Si es necesario, se pueden crear y asignar nuevas tareas a mitad del sprint. Al crear una tarea, es necesario asignarla al sprint actual, el encargado de realizarla, su prioridad y cuántas horas son necesarias dedicarle.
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
* Utilización de herramientas de IA para el desarrollo y documentación

### Utilización de la IA
El uso de la IA en este proyecto proporciona ventaja para cumplir con los objetivos establecidos en los sprints, gracias a la generación asistida de código, elaboración de plantillas y mejoras en la documentación. Sin embargo, su uso tiene ciertas restricciones para asegurar la calidad del producto y su mantenimiento:
* Todo el código generado debe ser revisado por una persona antes de integrarse. Los desarrolles deben entender el código generado para que sea posible añadir futuras funcionalidades y arreglar errores.
* Las decisiones técnicas nunca se delegan a la IA
* No se introducirán datos sensibles, credenciales ni información privada en los asistentes
* Los Pull Requests deben poder explicarse sin depender de la IA

## Pruebas
* Pruebas unitarias durante el desarrollo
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
* Más libertad e importancia en el proyecto a todos los miembros del equipo
* Aumento en productividad en tareas repetitivas y en documentar, gracias a la IA

### Negativas
* Requiere disciplina constante del equipo
* Este método adaptado es menos restrictivo que el Scrum original y, sumado a que no hay una persona encargada de gestionar el proyecto, la desorganización puede ser mayor

## Alternativas consideradas

1. Modelo en cascada
* Rechazado por baja adaptabilidad a cambios

2. Desarrollo sin metodología definida
* Rechazado por alto riesgo de desorganización