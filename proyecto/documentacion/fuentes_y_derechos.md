# Fuentes, adquisición y derechos

## IDAE
Fuente primaria: [resolución definitiva, 5 de diciembre de 2024, BDNS 709524](https://sede.idae.gob.es/sites/default/files/documentos/2024/almacenamiento/_388_resolucion_definitiva.pdf), anexo II, tabla 1, páginas impresas 45–46, y resumen de la página 3. Consulta 2/12/2026. Se transcriben únicamente hechos numéricos de los 35 proyectos de la línea eléctrica independiente. Se omiten títulos y NIF; los códigos B indican igualdad de beneficiario observada en la tabla. Los códigos G corresponden a componentes conexos por B o igualdad de MW/MWh. Se normalizan provincias. La fecha es de publicación del acto, no fecha de inversión real. No se distribuye el documento oficial. La descarga directa falló; el notebook incluye consulta opcional y reconstrucción documentada. Validación agregada: 690,20 MW, 2.820,01 MWh, 149.999.999,70 € de ayuda, 706.945.721,16 € de coste subvencionable. Las correcciones de lectura de los expedientes 222 y 121 se apoyan en el cuadro visual y reconciliación agregada. No se garantiza auditoría independiente celda por celda.

Fuentes candidatas: [TED CSV](https://data.europa.eu/data/datasets/ted-csv/?locale=en), [Eurostat nrg_pc_205](https://ec.europa.eu/eurostat/databrowser/view/nrg_pc_205/default/table?lang=en), [IDAE FEDER 2025](https://www.idae.es/noticias/el-idae-asigna-818-millones-126-proyectos-que-reforzaran-el-almacenamiento-energetico-gran). Las adjudicaciones TED no se pudieron convertir en un conjunto homogéneo verificable durante esta entrega; Eurostat no mide coste de proyectos. La convocatoria FEDER de 126 proyectos es una candidata de validación externa, no se incorpora al entrenamiento.

## Red Eléctrica
[Balance anual nacional, informe 2025](https://www.sistemaelectrico-ree.es/es/informe-del-sistema-electrico/demanda/evolucion-demanda) y [potencia instalada](https://www.sistemaelectrico-ree.es/es/informe-del-sistema-electrico/potencia-instalada). Instantánea heredada del dashboard anterior. Datos anuales 2021–2025, sin autoconsumo estimado. Los dos nulos de entrega por baterías se conservan. Se agrupan hidroeólica, otras renovables y residuos renovables. No se mezcla MW con MWh. Los objetivos del PNIEC tienen un alcance distinto de los registros operativos.

## Empresa y mercado
Las referencias de HESStec, ABB, Suma Capital, Elewit, CORDIS, MITECO, Eurostat y AIE se conservan enlazadas en `proyecto/dashboard/js/content.js` y `proyecto/dashboard/js/app.js`. No se ha realizado una auditoría nueva de todos los enlaces heredados. Los escenarios económicos 2027–2031 son simulaciones editables, no observaciones ni garantías.

## Derechos y condiciones
El [aviso legal de la sede IDAE](https://sede.idae.gob.es/la-sede/aviso-legal) establece restricciones de uso y distribución de contenidos. La [Ley 37/2007](https://www.boe.es/buscar/act.php?id=BOE-A-2007-19814) establece un marco de reutilización de información pública, pero no se ha determinado su aplicación específica al conjunto transcrito. Consultar el IDAE y el [aviso legal de REE](https://www.ree.es/es/aviso-legal) antes de publicar datos o derivados que reproduzcan información de origen. Se conserva atribución, fecha, unidad y sentido. Sin NIF ni logos de terceros en el repositorio. El HTML personal con la imagen aportada no debe redistribuirse sin autorización. No hay licencia abierta automática ni autorización de HESStec. Para publicación prudente se entrega una plantilla de código sin snapshots, salidas ni HTML generado; la reproducción con datos deberá realizarse localmente tras obtener los ficheros y verificar su reutilización.


## Catálogo de fuentes

El HTML contiene un catálogo navegable con referencias heredadas, sus usos específicos y enlaces a las secciones. Se añaden referencias metodológicas de scikit-learn: [escalado](https://scikit-learn.org/stable/auto_examples/preprocessing/plot_scaling_importance.html) y [preprocesamiento](https://scikit-learn.org/stable/modules/preprocessing.html). No se han vuelto a verificar individualmente los enlaces heredados.


## Edición GitHub Pages
Esta edición conserva el análisis, los datos previamente utilizados y los resultados derivados, y omite el logotipo. Es una entrega técnica para revisar antes de subir al repositorio; no constituye autorización de reutilización de datos. El aviso de proyecto independiente permanece visible. La licencia MIT aplica al código propio, no a recursos de terceros.
