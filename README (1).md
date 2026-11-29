# Análisis de clientes de ConnectaTel

## Objetivo del proyecto

Analizar el comportamiento de los clientes de ConnectaTel, una empresa de telecomunicaciones en Latinoamérica, utilizando información registrada hasta 2024. El proyecto busca construir un perfil estadístico de los usuarios, identificar patrones de consumo y valores atípicos, y segmentar a los clientes por edad y nivel de uso. Los resultados pueden servir como punto de partida para proponer estrategias de retención y oportunidades de mejora en los planes comerciales.

## Datasets utilizados

El notebook utiliza tres archivos CSV:

| Archivo | Contenido y uso |
|---|---|
| `plans.csv` | Catálogo de planes: precio, minutos y GB incluidos, así como costos por consumo adicional. |
| `users_latam.csv` | Información de los clientes, como edad, ciudad, fecha de registro, plan y datos relacionados con churn. |
| `usage.csv` | Registros de uso de los servicios, incluyendo llamadas y mensajes, asociados a cada usuario. |

Los archivos se cargan originalmente desde las rutas `/datasets/plans.csv`, `/datasets/users_latam.csv` y `/datasets/usage.csv`. Para reproducir el análisis, conserva esos nombres y adapta las rutas en el notebook a la ubicación en la que guardes los CSV. Los CSV deben estar disponibles junto al notebook o en una carpeta de datos; el notebook por sí solo no contiene los datos.

## Etapas del análisis

1. **Carga y exploración:** importación de `pandas`, `seaborn` y `matplotlib`; carga de los tres CSV; revisión inicial con `head()`, `shape()` e `info()`.
2. **Calidad de datos:** evaluación de valores nulos y sus proporciones; revisión de estadísticas descriptivas y valores únicos para detectar posibles sentinels e inconsistencias.
3. **Fechas y limpieza:** conversión de `reg_date` y `date` a formato fecha y revisión de los años disponibles. Se reemplaza el sentinel `-999` de `age` por la mediana y el valor `?` de `city` por un nulo. También se revisan las fechas fuera del periodo de referencia (hasta 2024).
4. **Tratamiento de nulos dependientes del tipo de registro:** se comprueba que los nulos de `duration` y `length` están relacionados con el tipo de evento (`call` o `text`). Por esa razón, se conservan como nulos cuando el campo no corresponde al tipo de registro.
5. **Resumen de uso por usuario:** se agregan los registros de uso por `user_id` para obtener la cantidad de mensajes, la cantidad de llamadas y el total de minutos de llamada. Después, el resumen se combina con la tabla de usuarios para formar `user_profile`.
6. **Estadística descriptiva y visualización:** cálculo de estadísticas de variables numéricas y distribución de planes; elaboración de histogramas para edad, mensajes, llamadas y minutos de llamada.
7. **Detección de valores atípicos:** uso de diagramas de caja (boxplots) y del método IQR para calcular límites superiores y contar outliers. En el análisis se propone conservar los valores atípicos de mensajes y llamadas, y revisar o tratar los valores extremos de minutos de llamada por su impacto en la distribución.
8. **Segmentación de clientes:** clasificación por nivel de uso (`Bajo uso`, `Uso medio`, `Alto uso`) según llamadas y mensajes, y por edad (`Joven`, `Adulto`, `Adulto Mayor`). Se visualizan las cantidades de usuarios en cada segmento.
9. **Conclusiones ejecutivas:** síntesis de problemas de calidad, composición de segmentos, patrones de uso y recomendaciones para ampliar el análisis, incluyendo el consumo de datos móviles (GB).

## Requisitos

- Python 3
- Jupyter Notebook o Google Colab
- Bibliotecas:
  - `pandas`
  - `numpy`
  - `seaborn`
  - `matplotlib`

En Google Colab normalmente puedes instalar las dependencias que falten con:

```python
!pip install pandas numpy seaborn matplotlib
```

## Cómo ejecutar el notebook

### Opción 1: Google Colab

1. Sube `S7 Version-Estudiante-Project-ConnectaTel.ipynb` a tu repositorio de GitHub.
2. Abre el notebook desde GitHub o entra a Google Colab y selecciona **Archivo → Abrir notebook → GitHub**.
3. Busca el repositorio y selecciona el notebook.
4. Sube los tres archivos CSV a la sesión de Colab o monta Google Drive si los tienes almacenados allí.
5. Actualiza las rutas de `pd.read_csv()` en la primera sección del notebook para que apunten a la ubicación real de los archivos. Por ejemplo, si los CSV están en una carpeta `data` junto al notebook en el entorno de trabajo:

   ```python
   plans = pd.read_csv('data/plans.csv')
   users = pd.read_csv('data/users_latam.csv')
   usage = pd.read_csv('data/usage.csv')
   ```

6. Ejecuta las celdas en orden desde el inicio: **Entorno de ejecución → Ejecutar todas**. También puedes ejecutarlas una por una para revisar los resultados de cada etapa.

## Hallazgos destacados del análisis

- La columna `churn_date` presenta una proporción alta de valores nulos (aproximadamente 88%), por lo que se considera poco útil para el análisis desarrollado.
- Los nulos en `duration` y `length` se interpretan en función del tipo de registro (`call` o `text`), por lo que no se imputan indiscriminadamente.
- Las distribuciones de mensajes y llamadas presentan sesgo hacia valores bajos.
- Se detectan valores extremos en los minutos de llamada que pueden influir de forma importante en las estadísticas descriptivas.
- La mayor concentración de clientes se identifica en el segmento de uso medio y en el grupo de edad adulto, de acuerdo con las conclusiones documentadas en el notebook.
