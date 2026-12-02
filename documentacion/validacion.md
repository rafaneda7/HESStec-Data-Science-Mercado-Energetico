# Verificación técnica

## Ejecutado

- Notebook completo ejecutado con nbclient en Python 3.13.5, 39 celdas (20 de código), sin salidas de error en la ejecución definitiva. 16 figuras analíticas generadas. Dependencias directas fijadas en pyproject.toml.
- Aserciones de 35 filas, identificadores únicos, valores positivos, totales oficiales, ausencia de nulos en IDAE, ausencia de grupos de beneficiario/diseños idénticos entre train y test, separación de grupos en los folds, columnas efectivas del pipeline y coincidencia de MAE con CSV. Los indicadores y escenarios REE también incluyen aserciones.
- Optuna 62 trials, 5 regresores y 2 baselines; configuración final Ridge con alpha 0,0523197923. Se corrigió un fallo de comprobación del ColumnTransformer que estaba contando columnas descartadas (remainder). La ejecución final es completa. La prueba se había mostrado en un prototipo previo; no se usó para elegir parámetros ni variables, pero no constituye confirmación externa.
- Sintaxis JS comprobada con Node. Chromium/Playwright: navegación de las siete secciones, filtro de año y descarga CSV de mercado, escenario favorable y CSV de ahorro, laboratorio con métrica y número de trials, apertura de panel desplegable, JSON de resultados exacto y CSV de siete predicciones. No se registraron excepciones JS en este recorrido.
- Laboratorio sin desbordamiento horizontal a 1440, 768 y 375 px (comprobación de escritorio visual y 768/375 por scrollWidth). Capturas en `resultados/graficos/`.

## Pendiente o bloqueado

- Apertura `file://`: Chromium del entorno devuelve ERR_BLOCKED_BY_ADMINISTRATOR. Se cargó el HTML autocontenido directamente en memoria, no se afirma que file:// haya pasado. Prueba local en el equipo del usuario.
- uv.lock: `uv lock --offline` falló por falta de paquetes en caché y red deshabilitada. Crear el archivo mediante uv lock con conexión.
- No se ha probado CI remoto, todos los navegadores, auditoría WCAG completa ni los enlaces externos individualmente.
- Revisión de condiciones de reutilización y validación externa del modelo. No se publicó repositorio ni se generó PDF.


## Revisión 4.1

- Notebook reestructurado con separación de instrucciones, sangría consistente, bloques de código e imports más legibles. Se ejecutaron las 20 celdas de código sin errores, incluidas las 62 pruebas de Optuna y el nuevo diagnóstico de escalado. El resultado final se conserva: Ridge, MAE CV 2.065.275,34 €, MAE de prueba 3.304.149,84 €.
- Cinco regresores y dos baselines; el diagnóstico compara diez configuraciones, con y sin escalado sobre los cuatro folds y sin usar la reserva. Se mantienen los hiperparámetros iniciales en ese diagnóstico; no constituye una comparación de hiperparámetros optimizados en ambas escalas.
- Node y Chromium/Playwright: siete pestañas, página auxiliar de fuentes (29 fuentes de datos y contexto, 9 complementarias), ambos accesos, búsqueda por IDAE, navegación a laboratorio, 38 enlaces externos presentes, vista a 1440/768/375 px sin desbordamiento de la página de fuentes. Probado filtro anual, exportación CSV de mercado, escenario favorable y CSV del simulador, exportación JSON de laboratorio. No se observan errores JS en el recorrido de navegación.
- Se preservan las restricciones anteriores sobre derechos, validación externa, enlaces externos no auditados individualmente, uv.lock y apertura file://.


## Revisión 4.2

- El notebook se ejecutó completo (20 celdas de código, sin errores). Las métricas de prueba coinciden exactamente con las de 4.1; no se modificó el entrenamiento, la selección de modelos ni el escalado.
- Se comprobaron las conclusiones de ML y mercado comparando sus valores con los JSON generados. Pruebas de ramas con copias de los objetos de resultados (solo casos de prueba, sin entrenar ni exportar datos sintéticos): modelo seleccionado distinto, MAE superior, inferior e igual a la referencia, sesgo positivo y ausencia de importancias positivas. Se mantiene la cautela sobre la reserva visible en el prototipo previo.
- Se corrigió la frase histórica de cuota renovable 2021–2025: el cálculo de las tablas empleadas da 47,2 % → 55,5 %, no 56,8 % → 55,5 %. No se alteró el dataset.
- Node comprobó la sintaxis de todos los archivos JavaScript. Chromium comprobó ambos HTML autocontenidos cargados en memoria: seis entradas comerciales, botón inferior derecho Machine Learning Lab y aria-current, los seis paneles, filtro anual, valores de escenarios procedentes del JSON, cambio de escenario, las seis conclusiones automáticas de ML, exportación JSON idéntica al resultado de Python y búsqueda de fuentes con navegación a ML. Sin excepciones JS en este recorrido. Acceso técnico visible a 1440, 768 y 375 px y laboratorio sin desbordamiento horizontal en las pruebas móviles.
- El notebook regenera `dashboard.html` y `dashboard-personal.html` si existe el logo local. Las conclusiones cuantitativas del mercado y el laboratorio se exportan con los datos. No se modifican automáticamente noticias, referencias, hipótesis comerciales ni el README histórico. Los cambios de esquema o nuevas convocatorias requieren revisar las aserciones.
- Siguen pendientes la validación externa del modelo, la auditoría exhaustiva de enlaces externos/accesibilidad, uv.lock y la comprobación de apertura por file:// en el ordenador del usuario. No se ha publicado el proyecto en GitHub.
