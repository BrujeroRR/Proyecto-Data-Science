# Proyecto Data Science — Uber NCR

Este repositorio contiene la entrega del curso de **Data Science en Coderhouse**.  
El objetivo es practicar un proceso **ETL + EDA** sobre un dataset de viajes tipo Uber.

---

## 📌 ETL (Extracción, Transformación y Carga)
1. Importación del dataset 
2. Limpieza de texto y normalización de categorías.
3. Unificación de valores de `Booking Status`.
4. Conversión de columnas de fecha/hora → `datetime`, `hour`, `weekday`.
5. Conversión de numéricos y tratamiento de valores nulos
  
8. Nuevas columnas:
   - `DiaSemana` (Lunes, Martes…)
   - `(horas pico 7–9 / 18–20)
   - (valor por km)

---

## 📊 EDA (Análisis Exploratorio de Datos)

### 1. Pedidos por día de la semana
- **Qué muestra:** conteo de viajes Lunes a Domingo.
- **Insight:** los pedidos son relativamente parejos entre días, sin grandes diferencias.

### 2. Pedidos por hora del día
- **Qué muestra:** evolución de viajes a lo largo del día (línea / área).
- **Insight:** picos claros en horas de entrada/salida laboral (7–9 y 18–20 hs).

### 3. Distribución de Ride Distance
- **Qué muestra:** histograma, KDE y boxplot de distancias.
- **Insight:** la mayoría de viajes son cortos/medios; existen outliers de viajes largos.

### 4. Vehicle Type × Booking Status
- **Qué muestra:** cantidad de viajes según vehículo, coloreado por estado.
- **Insight:** permite ver si algún tipo concentra más cancelaciones.

---

## 🚀 Cómo usar
1. Abrir el notebook en **Google Colab** (`ProyectoDSParte-Bebo-ETL-EDA-paso-a-paso.ipynb`).
2. Cargar el dataset `ncr_ride_bookings.csv` en la misma carpeta.
3. Ejecutar todas las celdas → se genera `ncr_ride_bookings_clean.csv`.
4. Revisar los gráficos y conclusiones.

---

## 📈 Próximos pasos
- Modelar probabilidad de cancelación.
- Analizar diferencias de demanda por vehículo y método de pago.
- Agregar mapas con zonas de mayor demanda (si hubiera coordenadas).

