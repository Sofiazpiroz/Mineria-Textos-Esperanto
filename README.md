# Clasificación de textos en Esperanto: comunicación digital

Práctica de Minería de Textos (4 INF-A, 2026/2027). Este sistema clasifica párrafos y páginas web en Esperanto en tres clases cercanas: `correo_electronico`, `mensajeria_instantanea` y `redes_sociales`.

**Equipo:** _completar_

## Ejecutar

1. Abrir https://colab.research.google.com/ → Archivo → Subir cuaderno → `Comunicacion_Digital_Completo.ipynb`.
2. Entorno de ejecución → Ejecutar todo. No necesita GPU ni ficheros adicionales; tarda menos de 1 minuto.

El cuaderno es autocontenido. Integra el código de generación del dataset, una copia fijada de los textos y de las páginas de prueba, de modo que funciona aunque fallen Wikipedia o las webs.

Parámetros, en la celda de preparación:

| Parámetro | Valor por defecto | Qué hace |
|---|---|---|
| `REGENERAR_DATOS` | `False` | Con `True`, descarga de nuevo el corpus desde la API de Wikipedia. |
| `DESCARGAR_WEB` | `True` | Intenta descargar en directo las páginas de prueba; si falla, usa la copia integrada. |

## Contenido

| Archivo | Contenido |
|---|---|
| `Comunicacion_Digital_Completo.ipynb` | Cuaderno completo (fases 1–3) con sus salidas. |
| `data/dataset.csv` | Dataset `text;class` (UTF-8, separador `;`). |
| `data/fuentes.csv` | Artículo, revisión e historial de cada párrafo. |
| `data/copia_fuentes.csv` | Copia fijada de los textos con su procedencia. |
| `data/muestra_revision.csv` | Muestra anotada (15 párrafos por clase) para medir el ruido. |
| `data/revision_propuesta.csv` | Todas las anotaciones de revisión. |
| `data/webs_reservadas.json` | Copia de las siete páginas web de prueba. |
| `resultados_comunicacion_digital/` | Comparación de modelos, métricas, validación cruzada, matriz de confusión, errores, ruido y resultados web. |
| `GUIA_DEFENSA.md` | Preguntas y decisiones que el equipo debe saber explicar. |

## Resumen de resultados

- **Corpus:** 575 párrafos de 108 artículos (correo 176, mensajería 129, redes sociales 270).
- **Ruido de etiquetas:** en una muestra anotada a mano, el 44 % de los párrafos son genéricos y ninguno pertenece a otra clase.
- **NLP propio:** tokenizador, lematizador, POS, morfología, stop-words y API como la de spaCy, con 22 casos de prueba superados.
- **Selección del modelo:** se compararon 5 representaciones (one-hot, BoW y TF-IDF, con y sin NLP) × 2 algoritmos (regresión logística y Naive Bayes) con validación cruzada solo sobre train.
  - Con los lemas del NLP propio mejoran todas las combinaciones: el mejor F1 pasa de 0,662 a 0,683.
  - Elegido: **BoW de lemas + Naive Bayes**.
- **Evaluación del modelo elegido:**
  - Test (20 % de los artículos): accuracy 0,679 y F1 macro 0,666.
  - Validación cruzada de 5 pliegues: F1 macro 0,734 ± 0,068, frente a 0,217 de la clase mayoritaria.
- **Páginas web:** 6 de 7 bien clasificadas, de tres fuentes (Vikipedio, Vikinovaĵoj y Libera Folio).

La partición en pliegues se hace con Python (`random`, semilla 42), así que los resultados son los mismos en cualquier versión de las librerías.

## Regenerar el dataset

En la celda de preparación del cuaderno, poner `REGENERAR_DATOS = True` y ejecutar todo. Se descargan de nuevo de la API de Wikipedia las revisiones fijadas de los 108 artículos; si alguna descarga falla, se usa la copia guardada.
