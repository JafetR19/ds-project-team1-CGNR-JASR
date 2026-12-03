# Reporte final


## Resumen ejecutivo

Debe responder:

¿Qué problema se abordó?
¿Cuáles fueron los principales hallazgos?

En la fase de exploración de datos identificar que se podían tener más de un reporte para un mismo incidente y que se registraban con un folio distinto, 

En el análisis supervizado creemos que es relevante destacar que un buen proceso de  ingeniería de variables puede ser clase para mejorar el desempeño de un modelo, más que utilizar algorirmos más complejos. 

Para el análisis no supervizado que 




¿Cuáles son las recomendaciones derivadas de los resultados?


## Introducción y contexto (Project Scoping)
Descripción y relevancia del problema.
Objetivos del proyecto.
Formulación analítica del problema.
Retomen los elementos de Project Scoping que revisamos en clase.

## Descripción y exploración de los datos

_Descripción de la fuente y características de los datos._

Los incidentes viales reportados por C5 provienen del C5 de la CDMX. Cada incidente registrado se corresponde con  un folio único, con excepción de las llamadas no procedentes o “falsas” (bromas, niños jugando, etc.). En la información se reporta: folio, fecha de creación del reporte, hora de creación del reporte, día de la semana de creación del reporte, fecha de cierre de reporte, hora de cierre de reporte, motivo del incidente dependiendo del tipo de emergencia, alcaldía donde sucedió el incidente, latitud y longitud del incidente, código de cierre del incidente reportado, clasificación del incidente, origen del incidente por tipo, alcaldía en que se dio resolución al incidente o emergencia (Centro de Comando, Control, Cómputo, Comunicaciones y Contacto Ciudadano de la CDMX [C5], 2026). 

_Principales problemas de calidad y decisiones de limpieza._

La base contiene siete variables categóricas y muestra una alta concentración de reportes en accidentes vehiculares: predominan los choques, tanto sin lesionados (46.12%) como con lesionados (29.02%), mientras que los accidentes representan 89.14% de los registros por tipo de incidente. En los códigos de cierre destacan los duplicados (42.57%), seguidos de los casos afirmativos (36.54%) y los falsos (20.22%). Casi todos los registros se clasifican como urgencias médicas o emergencias (99.90%), y el 911 es el principal medio de entrada (89.47%). Las fechas de creación y cierre cubren de diciembre de 2021 a febrero de 2024.

Empezando por el tipo de datos con el que se almacenó la información y el que debería tener, observamos que las columnas de fecha no están bien representadas ya que eran de tipo string fue necesario coercionar el tipo de valor a formato de fecha_hora_creacion y fecha_hora_cierre. También evaluámos si existían valores duplicados, primero explorando la columna folio, y pensando que cada que se genera un reporte se crea un nuevo folio, en principio no encontramos valores duplicados. Sin embargo, avaluando la longitud de los folios notamos que varían en el largo de la cadena de texto. Por ejemplo, algunos contienen 16 dígitos y otros 15 o 19. Otro punto de interés fue saber sí todos los puntos de latitud y longitud eran consistentes a partir de los polígonos que determina el INEGI, tras la evalución solo se encontraron 4 registros que no cumplian con este reqisito. Respecto 

Uno de los principales hallazgos, como ya mencionamos, es que todos los folios son únicos, ya que, al comparar el número total de registros con el número de valores únicos de la columna `folio`, obtuvimos el mismo resultado. Este hallazgo es relevante por su relación con la columna `codigo_cierre`, que permite identificar si un reporte corresponde a un incidente distinto o a uno previamente registrado. Esto se debe a que varias personas pueden reportar un mismo incidente, por lo que los registros duplicados se identifican con la letra "D" en dicha columna, aunque cada reporte conserve un folio único.

En relación con algunas variables categóricas, como `tipo_incidente_c4`, `incidente_c4`, `clas_con_f_alarma` y `tipo_entrada`, no identificamos registros extraños. Sin embargo, algunas categorías cuentan con muy pocas observaciones. Por ejemplo, en la variable de tipo de incidente, únicamente se registraron 22 observaciones correspondientes a incidentes ferroviarios. 

