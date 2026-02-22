# ADR‐0003: Arquitectura del sistema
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
* Fecha: 2026-02-22
* Responsables de la decisión: Equipo de desarrollo

## Contexto
El sistema para este proyecto consiste en una aplicación web de votación accesible desde navegador. El equipo necesita una arquitectura que permita:

* Facilidad de despliegue en entornos locales y, en el futuro, en entorno cloud
* Posibilidad de evolución futura
* Separación entre Frontend, Backend y bases de datos
* Entornos reproducibles para todos los desarrolladores

## Decisión

<img width="936" height="441" alt="image" src="https://github.com/user-attachments/assets/064bde5e-1c12-4526-8daf-e7afcdb653df" />

Se adopta una arquitectura en tres bloques ejecutados en contenedores Docker orquestados mediante Docker Compose:
* Frontend: Aplicación cliente desarrollada en React + TypeScript
* Backend: API REST desarrollada en Flask (Python)
* Base de datos: MySQL

### Comunicación entre componentes
* El Frontend se comunica exclusivamente con el Backend mediante API REST HTTP.
* Solo el Backend puede acceder directamente a la Base de Datos.

## Despliegue

Cada componente se ejecuta en un contenedor independiente:
* Contenedor frontend
* Contenedor backend
* Contenedor base de datos

El Docker Compose se utiliza para levantar el sistema completo con un único comando. La arquitectura también está diseñada para facilitar su despliegue en entornos cloud en el futuro.

## Consecuencias
### Positivas
* Seguridad: la base de datos no es accesible desde el cliente
* Despliegue sencillo para todos los desarrolladores
* Reproducibilidad del entorno
* Facilita pruebas independientes por componente

### Negativas
* Necesidad de gestionar comunicación entre servicios
* Posible aumento de latencia

## Alternativas consideradas

1. Un solo Docker para frontend, backend y base de datos
* Rechazado por peor mantenibilidad, peor seguridad y evitar tener un único punto de fallo

2. Kubernetes
* Rechazado por complejidad excesiva para el tamaño del proyecto

3. Podman
* Rechazado por tener menos conocimiento de su funcionamiento por parte del equipo de desarrollo. Además, su instalación podría haber dado problemas a ls desarrolladores que trabajan desde el laboratorio virtual (Guacamole).