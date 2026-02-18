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

El proceso que se va a seguir es el siguiente:

## Planificación
* Backlog gestionado mediante Issues
* Priorización y asignación de tareas realizada por todos los miembros del equipo. Si es necesario, se pueden crear y asignar nuevas tareas a mitad del sprint
* Sprints de 2 semanas
* Reuniones semanales para analizar el progreso del proyecto
* Reuniones retrospectivas para analizar qué ha ido bien y posibles mejoras

## Desarrollo
* Trabajo en ramas: main (producción), desarrollo (para las pruebas) y ramas personales para implementar código
* Integración mediante Pull Requests
* Commits pequeños y descriptivos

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

### Negativas
* Requiere disciplina constante del equipo
* No se sigue el método Scrum original por falta de tiempo

## Alternativas consideradas

1. Modelo en cascada
* Rechazado por baja adaptabilidad a cambios

2. Desarrollo sin metodología definida
* Rechazado por alto riesgo de desorganización