Respecto a los valores faltantes, únicamente las columnas `alcaldia_catalogo`, `colonia_catalogo` y `alcaldia_cierre` presentaron valores ausentes. En el caso de `alcaldia_catalogo`, esto se debe a que dicha información comenzó a generarse después de diciembre de 2023, por lo que los valores faltantes se concentran principalmente en 2022. Consideramos que una posible alternativa sería utilizar las coordenadas geográficas para recuperar esta información. No obstante, algunos registros de la variable `alcaldia_cierre` podrían permanecer como valores ausentes.

En las decisiones de limpieza se consideró adecuado eliminar los valores ausentes, y darle un formato adecuado a los campos de fecha, así como eliminar las coordenadas inconsistentes. 

_Principales hallazgos del análisis exploratorio y geoespacial._

El análisis exploratorio nos permitió conocer desde cuándo se tienen datos, el desbalance que hay en varias de las columnas. Así como reflexionar en qué momento se genera la información desde que se levanta el reporte y hasta que se atiende. Los medios por los que es más frecuente levantar el reporte, que resultó ser aplicativos y llamadas al 911. También observamos la proporción del código de cierre vs el tipo de incidente sobreasaliendo que cuando era atropellado el porcentaje de que fuese falso era superior al 50%. En cuanto a las variables numéricas, el tiempo de cierre tiene un promedio de 263.70 minutos y una mediana de 187.63 lo que nos indicaría que algnos reportes tienen cierres mucho más prolongados que los promedio. Considerando el día de la semana pareciera resultó más alto el número de incidentes reportados en viernes y sábado. 

En términos geográficos se identificó que las alcaldía con mayor número de reportes eran Iztapalapa, Cuauhtemoc y Gustavo Madero, con una cifra de 11.5 mil, 7.9 mil y 7.7 mil  casos mensuales respectivamente. Aunque, puede ser engañoso verlo en término abdsotos ya qeu se puede deber a un efecto de volumen, es decir, que sean alcaldías con un alto número de reportes y no solo de falsas alamas. Evaluando el número de falstas alamrmas entre el total de alamas encontramos que el panorama cambia y las alcaldías con más falsas alarmas son XXXX, XXXX, XXXX. 

Respecto el código de cierre resultó llamadivo que predominan los registros clasificados como duplicados, (42.57%), seguidos de afirmativo (36.54%) y con los falsos siendo de 20.22%. 



Visualizaciones relevantes para comprender el problema y que informaron las siguientes etapas del proyecto. 


Una vizualización clave son los reportes que se realizan por código de cierre 

Las proporciones relativas vs absolutas de los casos de fraude 

La relación del codigo de cierre con algunas otras variable 




## Aprendizaje supervisado
_Formulación del problema de aprendizaje supervisado: unidad de predicción, etiqueta, momento de predicción y predictores._

La *unidad de predicción* es cada fila del dataframe y se corresponde el reporte de un incidente. La etiqueta se hace con la columna codigo_cierre cuando es igual a falso, ahí se asigna un 1 y 0 para cupalquier otro caso. Cada que se reporta un incidente es el *momento de la implementación del modelo*. Pero únicamente considerando las *variables que se conocen en ese momento*, es decir: 'incidente_c4', 'tipo_incidente_c4', 'alcaldia_inicio', 'tipo_entrada'  'hora', 'dia', con estas variables el modelo dará una predicción. 

_Tasa base y línea base._

La *tasa base* es equivalente a la frecuencia con la que ocurre el evento (alrededor de 22% de llamadas son falsa). Mientras que línea base es el punto de constraste contra el cuál se evalurán los modelores, para el ejercicio se consideró un modelo _dummie classifier_.


_Descripción de la metodología y de los experimentos realizados._

La modelación supervisada es un enfoque del aprendizaje automático que consiste en entrenar un modelo para
predecir (cuando la variable objetivo es continua) o clasificar datos (cuando la variable objetivo es discreta).
En este contexto, _“supervisado”_ significa que el modelo se entrena utilizando ejemplos conocidos de entrada
y salida, lo que permite al modelo aprender la relación entre las entradas y las salidas esperadas. En el libro
“Interpretable Machine Learning” se apunta que la modelación supervizada tiene como objetivo (Molnar, 2024) 

