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


## Revisión del escalado y las fuentes

- Notebook reestructurado con separación de instrucciones, sangría consistente, bloques de código e imports más legibles. Se ejecutaron las 20 celdas de código sin errores, incluidas las 62 pruebas de Optuna y el nuevo diagnóstico de escalado. El resultado final se conserva: Ridge, MAE CV 2.065.275,34 €, MAE de prueba 3.304.149,84 €.
- Cinco regresores y dos baselines; el diagnóstico compara diez configuraciones, con y sin escalado sobre los cuatro folds y sin usar la reserva. Se mantienen los hiperparámetros iniciales en ese diagnóstico; no constituye una comparación de hiperparámetros optimizados en ambas escalas.
- Node y Chromium/Playwright: siete pestañas, página auxiliar de fuentes (29 fuentes de datos y contexto, 9 complementarias), ambos accesos, búsqueda por IDAE, navegación a laboratorio, 38 enlaces externos presentes, vista a 1440/768/375 px sin desbordamiento de la página de fuentes. Probado filtro anual, exportación CSV de mercado, escenario favorable y CSV del simulador, exportación JSON de laboratorio. No se observan errores JS en el recorrido de navegación.
- Se preservan las restricciones anteriores sobre derechos, validación externa, enlaces externos no auditados individualmente, uv.lock y apertura file://.


## Revisión de la sincronización

- El notebook se ejecutó completo (20 celdas de código, sin errores). Las métricas de prueba coinciden exactamente con las de la revisión del escalado; no se modificó el entrenamiento, la selección de modelos ni el escalado.
- Se comprobaron las conclusiones de ML y mercado comparando sus valores con los JSON generados. Pruebas de ramas con copias de los objetos de resultados (solo casos de prueba, sin entrenar ni exportar datos sintéticos): modelo seleccionado distinto, MAE superior, inferior e igual a la referencia, sesgo positivo y ausencia de importancias positivas. Se mantiene la cautela sobre la reserva visible en el prototipo previo.
- Se corrigió la frase histórica de cuota renovable 2021–2025: el cálculo de las tablas empleadas da 47,2 % → 55,5 %, no 56,8 % → 55,5 %. No se alteró el dataset.
- Node comprobó la sintaxis de todos los archivos JavaScript. Chromium comprobó ambos HTML autocontenidos cargados en memoria: seis entradas comerciales, botón inferior derecho Machine Learning Lab y aria-current, los seis paneles, filtro anual, valores de escenarios procedentes del JSON, cambio de escenario, las seis conclusiones automáticas de ML, exportación JSON idéntica al resultado de Python y búsqueda de fuentes con navegación a ML. Sin excepciones JS en este recorrido. Acceso técnico visible a 1440, 768 y 375 px y laboratorio sin desbordamiento horizontal en las pruebas móviles.
- El notebook regenera `dashboard.html` y `dashboard-personal.html` si existe el logo local. Las conclusiones cuantitativas del mercado y el laboratorio se exportan con los datos. No se modifican automáticamente noticias, referencias, hipótesis comerciales ni el README histórico. Los cambios de esquema o nuevas convocatorias requieren revisar las aserciones.
- Siguen pendientes la validación externa del modelo, la auditoría exhaustiva de enlaces externos/accesibilidad, uv.lock y la comprobación de apertura por file:// en el ordenador del usuario. No se ha publicado el proyecto en GitHub.

## Revisión visual y responsive

- Restaurada la navegación anterior desde el respaldo funcional. Eliminado el número de revisión visible de la interfaz; logotipo blanco personal sobre grafito. Colores y tipografía propuestos.
- Chromium/Playwright: las ocho páginas se renderizaron a 320, 375, 768, 820, 1024 y 1440 px sin desbordamiento horizontal del documento ni del área desplazable. Comprobados el buscador de fuentes, el botón de cabecera, el de barra lateral en escritorio, el acceso técnico, el filtro anual, las descargas de mercado, ahorro y laboratorio, el escenario favorable y la navegación móvil. Capturas actuales en `resultados/graficos/diseno_*.png`.
- Node comprobó la sintaxis de todos los archivos JavaScript. Ejecutada la celda de reconstrucción HTML. Notebook, CSV originales/procesados y resultados de regresión verificados byte a byte frente al respaldo; no se volvió a entrenar.
- No se ha efectuado auditoría WCAG integral ni verificación de todos los navegadores. Se mantienen los límites previos de la apertura file:// y de derechos.


