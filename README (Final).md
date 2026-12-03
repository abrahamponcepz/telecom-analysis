# Análisis de clientes de ConnectaTel

## Objetivo del proyecto

Analizar el comportamiento de los clientes de ConnectaTel, una empresa de telecomunicaciones en Latinoamérica, utilizando información registrada hasta 2024. El proyecto busca construir un perfil estadístico de los usuarios, identificar patrones de consumo y valores atípicos, y segmentar a los clientes por edad y nivel de uso. Los resultados sirven como base estratégica para proponer acciones de retención, optimización de paquetes comerciales y oportunidades de crecimiento en el mercado.

## Datasets utilizados

El análisis se apoya en tres archivos CSV principales:

| Archivo | Contenido y uso |
|---|---|
| `plans.csv` | Catálogo de planes: precio, minutos y GB incluidos, así como costos por consumo adicional. |
| `users_latam.csv` | Información demográfica y de cuenta de los clientes: edad (`age`), ciudad (`city`), fecha de registro, plan contratado y datos de cancelación (`churn`). |
| `usage.csv` | Registros transaccionales de uso de los servicios, incluyendo llamadas, duración en minutos y mensajes asociados a cada usuario. |

Los archivos se cargan originalmente desde las rutas `/datasets/plans.csv`, `/datasets/users_latam.csv` y `/datasets/usage.csv`. Para reproducir el análisis, conserva estos nombres y adapta las rutas en el notebook a la ubicación local o en la nube donde almacenes los CSV.

## Etapas del análisis

1. **Carga y exploración:** importación de `pandas`, `seaborn` y `matplotlib`; carga de los tres datasets y revisión inicial de dimensiones y tipos de datos (`head()`, `shape()`, `info()`).
2. **Calidad de datos:** auditoría de valores nulos y proporciones faltantes; revisión de estadísticas descriptivas y valores únicos para detectar sentinels e inconsistencias.
3. **Fechas y limpieza:** estandarización de fechas y revisión del horizonte temporal (hasta 2024). Tratamiento de valores sentinel (`-999` en edad y `?` en ciudad), así como identificación de fechas nulas y registros con fechas futuras (año 2026).
4. **Tratamiento de nulos por tipo de registro:** conservación estratégica de nulos en campos dependientes del tipo de evento (llamadas vs. mensajes) para evitar sesgos por imputación artificial.
5. **Resumen de uso por usuario:** agregación de registros por `user_id` para calcular total de mensajes, cantidad de llamadas y minutos acumulados (`cant_minutos_llamada`), consolidando el perfil en `user_profile`.
6. **Estadística descriptiva y visualización:** análisis de distribuciones numéricas, preferencia de planes y elaboración de histogramas por edad y métricas de consumo.
7. **Detección de valores atípicos:** evaluación mediante diagramas de caja (boxplots) y método IQR, identificando valores extremos significativos en los minutos de llamada.
8. **Segmentación de clientes:** clasificación por nivel de uso (`Bajo uso`, `Uso medio`, `Alto uso`) y por rangos etarios (`Joven`, `Adulto`, `Adulto Mayor`).
9. **Análisis ejecutivo y recomendaciones:** síntesis de hallazgos clave, detección de oportunidades comerciales por segmento y propuestas de ampliación del estudio.

## Requisitos

- Python 3
- Jupyter Notebook o Google Colab
- Bibliotecas:
  - `pandas`
  - `numpy`
  - `seaborn`
  - `matplotlib`

En Google Colab puedes instalar las dependencias necesarias ejecutando:

```python
!pip install pandas numpy seaborn matplotlib
```

## Cómo ejecutar el notebook

### Opción 1: Google Colab

1. Sube el notebook a tu repositorio de GitHub.
2. Abre Google Colab y selecciona **Archivo → Abrir notebook → GitHub**.
3. Selecciona tu repositorio y el archivo del proyecto.
4. Sube los tres archivos CSV a la sesión de Colab o monta tu unidad de Google Drive.
5. Actualiza las rutas de `pd.read_csv()` en la primera sección del notebook para que apunten a la ubicación real de los archivos:

   ```python
   plans = pd.read_csv('data/plans.csv')
   users = pd.read_csv('data/users_latam.csv')
   usage = pd.read_csv('data/usage.csv')
   ```

