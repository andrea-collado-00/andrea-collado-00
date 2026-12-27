# Andrea Collado · Inteligencia Artificial y Big Data

Busco oportunidades en un equipo de **Data Science o Machine Learning** donde pueda trabajar con Python y SQL. Me interesan especialmente la predicción de series temporales, la visión artificial y el análisis de datos con Spark, R y bases de datos NoSQL.

En mis proyectos del **Máster en Inteligencia Artificial y Big Data de IMF** muestro cómo comparo modelos, compruebo los resultados y explico sus límites.

Actualmente desarrollo un proyecto personal de software, aplicando mis conocimientos tecnológicos a la creación de una solución propia.

## Proyectos destacados

### [NutriSmart AI · Planificador interactivo de menús](https://github.com/andrea-collado-00/nutrismart-ai)

Diseñé una demo que permite comparar diez platos ficticios y ver cómo cambian el menú, los nutrientes y la lista de compra. El recomendador local combina tres criterios con pesos visibles y funciona sin conexión, sin cuentas ni servicios de IA generativa.

[Ver captura](https://github.com/andrea-collado-00/nutrismart-ai/blob/main/preview.png) · [Descargar la demo HTML](https://github.com/andrea-collado-00/nutrismart-ai/raw/refs/heads/main/demo/NutriSmart.html)

`React` · `TypeScript` · `Recomendaciones explicables`

## Proyectos del máster

### [Predicción de producción eléctrica](https://github.com/andrea-collado-00/sarima-energy-forecasting)

¿Merece la pena ajustar un modelo estacional si ya conocemos la producción del año anterior? Comparé SARIMA con una referencia que repite los últimos 12 meses. En 50 meses de validación, SARIMA **redujo el RMSE un 17,4 %**, de 4,403 a 3,638. La búsqueda por recocido simulado conservó la configuración inicial.

`Python` · `pandas` · `statsmodels` · `scikit-learn`

### [Clasificación de paisajes con redes neuronales](https://github.com/andrea-collado-00/vision-cnn-mobilenet)

Comparé tres redes convolucionales con MobileNetV2 para distinguir seis tipos de escenas. En el entrenamiento académico, MobileNetV2 alcanzó un **90,77 % de exactitud en validación**, frente al 82,04 % de la CNN avanzada. Queda por medir el rendimiento en un conjunto de prueba independiente.

`TensorFlow` · `Keras` · `MobileNetV2` · `Transfer learning`

### [Análisis de consumo móvil con PySpark](https://github.com/andrea-collado-00/telco-pyspark-analytics)

¿Cuándo alcanzan 20 480 MB los tres clientes de mayor consumo de cada segmento? Usé funciones de ventana para ordenar clientes y acumular tráfico por día. Con datos sintéticos, comprobé los cuatro segmentos, incluidos los dos que nunca alcanzan el umbral.

`PySpark` · `Spark SQL` · `Funciones de ventana`

### [Airbnb en Milán · Precios y verificación](https://github.com/andrea-collado-00/airbnb-milan-data-analysis)

Comparé 9.005 alojamientos con estancia mínima de hasta siete noches. El precio medio diario fue de 103,75 € sin verificación y 103,90 € con verificación. Las medianas fueron 75 € y 79 €, respectivamente.

`R` · `Análisis exploratorio` · `Estadística descriptiva`

### [Neo4j · Coincidencias en espacios compartidos](https://github.com/andrea-collado-00/neo4j-network-analysis)

Modelé seis visitas ficticias a dos salas. A y B coinciden 25 minutos en una sala, A y C suman 25 en dos salas y B y C comparten 10 minutos. D no coincide con nadie.

`Neo4j` · `Cypher` · `Grafos`

### [MongoDB · Calidad de datos de sensores](https://github.com/andrea-collado-00/mongodb-nosql-analytics)

Reconstruí una práctica de sensores con cinco lecturas ficticias. Tras corregir un error decimal conocido y excluir un valor nulo, las medias son 20 °C para T1 y 22,5 °C para T2.

`MongoDB` · `JavaScript` · `Aggregation Pipeline`

## Cómo explorar el código

Para empezar sin descargar datos, el ejemplo de **PySpark** genera sus propias tablas y el de **SARIMA** incluye una simulación. También puedes ejecutar el análisis de Milán en R con datos simulados. Cada proyecto incluye código, instrucciones y una demostración visual.
