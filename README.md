Análisis de clientes: ConnectaTel

Descripción del proyecto

Este proyecto analiza el comportamiento de los clientes de ConnectaTel, una empresa de telecomunicaciones en Latinoamérica, utilizando información registrada hasta 2024.

El análisis busca comprender los patrones de uso de llamadas y mensajes, identificar problemas de calidad en los datos, segmentar a los usuarios y generar insights que puedan apoyar decisiones comerciales.

Objetivos
-   Explorar y validar la estructura de los datasets.
-   Identificar y tratar valores faltantes, sentinels y fechas fuera de rango.
-   Analizar la distribución de las principales variables de uso.
-   Detectar y evaluar valores atípicos.
-   Crear métricas agregadas de comportamiento por usuario.
-   Segmentar clientes por nivel de uso y grupo de edad.
-   Explorar la relación entre edad y nivel de uso.
-   Traducir los hallazgos en recomendaciones para stakeholders.

Datasets

El proyecto utiliza tres datasets:
-   `plans.csv`: información de los planes disponibles.
-   `users_latam.csv`: información demográfica y de registro de los usuarios.
-   `usage.csv`: registros históricos de llamadas y mensajes.

Limpieza y calidad de datos

Durante la exploración se identificaron principalmente:

-   Aproximadamente **11% de valores faltantes en `city`**, que representan la principal limitación de calidad encontrada y deben considerarse en análisis geográficos.
-   Un **sentinel `-999` en `age`**, que fue reemplazado por la mediana.
-   Valores `"?"` en `city`, tratados como valores nulos.
-   Fechas de registro fuera del rango esperado en `reg_date`, que fueron marcadas como nulas.
-   Valores faltantes en `duration` y `length` relacionados con el tipo de registro (`type`). Estos se conservaron como nulos debido a su relación estructural con llamadas y mensajes.
-   Un solo usuario sin información de comportamiento agregada, clasificado como `Sin datos` para evitar asignarle
    artificialmente un nivel de uso.

Análisis realizado

Distribuciones

Se analizaron:

-   Edad de los usuarios.
-   Cantidad de mensajes.
-   Cantidad de llamadas.
-   Minutos acumulados de llamadas.

Las variables de uso presentan distribuciones unimodales, con una ligera asimetría hacia valores altos en llamadas y una asimetría más marcada en los minutos de llamada.

Identificación de Outliers

-   Se utilizaron boxplots y el método del rango intercuartílico (IQR) para identificar valores extremos.

-   Los outliers encontrados en mensajes, llamadas y minutos de llamadas se conservaron, ya que pueden representar comportamientos reales de usuarios con consumo intensivo y no necesariamente errores de captura.

Segmentación

Se crearon dos tipos de segmentos:

-   Por nivel de uso: Bajo uso, Uso medio, Alto uso y Sin datos

-   Por edad: Joven, Adulto y Adulto Mayor

La mayoría de los usuarios se concentra en el grupo de Uso medio y el grupo de edad Adulto.

También se construyó una tabla cruzada entre edad y nivel de uso para explorar la distribución del comportamiento entre segmentos.

Principales insights

-   La base de clientes está principalmente concentrada en usuarios adultos y en usuarios con un nivel de uso medio.
-   Los patrones de nivel de uso son similares entre los distintos grupos de edad; para comparar los segmentos de manera más precisa se recomienda complementar el análisis con porcentajes normalizados.
-   Los usuarios de alto consumo constituyen un segmento reducido que podría ser relevante para estrategias comerciales diferenciadas.
-   Los valores extremos de consumo deben conservarse y analizarse antes de considerarlos errores, ya que pueden representar usuarios reales con necesidades de consumo elevadas.
-   La presencia de solo un usuario sin información de comportamiento agregada sugiere una cobertura muy alta de los datos de llamadas y mensajes.

Recomendaciones

-   Mantener el monitoreo de calidad de datos, especialmente de `city`.
-   Complementar la segmentación con variables como plan contratado, permanencia e indicadores económicos para identificar los segmentos de mayor valor.
-   Normalizar la tabla cruzada de edad y nivel de uso para comparar proporcionalmente grupos de diferente tamaño.
-   Investigar con mayor detalle a los usuarios de alto consumo para evaluar oportunidades de retención, beneficios o planes de mayor capacidad.

Herramientas

-   Python
-   Pandas
-   NumPy
-   Matplotlib
-   Seaborn
-   Jupyter Notebook

Contenido del repositorio

-   `conectatel-customer-analysis.ipynb` notebook con el análisis completo.

Cómo ejecutar el notebook
El notebook fue desarrollado y ejecutado en el entorno educativo proporcionado por la plataforma del curso, donde los datasets utilizados se encuentran precargados.

Para reproducir el análisis:

1. Descarga o clona este repositorio.
2. Abre `connectatel-customer-analysis.ipynb` en Jupyter Notebook, JupyterLab o Google Colab.
3. Si se ejecuta fuera del entorno del curso, será necesario disponer de los tres datasets:
   - `plans.csv`
   - `users_latam.csv`
   - `usage.csv`
4. Coloca los archivos en una carpeta accesible desde el notebook y ajusta las rutas de `pd.read_csv()` según corresponda.
5. Ejecuta las celdas en orden.

> Nota: Las rutas originales (`/datasets/...`) corresponden al entorno de ejecución proporcionado por la plataforma educativa y pueden requerir modificación al ejecutar el notebook fuera de dicho entorno.


	Autora
	
	Cecilia Castillo

