# Introducción al Machine Learning aplicado a la actuaría

Materiales del curso intensivo dictado por Ian Evangelos Bounos en el Programa de Profesores Visitantes de la Facultad de Ciencias Económicas y de Administración (FCEA), Universidad de la República, Montevideo, del 30 de noviembre al 4 de diciembre de 2026.

Cada clase tiene una presentación interactiva (un único archivo HTML que se abre en el navegador) y uno o más cuadernos de Python para Google Colab.

**Presentaciones en línea:** https://ianbounos.github.io/ml-actuaria-udelar/

## Contenido

### Clase 1 · Introducción al aprendizaje automático

Aprendizaje supervisado, pérdida, sobreajuste, validación cruzada, k vecinos, regresión logística, k-medias y DBSCAN.

- Presentación: [clase1-introduccion/presentacion.html](clase1-introduccion/presentacion.html) · [ver en línea](https://ianbounos.github.io/ml-actuaria-udelar/clase1-introduccion/presentacion.html)
- Laboratorio guiado: [`clase1_laboratorio.ipynb`](clase1-introduccion/clase1_laboratorio.ipynb) [![Abrir en Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/ianbounos/ml-actuaria-udelar/blob/main/clase1-introduccion/clase1_laboratorio.ipynb)
- Ejercicios: [`clase1_ejercicios.ipynb`](clase1-introduccion/clase1_ejercicios.ipynb) [![Abrir en Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/ianbounos/ml-actuaria-udelar/blob/main/clase1-introduccion/clase1_ejercicios.ipynb)

### Clase 2 · Clasificación con clases raras y árboles

Fraude en siniestros de autos: métricas para clases desbalanceadas (ROC, precisión–exhaustividad), umbrales y árboles de decisión.

- Presentación: [clase2-clasificacion/presentacion.html](clase2-clasificacion/presentacion.html) · [ver en línea](https://ianbounos.github.io/ml-actuaria-udelar/clase2-clasificacion/presentacion.html)
- k vecinos, logística y árboles: [`clase2_knn_logistica_arboles.ipynb`](clase2-clasificacion/clase2_knn_logistica_arboles.ipynb) [![Abrir en Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/ianbounos/ml-actuaria-udelar/blob/main/clase2-clasificacion/clase2_knn_logistica_arboles.ipynb)
- Ejercicio: [`clase2_ejercicio.ipynb`](clase2-clasificacion/clase2_ejercicio.ipynb) [![Abrir en Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/ianbounos/ml-actuaria-udelar/blob/main/clase2-clasificacion/clase2_ejercicio.ipynb)

### Clase 3 · Ensambles

Bagging, bosques aleatorios y boosting; comparación con modelos lineales.

- Presentación: [clase3-ensambles/presentacion.html](clase3-ensambles/presentacion.html) · [ver en línea](https://ianbounos.github.io/ml-actuaria-udelar/clase3-ensambles/presentacion.html)
- Ensambles sobre fraude en autos: [`clase3_ensambles.ipynb`](clase3-ensambles/clase3_ensambles.ipynb) [![Abrir en Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/ianbounos/ml-actuaria-udelar/blob/main/clase3-ensambles/clase3_ensambles.ipynb)

### Clase 4 · Aplicaciones: análisis de supervivencia

Censura, Kaplan–Meier, Nelson–Aalen, modelo de Cox (verosimilitud parcial y regularización), log-rank, índice C, Brier y AUC dependientes del tiempo, árboles y bosques de supervivencia (Ishwaran et al., 2008).

- Presentación: [clase4-supervivencia/presentacion.html](clase4-supervivencia/presentacion.html) · [ver en línea](https://ianbounos.github.io/ml-actuaria-udelar/clase4-supervivencia/presentacion.html)
- Supervivencia con BrainCancer y SUPPORT: [`supervivencia_braincancer_support.ipynb`](clase4-supervivencia/supervivencia_braincancer_support.ipynb) [![Abrir en Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/ianbounos/ml-actuaria-udelar/blob/main/clase4-supervivencia/supervivencia_braincancer_support.ipynb)

### Clase 5 · Interpretar, causalidad y agrupar

Importancia por permutación, PDP/ICE, valores de Shapley, árboles sustitutos; el caso del asma y la neumonía; confusores, colisionadores, criterio de la puerta trasera, la falacia de la tabla 2 y la paradoja de Simpson; k-medias y DBSCAN.

- Presentación: [clase5-interpretabilidad-causalidad/presentacion.html](clase5-interpretabilidad-causalidad/presentacion.html) · [ver en línea](https://ianbounos.github.io/ml-actuaria-udelar/clase5-interpretabilidad-causalidad/presentacion.html)
- Para arrancar (antes de la clase): [`clase5_para_arrancar.ipynb`](clase5-interpretabilidad-causalidad/clase5_para_arrancar.ipynb) [![Abrir en Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/ianbounos/ml-actuaria-udelar/blob/main/clase5-interpretabilidad-causalidad/clase5_para_arrancar.ipynb)
- Versión completa: [`clase5_completo.ipynb`](clase5-interpretabilidad-causalidad/clase5_completo.ipynb) [![Abrir en Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/ianbounos/ml-actuaria-udelar/blob/main/clase5-interpretabilidad-causalidad/clase5_completo.ipynb)

### Trabajo final · Tarificación

Construcción de una prima pura (frecuencia × severidad) con exposición sobre una cartera de autos simulada.

- Consigna: [trabajo_final_tarificacion.pdf](trabajo-final/trabajo_final_tarificacion.pdf)
- Datos: [tf_autos_entrenamiento.csv](trabajo-final/tf_autos_entrenamiento.csv) y [tf_autos_cartera_nueva.csv](trabajo-final/tf_autos_cartera_nueva.csv)
- Presentación de apoyo: [conceptos_pricing.html](trabajo-final/conceptos_pricing.html) · [ver en línea](https://ianbounos.github.io/ml-actuaria-udelar/trabajo-final/conceptos_pricing.html)

## Cómo usar los materiales

- **Presentaciones:** descargá el HTML y abrilo con doble clic, o usá el enlace "ver en línea". Se navegan con las flechas del teclado. Las fórmulas necesitan conexión a internet (MathJax).
- **Cuadernos:** el botón "Abrir en Colab" los abre directamente. Si el CSV no está en la carpeta de trabajo, cada cuaderno lo descarga de este repositorio. Para correrlos en tu máquina alcanza con Python 3, `numpy`, `pandas`, `matplotlib` y `scikit-learn`; la clase 4 usa además `lifelines` y `scikit-survival`.
- **Datos:** todos los conjuntos de datos del curso son simulados, salvo los que se descargan de fuentes públicas dentro de los cuadernos (`insurance.csv` en la clase 1; BrainCancer y SUPPORT en la clase 4).

## Bibliografía

- Hastie, Tibshirani y Friedman, *The Elements of Statistical Learning*.
- James, Witten, Hastie y Tibshirani, *An Introduction to Statistical Learning*.
- Ishwaran, Kogalur, Blackstone y Lauer (2008), *Random survival forests*, Annals of Applied Statistics.
- Molnar, *Interpretable Machine Learning*.
- Pearl, Glymour y Jewell, *Causal Inference in Statistics: A Primer*.
