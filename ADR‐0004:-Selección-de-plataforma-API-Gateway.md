# ADR-0004: Selección de plataforma API Gateway

## Índice


## Estado
* Estado: Aceptado
* Fecha: 2026-03-11
* Responsables de la decisión: Equipo de desarrollo


## Contexto
Para mejorar la seguridad, escalabilidad y gestión del tráfico entre clientes y el backend, se va a emplear un API Gateway que actúe como punto único de entrada al sistema.

El proyecto será desplegado en la nube de Amazon (AWS). Para la elección del API Gateway, se tendrán en cuenta las siguientes características:
- Independencia tecnológica del proveedor cloud
- Independencia tecnológica del proveedor cloud
- Facilidad de despliegue
- Capacidad de evolución futura
- Compatibilidad con contenedores Docker

## Decisión
Se decide utilizar Kong API Gateway como plataforma de API Gateway en lugar de otras plataformas. 

## Despliegue
Kong se ejecutará dentro de un Docker nuevo y actuará como intermediario entre el frontend y el backend.

## Consecuencias
### Positivas
- Independencia del proveedor cloud (Vendor Lock-in): Se puede desplegar en AWS y también en otros entornos, por lo que 