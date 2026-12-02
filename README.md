# HESStec · Inteligencia empresarial y Data Science

**Proyecto de portfolio independiente | Regresión supervisada · Mercado energético español · Business Intelligence.**

Estudio de HESStec y del mercado de almacenamiento eléctrico, con un notebook autónomo de 18 capítulos y una aplicación HTML interactiva en español. No representa a HESStec ni utiliza información interna. El HTML sustituye a la presentación PDF. No se incluyen modelos de clasificación, series temporales ni scripts Python auxiliares.

## Presentación

- [Dashboard HTML autocontenido](dashboard.html): abre el archivo directamente en tu navegador.
- [Notebook completo](notebook_completo.ipynb): núcleo reproducible del proyecto.
- [Fuentes y derechos](documentacion/fuentes_y_derechos.md) · [Auditoría metodológica](documentacion/auditoria_referencia.md) · [Validación](documentacion/validacion.md).

![Perfil empresarial](resultados/graficos/dashboard_perfil.png)


## Pregunta de negocio

¿Puede estimarse el orden de magnitud del coste subvencionable de un proyecto de almacenamiento eléctrico independiente a partir de sus características físicas y geográficas? Se utiliza regresión transversal, no forecasting. El objetivo es una cifra publicada en una convocatoria de ayudas, no una adjudicación de suministro, una venta de HESStec, un coste ejecutado ni una estimación de ahorro real.

La empresa desarrolla integración de almacenamiento y optimización de activos, por lo que la escala de los proyectos puede orientar la investigación comercial. El dashboard conserva las seis secciones originales (perfil, cronología, mercado, oportunidades, ahorro y conclusiones) y reserva el análisis de regresión para el notebook y los archivos de resultados.

## Datos

| Fichero | Fuente | Cobertura | Uso |
|---|---|---|---|
| `datos/originales/idae_2024.csv` | IDAE, resolución de 5/12/2024, anexo II tabla 1, páginas 45–46 | 35 proyectos españoles eléctricos independientes | Regresión |
| `datos/originales/annual_balance.csv` | Red Eléctrica, informe anual 2025 | 2021–2025 | KPIs de mercado |
| `datos/originales/capacity_2025.csv` | Red Eléctrica, informe anual 2025 | Cierre de 2025 | Almacenamiento y capacidad |

Datos transcritos de publicaciones oficiales; no son descargas automatizadas. La transcripción de IDAE suma 690,20 MW, 2.820,01 MWh y 706.945.721,16 € de coste subvencionable. Se conservan referencias por fila, se normalizan topónimos y se sustituyen identificadores fiscales por códigos de agrupación. Se excluyen diez proyectos térmicos. No se incorporan datos inmobiliarios ni se emplean ayudas o intensidades como predictores. La fecha de consulta es 2/12/2026; no se confunden datos de 2024 con el estado actual de las obras.

## Metodología

