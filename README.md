# Detección de anomalías industriales con PatchCore

EL7008 Procesamiento Avanzado de Imágenes, Proyecto 6.

## Requisitos

Google Drive con estos archivos en la raíz de `MyDrive`:

- `mvtec_anomaly_detection.tar.xz` (MVTec AD).
- `cookie.tar.xz` (categoría *cookie* de MVTec 3D-AD).

## Archivos

| Archivo | Contenido |
|---|---|
| `Proyecto_PAdI.ipynb` | PatchCore, DINOv2, coreset, PaDiM, pocas imágenes, galletas y demo |
| `Anomalib_PAdI.ipynb` | PatchCore de anomalib (comparación) |

## Ejecución

1. Abrir `Proyecto_PAdI.ipynb` en Colab con GPU T4 y ejecutar las celdas en orden.
2. Abrir `Anomalib_PAdI.ipynb` en Colab con GPU T4 y ejecutar las celdas en orden.

Si la sesión se reinicia, volver a ejecutar la sección *Entorno y datos* y las celdas de definición de funciones antes de seguir.

## Resultados

Los CSV se guardan en `MyDrive`.

| Resultado del informe | Sección del notebook | CSV |
|---|---|---|
| Reproducción y tasa de coreset (Tablas 2 y 5) | Resultados en MVTec AD | `patchcore_coreset.csv` |
| Mapas de hazelnut (Fig. 3) | Mapas de anomalía | |
| DINOv2 (Tabla 3) | 2.1 Backbone DINOv2 | `backbones.csv` |
| Galletas (Tabla 4, Fig. 4) | 2.2 Dataset propio | `propio_patchcore.csv`, `propio_backbones.csv` |
| PaDiM (Tabla 6) | 3.2 PaDiM | `padim.csv` |
| Pocas imágenes (Fig. 5) | 3.3 Pocas imágenes de entrenamiento | `fewshot_15.csv` |
| anomalib (Tabla 2) | `Anomalib_PAdI.ipynb` | `anomalib_15.csv` |

## Demo

Ejecutar la subsección *Demo*, al final de `Proyecto_PAdI.ipynb`, después de *2.2 Dataset propio*. Cada ejecución de la última celda inspecciona una imagen al azar de `/content/propio/demo`.