De acuerdo con el mismo autor los principales pasos de la modelación supervizada son los siguientes:

- Preparación del conjunto de datos: se debe crear la etiqueta y preparar los datos para el modelado
- División de datos: los datos se dividen en un conjunto de entrenamiento y un conjunto de prueba
- Selección de los tipos de modelos (clasificación o regresión)
- Entrenamiento del modelo
- Evaluación del modelo
- Ajustes adicionales o experimentación 

El aprendizaje supervizado es un proceso iterativo donde se van realizando cambios en buscar de encontrar mejores resultados. Por otro lado, vale la penar destacar que una de las principales críticas a los algoritmos empleados es su baja interpretabildiad.

_Ingeniería de variables._

Para la ingeniería de variables se propuso agrupar las alcaldías por zona (norte, sur, oriente, poniente y centro) en lugar de aplicar one-hot encoding a cada una. Para reducir el número de categorías en diversas variables se conservaron sus valores más predominantes, en tipo_incidente_c4 se conservarían “accidente” y “lesionado” (89.2% y 10.4%, respectivamente), y las restantes se agruparon como “otros”. Se aplicó el mismo criterio a tipo_entrada, conservando “LLAMADA DEL 911”, “BOTÓN DE AUXILIO” y “RADIO” (89.6%, 5.6% y 4.2%). En incidente_c4 se mantendrían las categorías más frecuentes: “Choque sin lesionados”, “Choque con lesionados”, “Atropellado” y “Motociclista” (45%, 29.2%, 10.5% y 10%). Además, a partir de la fecha y la hora se crearían dos variables: una para identificar si el reporte ocurrió en fin de semana y otra para clasificar la hora del día en madrugada, mañana, tarde o noche.

_Esquema de validación temporal._

Nuestro esquema de validación temporal, es de ventana móvil expansiva, el conjunto de datos de entrenamiento va creciendo en cada split. Para el ejercicio consideramos cuatro cortes distribuidos de la siguiente manera:


Split 1: Entrenamiento [2021-12-01 ───────────── 2022-12-31]
         Prueba                                  [2023-01-01 ─ 2023-03-31]
Split 2: Entrenamiento [2021-12-01 ───────────────────────── 2023-03-31]
         Prueba                                              [2023-04-01 ─ 2023-06-30]
Split 3: Entrenamiento [2021-12-01 ──────────────────────────────────── 2023-06-30]
         Prueba                                                        [2023-07-01 ─ 2023-09-30]
Split 4: Entrenamiento [2021-12-01 ─────────────────────────────────────────────── 2023-09-30]
         Prueba                                                                    [2023-10-01 ─ 2023-12-31]


_Visualizaciones de las métricas de evaluación._

Se realizaron dos fases del experimento, en ambas partiendo de un enfoque de series de tiempo. En una primera se utilizó una partición del 80/20, 80% para los datos de entrenamiento y 20% para los datos de prueba. Para esta primerra fase se realizaron tres implementaciones utilizando el mismo corte temporal y las mismas pruebas par la evaluación. La primera utilizó solo las variables numéricas como día y mes. La segunda utilizó todas las regresoras disponibles al momento de realizar la estimación, haciendo un tratamiento específico para las variables categóricas. La tercera incorporó modelos más complejos.

En términos de los cambios entre implementaciones en el más básico no se logra predecir ni una sola alarma, el accuracy es muy similar al porcentaje del resto de las categorías y el AUC en todos los modelos es cercano a 0.50 lo que nos da cuenta de que tampoco usar modelos más sofisticados ayudó.  En la implementación con la ingeniería de variables el árbol de decisión y el radom forest detectaron 10 de las 5,492 falsas alarmas. Su cobertura es apenas 0.2%. Con relación a la eficiencia Random Forest acertó 10 de 27 (37.0%) y el Árbol acertó 10 de 35 (28.6%). En términos del AUC el modelo XGBoost fue mejor y aquí se ve una diferencia relevante con la linea base. Haciendo modificaciones en los parámetros se ve un mejora marginal en el AUC vs en la versión de ingeniería de variables, aunque detectando menos falsas alarmas (ver cuadro de abajo). 



