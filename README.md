# Hotel Booking Demand — Análisis de cancelaciones

Proyecto integrador individual de Análisis de Datos — Tecnicatura Universitaria en Programación (UTN), 2026.

Análisis de **119.390 reservas** reales de dos hoteles de Portugal (City Hotel y Resort Hotel, jul 2015 – ago 2017) para identificar **qué factores se asocian a la cancelación** y cómo se comporta la demanda efectiva.

**Stack:** Python · pandas · matplotlib · Databricks (notebook, dashboard con widgets y agente Genie)

## Qué incluye
- **Limpieza documentada:** nulos, duplicados, tipos y valores imposibles. Cada decisión está justificada con hipótesis y evidencia (por ejemplo, los 32.020 duplicados se conservaron porque corresponden mayormente a reservas grupales).
- **6 preguntas de análisis** con tasas, correlación, series de tiempo y descomposición estacional.
- **Dashboard** con KPIs y filtros por hotel y año.

## Hallazgos principales
| Factor | Resultado |
|---|---|
| Anticipación | La cancelación sube del 9,6 % (0–7 días) al 67,7 % (más de un año) |
| Segmento | Groups cancela el 61,1 %; Direct y Corporate, entre 15 % y 19 % |
| Depósito | Non Refund se cancela en un 99,4 %: refleja el canal de agencias, no una causa |
| Clientes que repiten | 14,5 % de cancelación contra 37,8 % de los nuevos |

## Dataset
[Hotel Booking Demand — Kaggle](https://www.kaggle.com/datasets/jessemostipak/hotel-booking-demand)

## Cómo verlo
Abrí `hotel_booking_analysis.ipynb`: GitHub lo muestra con el código, las tablas y los gráficos.
