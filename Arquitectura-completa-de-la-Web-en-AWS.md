# Arquitectura completa de la Web en AWS
## Introducción
Este documento tiene como objetivo la documentación completa de la arquitectura de la web en AWS siendo una evolución de la arquitectura inicial explicada en [ADR‐0007](https://github.com/GPIO-OT/Trabajo_GPIO/wiki/ADR%E2%80%900007:-Despliegue-y-componentes-de-AWS).

## Composición de la web
La web está compuesta por:
* Frontend web
* Kong API Gateway
* Backend desplegado en contenedores
* Base de datos MySQL en RDS

A continuación, se puede observar una imagen de la arquitectura completa:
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
* 