_Comparación de las implementaciones y recomendación del modelo final._

El segundo enfoque consideró la aplicación de la validación temporal, lo que permite tener un enfoque más robusto de XXXX

La implementación inicial muestra eficiencias semanales  bajas y cercanas a la tasa base. Con ingeniería de variables, la eficiencia aumenta en todos los trimestres. El Árbol de Decisión, Regresión Logística y Random Forest suelen quedar por encima de la tasa base, aunque su desempeño cambia entre semanas. El ajuste de parámetros produce resultados parecidos a los de la implementación con ingeniería de variables. Hay semanas en que algunos modelos alcanzan una eficiencia mayor, pero no se observa  una mejora sostenida y clara en todos los trimestres. Así, la ingeniería de variables aportar el cambio más evidente.

Como recomendación final, elegiríamos el _Random Forest_ con ingeniería de variables. En la gráfica, el Random Forest suele ubicarse entre los modelos con mayor eficiencia. La eficiencia semanal que tiene (alrededor de 40%) significa que de los 100 reportes seleccionados esa semana, alrededor de 40 fueron falsas alarmas, superior a la tasa base. Por el lado de la cobertura el reporte también mostró un mejoría vs la línea base.




## Aprendizaje no supervisado

_Objetivo del análisis._

El objetivo de anpalisis no supervizado es implementar DBSCAN para identificar concentraciones geográficas de reportes.

_Descripción de la metodología y selección de parámetros de DBSCAN._

El algoritmo DBSCAN (_Density-Based Spatial Clustering of Applications with Noise_, por sus siglas en inglés) es un algoritmo de clustering basado en la densidad. Busca regiones de alta densidad y, a diferencia de otras alternativas, no requiere especificar previamente el número de conglomerados, pues este es un resultado del algoritmo. Sin embargo, es necesario definir un par de parámetros. Además, DBSCAN etiqueta como ruido las observaciones que no pudieron incluirse en ningún clúster, por esta razón, puede utilizarse para detectar anomalías (Alonso C. et al., 2025).

De acuerdo con los autores, el algoritmo sigue estos pasos (Alonso C. et al., 2025): 
- En la primera iteración, todos los puntos se consideran «no visitados».
- Se selecciona al azar uno de los puntos no visitados y se calcula su distancia respecto de los demás.
- Si el punto tiene un número suficiente de vecinos dentro de cierta distancia, se crea un nuevo clúster y se marca como visitado tanto ese punto como los demás que cumplen el requisito.
- El proceso se repite hasta que no haya más puntos que agregar al clúster.
- Los puntos que no pueden incluirse en ningún clúster se clasifican como ruido.

Así, DBSCAN busca, de manera iterativa, aquellos individuos que se encuentran en un radio inferior (parámetro _eps_) y el número mínimo de individuos que deben estar dentro de la vecindad _minPts_.

_Visualización e interpretación de los clústeres._

Se evaluarón cuatro combinaciones de parámetros para aplicar el algoritmo de DBSCAN. El parámetro eps_km consideró distancias 0.5, 1.0, 1.5 y 2.0 km con min_samples de 5, 10, 15 y 20 reportes. Además, para medir la distancia geográfica se utilizó la métrica Haversine. En cada combinación se compararon el número de clústeres, sus tamaños y la proporción de reportes clasificados como ruido (-1). Los resultados muestran que en cualquiera de las configuraciones un solo clúster concentra la mayor cantidad de información. Por ejemplo, en el primero son 61 clústeres, pero de todos modos el primero tiene la mayor parte de observaciones. En este ejemplo el clúster más grande reúne 4,737 de los 5,726 reportes asignados a algún clúster, es decir, alrededor de 82.7%. Los otros 60 reúnen en conjunto los 989 reportes restantes. En las otras configuraciones, el clúster más grande concentra entre 98% y 99% de los reportes asignados. Esto es más fácil de ver en los mapas, ya que la mayor zona o la mayor área es de color azul y los otros glóster están indicados en otros colores.





