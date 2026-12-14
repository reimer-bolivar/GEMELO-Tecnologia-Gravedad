# Capítulo T05 — Knelson semicontinuo

**Revisión:** R00 | **Estado:** anteproyecto doctoral, no validado industrialmente | **Fecha:** 2026-12-10.

Fuente interna: `TES-AU-MASTER-001_R01.md`, `TES-AU-MASTER-001_R02_FICHAS.md`, `TES-AU-MASTER-001_R03_INFOGRAFIAS.md`, `TES-AU-MASTER-001_R04_PLANOS.md` e `inventario_activos_fichas.csv` de la carpeta matriz. Se conservan TAG y códigos originales. Los complementos metodológicos son propuestas R00.

## Propósito de investigación
Evaluar la aptitud de esta ruta para recuperar oro liberado mediante separación física o preparación mineral, cuantificando recuperación, ley, consumo de agua y energía y variabilidad por dominio mineralógico. No se presupone un rendimiento industrial.

## Hipótesis y metodología
La respuesta depende de liberación, tamaño, densidad efectiva y condiciones hidráulicas. Contrastar por campañas bloqueadas por dominio mineralógico; replicar ensayos, aleatorizar condiciones cuando sea viable y estimar intervalos de incertidumbre. Comparar recuperación a igual rendimiento másico y reportar consumo específico.

#### T05-E01 — Recepción y alimentación

Tecnología: Knelson semicontinuo. Estado: propuesta conceptual.

##### Función y criterio de selección
Variabilidad de alimentación, humedad y tamaño máximo. La etapa debe demostrar su contribución al balance global mediante muestreo representativo y pruebas adecuadas.

##### Interfaces
Entrada: alimentación externa caracterizada. Salida principal conceptual: Molienda y clasificación. Relaves, retornos y servicios son ramales, no necesariamente pasos en serie.

##### Especificación y validación
Para cada ficha: fabricante, modelo, servicio, capacidad y rango, dimensiones, materiales, potencia, interfaces, protecciones, mantenimiento, repuestos, garantía, plano GA, manual IOM, FAT/SAT y revisión. No asignar valores sin datos de mineral y oferta técnica.

##### Control, mantenimiento y verificación
Registrar entradas y salidas, disponibilidad, consumo específico aplicable, calidad de producto y desviaciones. Definir instrumentos mediante P&ID y matriz causa-efecto; verificar calibración, inspecciones, aislamiento de energía y competencia del operador. Para operaciones químicas, térmicas o presurizadas exigir ingeniería especializada, procedimientos autorizados y evaluación HAZOP.

