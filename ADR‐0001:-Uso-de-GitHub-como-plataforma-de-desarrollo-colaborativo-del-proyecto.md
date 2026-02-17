# ADR-0001: Uso de GitHub para almacenamiento y control de versiones del código fuente

## Índice
- [Estado](#Estado)
- [Contexto](#Contexto)
- [Decisión](#Decisión)
- [Consecuencias](#Consecuencias)
- [Alternativas consideradas](#Alternativas-consideradas)

## Estado

* Estado: Aceptado

* Fecha: 2026-02-17

* responsables de la decisión: Equipo de desarrollo

## Contexto

El equipo inicia el desarrollo de una página web en la nube como sistema de votación para la nueva edición de Operación Triunfo. El proyecto requerirá:

* Colaboración simultánea de varios desarrolladores
* Historial de cambios del código
* Recuperación ante errores
* Revisión de código antes de integrar cambios
* Integración futura con herramientas de despliegue continuo (CI/CD)
* Acceso remoto al repositorio desde distintas ubicaciones

## Decisión

Se decide utilizar Git como sistema de control de versiones y GitHub como plataforma remota de almacenamiento, colaboración y gestión del ciclo de vida del desarrollo del código fuente. 

La elección de GitHub no se basa solamente en su capacidad para alojar repositorios, también actúa como una plataforma integral de trabajo colaborativo para el equipo de desarrollo: 
* Incluye un sistema de gestión de Proyectos y de gestión de tareas (Issues) que permite asignar trabajo, priorizar funcionalidades y hacer seguimiento de errores.
* Integra una Wiki para compartir la documentación completa del proyecto.

Además, el equipo de desarrollo ya posee experiencia previa utilizando GitHub, lo que reduce significativamente la curva de aprendizaje y los riesgos iniciales del proyecto. 

## Consecuencias

### Positivas
* Historial completo y trazable de cambios
* Trabajo paralelo seguro entre desarrolladores
* Revisión de código estructurada
* Backup remoto automático del proyecto
* Gestión del proyecto, y gestión de tareas y errores mediante Issues
* Integra herramienta para compartir documentación
* Reducción de costes de infraestructura al usar un servicio con plan gratuito suficiente para el proyecto

### Negativas
* Curva de aprendizaje inicial para miembros sin experiencia en Git, en caso de que se integre un nuevo miembro al proyecto
* No es apta para usuarios no técnicos que necesitan visualizar el estado o documentación del proyecto, ya que la interfaz está orientada a desarrolladores

## Alternativas consideradas

1. Compartir código mediante almacenamiento en la nube (Drive/Dropbox)

* Rechazado: fácil de usar pero no proporciona un control de versiones adecuado

2. Repositorio local sin servidor remoto

* Rechazado: No permite colaboración distribuida ni backup confiable.

3. Otros proveedores de repositorios remotos

* No seleccionados porque el equipo de desarrollo tiene más experiencia trabajando con el repositorio elegido.