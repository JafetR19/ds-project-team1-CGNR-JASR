# Proyecto: Aprendizaje supervisado y no supervisado con datos del C5

**Integrantes**
Cintia Gisela Nava Roa
Jafet Abimael Sánchez Romero


## Objetivo del proyecto

Supervisado: mejorar un modelo para identificar reportes que podrían cerrar como falsa alarma (F).
No supervisado: implementar DBSCAN para identificar concentraciones geográficas de reportes.

## Contexto

Este proyecto analiza reportes del C5 desde dos perspectivas. El notebook de aprendizaje supervisado busca clasificar los reportes según su código de cierre. El notebook de aprendizaje no supervisado explora la concentración geográfica de los reportes mediante DBSCAN.

Cada notebook se ejecuta de forma independiente. No es necesario correr uno antes que el otro, aunque ambos requieren que la base de datos esté disponible en la ruta indicada dentro de cada notebook.

## Notebooks

- `nb01_estructura_perfilado`: exploración incial de los datos 
- `nb02_preguntas_visualizaciones`: geenración de preguntas para responder mediante vizualizaciones
- `notebooks/nb03_supervisado_c5.ipynb`: entrena y evalúa modelos supervisados para identificar reportes con código de cierre `F`. Incluye preparación de variables, validación temporal y métricas de clasificación.
- `notebooks/nb04_no_supervisado_c5.ipynb`: explora agrupaciones geográficas de los reportes usando DBSCAN y distancia Haversine. Compara distintas combinaciones de parámetros y la distribución de los códigos de cierre dentro de los clústeres y en los puntos clasificados como ruido.
- `nb03_supervizado_c5_pro_final`: es una versión más sintética del notebook de aprendizaje supervizado orientado a tener un poco de meyor facilidad para la evaluación delos modelos 



## Requisitos

El proyecto utiliza Python y `uv` para administrar el entorno y las dependencias.

Desde la carpeta raíz del repositorio, instala los paquetes necesarios, por ejemplo :

    uv add pandas numpy matplotlib seaborn scikit-learn jupyter

Si el notebook supervisado utiliza XGBoost, instala también:

    uv add xgboost

Si las dependencias ya están registradas en `pyproject.toml` y existe un archivo `uv.lock`, puedes sincronizar el entorno con:

    uv sync

## Datos

Antes de ejecutar cada notebook, verifica que la base de datos esté disponible en la ruta indicada en su celda de carga. Si cambian el nombre o la ubicación del archivo, actualiza esa ruta.

Los notebooks requieren las columnas que utilizan en sus análisis. Para el aprendizaje supervisado se necesitan el código de cierre y las variables predictoras definidas en el notebook. Para el análisis geográfico se requieren las coordenadas de latitud y longitud y el código de cierre.

Si se utiliza una muestra, las etiquetas de los clústeres deben corresponder a las mismas filas y conservar el mismo orden que las coordenadas utilizadas para ejecutar DBSCAN.

## Consideraciones

- En el notebook supervisado, la etiqueta se define a partir del código de cierre `F`. La validación temporal ordena los reportes por fecha de creación y evalúa cada periodo de prueba usando información anterior a ese periodo.
- En el notebook geográfico, DBSCAN agrupa reportes por cercanía espacial. `eps` define la distancia máxima entre vecinos y `min_samples` establece el mínimo de observaciones cercanas para formar un clúster.
- Para usar la métrica Haversine, las coordenadas deben estar en el orden latitud-longitud y expresadas en radianes. Si `eps` se define en kilómetros, debe convertirse a radianes usando el radio de la Tierra.
- DBSCAN asigna la etiqueta `-1` a los puntos que no cumplen el criterio de densidad. Estos puntos se consideran ruido dentro del algoritmo; esto no significa necesariamente que sus coordenadas sean incorrectas.
- Los resultados de DBSCAN dependen de los parámetros elegidos. Al comparar configuraciones, conviene cambiar un parámetro a la vez para distinguir su efecto.
- Si DBSCAN se ejecuta sobre una muestra aleatoria, los clústeres y la proporción de ruido corresponden a esa muestra. Los resultados pueden variar al cambiar el tamaño o la selección de la muestra.
- Un clúster con muchos reportes no necesariamente tiene una mayor proporción de reportes con código `F`. Para comparar los grupos, se debe revisar la proporción de códigos de cierre dentro de cada clúster.

## Funcionamiento de uv

Para agregar paquetes a uv

```
uv add paquete
```

Para agregar paquetes en grupos

```
uv add --group nombre_del_grupo paquete
```


Para actualizar grupos

```
uv sync --groups nombre_del_grupo
```


Para actualizar grupos

```
uv sync --groups nombre_del_grupo
```

Listo


Voy a intentar hacer un PR