6. Ejecuta todas las celdas en orden mediante **Entorno de ejecución → Ejecutar todas**.

---

## Análisis ejecutivo

### ⚠️ Problemas detectados en los datos

- **Valores nulos críticos:** El **88%** de los registros carece de información en la columna `churn` y un **11%** presenta valores faltantes en la columna `city`.
- **Valores atípicos extremos (Outliers):** Se identificaron valores excesivos en la columna `cant_minutos_llamada`, alejados significativamente de la distribución normal del resto de los usuarios.
- **Sentinels e inconsistencias temporales:**
  - En `age`: se detectó el valor sentinel `-999` en **55 entradas**.
  - En `city`: se identificó el carácter `?` como valor sentinel en **96 entradas**.
  - En el dataframe `usage`: se encontraron **40 registros con fechas futuras (año 2026)** fuera del periodo de estudio y **40 registros con fechas nulas**.

### 🔍 Segmentos por Edad

- **Segmento principal (Adultos, 30–60 años):** Representa el **50.45%** de la base total de usuarios, consolidándose como el grupo de mayor relevancia actual para la empresa y el foco principal para estrategias comerciales y de retención.
- **Área de oportunidad (Jóvenes, < 30 años):** Representa apenas el **19%** del total de usuarios. Dado el alto uso cotidiano de servicios de telecomunicaciones en este grupo demográfico, existe una clara oportunidad de expansión y captación de mercado.

### 📊 Segmentos por Nivel de Uso

- **Concentración en uso medio:** El **73.57%** de los usuarios se ubica en el segmento de uso medio (entre 5 y 10 registros de llamadas y mensajes). Dentro de este comportamiento, la base general supera en un **65%** al grupo de adultos mayores y en un **165%** al grupo joven.
- **Comportamiento en Adultos Mayores (70–80 años):** Aunque por la naturaleza del mercado este segmento no suele representar el mayor potencial de expansión masiva frente al público joven, las visualizaciones revelan una marcada preferencia por el **plan Premium** en el límite superior de edad (70–80 años).

### ➡️ Interpretación estratégica

El sector que genera mayor valor actualmente para ConnectaTel está conformado por el grupo de **Adultos con nivel de uso medio**. Haber identificado este núcleo permite diseñar estrategias de crecimiento orgánico sin recurrir a campañas agresivas que fuercen el consumo o incrementen el riesgo de cancelación (`churn`):

- Diseñar paquetes intermedios o escalonados que incentiven de forma natural la transición de **uso medio a uso alto**, capitalizando ingresos por cargos adicionales.
- Promover la migración hacia el **plan Premium** entre los usuarios básicos de este segmento, aumentando el ingreso promedio por usuario (ARPU) de manera sostenible.

### 💡 Recomendaciones

1. **Incorporar el consumo de datos móviles (GB) al análisis:**
   - Aunque el catálogo (`plans.csv`) incluye información sobre gigabytes (GB), esta métrica no formó parte del presente estudio centrado en llamadas y mensajes hasta 2024.
   - Ampliar el análisis para incluir el tráfico de internet permitirá descubrir patrones reales de consumo digital—especialmente relevantes para captar al segmento joven—que actualmente permanecen ocultos.
2. **Segmentación de paquetes por preferencia de canal de comunicación:**
   - Personalizar la oferta comercial según la afinidad de cada grupo etario hacia llamadas o mensajes.
   - *Ejemplo:* Crear un paquete dirigido a **adultos mayores** con mayor asignación de minutos de llamada y menor volumen de mensajes, alineado con sus hábitos reales de comunicación. Replicar esta lógica en cada segmento permitirá elevar los índices de adopción tanto en planes estándar como en sus versiones Premium.