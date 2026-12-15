# Examen 02 - A Tiempo

Sistema de alerta temprana de brotes post-inundacion en Ecuador para priorizar la revision de posibles riesgos de dengue y leptospirosis por provincia.

## Descripcion

El proyecto integra casos del Ministerio de Salud Publica, lluvia, agua detectada por radar, temperatura, humedad y poblacion. La unidad de analisis es provincia por semana epidemiologica y el sistema calcula una señal de riesgo con entre dos y cuatro semanas de anticipacion.

El resultado se presenta en un dashboard web y en un mapa 3D con ranking de intervencion. La herramienta funciona como apoyo para priorizar revisiones; no confirma brotes ni reemplaza decisiones de salud publica.

## Arquitectura y tecnologias

* **Ingestion y ETL:** Python, datos del MSP, CHIRPS, Open-Meteo, Sentinel-1, SRTM y WorldPop.
* **Procesamiento masivo:** Apache Kafka, Spark Structured Streaming y HDFS.
* **Machine Learning:** Spark MLlib con Random Forest y Gradient-Boosted Trees.
* **Visualizacion:** dashboard web, Three.js y mapa 3D de riesgo.
* **Infraestructura:** Docker Compose con HDFS, Kafka, Spark, streaming y Nginx.

## Funcionalidades clave

1. Normalizacion de datos epidemiologicos, climaticos, hidrologicos y poblacionales.
2. Procesamiento de eventos mediante topicos Kafka y Spark Structured Streaming.
3. Entrenamiento y evaluacion temporal de modelos de riesgo.
4. Publicacion de alertas por provincia y semana.
5. Visualizacion 3D del relieve, agua, lluvia, casos y riesgo.

## Repositorio oficial

[juanferp912uees/Examen2PMDDJFyGJ](https://github.com/juanferp912uees/Examen2PMDDJFyGJ)
