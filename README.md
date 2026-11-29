# Dataset de veredas de Lima Metropolitana

Clasificación de accesibilidad de veredas a partir de fotografías, en tres categorías:
A (accesible), B (parcialmente accesible) y C (no accesible).

## Archivos del repositorio
- `Análisis_EDA.ipynb`: análisis exploratorio (Python, Pandas y Matplotlib en Google Colab).
- `dataset.csv`: 286 fotografías propias (A = 160, B = 80, C = 46).
- `dataset_limpio.csv`: tras eliminar duplicados y completar datos faltantes.
- `dataset_particionado.csv`: incluye la columna `conjunto` (entrenamiento_validacion o prueba).
- `Análisis_EDA.ipynb`: análisis exploratorio y partición (Python, Pandas, Matplotlib; Google Colab).
- `dataset_limpio.csv`: 286 fotografías tras limpieza (sin duplicados; fecha y hora faltantes completadas).
- `dataset_particionado_v2.csv`: 267 fotografías (sin 19 de origen dudoso) con la columna `conjunto`
  (entrenamiento_validacion, prueba o reserva_sin_usar).
- `predicciones_prueba.csv`: predicciones del modelo sobre 30 fotografías de prueba
  (la matriz de confusión del documento usa 28, tras retirar 2 de origen dudoso).
- `plantilla_kappa.csv`: 40 fotografías etiquetadas por un etiquetador asistido por IA, para el kappa de Cohen.
- `requirements.txt`: librerías necesarias.

## Fotografías
- Dataset completo: https://drive.google.com/file/d/1DBjSSRU2HUCjAo-R1fQ6Odlv3_gO-On1/view?usp=sharing
- Partición (entrenamiento/validación y prueba): https://drive.google.com/file/d/13RLLtqOA-X_IhoyczNQjrUSH86pFn_cW/view?usp=drive_link

## Cómo ejecutar el código
1. Entra a https://colab.research.google.com y abre el cuaderno:
   Archivo > Abrir cuaderno > GitHub, y pega la URL de este repositorio.
2. Descarga `dataset.csv` de este repositorio y súbelo al panel de archivos de Colab.
3. Ejecuta las celdas en orden (Entorno de ejecución > Ejecutar todo).
4. Para la partición, descarga también las fotografías desde el enlace de Drive,
   súbelas a Colab y descomprímelas antes de ejecutar el cuaderno de partición.
Código: descargar `Análisis_EDA.ipynb` (botón Raw o Download) y abrirlo en Google Colab.
Requisitos (opcional, para uso local): `pip install pandas matplotlib numpy scikit-learn pillow`

## Qué hace el análisis
Responde: total de fotografías, cantidad por categoría, categoría minoritaria,
imágenes duplicadas y datos faltantes. Proporción por categoría: p_c = n_c / N × 100 %.
La partición separa ≈ 15 % para prueba, con bloques de captura completos en un solo
conjunto para evitar fuga de datos.
## Abrir Teachable Machine en su computadora 
Link del teachable Machine: https://teachablemachine.withgoogle.com/models/k-_0qlEW0/
Para usarlo: 
- Copia y pega el link en una ventana de google.
- Dentro de la página, sube una imagen de veredas en Lima metropolitana y verificar la categoría.

## Como abrir el prototipo web
Descargar el archivo: evaluador-de-veredas.html.zip
Descomprime el archivo y abre el pdf en google. 
## Autores
Grupo N°3 – Universidad de Lima / Inteligencia Artificial Aplicada – 2026
