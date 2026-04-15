# ADR-0006: Integración Continua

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

En el proyecto es necesario garantizar la calidad del código antes de integrarlo en ramas importantes como develop y main. Además, se busca un equilibrio entre velocidad de desarrollo y nivel de validación.

Para ello, se requiere un sistema de Integración Continua (CI) que automatice la ejecución de validaciones cada vez que se abre una Pull Request (PR), evitando errores humanos y asegurando estándares mínimos de calidad.

Los procesos de CI consisten en una serie de pasos automáticos que se ejecutan al abrir una PR. 

En nuestro caso, el flujo incluye:

- Descarga del código del repositorio.
- Configuración del entorno con Python 3.10.
- Instalación de dependencias del backend mediante pip.
- Ejecución de herramientas de validación y testing.

Dependiendo de la rama destino (develop o main), se ejecutan distintos niveles de validación.

## Decisión

Se decide utilizar GitHub Actions como herramienta de Integración Continua.
Para ello se decide definir workflows automáticos dentro del repositorio que se ejecutan al abrir una Pull Request.

Se utilizaran 2 estrategias de validación según el tipo de Pull Request.

### Estrategia de validación:

- Pull Request hacia develop:
  - Se ejecuta unas comprobaciones rápidas con tests unitarios con Pytest y se aplica un formateo de código con Black.

- Pull Request hacia main:
  - Se ejecuta una validación más compleja para asegurar la calidad final del código con tests unitarios con Pytest, test End-to-End(E2E) con Pytest y se aplica un formateo de código con Black.

### Comportamiento del sistema

- Las validaciones se ejecutan automaticamente al abrir una Pull Request hacia develop o main.
- En el caso de que alguna validación falle, la PR se marca como fallida.
- No se permite hacer merge hasta que todas las validaciones pasen correctamente.

### Herramientas utilizadas

- GitHub Actions: orquestación de workflows
- actions/checkout: descarga del código
- actions/setup-python: configuración de Python 3.10
- pip: instalación de dependencias
- Black: formateo de código
- Pytest: ejecución de tests

## Consecuencias

### Positivas

- Mejora de la calidad del código de forma automática.
- Detección temprana de errores antes de integrar cambios.
- Estandarización del formato del código.
- Reducción de errores en producción.
- Flujo de desarrollo más seguro y controlado.

### Negativas

- Aumento del tiempo necesario para validar cambios en PR hacia main.
- Dependencia de la infraestructura de CI (GitHub Actions).
- Posibles bloqueos en el flujo de trabajo si los tests fallan frecuentemente.

## Alternativas consideradas

1. Ejecutar todos los checks en todas las ramas:
- Rechazado por ralentizar excesivamente el desarrollo diario.
2. No utilizar CI y hacer validaciones manuales:
- Rechazado por ser propenso a errores humanos y falta de consistencia.
3. Usar otras herramientas de CI (GitLab CI, Jenkins):
- Rechazado por mayor complejidad de configuración y menor integración directa con el repositorio en GitHub.
