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
- Independencia del proveedor cloud: Se puede desplegar en AWS y también en otros entornos, por lo que no sería un problema si en el futuro se cambia de proveedor cloud
- Despliegue en contenedores: se puede desplegar en un contenedor, como el resto de los componentes de la web. Esto permite el escalado horizontal
- Soporta el estándar OAuth2: permite utilizar el estándar de autorización segura
- Se puede utilizar la versión gratuita

### Negativas
- Dificultad en integrarlo por primera vez y que funcione


## Alternativas consideradas 
- AWS API Gateway
1- Dependencia del proveedor.
2- Deja de ser gratuito después de 12 meses. Además, los primeros 12 meses son gratuitos solamente si no superas el limite de llamadas.

- No usar API Gateway
1- Rechazado por problemas de seguridad
2- Habría que añadir un balanceador de carga