_Principales hallazgos del análisis geográfico._

Los resultados permiten ver como se distribuyen porcentualmente las falsas alarmas. Si analizamos los números absolutos podemos tener un número muy alto de falsas alarmas, pero eso cambia al ver la proporción. En general, todos los clústers número 1 tuvieron un número absoluto más alto de falsas alarmas, pero en términos relativos eran muy similares a otros clústers. En otras palabras, que un clúster concentre muchos reportes no significa que tenga una mayor tasa de falsas alarmas. Para comparar las zonas, debemos revisar la proporción de reportes falso respecto al total de reportes de cada clúster. Además, el resultado depende de la muestra y de los parámetros utilizados; DBSCAN muestra dónde se agrupan los reportes, pero no explica por qué se concentran ahí ni determina por sí solo si existe una mayor incidencia de falsas alarmas.


## Discusión de resultados
Interpretación de los principales resultados del proyecto.
Comparación del desempeño de los modelos respecto de la línea base.
¿Qué aprendieron de los datos, del problema y de las técnicas implementadas?
¿Qué recomendaciones pueden realizar a partir de sus resultados?

## Limitaciones y trabajo futuro

_Limitaciones de los datos y de la formulación del problema_

La unidad de análisis es cada reporte, y la etiqueta se define a partir del código de cierre cuando es falso. El modelo aprende a identificar reportes que recibieron ese código y se debería evaluar que tanta es la calidad de la información,  tenemos que reconocer que puede haber ciertos errores en la caputa de la información, incluso en la página de la C5 dice que sí se pueden realizar modificaciones. Además, el código de cierre se conocer hasta después de atender el reporte, mientras que los predictores deben estar disponibles cuando este se crea. Antes de usar el modelo, es muy importante verificar que ninguna variable incluya información generada después de levantar el reporte. 

Los resultados también dependen de la calidad y cobertura de los datos. Por ejemplo, si hay diferencias en la captura de coordenadas, el registro de los códigos de cierre o el volumen de reportes entre alcaldías y tipos de incidente. También es importante revisar los reportes duplicados, por un lado aportan más información al modelo, pero también podrían estando sobrerrepresentando ciertos casos.

_Limitaciones metodológicas de las técnicas implementadas_

En el aprendizaje supervisado, la clase falsp representa una parte relativamente baja de los reportes, eso puede representar u nreto para que el modelo lo pueda predecir adecuadamente. El reflejo de esta situació nes que el accuracy fuera alto, con las me´tricas de eficiencia y recall bajas, incluso con la implmentación incial sin predecir adecuadamente las falsas alarma. aunque se detecten pocas falsas alarmasXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXX XXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXX

DBSCAN aporta una descripción geográfica, pero sus resultados son sensibles a la elección de los parámetros (eps y min_samples) y al tamaño de la muestra. En las pruebas, ambos parámetros cambiaron al mismo tiempo, así que no se puede separar su efecto. También se observó un clúster dominante, lo que reduce la capacidad de segmentar el área en grupos de tamaño semejante. DBSCAN no utiliza los códigos de cierre para construir los grupos ni predice la etiqueta de un reporte nuevo, la distribución de F se analiza después, comparando los códigos dentro de cada clúster.

_Supuestos de la evaluación retrospectiva y diferencias con una implementación en tiempo real_

Las métricas semanales se calcularon ordenando retrospectivamente los reportes de cada semana y seleccionando los 100 scores más altos. Este cálculo supone que ya se conoce el conjunto completo de reportes de esa semana. En tiempo real, los reportes llegan de manera continua, al inicio de la semana aún no se sabe cuántos casos van a llegar después y, por tanto, cuáles terminarán entre los 100 scores más altos.

El límite semanal tampoco nos puede decir por sí solo cómo distribuir la capacidad entre turnos y horas. Si se revisan hasta cinco casos por turno, con tres turnos al día, la capacidad supuesta sería de 15 verificaciones diarias. Frente a más de 40 casos falsos que llegan al día, la capacidad no alcanzaría para revisar todos, habría que establecer cómo priorizar los casos, qué hacer con los pendientes y cómo considerar la disponibilidad de operadores y cámaras. Una selección al cierre de cada hora permitiría ordenar los casos de ese intervalo, pero implicaría esperar hasta que termine la hora. Una decisión inmediata requeriría una regla de priorización continua.

