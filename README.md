# Clasificación de textos en Esperanto: comunicación digital

Proyecto de **Minería de Textos · 5 ADE-INF · Curso 2026/2027**.

**Autoras:** Sofia Azpiroz, Paloma Belenguer y Gabriela Fernández.

Desarrollamos un sistema que clasifica párrafos en Esperanto sobre tres temas próximos: **correo electrónico, mensajería instantánea y redes sociales**. El proyecto recorre el proceso completo: recopilación de textos, procesamiento lingüístico mediante reglas propias, entrenamiento y evaluación de clasificadores y aplicación a páginas web reales.

El código, los datos de respaldo y los resultados se encuentran en el [notebook del proyecto](<Comunicacion_Digital_Completo(1).ipynb>).

## Categorías y datos

Las categorías comparten vocabulario sobre usuarios, mensajes y servicios de comunicación, por lo que distinguirlas requiere algo más que separar temas completamente diferentes.

| Etiqueta | Contenido | Párrafos | Artículos |
|---|---|---:|---:|
| `correo_electronico` | Correo, buzones, clientes, protocolos y spam | 176 | 23 |
| `mensajeria_instantanea` | Chats, SMS y aplicaciones de mensajería | 129 | 40 |
| `redes_sociales` | Perfiles, publicaciones y comunidades en línea | 270 | 45 |
| **Total** | | **575** | **108** |

El corpus procede de Wikipedia en Esperanto. Cada párrafo conserva la categoría de su artículo, y su procedencia se registra con el título, la revisión y los enlaces correspondientes.

## Cómo ejecutar el proyecto

### Google Colab

