# Despliegue en GitHub Pages

Repositorio: `rafaneda7/HESStec-Data-Science-Mercado-Energetico`.

## Migrar desde la estructura anterior

1. Revisa los derechos de reutilización de datos y resultados (véase [fuentes y derechos](fuentes_y_derechos.md)). No se incluye el logotipo oficial. La separación de la web no convierte los archivos de un repositorio público en privados.
2. Desde el clon local, comprueba `git status`, guarda tus cambios propios y ejecuta `git switch main` y `git pull --ff-only origin main`. Si `main` está protegida, usa una rama y un Pull Request.
3. Extrae el ZIP en una carpeta temporal; copia sus contenidos (incluidos los archivos ocultos) a la raíz del clon. Conserva `.git`. Verifica que `docs/index.html` y `proyecto/` están presentes y completos antes de retirar las rutas antiguas.
4. Desde la raíz del clon, retira **solo** las antiguas rutas versionadas tras comprobar que no contienen cambios personales que necesites conservar:

```bash
git rm -r --ignore-unmatch -- dashboard datos documentacion resultados
git rm --ignore-unmatch -- dashboard.html index.html .nojekyll
git add docs proyecto README.md notebook_completo.ipynb .gitignore pyproject.toml LICENSE .gitattributes
git status
git diff --cached --stat
git commit -m "refactor: reorganize repository and isolate GitHub Pages site"
git push origin main
```

Si la rama está protegida, sustituye el último comando por `git push -u origin <nombre-de-rama>` y completa el Pull Request. No uses `git rm -f` ni borres archivos sin respaldo.

## Configuración de GitHub Pages

En [Settings > Pages](https://github.com/rafaneda7/HESStec-Data-Science-Mercado-Energetico/settings/pages), selecciona **Deploy from a branch**, `main`, `/docs` y pulsa **Save**. Conserva HTTPS. En [Actions](https://github.com/rafaneda7/HESStec-Data-Science-Mercado-Energetico/actions), comprueba que la publicación de Pages termine correctamente y corresponda al commit nuevo.

- URL pública principal: https://rafaneda7.github.io/HESStec-Data-Science-Mercado-Energetico/
- El enlace antiguo terminado en `/dashboard.html` deja de ser la ruta de publicación. Usa la URL principal.
- `docs/index.html` contiene toda la presentación, sin redirecciones ni recursos locales obligatorios. `docs/.nojekyll` desactiva el procesamiento Jekyll.
- Solo `docs/` se publica como sitio; no se requiere Python, entrenamiento de ML ni un workflow personalizado en el servidor.

## Actualización del análisis

Desde la raíz, instala las dependencias con `uv sync` y abre el notebook con `uv run jupyter lab`. Ejecuta el notebook; la celda final genera `docs/index.html` a partir de `proyecto/dashboard/`. Abre el HTML en el navegador, verifica el resultado y sube los cambios revisados a `main`. GitHub Pages volverá a publicar el sitio.

Este ZIP conserva los datos y resultados de la edición analítica previa; no certifica sus derechos de redistribución. No se han publicado commits ni modificado permisos remotamente.
