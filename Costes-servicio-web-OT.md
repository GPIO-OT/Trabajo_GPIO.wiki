# Costes del servicio web de Operación Triunfo

## Estado
* Estado: Aceptado
* Fecha: 2026-05-11
* Responsables de la decisión: Equipo de desarrollo

## Introducción
El presente informe detalla los costes totales para el servicio web de votación de Operación Triunfo durante 7 años. El cálculo del coste tendrá en cuenta los siguientes apartados:
* Empleados de la empresa: los cuatro fundadores más gestoría externa
* Licencias del software utilizado
* Infraestructura Cloud


A continuación, se detallan los costes desglosados para el primer año. Al final, se calculan los costes totales para todos los años
## Costes de RRHH
La empresa está formada por 4 socios: cada uno cobra 2000€ brutos mensuales (equivalente a 1500€ netos mensuales). Incluyendo Seguridad Social, cotizaciones, etc., el coste de cada empleado asciende a 2600€ mensual.
Gastos de electricidad más internet de, aproximadamente, 182,63€ anuales (0.5€ diarios) para cada empleado.
Se contrata una gestoría externa con un coste de 3000€ anual.

|                                             | Empleado 1 | Empleado 2 | Empleado 3 | Empleado 4 | Gestoría externa | Total     
|---------------------------------------------|------------|------------|------------|------------|------------------|-----------
| Salario neto mensual                        | 1500       | 1500       | 1500       | 1500       |                  | 6000      
| Salario bruto mensual                       | 2000       | 2000       | 2000       | 2000       |                  | 8000      
| Coste salario empresa mensual               | 2600       | 2600       | 2600       | 2600       |                  | 10400     
| Otros costes (electricidad, internet) Anual | 182,63     | 182,63     | 182,63     | 182,63     |                  | 730,50          
| Coste empresa anual                         | 31382,63   | 31382,63   | 31382,63   | 31382,63   | 3000             | 128530,50 

## Github CI/CD
* Una cuenta Github Team para cada empleado
* Cada cuenta cuesta 4 dólares (3.39€)
* La cantidad de minutos mensuales para CI/CD son suficientes con este tipo de cuenta. En principio, no será necesario pagar un extra.

|               | Licencia Github Team | Total  
|---------------|----------------------|--------
| Coste mensual | 3,39                 | 13,56  
| Coste anual   | 40,68                | 162,72 

## Costes AWS
* Gasto diario en producción de 2.5 dólares (2.12€)
* Servidor de desarrollo para realizar pruebas e investigar nuevas funcionalidades:   2.5 dólares mensuales (2.12€). Es significativamente más barato que el de producción porque no es necesario mantenerlo activo.
* En temporada de programa, se almacenarán alrededor de 150 millones de logs, por lo que aumentará el coste de su ingesta y almacenamiento a 125 dólares (106.04€).

|              | Consumo producción | Consumo desarrollo | Almacenamiento Logs | Total  |
|--------------|--------------------|--------------------|---------------------|--------|
| Coste diario | 2,12               | 0,071              | 0,29                | 2,48   |
| Coste anual  | 774,33             | 25,81              | 106,04              | 906,18 |


Gráfica con los costes por servicio:

<img width="662" height="432" alt="image" src="https://github.com/user-attachments/assets/82e911f2-3ab1-4baf-8ec2-7bebc1f8ba94" />



# Otros costes operativos
* Docker Team: 15 dólares mensuales por usuario (12.72€)
* Kong Konnect: 105 dólares mensuales (89.07€)
* Dominio web .com: 15€ anuales
* Herramientas de IA para cada desarrollador: 19 dólares (16,12€)
* Los para desarrollo serán con licencia gratuita. Para monitorizar, se utilizará el plan gratuito de Grafana

|               | Licencia Docker Team | Licencia Kong Konnect | Dominio web .com | Herramientas IA | Total   |
|---------------|----------------------|-----------------------|------------------|----------------|---------|
| Coste mensual | 12,72                | 89,07                 |                  | 90,03          | 229,98  |
| Coste anual   | 152,64               | 1068,84               | 15               | 1080,36        | 2774,76 |

## Coste total anual
* Cada año hay un incremento salarial del 2%
* Cada año se incrementa un 3% el coste de las herramientas

|Año        |Coste salarial estimado|Coste herramientas|Coste    |
|-----------|-----------------------|------------------|---------|
|1          |128530,50              |3843,66           |132374,16|
|2          |131101,11              |3958,97           |135060,08|
|3          |133723,13              |4077,74           |137800,87|
|4          |136397,59              |4200,07           |140597,67|
|5          |139125,55              |4326,07           |143451,62|
|6          |141908,06              |4455,86           |146363,91|
|7          |144746,22              |4589,53           |149335,75|
|Coste total|955532,16              |29451,91          |984984,07|
