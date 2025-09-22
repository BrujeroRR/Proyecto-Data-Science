
# Uber NCR Bookings — ETL + EDA **paso a paso**

Este repositorio acompaña la entrega de Coderhouse mostrando **cada proceso** aplicado al dataset.

## Estructura
- `ProyectoDSParte-Bebo-ETL-EDA-paso-a-paso.ipynb` → Notebook con **bitácora** y gráficos.
- `ncr_ride_bookings.csv` → Dataset original.
- `ncr_ride_bookings_clean.csv` → Generado por el ETL en el notebook.

## Pipeline (resumen de pasos)
1. **Carga** y *data health check* (shape, `info()`, nulos, duplicados).
2. **Trim/Normalización** de texto (Title Case) en `Vehicle Type`, `Payment Method`, `Pickup/Drop`.
3. **`Booking Status`**: mapeo consistente (Completed, Cancelled, Cancelled By Driver/Customer, No Car Available, Incomplete).
4. **Fechas**: parseo `Date` + `Time` → `datetime` y *features* (`year`, `month`, `day`, `hour`, `weekday`).
5. **Numéricos**: coerción segura a `float` y **saneo** de negativos.
6. **Outliers**: **winsorize** p1–p99 en `Ride Distance` y `Booking Value`.
7. **Duplicados**: drop por `Booking ID` (keep first).
8. **Features**: `value_per_km`, `trip_bucket` (quantiles), `is_peak` (7–9 & 18–20), `is_cancelled`.
9. **Export**: `ncr_ride_bookings_clean.csv`.
10. **EDA**: barras por estado, histograma de distancia, boxplot valor×vehículo, scatter valor~distancia, heatmap hora×estado.

> La **bitácora** con el *antes/después* de cada paso se genera dentro del notebook (`show_log()`).
