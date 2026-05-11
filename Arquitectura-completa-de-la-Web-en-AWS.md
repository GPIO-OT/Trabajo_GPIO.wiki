# Arquitectura completa de la Web en AWS
## Introducción
Este documento tiene como objetivo la documentación completa de la arquitectura de la web en AWS siendo una evolución de la arquitectura inicial explicada en [ADR‐0007](https://github.com/GPIO-OT/Trabajo_GPIO/wiki/ADR%E2%80%900007:-Despliegue-y-componentes-de-AWS).

## Composición de la web
La web está compuesta por:
* Frontend web
* Kong API Gateway
* Backend desplegado en contenedores
* Base de datos MySQL en RDS

A continuación, se puede observar una imagen de la arquitectura completa para entender su funcionamiento:
<img width="737" height="496" alt="image" src="https://github.com/user-attachments/assets/367133b6-124c-41b0-aef6-4b8cdbb36aef" />

## Red y conectividad
* VPC (aws_vpc.main) con DNS habilitado
* Subredes públicas (aws_subnet.public): Dos subredes en diferentes zonas de disponibilidad, con IPs públicas automáticas y enrutamiento a través del Internet Gateway.
* Subredes privadas (aws_subnet.private): Dos subredes sin IPs públicas (no son accesibles directamente desde Internet), con salida a Internet a través de NAT Gateways.
* Internet Gateway (aws_internet_gateway.main): Permite la comunicación con internet para las subredes públicas.
* NAT Gateways  (aws_nat_gateway.main): Uno por cada subred pública. Permiten a los recursos en subredes privadas puedan comunicarse con internet, sin que lo tengan que hacer directamente.
* Route Tables: Tabla pública (ruta 0.0.0.0/0) que redirige el tráfico hacia el Internet Gateway. Tablas privadas (ruta 0.0.0.0/0) redirige el tráfico hacia el NAT Gateway correspondiente.

## Seguridad
Se han creado los siguientes Security Groups para los componentes:
* Security Group alb para el ALB público (puerto 80) 
* Security Group kong para Contenedor Kong. El Kong API Gateway no es accesible directamente desde Internet
* Security Group frontend para el Frontend, que se publica mediante el ALB público.
* Security Group backend para el Backend. Permite tráfico únicamente desde el ALB interno, dejando al Backend aislado del exterior
* Security Group backend_alb para el ALB interno. Permite tráfico desde el Kong API Gateway y el Frontend
* Security Group ecs_instances para instancias EC2 del clúster. Solo reglas de salida (todo el tráfico)
* Security Group rds para la Base de datos MySQL. Hace que la base de datos solo se comunique con el Backend

## Almacenamiento y Datos
* Repositorios ECR: los tres repositorios Backend, Kong, Frontend para almacenar las imágenes Docker. Tienen escaneo automático de vulnerabilidades y borrado forzado
* RDS MySQL: se despliega una instancia MySQL en RDS, con la siguiente configuración:

|Característica | Valor|
|-- | --|
|Motor | MySQL 8.0|
|Tipo | db.t3.micro|
|Multi-AZ | Sí|
|Almacenamiento | 20 GB|
|Backups | 7 días|
|Acceso público | No|

* ECS y EC2: 
  * Cluster ECS (aws_ecs_cluster.main): ejecución de contenedores
  * Launch Template (aws_launch_template.ecs): AMI oficial de ECS optimizada
  * EC2 Auto Scaling Group (aws_autoscaling_group.ecs): Capacidad fija de 3 instancias (deseada, mínima, máxima).
  * Capacity Provider (aws_ecs_capacity_provider.main): Gestiona el escalado automático
  * Task Definition - tres definiciones (awsvpc):
    * backend: CPU 256, memoria 384
    * kong: CPU 256, memoria 768
    * frontend: CPU 256, memoria 256

## Balanceo de Carga
ALB público (aws_lb.main): 
* Punto de entrada de la web desde Internet (puerto 80)
* Target groups:
  * frontend-tg: puerto del frontend, health check en /
  * kong-tg: puerto de Kong, health check en /gateway/alive
* Listener principal (aws_lb_listener.http): por defecto reenvía al target group de frontend
* Regla adicional (aws_lb_listener_rule.gateway_to_kong): Para rutas que coinciden con /gateway o /gateway/*, redirige al target group de Kong (prioridad 20)
ALB interno (aws_lb.backend_internal):
* Privado (aísla el backend)
* Target group backend-tg con health check en var.backend_health_check_path
* Listener en puerto backend_container_port que reenvía al backend

## Configuración de Kong (API Gateway)
Funciones: Autenticación, Autorización, Auditoría
Características: CPU 256, memoria 768

## Logs y Monitorización
Cada servicio tiene su propio grupo de logs, con una retención de 30 días:
* Frontend: /ecs/project-frontend
* Kong: /ecs/project-kong
* Backend: /ecs/project-backend


