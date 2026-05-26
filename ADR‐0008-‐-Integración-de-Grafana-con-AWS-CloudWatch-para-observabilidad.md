# ADR-0008: Integración de Grafana con AWS CloudWatch para observabilidad

## Índice

- [Estado](#Estado)
- [Contexto](#Contexto)
- [Decisión](#Decisión)
- [Consecuencias](#Consecuencias)
- [Alternativas consideradas](#Alternativas-consideradas)

## Estado

- Estado: Aceptado
- Fecha: 2026-05-10
- Responsables de la decisión: Equipo de desarrollo

## Contexto

El proyecto ya cuenta con un despliegue en AWS definido mediante Terraform. 

La arquitectura desplegada incluye servicios ECS para backend, Kong y frontend, una base de datos RDS MySQL, balanceadores de carga y log groups de CloudWatch asociados a los contenedores.

El ADR-0007 ya recoge la necesidad de monitorizar logs y sistema dentro del despliegue en AWS. Sin embargo, consultar CloudWatch directamente desde la consola de AWS no resulta tan cómodo para una demostración del proyecto, especialmente cuando se quiere enseñar en una única pantalla el estado de varios componentes.

Además, el entorno utilizado es AWS Academy Learner Lab, que tiene credenciales temporales, permisos limitados y recursos que deben minimizarse para evitar consumo innecesario. 

Por ello se necesita una solución de observabilidad que sea fácil de levantar, reproducible, compatible con el laboratorio y que no incremente de forma significativa la infraestructura desplegada en AWS.

Las necesidades principales son:

- Debe funcionar con AWS Academy Learner Lab.
- Debe reutilizar los logs y métricas que ya genera AWS mediante CloudWatch.
- No debe requerir crear servicios gestionados adicionales complejos dentro de AWS.
- Debe ser fácil de ejecutar desde el entorno local del alumno.
- Debe permitir verificar backend, Kong, frontend, ECS y RDS desde una interfaz visual.
- Debe ser documentable y reproducible por cualquier miembro del equipo.
- Debe evitar la exposición de credenciales en el repositorio.

## Decisión

Se decide utilizar Grafana Open Source ejecutado localmente con Docker Compose y configurado con un datasource de Amazon CloudWatch.

La opción elegida es Grafana local + CloudWatch, porque permite visualizar logs y métricas reales del despliegue en AWS sin crear un servicio adicional gestionado dentro del laboratorio. Grafana se ejecuta en el ordenador del alumno, mientras que los datos consultados proceden de CloudWatch en la cuenta temporal de AWS Academy.

La integración se realiza mediante:

- Servicio `grafana` en `docker-compose.yml`.
- Archivo de provisioning `grafana/provisioning/datasources/cloudwatch.yml`.
- Credenciales temporales del Learner Lab montadas deben de estar en `~/.aws/credentials`.
- Datasource llamado `CloudWatch-AWS-Academy`.
- Logs de ECS disponibles en:
  - `/ecs/backend-web-backend`
  - `/ecs/backend-web-kong`
  - `/ecs/backend-web-frontend`
- Métricas de ECS mediante `ECS/ContainerInsights`.
- Métricas de RDS mediante `AWS/RDS`.

## Consecuencias

### Positivas

- Se mejora la observabilidad del proyecto sin modificar la arquitectura principal de AWS.
- Se aprovechan los log groups y métricas ya existentes en CloudWatch.
- La demostración del proyecto es más clara, ya que se pueden enseñar logs y métricas desde `http://localhost:3000`.
- No se despliega un Grafana permanente en AWS, reduciendo complejidad y consumo de recursos.
- La configuración queda versionada mediante archivos de Docker Compose y provisioning.
- La solución es compatible con el enfoque de aprendizaje de AWS Academy.
- Permite detectar errores del backend, comprobar tráfico en Kong y revisar actividad del frontend.

### Negativas

- Depende de que las credenciales temporales de AWS Academy estén actualizadas.
- Si el Learner Lab se reinicia, puede ser necesario actualizar `.aws/credentials` y reiniciar Grafana.
- Grafana local no almacena por sí mismo los logs; solo consulta CloudWatch.
- Hay una curva de aprendizaje inicial para distinguir consultas de logs y consultas de métricas en Explore.
- Las consultas de CloudWatch Logs Insights pueden tener coste si se usan rangos temporales demasiado amplios.

## Alternativas consideradas

### 1. Usar únicamente la consola de AWS CloudWatch

- Positivo: no requiere añadir ningún componente adicional.
- Positivo: está disponible directamente desde AWS.
- Negativo: es menos cómodo para una presentación del proyecto.
- Negativo: obliga a navegar entre varios servicios y pantallas de AWS.
- Negativo: no permite construir dashboards tan claros para backend, Kong, frontend, ECS y RDS en una sola vista.

### 2. Amazon Managed Grafana

- Positivo: es un servicio gestionado por AWS.
- Positivo: se integra de forma natural con CloudWatch.
- Negativo: puede no estar habilitado o puede estar limitado en AWS Academy Learner Lab.
- Negativo: puede requerir configuración adicional de autenticación.
- Negativo: añade otro recurso gestionado con posible impacto en costes y permisos.

### 3. Grafana Open Source local conectado a CloudWatch

- Positivo: se ejecuta con Docker Compose y no requiere crear infraestructura adicional en AWS.
- Positivo: permite consultar logs y métricas reales de AWS.
- Positivo: es fácil de parar, reiniciar y borrar.
- Positivo: encaja bien con el entorno de laboratorio y con la documentación del proyecto.
- Negativo: requiere mantener actualizadas las credenciales temporales del Learner Lab.

### 4. Grafana desplegado dentro de ECS

- Positivo: quedaría integrado dentro de la infraestructura cloud.
- Negativo: aumenta la complejidad de Terraform, red, seguridad, almacenamiento y exposición pública.
- Negativo: consume recursos del laboratorio.
- Negativo: no es necesario para el alcance del proyecto.

