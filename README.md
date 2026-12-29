# Clasificación de especies de iris con Gamma Pydra

Implementé Gamma Pydra en Python para distinguir tres especies de iris. La validación cruzada estratificada de cinco particiones produjo una exactitud media del **92.67 %**.

| Partición | 1 | 2 | 3 | 4 | 5 |
|---|---:|---:|---:|---:|---:|
| Exactitud | 96.67 % | 90.00 % | 90.00 % | 93.33 % | 93.33 % |

El [cuaderno](gamma-pydra.ipynb) compara una división fija con validación cruzada. También simula datos faltantes en una prueba separada. El conjunto Iris se carga desde scikit-learn.

Para reproducirlo, instala las dependencias con `python -m pip install -r requirements.txt` y abre el cuaderno con `python -m jupyterlab`. Ejecuta las celdas en orden.