### Ajuste final de navegación
Se recuperó el diseño aprobado sin modificar sus estilos previos. Solo se trasladaron los dos accesos globales a la esquina inferior izquierda, sin bordes ni cajas. Se probaron las ocho pantallas a 320, 375, 768, 820, 1024 y 1440 px, ambos accesos y el buscador de fuentes en Chromium. No se detectaron errores JS ni desbordamientos. Se verificaron las posiciones idénticas de los principales componentes en escritorio frente al respaldo, y la integridad del notebook, datos y resultados. Se ejecutó la celda de construcción del HTML, no el entrenamiento completo.


## Simplificación de la presentación

Se eliminó la copia final sin logotipo. La celda de construcción del notebook genera exclusivamente `dashboard-personal.html`; exige el logotipo local y conserva `dashboard/index.html` como plantilla fuente. Se ejecutó la celda de construcción y se verificó la igualdad byte a byte del HTML con el diseño aprobado. No se repitió el entrenamiento ni se modificaron las métricas. Las referencias a dos presentaciones en las revisiones históricas anteriores describen estados previos.

### Selector claro/oscuro
Chromium/Playwright: ocho pantallas en ambos temas a 320, 375, 768 y 1440 px, sin errores JavaScript ni desbordamiento horizontal del documento. Verificado el cambio de color de las series SVG, la conservación de valores del simulador y el retorno a los estilos claros. La apertura file:// y la persistencia tras recargar no pudieron verificarse por las restricciones de navegación del entorno; las pruebas se hicieron cargando HTML en memoria. Se ejecutó solo la celda de construcción del notebook, sin repetir el entrenamiento.


## Retirada del laboratorio de la presentación
Se elimina la vista técnica y sus enlaces de navegación; los resultados de ML permanecen en el notebook, CSV y JSON. Se genera exclusivamente `dashboard.html` con el logotipo. Construcción ejecutada, sintaxis JS comprobada con Node y navegación de siete vistas en modo claro/oscuro a 375 y 1440 px con Chromium, HTML cargado en memoria. Comprobada búsqueda de fuentes y ausencia de accesos al laboratorio. La apertura file:// está bloqueada por el entorno. No se repite entrenamiento.


## Edición para GitHub Pages
La edición actual conserva la paleta grafito/amarillo y las seis secciones más fuentes, con marca tipográfica sin logotipo. El notebook genera solamente `dashboard.html` sin exigir archivos de imagen. El `index.html` raíz redirige al dashboard; `.nojekyll` desactiva el procesamiento Jekyll. Se eliminaron las capturas antiguas y se generaron cinco nuevas. Se comprobó sintaxis de JavaScript y se ejecutó la celda final de construcción. En Chromium se comprobaron las siete vistas en ambos temas a 375 y 1440 px, la selección de escenario y el buscador de fuentes, sin errores JavaScript ni desbordamiento del documento. El navegador del entorno bloquea navegación HTTP local, por lo que las pruebas fueron con HTML cargado en memoria; no se verificó la redirección real, persistencia tras recargar ni el despliegue remoto. No se repitió entrenamiento.


## Reorganización del repositorio para GitHub Pages

Las rutas de las secciones anteriores son históricas. La edición reorganizada mantiene el notebook y `pyproject.toml` en la raíz y traslada las fuentes, los datos, los resultados y la documentación a `proyecto/`. La salida autónoma se genera en `docs/index.html`; `docs/.nojekyll` acompaña al sitio. La raíz contiene ocho elementos. Se validó el esquema del notebook, la sintaxis de todas sus celdas de código y de los tres scripts JavaScript, la existencia de los destinos relativos del README y la celda final de generación. El HTML generado, las fuentes frontend y los archivos de datos y resultados coinciden byte a byte con la entrega anterior. En Chromium se comprobaron las siete vistas en modo claro y oscuro a 375 y 1440 px, sin excepciones JavaScript ni desbordamiento horizontal del documento, cargando el HTML en memoria. No se repitió el entrenamiento ni se verificó la publicación remota.
