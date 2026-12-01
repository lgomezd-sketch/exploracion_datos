# Guía 1: Entorno de trabajo y exploración inicial de datos (INFB6052)

Este repositorio contiene el desarrollo completo de la Guía 1 de exploración inicial de señales unidimensionales (1D) e imágenes bidimensionales (2D), cumpliendo con los estándares de reproducibilidad, documentación de fuentes y análisis técnico inicial.

## Estructura del proyecto

* `datos/`
  * `senal_1d/co2_mauna_loa.csv`: Serie histórica mensual de concentración atmosférica de $\text{CO}_2$ (NOAA Global Monitoring Laboratory).
  * `imagen_2d/superficie_lunar_nasa.jpg`: Imagen óptica telescópica de la superficie lunar (NASA / Wikimedia Commons).
* `notebooks/exploracion_inicial.ipynb`: Cuaderno Jupyter ejecutable de principio a fin con verificación del entorno, ensayos sintéticos y análisis exploratorio de ambas fuentes reales.
* `figuras/`: Gráficos exportados en alta resolución (`actividad_a_co2_mauna_loa.png` y `actividad_b_superficie_lunar.png`).
* `requirements.txt`: Dependencias exactas del entorno virtual.

## Instrucciones de reproducción

1. Clonar el repositorio y ubicarse en la carpeta raíz `exploracion_datos/`.
2. Crear y activar el entorno virtual (Python 3.12+):
   ```bash
   python -m venv .venv
   # En Windows:
   .venv\Scripts\activate
   # En Linux/macOS:
   source .venv/bin/activate