##### Fuentes y material técnico
- [JIN](https://www.jinpengmining.com/gold.html)
- [XIN](https://www.xinhaimining.com/dynamic/gold)
- [MET](https://www.metso.com/commodities/gold/)

Manuales IOM específicos y fichas certificadas: pendientes de selección de modelo y solicitud formal.


##### Desarrollo metalúrgico propuesto
Frontera de control: mineral ROM → mineral alimentado; inventario y humedad. Medir F húmeda, humedad, ley Au, granulometría y variabilidad por lote. Segregación, sesgo de muestreo, variabilidad de caudal; verificar báscula y stock.

##### Programa experimental y criterio de aceptación
Incrementos de sección completa durante descarga; humedad por secado y Au por ensayo al fuego; evaluar efecto pepita mediante ensayo por tamiz metálico. Determinar incertidumbre mediante duplicados y réplicas; aceptar solo resultados con cierre de masa y Au dentro de límites definidos antes de la prueba conforme a incertidumbre instrumental. Si no se cumple, investigar inventarios, errores de muestreo y sincronización antes de optimizar.

##### Entregables vinculados
Consultar [activos](GR_ACT_R00.md), [planos](GR_PL_R00.md), [balances](GR_BAL_R00.md) y [laboratorio](GR_LAB_R00.md) por código T05-E01.

#### T05-E02 — Molienda y clasificación

Tecnología: Knelson semicontinuo. Estado: propuesta conceptual.

##### Función y criterio de selección
Liberación, índice Bond, carga circulante y energía específica. La etapa debe demostrar su contribución al balance global mediante muestreo representativo y pruebas adecuadas.

##### Interfaces
Entrada: Recepción y alimentación. Salida principal conceptual: Concentración Knelson semicontinua. Relaves, retornos y servicios son ramales, no necesariamente pasos en serie.

##### Especificación y validación
Para cada ficha: fabricante, modelo, servicio, capacidad y rango, dimensiones, materiales, potencia, interfaces, protecciones, mantenimiento, repuestos, garantía, plano GA, manual IOM, FAT/SAT y revisión. No asignar valores sin datos de mineral y oferta técnica.

##### Control, mantenimiento y verificación
Registrar entradas y salidas, disponibilidad, consumo específico aplicable, calidad de producto y desviaciones. Definir instrumentos mediante P&ID y matriz causa-efecto; verificar calibración, inspecciones, aislamiento de energía y competencia del operador. Para operaciones químicas, térmicas o presurizadas exigir ingeniería especializada, procedimientos autorizados y evaluación HAZOP.

##### Fuentes y material técnico
- [JIN](https://www.jinpengmining.com/gold.html)
- [XIN](https://www.xinhaimining.com/dynamic/gold)
- [MET](https://www.metso.com/commodities/gold/)

Manuales IOM específicos y fichas certificadas: pendientes de selección de modelo y solicitud formal.


##### Desarrollo metalúrgico propuesto
Frontera de control: alimentación fresca + retorno → rebose y descarga clasificada. Medir F80/P80, potencia, sólidos, densidad, carga circulante y Au por tamaño. Sobremolienda y acumulación de oro; evaluar clasificación y capacidad de bombeo.

##### Programa experimental y criterio de aceptación
Muestreo sincronizado de molino y ciclones; tamizado, densidad y Au; mineralogía de liberación. Determinar incertidumbre mediante duplicados y réplicas; aceptar solo resultados con cierre de masa y Au dentro de límites definidos antes de la prueba conforme a incertidumbre instrumental. Si no se cumple, investigar inventarios, errores de muestreo y sincronización antes de optimizar.

##### Entregables vinculados
Consultar [activos](GR_ACT_R00.md), [planos](GR_PL_R00.md), [balances](GR_BAL_R00.md) y [laboratorio](GR_LAB_R00.md) por código T05-E02.

#### T05-E03 — Concentración Knelson semicontinua

Tecnología: Knelson semicontinuo. Estado: propuesta conceptual.

##### Función y criterio de selección
Ensayo GRG, recuperación por ciclo e inventario de oro. La etapa debe demostrar su contribución al balance global mediante muestreo representativo y pruebas adecuadas.

##### Interfaces
Entrada: Molienda y clasificación. Salida principal conceptual: Espesamiento, filtrado y despacho de concentrado. Relaves, retornos y servicios son ramales, no necesariamente pasos en serie.

##### Especificación y validación
Para cada ficha: fabricante, modelo, servicio, capacidad y rango, dimensiones, materiales, potencia, interfaces, protecciones, mantenimiento, repuestos, garantía, plano GA, manual IOM, FAT/SAT y revisión. No asignar valores sin datos de mineral y oferta técnica.

##### Control, mantenimiento y verificación
Registrar entradas y salidas, disponibilidad, consumo específico aplicable, calidad de producto y desviaciones. Definir instrumentos mediante P&ID y matriz causa-efecto; verificar calibración, inspecciones, aislamiento de energía y competencia del operador. Para operaciones químicas, térmicas o presurizadas exigir ingeniería especializada, procedimientos autorizados y evaluación HAZOP.

##### Fuentes y material técnico
- [FLS](https://fls.com/en/equipment/precious-metal-recovery/gravity-concentration)
- [CON](https://consep.com.au/gold-and-mineral-processing/)
- [VKN](https://www.youtube.com/watch?v=4_2Pldf934U)
- [ACA](https://www.tandfonline.com/doi/full/10.1080/08827508.2024.2395824)

Manuales IOM específicos y fichas certificadas: pendientes de selección de modelo y solicitud formal.


##### Desarrollo metalúrgico propuesto
Frontera de control: pulpa → colas continuas + concentrado por ciclo. Medir masa por ciclo, agua de fluidización, duración, Au retenido y recuperación. Saturación del lecho e inventario variable; reconciliar ciclos completos.

##### Programa experimental y criterio de aceptación
Recolectar descarga completa por ciclo y compuestos de alimentación/colas; ensayo GRG por protocolo acordado. Determinar incertidumbre mediante duplicados y réplicas; aceptar solo resultados con cierre de masa y Au dentro de límites definidos antes de la prueba conforme a incertidumbre instrumental. Si no se cumple, investigar inventarios, errores de muestreo y sincronización antes de optimizar.

##### Entregables vinculados
Consultar [activos](GR_ACT_R00.md), [planos](GR_PL_R00.md), [balances](GR_BAL_R00.md) y [laboratorio](GR_LAB_R00.md) por código T05-E03.

#### T05-E04 — Espesamiento, filtrado y despacho de concentrado

Tecnología: Knelson semicontinuo. Estado: propuesta conceptual.

##### Función y criterio de selección
Humedad de producto, pérdidas y términos comerciales. La etapa debe demostrar su contribución al balance global mediante muestreo representativo y pruebas adecuadas.

##### Interfaces
Entrada: Concentración Knelson semicontinua. Salida principal conceptual: producto o corriente a circuito receptor según PFD. Relaves, retornos y servicios son ramales, no necesariamente pasos en serie.

##### Especificación y validación
Para cada ficha: fabricante, modelo, servicio, capacidad y rango, dimensiones, materiales, potencia, interfaces, protecciones, mantenimiento, repuestos, garantía, plano GA, manual IOM, FAT/SAT y revisión. No asignar valores sin datos de mineral y oferta técnica.

##### Control, mantenimiento y verificación
Registrar entradas y salidas, disponibilidad, consumo específico aplicable, calidad de producto y desviaciones. Definir instrumentos mediante P&ID y matriz causa-efecto; verificar calibración, inspecciones, aislamiento de energía y competencia del operador. Para operaciones químicas, térmicas o presurizadas exigir ingeniería especializada, procedimientos autorizados y evaluación HAZOP.

##### Fuentes y material técnico
- [JIN](https://www.jinpengmining.com/gold.html)
- [XIN](https://www.xinhaimining.com/dynamic/gold)
- [MET](https://www.metso.com/commodities/gold/)

Manuales IOM específicos y fichas certificadas: pendientes de selección de modelo y solicitud formal.


##### Desarrollo metalúrgico propuesto
Frontera de control: concentrado húmedo → torta/despacho + filtrado/agua. Medir humedad, sólidos, Au en torta y agua, inventario. Pérdida de finos y discrepancias de custodia; pesar y sellar lotes.

##### Programa experimental y criterio de aceptación
Muestrear torta por lote, rebose y filtrado; sólidos y Au. Determinar incertidumbre mediante duplicados y réplicas; aceptar solo resultados con cierre de masa y Au dentro de límites definidos antes de la prueba conforme a incertidumbre instrumental. Si no se cumple, investigar inventarios, errores de muestreo y sincronización antes de optimizar.

##### Entregables vinculados
Consultar [activos](GR_ACT_R00.md), [planos](GR_PL_R00.md), [balances](GR_BAL_R00.md) y [laboratorio](GR_LAB_R00.md) por código T05-E04.

#### T05-E05 — Relaves y agua

Tecnología: Knelson semicontinuo. Estado: propuesta conceptual.

##### Función y criterio de selección
Balance de agua, caracterización geoquímica, GISTM y permisos. La etapa debe demostrar su contribución al balance global mediante muestreo representativo y pruebas adecuadas.

##### Interfaces
Entrada: Espesamiento, filtrado y despacho de concentrado. Salida principal conceptual: producto o corriente a circuito receptor según PFD. Relaves, retornos y servicios son ramales, no necesariamente pasos en serie.

##### Especificación y validación
Para cada ficha: fabricante, modelo, servicio, capacidad y rango, dimensiones, materiales, potencia, interfaces, protecciones, mantenimiento, repuestos, garantía, plano GA, manual IOM, FAT/SAT y revisión. No asignar valores sin datos de mineral y oferta técnica.

##### Control, mantenimiento y verificación
Registrar entradas y salidas, disponibilidad, consumo específico aplicable, calidad de producto y desviaciones. Definir instrumentos mediante P&ID y matriz causa-efecto; verificar calibración, inspecciones, aislamiento de energía y competencia del operador. Para operaciones químicas, térmicas o presurizadas exigir ingeniería especializada, procedimientos autorizados y evaluación HAZOP.

##### Fuentes y material técnico
- [GISTM](https://globaltailingsreview.org/global-industry-standard/)
- [IFC](https://www.ifc.org/en/insights-reports/general-environmental-health-and-safety-guidelines/ehs-guidelines-oil-gas-mining)

Manuales IOM específicos y fichas certificadas: pendientes de selección de modelo y solicitud formal.


##### Desarrollo metalúrgico propuesto
Frontera de control: colas + agua → relave dispuesto + agua recuperada. Medir masa seca, agua, Au residual, densidad y volumen. Fugas, sedimentación y variabilidad; validar gestión de relaves y recirculación.

##### Programa experimental y criterio de aceptación
Muestreo compuesto de colas, agua recuperada y descarga; sólidos, Au y química según riesgo. Determinar incertidumbre mediante duplicados y réplicas; aceptar solo resultados con cierre de masa y Au dentro de límites definidos antes de la prueba conforme a incertidumbre instrumental. Si no se cumple, investigar inventarios, errores de muestreo y sincronización antes de optimizar.

##### Entregables vinculados
Consultar [activos](GR_ACT_R00.md), [planos](GR_PL_R00.md), [balances](GR_BAL_R00.md) y [laboratorio](GR_LAB_R00.md) por código T05-E05.

#### T05-E06 — Servicios transversales

Tecnología: Knelson semicontinuo. Estado: propuesta conceptual.

##### Función y criterio de selección
Disponibilidad, calibración, mantenimiento, seguridad y ciberseguridad. La etapa debe demostrar su contribución al balance global mediante muestreo representativo y pruebas adecuadas.

##### Interfaces
Entrada: Relaves y agua. Salida principal conceptual: producto o corriente a circuito receptor según PFD. Relaves, retornos y servicios son ramales, no necesariamente pasos en serie.

##### Especificación y validación
Para cada ficha: fabricante, modelo, servicio, capacidad y rango, dimensiones, materiales, potencia, interfaces, protecciones, mantenimiento, repuestos, garantía, plano GA, manual IOM, FAT/SAT y revisión. No asignar valores sin datos de mineral y oferta técnica.

##### Control, mantenimiento y verificación
Registrar entradas y salidas, disponibilidad, consumo específico aplicable, calidad de producto y desviaciones. Definir instrumentos mediante P&ID y matriz causa-efecto; verificar calibración, inspecciones, aislamiento de energía y competencia del operador. Para operaciones químicas, térmicas o presurizadas exigir ingeniería especializada, procedimientos autorizados y evaluación HAZOP.

##### Fuentes y material técnico
- [ISO](https://www.iso.org/management-system-standards-list.html)
- [IFC](https://www.ifc.org/en/insights-reports/general-environmental-health-and-safety-guidelines/ehs-guidelines-oil-gas-mining)

Manuales IOM específicos y fichas certificadas: pendientes de selección de modelo y solicitud formal.
##### Desarrollo metalúrgico propuesto
Frontera de control: electricidad, agua y consumibles → servicios distribuidos y pérdidas. Medir kWh, m³, disponibilidad, inventarios y consumos; Au solo si hay corrientes auríferas. Fallos de energía/agua y aislamiento; mantenimiento y respuesta a emergencia.

##### Programa experimental y criterio de aceptación
Medidores calibrados, blancos de agua y controles de laboratorio; registrar consumos. Determinar incertidumbre mediante duplicados y réplicas; aceptar solo resultados con cierre de masa y Au dentro de límites definidos antes de la prueba conforme a incertidumbre instrumental. Si no se cumple, investigar inventarios, errores de muestreo y sincronización antes de optimizar.

##### Entregables vinculados
Consultar [activos](GR_ACT_R00.md), [planos](GR_PL_R00.md), [balances](GR_BAL_R00.md) y [laboratorio](GR_LAB_R00.md) por código T05-E06.


## Discusión y conclusiones previstas
Comparar escenarios mediante recuperación global y costo por unidad de oro recuperado. Reportar límites de extrapolación, sensibilidad a alimentación y agua, incertidumbre, riesgos y pruebas pendientes. No hay resultados experimentales disponibles para afirmar la hipótesis.

# Directorio de fuentes

- [JIN](https://www.jinpengmining.com/gold.html)
- [XIN](https://www.xinhaimining.com/dynamic/gold)
- [MET](https://www.metso.com/commodities/gold/)
- [FLS](https://fls.com/en/equipment/precious-metal-recovery/gravity-concentration)
- [FAL](https://www.seprosystems.com/sepro-products/concentrators/)
- [MUL](https://www.multotec.com/en/mineral-processing-plants)
- [CON](https://consep.com.au/gold-and-mineral-processing/)
- [GEK](https://www.gekkos.com/processes/)
- [BIO](https://www.metso.com/portfolio/biox-process/)
- [ALB](https://www.glencoretechnology.com/en/technologies/albion-process)
- [REF](https://www.metso.com/insights/blog/mining-and-metals/complete-process-and-equipment-solutions-for-refractory-gold-treatment/)
- [ADR](https://www.metso.com/portfolio/elution-and-goldroom-plant/)
- [SOR](https://www.tomra.com/mining/media-center/customer-stories/vertex-minerals-gold-laser-sorting)
- [ACA](https://www.tandfonline.com/doi/full/10.1080/08827508.2024.2395824)
- [NAS](https://www.nationalacademies.org/read/26643/chapter/5)
- [ICMI](https://cyanidecode.org/about-the-cyanide-code/the-cyanide-code/)
- [GISTM](https://globaltailingsreview.org/global-industry-standard/)
- [IFC](https://www.ifc.org/en/insights-reports/general-environmental-health-and-safety-guidelines/ehs-guidelines-oil-gas-mining)
- [ISO](https://www.iso.org/management-system-standards-list.html)
- [VID](https://labs.seprosystems.com/resources/)
- [VKN](https://www.youtube.com/watch?v=4_2Pldf934U)
- [CUR](https://training.gekkos.com/courses/courses-intensive-leaching-of-gold-ilr/)

Proveedores mencionados por láminas, pendientes de homologación específica: HZE, ZOOMJO, HC Machinery, CITIC HIC, Weir, Kemix, Ansac/Stantil, APT, JXSC, Beckhoff, Metrohm, Thermo Fisher, Malvern Panalytical, Endress+Hauser, Grundfos, SGS y ALS.