_Implicaciones prácticas y éticas_

El modelo debería utilizarse como apoyo para priorizar revisiones, no para confirmar automáticamente que un reporte es una falsa alarma ni para reducir la atención que recibe. Un falso negativo podría dejar sin revisión un caso que sí requería atención, mientras que una concentración excesiva de recursos en zonas con muchos reportes podría dejar con menor cobertura a zonas con menos registros.

También es importante recordar que el código F es una clasificación de cierre y no demuestra por sí solo la intención de quien realizó la llamada. Los resultados deben revisarse con personal operativo y monitorearse por alcaldía, tipo de incidente y canal de entrada. El acceso a folios y coordenadas debe limitarse a lo necesario para la evaluación, manteniendo controles sobre el uso y resguardo de esos datos.


_Posibles mejoras y siguientes pasos_

Como siguientes pasos, primero se podría acortar el periodo de análisis, ya que en el primer trimestre con el que se tienen datos se observa un valor atípico de falsas alarmar, quizá eliminándolo las métricas del modelo podrían mejorar. Además, se podría complementar la información de la base del C5 con datos externos sobre la infraestructura vial cercana a cada reporte. Por ejemplo, se podría identificar el tipo de vialidad y si se trata de una avenida con alta afluencia vehicular. También se podría incorporar información relacionada con as condiciones del tiempo en el  momento del reporte, e.g. lluvia, si es hora pico, etc.

También se podrían agrupar algunas variables categóricas a partir de su relación con el código de cierre. Por ejemplo, si ciertos tipos de accidente presentan una proporción de cierres falso superior al 40%, se podría crear una categoría que los reúna y comparar su capacidad predictiva con la de las categorías originales. Aunque ese umbral se tendría que calcularse con los datos de entrenamiento de cada partición temporal, para evitar  _data leakage_.

Además, se podrían hacer experimentos agregando o quitando grupos de variables y comparando los resultados para los mismos periodos y métricas, en especial la eficiencia@100 y la cobertura@100. Así se podría identificar qué información mejora la priorización semanal y si esa mejora se mantiene en distintos trimestres.

Respecto a cómo conciliar la formulació ndel modelo con la vida real, se propone realizar una prueba en pseudo tiempo real. Se entrenaría el modelo con datos anteriores y después se le entregarían los reportes de prueba uno por uno, respetando el orden y las fechas en que ocurrieron. El modelo calcularía cada score con las variables disponibles al momento de crear el reporte. La simulación incorporaría una capacidad por turno u hora, según el número de operadores y cámaras disponibles, y permitiría mantener una cola priorizada de casos pendientes.

Al concluir la simulación, cuando ya se conozcan los códigos de cierre, se medirían eficiencia y cobertura por periodo, además del tiempo de espera, el tamaño de la cola, los casos que no se atendieron y la capacidad que quedó sin usar. Esto permitiría comparar una regla de capacidad semanal con alternativas por turno u hora. Si la simulación resulta viable, el siguiente paso sería una prueba piloto en modo sombra: generar scores sin modificar la atención actual y contrastar posteriormente las prioridades con los códigos de cierre reales.


## Referencias

Centro de Comando, Control, Cómputo, Comunicaciones y Contacto Ciudadano de la CDMX (C5). (2026, 1 de septiembre). Incidentes viales reportados por C5 [Conjunto de datos]. Portal de Datos Abiertos de la CDMX. Recuperado el 30 de noviembre de 2026, de https://datos.cdmx.gob.mx/dataset/incidentes-viales-c5

Alonso C., J. C., Hoyos B., C. C., & Largo L., M. F. (2025). Una introducción a los modelos de Clústering empleando R. Universidad Icesi. https://doi.org/10.18046/EUI/bda.h.6

Molnar, Christoph (2024). Interpretable Machine Learning. A Guide for Making Black Box Models Explainable. Independently published.