El [repositorio de referencia](https://github.com/mrosm-dev/ML_Prediccion_Precio_Vivienda_Madrid) inspira la secuencia, no los datos. El notebook adjunto de 106 celdas se auditó y su filosofía se adapta en 18 capítulos: extracción, objetivo, calidad, partición, K-Means exploratorio, pretratamiento, EDA uni/bi/multivariante, transformación de y, comparación, Optuna, finalistas, selección, ajuste definitivo, prueba, interpretación y exportación. Todas las funciones Python están en `notebook_completo.ipynb`.

- 28 proyectos de entrenamiento y 7 de prueba; 17 grupos en total (13/4). Componentes conexos por beneficiario o configuración MW/MWh idéntica. Semilla de partición 46, elegida según tamaño de la prueba sin mirar costes.
- `GroupKFold` de 4 folds, transformaciones aprendidas dentro de cada fold. `Pipeline`, `ColumnTransformer`, imputación, OneHot, escalado según algoritmo y `TransformedTargetRegressor` para comparar y original con log1p.
- Baseline mediano y baseline físico €/MWh, Lineal, Ridge, Árbol, Random Forest y XGBoost. Optuna con 62 trials ejecutados, incluyendo ajuste tras selección de características. Clustering solo exploratorio. LightGBM, CatBoost y SHAP no se fuerzan dada la muestra.
- Elección por MAE de validación. La selección de columnas forma parte del pipeline final. Evaluación de residuos y permutación sobre folds de entrenamiento.

### Escalado por familia

Ridge emplea `StandardScaler` en las variables numéricas por la penalización L2. Se mantiene en OLS por estabilidad numérica, aunque con intercepto no suele cambiar sus predicciones. Árbol, Random Forest y XGBoost (`gbtree`) no requieren escalado; los baselines mantienen sus unidades. Las variables OneHot permanecen en 0/1. Todo ajuste aprendido se realiza dentro de cada fold. El notebook genera `comparacion_escalado.csv` con una comparación diagnóstica de los cinco regresores en ambas configuraciones, sin consultar la prueba. El catálogo de fuentes se abre desde el acceso inferior izquierdo y muestra las secciones y usos concretos de cada referencia.

## Resultados (instantánea de la ejecución entregada) reproducidos

| Modelo | MAE inicial de validación |
|---|---:|
| Baseline €/MWh | 2,440 M€ |
| Ridge (original) | 3,369 M€ |
| Random Forest (log1p) | 4,764 M€ |
| Lineal (original) | 4,952 M€ |

Ridge final: `alpha=0.052319792315890665`, escala original del objetivo, columnas `potencia_mw`, `capacidad_mwh`, `isla`. MAE CV: 2,065 M€ (15,36 % menor que el baseline físico). El baseline físico se conserva como alternativa comercial simple.

| Prueba reservada (7 proyectos) | Ridge definitivo | Baseline €/MWh |
|---|---:|---:|
| MAE | 3,304 M€ | 5,099 M€ |
| RMSE | 5,056 M€ | 7,493 M€ |
| R² | 0,8316 | 0,6301 |
| MAPE | 16,17 % | 21,85 % |

La reducción observada de MAE es 35,21 %. El sesgo medio real menos estimado es −2,674 M€ (sobreestimación). El test no se usa para escoger parámetros ni columnas en la ejecución definitiva. No obstante, se había mostrado el test del baseline durante una ejecución preliminar antes de corregir el orden de selección de variables. Esta revisión se documenta; no se debe presentar la muestra como una validación confirmatoria totalmente nueva. Se necesita una cohorte externa y más observaciones.

![Evaluación final](resultados/graficos/13_prueba.png)

## Estructura

```text
.
├── README.md
├── notebook_completo.ipynb
├── pyproject.toml
├── .gitignore
├── dashboard.html
├── datos/
│   ├── originales/
│   └── procesados/
├── dashboard/
│   ├── index.html
│   ├── css/
│   ├── js/
│   └── assets/
├── resultados/
│   ├── graficos/
│   ├── metricas/
│   └── predicciones/
└── documentacion/
```

El notebook genera `resultados/metricas/regresion.json`, los CSV de modelos, Optuna, selección, escenarios y predicciones, `dashboard/js/data.js` y `dashboard.html`. JavaScript presenta resultados exportados, no entrena modelos ni inventa estadísticas. La calculadora de ahorro conserva su lógica de simulación independiente. No hay scripts `.py` ni PDF generados.

## Instalación con uv

Requiere Python 3.13 (probado con 3.13.5) y [uv](https://docs.astral.sh/uv/). Abre la raíz del proyecto en VS Code o terminal:

```bash
uv sync --python 3.13
uv lock
uv run jupyter lab
```

Abre `notebook_completo.ipynb` y ejecuta todas las celdas en orden. También puedes ejecutar sin interfaz:

```bash
uv run jupyter nbconvert --to notebook --execute --inplace --ExecutePreprocessor.timeout=240 notebook_completo.ipynb
```

Las dependencias directas están fijadas a las versiones utilizadas. `uv.lock` **no se incluye**: `uv lock --offline` falló porque el entorno no tiene red ni caché de ipykernel. Genera el lock con conexión y conserva el archivo resultante en el repositorio. Los tiempos pueden variar; resultados deterministas por semillas dentro de la versión de bibliotecas utilizada.

## Visualización

Abre `dashboard.html` directamente o ejecuta desde la raíz:

```bash
uv run python -m http.server 8000
```

Accede a `http://localhost:8000/dashboard.html`. El HTML autocontenido no necesita instalación ni servicios remotos. Las fuentes enlazadas sí requieren conexión. La ruta `file://` se bloqueó por políticas del entorno de pruebas; se verificó el HTML autocontenido cargado en memoria en Chromium.

## Limitaciones y siguientes pasos

Una sola convocatoria y siete casos de prueba: no es un sistema de cotización ni una estimación causal. La muestra contiene exclusivamente proyectos seleccionados para ayuda, con sesgo de selección, y las empresas relacionadas pueden no quedar totalmente identificadas. Un error medio de 3,3 M€ es significativo. La CV se reutiliza para optimización y selección, por lo que no equivale a CV anidada. Debe incorporarse una nueva cohorte independiente, p. ej. la convocatoria FEDER 2025 previa comprobación de comparabilidad, así como datos sobre tecnología, alcance y precios. No se confunden proyecciones de ahorro con resultados ML.

## Atribuciones y publicación

**Esta entrega completa es para estudio local/personal. No publicar los datos ni resultados que los reproducen sin confirmar condiciones de reutilización.** El aviso legal de la sede IDAE restringe la reproducción/distribución de contenidos y el uso comercial; no se ha verificado una autorización específica aplicable a estas transcripciones. Consultar [aviso IDAE](https://sede.idae.gob.es/la-sede/aviso-legal), [Ley 37/2007](https://www.boe.es/buscar/act.php?id=BOE-A-2007-19814) y [aviso REE](https://www.ree.es/es/aviso-legal). Citar fuente, fecha y naturaleza de los datos. El ZIP local contiene el logotipo proporcionado para uso personal. El fichero `dashboard/assets/logo-personal.png` y `dashboard.html` quedan excluidos por `.gitignore` y de la plantilla para GitHub. No se usa la marca como afiliación oficial. No se ha asignado una licencia abierta a contenidos de terceros. Para GitHub, revisar derechos antes de añadir datos, salidas de notebook, imágenes y HTML generado; se proporciona además una plantilla de código sin datos ni salidas para una publicación prudente. No se ha publicado nada automáticamente.


## Sincronización de resultados y presentación

El menú principal contiene seis secciones comerciales. El catálogo de fuentes se abre mediante el acceso de la esquina inferior izquierda. El análisis de Machine Learning se consulta exclusivamente en el notebook y sus resultados exportados. La ejecución completa del notebook vuelve a generar las conclusiones de ML (modelo seleccionado, variables, métricas, comparación con el baseline, sesgo, cobertura, importancia y limitaciones) en `regresion.json` y las conclusiones cuantitativas del mercado en `mercado.json`. Los tres escenarios iniciales del simulador también proceden del notebook. JavaScript representa estos datos; la calculadora conserva únicamente sus cálculos interactivos de escenarios hipotéticos.

1. Edita el notebook en la raíz y ejecuta todas las celdas, preferentemente tras reiniciar el kernel.
2. Abre o recarga `dashboard.html`, la única presentación final, con el logotipo integrado.
3. Conserva `dashboard/assets/logo-personal.png` y la carpeta `dashboard/`: contienen la plantilla y recursos necesarios para reconstruir el HTML. La copia descargada por separado es una instantánea y no se actualiza fuera de la carpeta del proyecto.

Los cambios de código compatibles con el esquema de exportación se reflejan al terminar la ejecución. Los textos históricos, referencias, hipótesis comerciales y cambios de estructura de datos requieren revisión manual. Las aserciones de integridad del dataset IDAE y el periodo REE corresponden a las instantáneas originales: si se incorporan nuevas fuentes, hay que revisar dichos controles y la metodología. El README conserva los resultados de esta entrega como instantánea; para resultados nuevos consulta los JSON regenerados y el notebook. No se necesita un servicio de pago ni una API de IA para las conclusiones.

## Identidad visual y navegación

Paleta de blanco, grafito y amarillo lima inspirada en la web de HESStec y la captura facilitada, con colores de gráficos diferenciados por significado. Los códigos de color son una propuesta de diseño, no un manual oficial de marca. El acceso a fuentes está situado en la esquina inferior izquierda, sin marcos. En móvil ocupa una franja propia sin tapar el contenido.

### Apariencia del dashboard
El icono de luna/sol de la esquina superior derecha permite alternar entre el modo claro (predeterminado) y el oscuro, sin reiniciar filtros ni simulaciones. La preferencia se guarda si el navegador permite almacenamiento local. Ambos temas se incluyen al reconstruir `dashboard.html` desde el notebook.
