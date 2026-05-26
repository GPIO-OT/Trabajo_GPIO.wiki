# ADR-0005: Tests de código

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

En el proyecto es necesario asegurar la calidad del código y detectar errores lo antes posible durante el desarrollo.

Para ello, se definen distintos tipos de tests que permiten validar el comportamiento del sistema en diferentes niveles:

- Tests unitarios que verifican el correcto funcionamiento de componentes individuales del código.
- Tests End-to-End (E2E) que validan el comportamiento completo del sistema desde el punto de vista del usuario.

Además, se utiliza una herramienta de formateo de código (Black) para garantizar consistencia en el estilo.

Se busca un equilibrio entre rapidez en el desarrollo y nivel de validación del código, evitando procesos innecesariamente lentos en fases tempranas, pero asegurando un control más exhaustivo en fases finales.

## Decisión

El equipo decide usar una estrategia de testing basada en distintos niveles de validación.

### Tipos de tests utilizados

- Tests unitarios:
  - Implementados con Pytest.
  - Validan funcionalidades aisladas del sistema.
  - Son rápidos de ejecutar.
- Tests End-to-End (E2E):
  - Implementados también con Pytest.
  - Simulan flujos completos del sistema.
  - Tienen mayor coste de ejecución.
- Formateo de código:
  - Se utiliza Black para asegurar un estilo de código uniforme.

### Estrategia de ejecución

Se establecen dos niveles de validación:

- Validación básica (rápida):
  - Tests unitarios
  - Black
- Validación completa (exhaustiva):
  - Tests unitarios
  - Tests E2E
  - Black

La validación básica permite comprobar rápidamente que el código cumple unas condiciones mínimas, mientras que la validación completa garantiza un mayor nivel de calidad y robustez del sistema.


### Comportamiento del sistema

- Todos los tests deben ejecutarse en un entorno controlado con Python 3.10.
- Las dependencias del proyecto deben instalarse previamente mediante pip.
- Si algún test falla o el código no cumple el formato establecido, se considera que el código no es válido hasta su corrección.


## Consecuencias

### Positivas

- Mejora de la calidad del código.
- Detección temprana de errores.
- Mayor confianza en los cambios realizados.
- Cobertura de diferentes niveles del sistema (unitario y funcional).
- Consistencia en el formato del código gracias a Black.
- Reducción de errores en fases finales del desarrollo.

### Negativas

- Incremento del tiempo de ejecución en validaciones completas.
- Mayor esfuerzo inicial para mantener tests actualizados.
- Complejidad adicional al mantener tests E2E.
- Posibles falsos negativos si los tests no están bien diseñados.


### Alternativas consideradas

1. únicamente tests unitarios:
- Rechazado por no cubrir el comportamiento completo del sistema.

2. Usar únicamente tests E2E:
- Rechazado por ser más lentos y difíciles de mantener.

3. No utilizar formateo automático de código:
- Rechazado por generar inconsistencias en el estilo del código.

4. Ejecutar siempre todos los tests:
- Rechazado por aumentar innecesariamente el tiempo en validaciones rápidas.


