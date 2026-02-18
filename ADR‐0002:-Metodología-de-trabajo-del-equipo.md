# ADR-0002: Metodología de trabajo del equipo

## Índice
[Estado](#Estado)
[Contexto](#Contexto)

## Estado
* Estado: Aceptado
* Fecha: 2026-02-17
* Responsables de la decisión: Equipo de desarrollo

## Contexto

El proyecto será desarrollado por un equipo de 4 personas que realizarán el análisis, desarrollo, pruebas, despliegue y mantenimiento del sistema: 

Se requiere una metodología que permita:

* Coordinar trabajo paralelo

* Mantener trazabilidad de tareas

* Garantizar calidad del software

* Permitir entregas frecuentes

Como el equipo posee un tamaño reducido, las metodologías basadas en documentación extensa ralentizarían el progreso. Sin embargo, la ausencia de documentación puede provocar desorganización y deuda técnica.

## Decisión

Se adopta una metodología ágil basada en Scrum adaptado a equipo pequeño.

El proceso que se va a seguir es el siguiente:

## Planificación

* Backlog gestionado mediante Issues

* Priorización realizada por el Product Owner

* Sprints de 2 semanas

## Desarrollo
* Commits pequeños y descriptivos

## Pruebas

* Pruebas unitarias durante el desarrollo

* Pruebas de integración al finalizar cada funcionalidad

* Pruebas manuales de aceptación al final del sprint

## Despliegue

* Entorno local reproducible mediante contenedores

* Posibilidad de despliegue continuo en el futuro
