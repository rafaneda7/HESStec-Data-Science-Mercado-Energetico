# Despliegue en GitHub Pages

Edición preparada para el repositorio `rafaneda7/HESStec-Data-Science-Mercado-Energetico`.

1. Comprueba los derechos de reutilización de datos y resultados antes de publicar. Consulta `fuentes_y_derechos.md`. No se incluye el logotipo oficial.
2. Copia el contenido del ZIP sobre tu clon del repositorio (no reemplaces `.git`). Elimina los archivos antiguos `dashboard/js/lab.js` y `dashboard/js/ml-data.js` si existen; ya no son necesarios. No borres el notebook ni los gráficos de análisis.
3. Revisa `git status` y `git diff` antes de confirmar. Incluye los archivos nuevos `index.html` y `.nojekyll`, el HTML y sus fuentes, el notebook, README y documentación. Usa una rama y Pull Request si `main` está protegida.
4. En Settings > Pages, selecciona Deploy from a branch, `main`, `/ (root)` y Save. Ya estaba configurado en la captura anterior. En Actions comprueba que la ejecución de Pages termina en verde.
5. Abre https://rafaneda7.github.io/HESStec-Data-Science-Mercado-Energetico/ y prueba navegación, fuentes, simulador y tema.

El archivo raíz `index.html` redirige a `dashboard.html`; no duplica el contenido. `.nojekyll` permite servir los archivos sin procesarlos con Jekyll. El notebook genera el único dashboard autónomo. No necesitas instalar Python en el servidor ni entrenar ML en GitHub Actions. Para actualizar análisis, ejecuta el notebook localmente con `uv`, verifica el HTML regenerado y confirma los archivos revisados en Git.

La configuración desde raíz publica los archivos de la rama; revisa que no existan datos privados, credenciales ni recursos sin autorización. Este ZIP conserva los datos y resultados de la edición analítica anterior; no certifica sus derechos de redistribución. No se han cambiado permisos ni publicado commits remotamente.
