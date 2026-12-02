# HESStec — Business Intelligence & Data Science

**Inteligencia empresarial, análisis del mercado energético y oportunidades comerciales.**

Proyecto independiente de portfolio centrado en Hybrid Energy Storage Solutions S.L. (HESStec), empresa especializada en soluciones de almacenamiento energético y gestión inteligente de activos eléctricos.

El proyecto combina investigación empresarial, análisis de datos públicos y visualización interactiva para comprender el mercado español de la energía, identificar oportunidades de negocio y explorar el valor económico del almacenamiento energético. Su enfoque está orientado al análisis comercial y al apoyo a la toma de decisiones de preventa.

## Presentación del proyecto

El dashboard reúne la investigación y el análisis en una aplicación HTML interactiva, completamente en español, con una identidad visual inspirada en HESStec.

[**Abrir demo en GitHub Pages**](https://rafaneda7.github.io/HESStec-Data-Science-Mercado-Energetico/) · [**Consultar notebook completo**](notebook_completo.ipynb)

![Captura del dashboard HESStec: perfil empresarial, indicadores y navegación](proyecto/resultados/graficos/dashboard_presentacion.png)

*Captura de la aplicación en modo claro. El dashboard también dispone de modo oscuro.*

### Contenido del dashboard

| Sección | Descripción |
| --- | --- |
| Perfil de la empresa | Actividad, tecnologías, productos, servicios y proyectos. |
| Cronología empresarial | Evolución, alianzas e hitos corporativos documentados. |
| Mercado energético | KPIs, gráficos y filtros sobre generación renovable, demanda y almacenamiento. |
| Oportunidades comerciales | Segmentos de clientes, necesidades y posibles soluciones energéticas. |
| Estudio de mercado y ahorro | Simulador interactivo de escenarios económicos y rentabilidad. |
| Conclusiones estratégicas | Interpretación de tendencias y oportunidades de negocio. |

La aplicación incorpora un catálogo de fuentes, exportación de datos, diseño adaptable a diferentes pantallas y selector de modo claro u oscuro. Para visualizarla localmente, abre `docs/index.html` en el navegador; no requiere servicios de pago. La [guía de despliegue](proyecto/documentacion/despliegue.md) explica cómo actualizar la versión en GitHub Pages.

### Estructura del repositorio

| Ruta | Contenido |
| --- | --- |
| [`docs/`](docs/) | Única presentación autónoma publicada en GitHub Pages. |
| [`proyecto/dashboard/`](proyecto/dashboard/) | Plantilla HTML, CSS y JavaScript. |
| [`proyecto/datos/`](proyecto/datos/) | Datos originales y procesados. |
| [`proyecto/resultados/`](proyecto/resultados/) | Gráficos, métricas y predicciones. |
| [`proyecto/documentacion/`](proyecto/documentacion/) | Fuentes, validación y despliegue. |
| [`notebook_completo.ipynb`](notebook_completo.ipynb) | Análisis reproducible y generación del sitio. |
| `pyproject.toml` | Dependencias gestionadas con `uv`. |

### Base analítica y tecnologías

El análisis reproducible se encuentra en `notebook_completo.ipynb`. Se utilizan Python, Pandas, NumPy, Matplotlib, Seaborn, scikit-learn y Optuna para el tratamiento y análisis de datos; HTML, CSS, JavaScript y SVG para la presentación interactiva. Las dependencias de Python se gestionan mediante `uv`.

Las fuentes principales son HESStec, Red Eléctrica, IDAE y MITECO. El catálogo del dashboard y la [documentación de fuentes](proyecto/documentacion/fuentes_y_derechos.md) recogen las referencias y su utilización.

---

**Aviso:** proyecto independiente, no oficial y sin afiliación con HESStec. Los escenarios económicos son simulaciones, no presupuestos ni ahorros reales de clientes. Esta edición no incorpora el logotipo oficial. Los derechos de reutilización de datos y derivados deben verificarse antes de publicar; la licencia MIT del repositorio no se extiende a contenidos de terceros.
