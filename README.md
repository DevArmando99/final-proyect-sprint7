# 📊 Proyecto 6 - Análisis de una Empresa de Telecomunicaciones

## Objetivo del proyecto

El objetivo de este proyecto es analizar el comportamiento de los clientes de ConnectaTel para comprender cómo utilizan los servicios de llamadas y mensajería móvil. A través del análisis de datos se busca identificar patrones de uso, detectar comportamientos atípicos y evaluar diferencias entre segmentos de usuarios según características demográficas y el plan contratado.

---

## Datasets utilizados

El análisis se realizó utilizando tres conjuntos de datos:

### `plans.csv`
Contiene información sobre los planes disponibles, incluyendo:
- Precio mensual.
- Minutos incluidos.
- Datos móviles incluidos.
- Costos por consumo adicional.

### `users_latam.csv`
Contiene información de los clientes:
- Identificador de usuario.
- Edad.
- Ciudad y país.
- Fecha de registro.
- Plan contratado.
- Estado de churn.

### `usage.csv`
Contiene el registro de actividad de los usuarios:
- Llamadas realizadas.
- Duración de llamadas.
- Mensajes enviados.
- Longitud de mensajes.

---

## Etapas del análisis

1. **Carga y exploración de datos**
   - Revisión de estructura, tipos de datos y dimensiones de cada dataset.

2. **Limpieza y preparación**
   - Identificación y tratamiento de valores faltantes.
   - Corrección de tipos de datos.
   - Detección de inconsistencias.

3. **Análisis exploratorio**
   - Cálculo de estadísticas descriptivas.
   - Análisis de distribuciones de llamadas y mensajes.

4. **Detección de valores atípicos**
   - Uso de histogramas y diagramas de caja para identificar comportamientos inusuales.

5. **Segmentación de usuarios**
   - Comparación de patrones de uso según edad, país y tipo de plan.

6. **Generación de insights**
   - Elaboración de conclusiones y recomendaciones basadas en los resultados obtenidos.

---

## Cómo ejecutar el notebook

Este proyecto fue desarrollado y ejecutado en **Google Colab**.

Para ejecutarlo:

1. Descargar o clonar este repositorio.
2. Abrir el archivo `.ipynb` en Google Colab.
3. Subir los archivos `plans.csv`, `users_latam.csv` y `usage.csv` al entorno de Colab.
4. Ejecutar las celdas del notebook en orden.

---

## Guía de reproducción

1. Abrir el notebook en Google Colab.
2. Cargar los tres datasets requeridos.
3. Ejecutar todas las celdas desde el inicio hasta el final.
4. Revisar las visualizaciones, estadísticas y conclusiones generadas durante el análisis.

El notebook contiene todo el flujo de trabajo necesario para reproducir los resultados obtenidos en el proyecto.
