# Auditoría del notebook de referencia

Referencia: `notebook_completo(3).ipynb` aportado por el usuario (106 celdas, índices 0–105); árbol del repositorio `mrosm-dev/ML_Prediccion_Precio_Vivienda_Madrid`, rama main. Su estructura de repositorio contiene `main.ipynb`, el notebook completo en `src/notebooks`, utilidades, datos, modelos y una presentación PDF. El nuevo proyecto no copia código ni datos: conserva una secuencia didáctica única y el HTML sustituye a la presentación.

| Celdas originales | Técnica y papel | Adaptación |
|---|---|---|
| 0–4 | Importaciones, scraping paginado, objetivo | Fuente oficial, snapshot, control de errores, coste subvencionable |
| 5–30 | Inspección y normalización de campos semiestructurados | Esquema, unidades, identidad, nulos, calidad, riesgo de fuga |
| 31–34 | Train/test 80/20 | GroupShuffleSplit, semilla según tamaño, aislamiento de beneficiarios y diseños |
| 35–48 | K-Means, StandardScaler, codo, silhouette | Exploración log(MW/MWh) en train; no predictor |
| 49–61 | Feature engineering y univariante | Transformación determinista, pipeline y estadística train |
| 62–72 | Bivariante y correlaciones | Categóricas, Pearson/Spearman, redundancia, multivariante |
| 73–77 | Logaritmo del objetivo | Comparación de ambas escalas en euros mediante CV |
| 78–83 | Comparación de regresores | Dos baselines y cinco familias, 4 folds por grupos |
| 84–97 | Optuna top tres y evaluación repetida del test | Búsqueda solo en train, 62 trials totales |
| 98–101 | Comparación de error/tiempo, eliminación de columnas | Criterios explícitos, subconjuntos físicamente justificados |
| 102–105 | Ajuste final y gráfico de test | Columnas realmente aplicadas al pipeline y evaluación reservada |

## Dependencias originales observadas

`requests`, `BeautifulSoup`, `pandas`, `numpy`, `seaborn`, `matplotlib`, `optuna`, `scikit-learn`, `xgboost`, `lightgbm`, `catboost`, `joblib`, además de módulos propios `src.utils.kmeanscluster`, `toolbox_ML_v2`, `utils` y `bootcampviztools`. En el nuevo notebook no hay imports de módulos del proyecto ni modificación de sys.path; no se reutiliza el scraper inmobiliario. El código de los módulos originales no forma parte del notebook adjunto y no se auditaron internamente; por ello la posible fuga de características preprocesadas antes de CV es un riesgo, no un defecto confirmado del módulo. Se comprueba que las transformaciones aprendidas se ajusten dentro de cada fold.

## Mejoras metodológicas

Se detectan llamadas directas al test después de entrenar cada finalista (celdas 88–97), y la eliminación de variables se realiza sobre `X_train_opt` (101) mientras el pipeline final vuelve a recibir `X_train` (103); no se puede demostrar que las utilidades ocultas apliquen ese subconjunto. En el proyecto HESStec no se usan etiquetas de prueba en Optuna, ni se usa el coste para construir predictores. Se verifica la selección efectiva del ColumnTransformer. La muestra pequeña y CV reutilizada impiden inferencias confirmatorias. Se documenta una ejecución preliminar del baseline que mostró su test antes de reorganizar el orden de selección; la configuración final se elige por CV, pero la misma reserva no es una nueva validación externa.
