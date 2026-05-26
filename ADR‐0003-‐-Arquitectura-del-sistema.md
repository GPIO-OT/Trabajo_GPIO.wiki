# ADR‐0003: Arquitectura del sistema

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
El sistema consiste en una aplicación web de votación accesible desde navegador. El equipo necesita una arquitectura que permita:

* Facilidad de despliegue en entornos locales y, en el futuro, en entorno cloud
* Posibilidad de evolución futura
* Separación entre Frontend, Backend y bases de datos
* Entornos reproducibles para todos los desarrolladores

## Decisión

<img width="704" height="310" alt="image" src="https://github.com/user-attachments/assets/1fe7cbad-0104-4e44-896d-208df8cbb9d0" />

Se adopta una arquitectura en tres bloques, ejecutados en contenedores Docker, orquestados mediante Docker Compose:
* Frontend: Aplicación cliente desarrollada en React + TypeScript
* Backend: API REST desarrollada en Flask (Python)
* Base de datos: MySQL + ORMs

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
* Escalabilidad horizontal: permite agregar más contenedores si una de las partes se satura

### Negativas
* Necesidad de gestionar comunicación entre servicios
* Posible aumento de latencia en la conexión Frontend-Backend

## Alternativas consideradas

1. Un solo Docker para frontend, backend y base de datos
* Rechazado por ser peor para realizar mantenimiento y cambios, peor seguridad y para evitar tener un único punto de fallo

2. Kubernetes
* Rechazado por complejidad excesiva para el tamaño del proyecto

3. Podman
* Rechazado porque el el equipo de desarrollo tiene menos conocimiento de su funcionamiento. Además, su instalación podría haber dado problemas a los desarrolladores que trabajan desde el laboratorio virtual (Guacamole).