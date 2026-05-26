# ADR-0007: Despliegue y componentes de AWS

## Índice
- [Estado](#Estado)
- [Contexto](#Contexto)
- [Decisión](#Decisión)
- [Consecuencias](#Consecuencias)
- [Alternativas consideradas](#Alternativas-consideradas)

## Estado

* Estado: Aceptado

* Fecha: 2026-04-14

* Responsables de la decisión: Equipo de desarrollo

## Contexto

El proyecto requiere una infraestructura escalable, reproducible y automatizada para desplegar un backend basado en contenedores Docker junto con una base de datos relacional.

En el entorno local, el despliegue se realizaba mediante Docker, incluyendo un contenedor para la base de datos MySQL que se inicializaba desde cero. Sin embargo, este enfoque presenta limitaciones en cuanto a escalabilidad, mantenimiento y monitorización en producción.

Se plantea el uso de AWS como proveedor cloud, utilizando Terraform como herramienta de infraestructura para automatizar el despliegue.

Las necesidades principales son:

- Desplegar un backend en contenedores Docker.
- Disponer de una base de datos relacional gestionada.
- Implementar balanceo de carga.
- Garantizar escalabilidad y alta disponibilidad.
- Monitorizar logs y sistema.


## Decisión

El equipo decide adoptar una arquitectura basada en AWS, desplegada mediante Terraform, orientada a contenedores y servicios gestionados, con el objetivo de garantizar escalabilidad, automatización y facilidad de despliegue.

### Arquitectura en AWS

1. Capa de entrada (Load Balancer)
- Balanceador de carga (Elastic Load Balancer):
  - Actúa como punto de entrada único al sistema.
  - Expone el servicio mediante HTTP.
  - Distribuye las peticiones entrantes entre las instancias del backend.
  - Permite desacoplar cliente y servicio.

2. Capa de computación (ECS + EC2)
- Cluster ECS
  - Se utiliza ECS (Elastic Container Service) para manejar contenedores Docker.
  - Permite simular un entorno de ejecución similar a Docker local, pero en AWS.
  - Contiene los servicios del backend (posibilidad de escalar a múltiples servicios).

- Auto Scaling Group (ASG) en EC2

  El cluster ECS se apoya en un Auto Scaling Group, que define:
  - Tipo de instancia (microprocesador)
  - Recursos (CPU y memoria)
  - Sistema operativo
  - Rol de la instancia (IAM Role)
  - Capacidad mínima y máxima (escalado automático)
  - SSH Key Pair (para acceso y conexión con repositorios)
  - Asociación a subredes (red interna)

  Esto permite:
  - Escalar horizontalmente añadiendo o eliminando instancias.
  - Ajustar la capacidad según la carga del sistema.


3. Capa de contenedores (ECS Task & Service)

- Task Definition

  Define cómo se ejecuta el contenedor del backend:

  - Arquitectura del sistema operativo.
  - Tipo de red.
  - Recursos asignados:
    - CPU.
    - Memoria (configurada a 512MB).
  - Roles y permisos de ejecución.
  - Imagen Docker del backend (almacenada en ECR).

- ECS Service
  - Mantiene el número deseado de tareas (contenedores) en ejecución.
  - Gestiona la disponibilidad del backend.
  - Permite escalado automático.
  - Se integra con el Load Balancer.

4. Capa de datos (RDS / Aurora)

  Se utiliza RDS (Relational Database Service) con motor MySQL (Aurora compatible)

  Características principales:

  - Motor: MySQL 8.0
  - Tipo de instancia: db.t3.micro
  - Almacenamiento: 20GB (gp2)
  - Backups automáticos (retención de 7 días)
  - Acceso privado (no expuesto a internet)
  - Monitorización integrada

  Diferencias respecto a Docker local:

  - En local: base de datos en contenedor Docker inicializada desde cero.
  - En AWS: base de datos gestionada, más robusta y monitorizable.

5. Monitorización (CloudWatch)

Uso de CloudWatch Logs para:

- Registro de logs del backend
- Monitorización del balanceador de carga
- Permite análisis y diagnóstico del sistema


6. Seguridad y red

Security Groups

- Load Balancer:
  - Permite tráfico HTTP desde internet (puerto 80)
- ECS:
  - Solo acepta tráfico proveniente del Load Balancer
- RDS:
  - Solo permite conexiones desde ECS
  - Puerto habilitado: 3306 (MySQL)

Subnet Group

- Se utilizan subredes por defecto dentro de la VPC


### Despliegue con Terraform

Estructura de archivos:

- variables.tf
  - Definición de variables configurables del sistema.
- main.tf
  - Despliegue completo de la infraestructura:
    - Security Groups.
    - Cluster ECS.
    - Servicios backend.
    - Base de datos RDS.
- outputs.tf
  - Exporta información relevante:
    - DNS del balanceador (URL pública).
    - Endpoint de la base de datos.
    - URL de la imagen en ECR.
- push-backend.sh
  - Script para:
    - Construir la imagen Docker del backend.
    - Subirla al repositorio ECR.

### Plan de despliegue

1. Configuración de variables en variables.tf.

2. Ejecución del script push-backend.sh para publicar la imagen.

3. Ejecución de Terraform:
- terraform init
- terraform plan
- terraform apply

4. Creación automática de:
- Infraestructura completa.
- Cluster ECS.
- Servicios backend.
- Base de datos.

5. Obtención de endpoints mediante outputs.tf

### Despliegue continuo (CD)

Además del despliegue inicial de infraestructura con Terraform, el proyecto dispone de un proceso de despliegue continuo automatizado mediante GitHub Actions.

#### Funcionamiento
El workflow de CD se ejecuta automáticamente cuando se realiza un push sobre la rama main.

Su objetivo no es crear infraestructura nueva, sino actualizar la aplicación desplegada en AWS.

El proceso realiza las siguientes acciones:
1. Descarga el código del repositorio.
2. Se autentica en AWS mediante credenciales almacenadas como secretos de GitHub.
3. Construye las imágenes Docker del backend, frontend y Kong.
4. Publica dichas imágenes en Amazon ECR.
5. Fuerza un nuevo despliegue de los servicios ECS para que descarguen la versión más reciente de las imágenes.
6. Espera a que los servicios queden estables.

#### Alcance del CD
Este despliegue continuo actúa únicamente sobre los contenedores y servicios ya existentes en AWS.

No ejecuta `terraform apply`, por lo que:
- Los cambios en el código de la aplicación sí se despliegan automáticamente.
- Los cambios en la infraestructura definida en `main.tf` no se aplican automáticamente.
- Si se modifica la infraestructura, es necesario ejecutar Terraform manualmente.

#### Ventajas
- Automatiza la publicación de nuevas versiones.
- Reduce el despliegue manual de cambios de aplicación.
- Mantiene actualizado el entorno desplegado tras cambios en `main`.

### Prueba del sistema

El despliegue del sistema proporciona:

- Un DNS público accesible (Load Balancer).
- Backend operativo en ECS.
- Conexión funcional con la base de datos RDS.

La validación se realiza accediendo a la URL pública y verificando el funcionamiento del servicio.


### Escalabilidad y elasticidad

La solución es escalable gracias a:

- Auto Scaling Group (ASG):
  - Ajusta dinámicamente el número de instancias EC2
- ECS Service:
  - Mantiene y escala contenedores automáticamente
- Load Balancer:
  - Distribuye la carga entre instancias disponibles
- RDS:
  - Permite escalado vertical y gestión automatizada


### Costes de la solución

Los principales costes provienen de:

- Instancias EC2 (ASG)
- Ejecución de contenedores en ECS
- Balanceador de carga
- Instancia RDS (db.t3.micro)
- Almacenamiento (EBS y RDS)
- Transferencia de datos
- CloudWatch Logs

Se han seleccionado configuraciones de bajo coste para entornos de desarrollo, optimizando el uso de recursos.



## Consecuencias

### Positivas

- Infraestructura reproducible mediante Terraform
- Alta escalabilidad y elasticidad
- Separación clara entre servicios (backend y base de datos)
- Mejora en monitorización (CloudWatch)
- Reducción de mantenimiento en base de datos (RDS gestionado)
- Despliegue automatizado desde local

### Negativas

- Mayor complejidad frente a Docker local
- Coste económico en AWS
- Dependencia del proveedor cloud
- Curva de aprendizaje de AWS y Terraform
- Necesidad de gestión de permisos y roles


## Alternativas consideradas

1. Docker Compose en servidor único:
- Más simple pero no escalable ni tolerante a fallos

2. Base de datos en contenedor Docker:
- Menor coste pero sin monitorización ni alta disponibilidad

3. Kubernetes (EKS):
- Más potente pero excesivo para el alcance del proyecto

4. Despliegue manual sin Terraform:
- Menos automatización y mayor riesgo de errores







