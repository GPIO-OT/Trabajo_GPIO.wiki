# ADR-0004: Selección de plataforma API Gateway

## Índice


## Estado
* Estado: Aceptado
* Fecha: 2026-03-11
* Responsables de la decisión: Equipo de desarrollo


## Contexto
Para mejorar la seguridad, escalabilidad y gestión del tráfico entre clientes y el backend, se va a emplear un API Gateway que actúe como punto único de entrada al sistema.

El proyecto será desplegado en la nube de Amazon (AWS), pero se busca mantener cierto grado de independencia tecnológica para facilitar futuras migraciones o cambios de proveedo

El proyecto será desplegado en la nube de Amazon (AWS). Para la elección del API Gateway, se tendrán en cuenta las siguientes características:
- Independencia tecnológica del proveedor cloud
- Facilidad de despliegue
- Capacidad de evolución futura
- Compatibilidad con contenedores Docker
- Soporte de autenticación y autorización
- Capacidad de monitorización y registro de actividad (logs)

## Decisión
Se decide utilizar Kong API Gateway como plataforma de API Gateway en lugar de otras plataformas. 

Kong se utilizará como intermediario entre el cliente (frontend o testing) y el backend, centralizando:

- Control de acceso
- Gestión de usuarios
- Monitorización del tráfico
- Registro de actividad (logs)

Además, permite implementar de forma sencilla mecanismos de:

### Autenticación

Se gestionan usuarios mediante API Keys y grupos de acceso (ACLs):

- cliente-web
  - API Key: gpio-api-key-2026
  - Grupo (ACL): frontend
  - Tiene acceso a los endpoints:
     - "/participants"
     - "/"

- cliente-test
  - API Key: gpio-test-key-2026
  - Grupo (ACL): testing
  - Tiene acceso a los endpoints:
     - "/"

Cada usuario debe incluir su API Key en las peticiones para ser autenticado.


### Autorización

Kong permite restringir el acceso a endpoints según el grupo del usuario:

- Se definen permisos por grupos (ACLs)
- Ejemplo:
  - Un usuario intenta acceder al endpoint de participantes
  - Kong verifica si su grupo tiene permisos
  - Si no los tiene → acceso denegado

Esto permite diferenciar privilegios entre distintos tipos de clientes.

### Contabilidad (Logging y métricas)

Kong facilita el registro de actividad de los usuarios:

- Se registran logs por cada petición realizada
- Permite analizar uso, tráfico y comportamiento del sistema
- Configuración utilizada:

  `- name: file-log`

  `path: /dev/stdout`

-Los logs pueden integrarse con sistemas externos (ej. monitorización en AWS)

## Despliegue

- Kong se ejecuta dentro de un contenedor Docker independiente
- Se configura mediante el archivo kong.yml
- Actúa como intermediario entre:
  - Frontend → Kong → Backend

- Ventajas del despliegue:

  - Integración sencilla con el resto de servicios Docker
  - Compatible con despliegue en AWS (ECS)
  - Escalable horizontalmente


## Consecuencias
### Positivas
- Independencia del proveedor cloud: Se puede desplegar en AWS y también en otros entornos, por lo que no sería un problema si en el futuro se cambia de proveedor cloud
- Despliegue en contenedores: se puede desplegar en un contenedor, como el resto de los componentes de la web. Esto permite el escalado horizontal
- Soporta el estándar OAuth2: permite utilizar el estándar de autorización segura
- Gestión de autenticación y autorización: Permite controlar accesos mediante API Keys y ACLs
- Capacidad de monitorización (logs): Registro de actividad de usuarios para análisis y auditoría
- Flexibilidad y extensibilidad: Permite añadir plugins y nuevas funcionalidades en el futuro
- Se puede utilizar la versión gratuita

### Negativas
- Dificultad en integrarlo por primera vez y que funcione
- Mayor complejidad inicial: Configuración y puesta en marcha más compleja que soluciones gestionadas
- Gestión manual: Requiere definir y mantener configuraciones (usuarios, ACLs, rutas)
- Curva de aprendizaje: Necesidad de entender el funcionamiento de Kong y sus plugins


## Alternativas consideradas 
- AWS API Gateway
1. Dependencia del proveedor.
2. Deja de ser gratuito después de 12 meses. Además, los primeros 12 meses son gratuitos solamente si no superas el limite de llamadas.

- No usar API Gateway
1. Rechazado por problemas de seguridad
2. Habría que añadir un balanceador de carga


