# Andrea Collado · Inteligencia Artificial y Big Data

Busco oportunidades en un equipo de **Data Science o Machine Learning** donde pueda trabajar con Python y SQL. Me interesan especialmente la predicción de series temporales, la visión artificial y el procesamiento distribuido con Spark.

En estos proyectos del **Máster en Inteligencia Artificial y Big Data de IMF** muestro cómo comparo modelos, compruebo los resultados y explico sus límites.

## Proyectos destacados

### [Predicción de producción eléctrica](https://github.com/andrea-collado-00/sarima-energy-forecasting)

¿Merece la pena ajustar un modelo estacional si ya conocemos la producción del año anterior? Comparé SARIMA con una referencia que repite los últimos 12 meses. En 50 meses de validación, SARIMA **redujo el RMSE un 17,4 %**, de 4,403 a 3,638. La búsqueda por recocido simulado conservó la configuración inicial.

`Python` · `pandas` · `statsmodels` · `scikit-learn`

### [Clasificación de paisajes con redes neuronales](https://github.com/andrea-collado-00/vision-cnn-mobilenet)

Comparé tres redes convolucionales con MobileNetV2 para distinguir seis tipos de escenas. En el entrenamiento académico, MobileNetV2 alcanzó un **90,77 % de exactitud en validación**, frente al 82,04 % de la CNN avanzada. Queda por medir el rendimiento en un conjunto de prueba independiente.

`TensorFlow` · `Keras` · `MobileNetV2` · `Transfer learning`

### [Análisis de consumo móvil con PySpark](https://github.com/andrea-collado-00/telco-pyspark-analytics)

¿Cuándo alcanzan 20 480 MB los tres clientes de mayor consumo de cada segmento? Usé funciones de ventana para ordenar clientes y acumular tráfico por día. Con datos sintéticos, comprobé los cuatro segmentos, incluidos los dos que nunca alcanzan el umbral.

`PySpark` · `Spark SQL` · `Funciones de ventana`

## Cómo explorar el código

Para empezar sin descargar datos, el ejemplo de **PySpark** genera sus propias tablas y el de **SARIMA** incluye una simulación. Cada repositorio contiene un cuaderno, instrucciones de ejecución y un gráfico de resultados.
