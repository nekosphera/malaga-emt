# Posiciones de autobuses EMT Málaga

Copia automática (cada hora) del dataset abierto del Ayuntamiento de Málaga:
https://datosabiertos.malaga.eu/recursos/transporte/EMT/EMTlineasUbicaciones/lineasyubicaciones.csv

- `data/ubicaciones_actual.csv` → última descarga
- `data/historico/AAAA-MM-DD/AAAA-MM-DD_HHMM.csv` → todas las descargas

Uso en Databricks Free Edition: Workspace → Create → Git folder → pegar la URL de este repo (sin cambiar el nombre de la carpeta) → abrir `databricks_lectura.py` → Run all.