1. Descarga el notebook de este repositorio o ábrelo desde la pestaña **GitHub** de [Google Colab](https://colab.research.google.com/).
2. Utiliza un entorno de ejecución de Python con CPU; el proyecto no necesita GPU.
3. Revisa los parámetros de la celda de preparación.
4. Selecciona **Entorno de ejecución → Ejecutar todo**.

El cuaderno incorpora una copia comprimida del corpus y copias de las páginas de prueba. No requiere subir archivos de datos ni introducir respuestas durante la ejecución. Las descargas tienen control de errores y recurren a las copias guardadas si fallan.

Si falta alguna dependencia, ejecuta esta celda antes de los imports:

```python
%pip install requests beautifulsoup4 pandas numpy matplotlib scikit-learn
```

### Ejecución local

Con Python 3 y un entorno virtual activo, instala las dependencias y abre Jupyter:

```bash
python -m pip install jupyter requests beautifulsoup4 pandas numpy matplotlib scikit-learn
jupyter notebook
```

Abre el archivo `.ipynb` y ejecuta sus celdas en orden. La carpeta de resultados se crea en el directorio de trabajo de la sesión.

### Parámetros

| Parámetro | Valor inicial | Función |
|---|---|---|
| `REGENERAR_DATOS` | `False` | Usa el corpus integrado. Con `True`, vuelve a descargar las revisiones fijadas de los artículos mediante la API. |
| `DESCARGAR_WEB` | `True` | Descarga las páginas de prueba en directo. Si una descarga falla, usa su copia de respaldo. |
| `SEMILLA` | `42` | Fija los muestreos y la distribución de artículos entre pliegues. |
| `SALIDA` | `'resultados_comunicacion_digital'` | Define dónde se guardan los archivos generados. |

Para trabajar sin realizar peticiones a las fuentes web, configura `REGENERAR_DATOS = False` y `DESCARGAR_WEB = False`. Las dependencias deben estar instaladas previamente.

## Desarrollo

### 1. Construcción del dataset

- Obtención de revisiones concretas de Wikipedia en Esperanto mediante su API.
- Extracción de párrafos con `BeautifulSoup`, excluyendo tablas, referencias y otros bloques ajenos al contenido principal.
- Normalización Unicode y limpieza de enlaces, direcciones de correo, referencias y espacios.
- Filtrado de párrafos con menos de 15 palabras y eliminación de duplicados exactos.
- Exportación de `dataset.csv` en UTF-8, con separador `;` y cabecera `text;class`.
- Registro de procedencia en `fuentes.csv`.

Se revisa una muestra de **45 párrafos**, 15 por clase, para distinguir textos claros, dudosos o fuera de categoría. En los resultados guardados, **20 de 45** se consideran dudosos y ninguno de la muestra se marca como fuera de clase. Por defecto no se retiran párrafos mediante esta revisión.

### 2. Modelo lingüístico propio

El procesamiento del Esperanto se implementa desde cero mediante reglas, sin utilizar spaCy, NLTK ni Stanza para el análisis lingüístico.

Incluye:

- Tokenización y división básica en oraciones.
- Lematización mediante terminaciones y excepciones.
- Etiquetado gramatical y rasgos morfológicos.
- Gestión de stopwords, conservando la negación `ne`.
- Objetos `Doc`, `Token` y `Oracion`, con una interfaz inspirada en spaCy.

Ejemplo de uso, una vez ejecutadas las celdas que definen `nlp`:

```python
doc = nlp('La uzantoj sendis privatajn mesaĝojn.')

for token in doc:
    print(token.text, token.lemma_, token.pos_, token.morph)

doc.to_dataframe()
```

El notebook incluye **22 casos de comprobación** de lema, categoría gramatical y morfología, además de verificaciones de normalización, stopwords y oraciones.

### 3. Entrenamiento y evaluación

Se comparan cinco representaciones con dos algoritmos:

| Representaciones | Algoritmos |
|---|---|
| BoW y TF-IDF de palabras sin el NLP propio | Regresión logística y Naive Bayes multinomial |
| One-hot, BoW y TF-IDF de lemas | Regresión logística y Naive Bayes multinomial |

La partición se realiza **por artículos**: todos los párrafos de un mismo artículo pertenecen al mismo pliegue. Así se evita compartir artículos entre entrenamiento y prueba.

El pliegue 0 se reserva como test. Los cuatro restantes se utilizan para comparar las diez combinaciones mediante validación cruzada, eligiendo la de mayor **F1 macro medio**. La vectorización se integra en un `Pipeline`, de modo que el vocabulario se aprende dentro de cada entrenamiento.

La combinación elegida se evalúa en el test reservado con accuracy, F1 macro, métricas por clase y matriz de confusión. También se compara con un clasificador que siempre predice la clase mayoritaria del entrenamiento.

### 4. Clasificación de páginas web

El método seleccionado se vuelve a entrenar con todo el corpus y se aplica a **siete páginas**: una de Wikipedia, tres de Vikinovaĵoj y tres de Libera Folio.

El scraping extrae el contenido principal de cada página. Se descartan párrafos idénticos a los del corpus y se calcula la probabilidad de cada categoría por párrafo. La predicción de la página corresponde a la categoría con mayor probabilidad media.

## Resultados guardados en el notebook

El modelo seleccionado es **BoW de lemas + Naive Bayes multinomial**.

| Medida | Resultado |
|---|---:|
| Párrafos de entrenamiento / test | 416 / 159 |
| Artículos de entrenamiento / test | 86 / 22 |
| Mejor F1 macro en validación sobre train, sin NLP propio | 0,662 |
| Mejor F1 macro en validación sobre train, con lemas | 0,683 |
| Accuracy en test | 0,679 |
| F1 macro en test | 0,666 |
| F1 macro en test del baseline de clase mayoritaria | 0,123 |
| F1 macro en validación cruzada adicional sobre todo el corpus | 0,734 ± 0,068 |
| Páginas clasificadas según su etiqueta esperada | 6 de 7 |

La validación cruzada adicional resume la variación entre cinco pliegues. Como el método ya se seleccionó utilizando parte de esos datos, se interpreta como un análisis complementario, no como una segunda evaluación completamente independiente.

## Archivos generados

Los siguientes archivos se escriben en la carpeta indicada por `SALIDA`:

| Archivo | Contenido |
|---|---|
| `dataset.csv` | Corpus etiquetado con columnas `text;class` |
| `fuentes.csv` | Procedencia, revisión y atribución de los párrafos |
| `muestra_revision.csv` | Muestra anotada para revisar el ruido de las etiquetas |
| `particiones.csv` | Asignación de párrafos y artículos a los pliegues |
| `comparacion_modelos.csv` | Comparación de las diez combinaciones |
| `metricas.csv` e `informe_clasificacion.csv` | Métricas globales y por categoría |
| `matriz_confusion.csv` | Aciertos y confusiones entre clases |
| `predicciones_test.csv` y `errores.csv` | Predicciones del test y casos mal clasificados |
| `validacion_cruzada.csv` | Resumen de la validación cruzada adicional |
| `resultados_web.csv` y `parrafos_web.csv` | Predicciones y textos de las páginas de prueba |
| `resumen_ejecucion.json` | Resumen de datos, método y resultados |
| Archivos `.png` | Gráficos de comparación, matriz de confusión y probabilidades web |

Los modelos permanecen en memoria durante la sesión: el notebook no exporta un clasificador serializado.

## Limitaciones y comprobación de resultados

- **Tamaño y desequilibrio del corpus.** Las clases tienen distinta representación y ninguna alcanza los 300 párrafos recomendados en el enunciado. La ponderación de clases se utiliza en regresión logística; el Naive Bayes seleccionado conserva su configuración por defecto.
- **Etiquetas heredadas del artículo.** Un párrafo puede hablar de fechas o empresas sin distinguir claramente la categoría. El 44 % de casos dudosos corresponde a la muestra revisada, no a una medición exacta de todo el corpus.
- **Reglas lingüísticas sin contexto.** Las excepciones y la división básica en oraciones no cubren todos los usos del Esperanto. Superar los casos de comprobación no equivale a medir la precisión del NLP sobre textos nuevos.
- **Errores diferentes según la clase.** Redes sociales tiene recall de 0,917, pero precisión de 0,485 en test: recupera muchos párrafos de su clase y también recibe falsos positivos.
- **Evaluación web pequeña.** Siete páginas sirven como demostración. Acertar seis no permite estimar con precisión el rendimiento en cualquier web en Esperanto.
- **Probabilidades orientativas.** Las salidas de Naive Bayes no se han calibrado y no deben interpretarse como certezas.
- **Reproducibilidad.** La semilla y las revisiones fijadas estabilizan los datos y las particiones. Las dependencias no están fijadas a versiones concretas y las páginas descargadas en directo pueden cambiar.

Para comprobar los resultados, ejecuta el cuaderno completo con la copia integrada del corpus y contrasta las tablas con `metricas.csv`, `informe_clasificacion.csv` y `resumen_ejecucion.json`. La columna `origen` de `resultados_web.csv` permite distinguir descargas directas y copias de respaldo.

Posibles mejoras son ampliar el corpus, revisar las etiquetas párrafo a párrafo, añadir pruebas lingüísticas independientes, calibrar probabilidades y utilizar una evaluación anidada para comparar modelos con mayor rigor.

## Fuentes y atribución

- [Wikipedia en Esperanto](https://eo.wikipedia.org/): fuente del corpus y de la página de prueba sobre MIME. La atribución y las revisiones del corpus se exportan en `fuentes.csv`; el notebook identifica estos textos con licencia [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/).
- [Vikinovaĵoj](https://eo.wikinews.org/): tres noticias de prueba, con URL, revisión y atribución registradas en el notebook.
- [Libera Folio](https://www.liberafolio.org/): tres artículos de prueba; sus condiciones de reproducción se enlazan en [Pri Libera Folio](https://www.liberafolio.org/pri-libera-folio/).
- [Guía de Esperanto de la asignatura](https://jparisu.github.io/nlp-esperantilo/es/guide/esperanto/): referencia lingüística del proyecto.

Las condiciones de los textos de terceros se mantienen separadas de las del código. Este README no establece una licencia de software para el proyecto.

## Uso de IA

Se han utilizado herramientas de IA como apoyo en la programación y la revisión, según se declara en el notebook. El proyecto incluye las decisiones metodológicas, el código y los resultados para facilitar su revisión y explicación.
