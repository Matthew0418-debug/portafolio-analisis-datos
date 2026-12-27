# Portafolio de análisis de datos

**Mateo Úsuga Pérez** | Data Analyst | SQL, Python, Power BI, Tableau | [LinkedIn](https://www.linkedin.com/in/mateo-usuga)

Tres proyectos de mi formación en TripleTen, hechos con datos del programa.

| Proyecto | Herramientas | Resultado principal | Ver |
|---|---|---|---|
| Experimento A/B de una página de inicio | Python, Pandas, SciPy, statsmodels | La versión B convirtió 15,96% frente a 12,57% de la A | [Notebook](01-experimento-ab/experimento_ab.ipynb) |
| Embudo y retención de MercadoLibre | SQL, Google Sheets | El 85,7% de quienes seleccionan un producto no lo agrega al carrito | [Consultas SQL](02-embudo-mercadolibre) y [informe](https://docs.google.com/spreadsheets/d/1esdAdKDOascOjNqbpfEk_1n9nv8tHbJ8qRr-W3xX1OQ/edit) |
| Desempeño comercial de Andes Retail Group | Tableau | Los ingresos bajaron 6,8% entre 2024 y 2025 | [Dashboard interactivo](https://public.tableau.com/app/profile/mateo.usuga/viz/AndesRetailGroup-DesempeoComercial2024-2025_17982601254510/OverviewEjecutivo) |

## 1. Experimento A/B de una página de inicio

**Pregunta:** ¿cuál de las dos versiones de la página conviene dejar?

**Análisis:** 40.000 visitas, con prueba Z de proporciones para la conversión, t de Welch para el gasto y chi-cuadrado para la fuente de tráfico y el tipo de usuario.

| Métrica | Versión A | Versión B | Valor p |
|---|---|---|---|
| Tasa de conversión | 12,57% | 15,96% | < 0,001 |
| Gasto promedio por comprador | 61,09 USD | 68,75 USD | < 0,001 |

**Recomendación:** adoptar la versión B.

**Limitaciones:** la prueba duró 28 días, así que puede haber un efecto de novedad, y el gasto se compara solo entre quienes compraron.

## 2. Embudo y retención de MercadoLibre

**Pregunta:** ¿en qué paso se pierden los usuarios y cuántos regresan, en 10 países de Latinoamérica entre enero y agosto de 2025?

| Etapa | % de la primera visita |
|---|---|
| Seleccionar producto | 76,9% |
| Agregar al carrito | 11,0% |
| Iniciar pago | 4,0% |
| Datos de envío | 2,4% |
| Datos de pago | 2,1% |
| Compra | 1,3% |

La retención pasa de entre 79% y 87% en el día 7 a entre 1,6% y 3,2% en el día 28, según el país.

**Recomendación:** investigar primero la página de producto, donde está la mayor pérdida.

**Consultas:** [embudo por país](02-embudo-mercadolibre/embudo_por_pais.sql) y [retención por cohorte](02-embudo-mercadolibre/retencion_por_cohorte.sql).

## 3. Desempeño comercial de Andes Retail Group

**Pregunta:** ¿cómo evolucionaron los ingresos y qué países, categorías y segmentos los sostienen?

Dashboard en Tableau sobre 5.000 pedidos de Perú, Chile y Colombia, con una vista ejecutiva y una de detalle.

- Los ingresos bajaron de 2,86 a 2,67 millones, con un margen global del 35,1%.
- El verano generó 2,24 millones y el invierno 0,65.
- El 44% de los pedidos, los de 1.000 o más, aporta el 72% de los ingresos.

**Recomendación:** lanzar campañas antes del invierno e impulsar los pedidos de mayor valor.

[Abrir el dashboard en Tableau Public](https://public.tableau.com/app/profile/mateo.usuga/viz/AndesRetailGroup-DesempeoComercial2024-2025_17982601254510/OverviewEjecutivo)
