# Análisis de la evolución de las ventas de Grupo Saporiti (2024-2026)
## Descripción general
Grupo Saporiti es una empresa que desarrolla ingredientes, sabores, colores y soluciones nutricionales para la industria de alimentos y bebidas.
El presente proyecto propone analizar los registros de ventas de la empresa entre enero de 2024 y noviembre de 2026. Se estudiará la evolución de las ventas tanto en volumen como en facturación. También se analizará la distribución de las ventas por producto, segmento y vendedor.
A partir de este análisis, se busca identificar tendencias, posibles patrones de estacionalidad y oportunidades de mejora que puedan servir como información de apoyo para la toma de decisiones comerciales y la planificación de la producción.

## Preguntas de análisis
•	¿Cómo evolucionaron las ventas a lo largo del período?

•	¿Qué productos y segmentos concentran la mayor parte de las ventas?

•	¿Existen meses en los que las ventas aumentan o disminuyen de manera recurrente?

•	¿Cómo varían las ventas según el vendedor y el tipo de producto?

•	¿La evolución de la facturación en dólares coincide con la evolución del volumen vendido?

## Fuente de datos
La fuente de datos es una base de ventas de Grupo Saporiti, proporcionada en formato Excel (.xlsx). Contiene 66.560 registros y 34 columnas, correspondientes al período comprendido entre el 2 de enero de 2024 y el 30 de noviembre de 2026.
Entre las variables disponibles se encuentran la fecha de facturación, el código y la descripción del producto, el cliente, el vendedor, el segmento, el volumen en kilogramos y los importes en dólares y pesos.
La base fue seleccionada por su relevancia para el análisis comercial, su cobertura temporal y la variedad de variables que permite estudiar. 

## Herramientas utilizadas
•	Google Colab: entorno de desarrollo y ejecución del notebook.

•	Python: lenguaje de programación para el procesamiento y análisis de datos.

•	pandas: limpieza, transformación, agrupación y análisis de la base de ventas.

•	Matplotlib y Seaborn: visualización de tendencias, comparaciones y distribuciones.

•	GitHub: documentación y organización del proyecto.

## Estructura del proyecto
•	datos/ → datasets limpios y dataset final

•	notebooks/ → análisis en Python  

•	visualizaciones/ → gráficos exportados  

•	panel de control/ → tablero Power BI  

## Resultados obtenidos

![Estacionalidad de volumen](Visualizaciones/estacionalidad_volumen.png)

Se observa que las ventas siguen una estacionalidad: en junio/julio es donde tenemos la temporada baja mientras que en octubre y noviembre tenemos las ventas más altas. Lo cual es correcto ya que es una empresa B2B (business to business) donde el pico de ventas de nuestros clientes es en diciembre (helados y gaseosas).

![segmento_facturación](Visualizaciones/segmento_facturacion.png)
 
El segmento de mayor facturación son las bebidas sin alcohol, siguiéndolo los farináceos. 

![TOP3_Facturación](Visualizaciones/top3_facturacion.png)
![TOP3_Volumen](Visualizaciones/top3_volumen.png)
  
Bebidas sin alcohol y Farináceos lideran tanto en facturación como en volumen de ventas. El tercer puesto varía según el indicador: Filial Saporiti (exportaciones) en facturación y Lácteos en volumen.

![Clientes_Facturación](Visualizaciones/clientes_facturacion.png)

Lo mismo podemos observar con los clientes, difiere la participación dependiendo si miramos su facturación o volumen.

![Clientes_Clasificacion](Visualizaciones/clasificacion_volumen.png)

Si bien los principales clientes son los clasificados como A, no debemos subestimar la importancia de los clientes B, que concentran más del 50% de nuestra facturación.

## Dashboard

*   **Vista previa con imagen enlazada (el truco más visual):** Exportá la primera página (o una captura) del PDF como `.png` y usala como botón que dirige al archivo PDF:```markdown
[![Vista previa del informe](Panel_de_control/portada_pdf.png)](Panel_de_control/Análisis_de_ventas.pdf)

 
El análisis comercial de 2026 evidencia un crecimiento del volumen vendido, pero una disminución de la facturación respecto de 2025, lo que plantea la necesidad de revisar precios y mix de productos. Asimismo, se identifican patrones de estacionalidad que permiten mejorar la planificación productiva y la gestión de stocks. Por otro lado, la facturación presenta una concentración importante en determinados segmentos y diferencias de participación entre vendedores y zonas, lo que permite reconocer cuentas estratégicas y detectar oportunidades de desarrollo comercial.

Licencia y autoría
© 2025 - Proyecto académico realizado por Victoria Rodriguez
Licencia: Creative Commons Attribution 4.0  

