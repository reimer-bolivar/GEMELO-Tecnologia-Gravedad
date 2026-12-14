# Listado maestro de balances metalúrgicos — GRAVEDAD

**Revisión:** R00 | **Estado:** anteproyecto doctoral, no validado industrialmente | **Fecha:** 2026-12-10.

## Convenciones y metodología
Base de referencia del repositorio: 500 t/d de mineral seco, no capacidad asignada a cada módulo. Para H horas efectivas/día, F=500/H t/h. Mseca=Mhúmeda(1-humedad fraccional); Au (g/h)=Mseca (t/h) × ley (g/t). Cierre de masa: entradas − salidas − acumulación; mismo criterio para Au y agua. Recuperación=100×Au del producto/Au de alimentación, rendimiento másico=100×masa producto/masa alimentación. Para circuitos con retorno no sumar recirculaciones al balance externo. Registrar inventario al inicio y fin de cada ciclo. Agua en m³/h, densidad en t/m³. Incertidumbre y tolerancias según instrumentos y campaña.

Ejemplo exclusivamente ilustrativo: 500 t/d a 2 g/t contiene 1.000 g Au/d; si concentrado 5 t/d a 120 g/t, contiene 600 g/d (60% recuperación, 1% rendimiento másico); colas 495 t/d a 400/495=0,80808 g/t. No es resultado de planta ni garantía. Para cada balance capturar fecha, lote, corriente, caudal, humedad, ley, Au, inventario, error y responsable. Los balances de servicios no implican Au si no existe corriente aurífera.

## T01 — Lavado aluvial

### T01-E01 — Recepción y alimentación

| Código | Balance requerido | Variables / frontera |
|---|---|---|
| BAL-T01-E01-01 | Masa seca y húmeda | mineral ROM → mineral alimentado; inventario y humedad |
| BAL-T01-E01-02 | Oro e inventario (si aplica) | Ley y masa de cada corriente aurífera; variación de inventario |
| BAL-T01-E01-03 | Agua y sólidos | Agua fresca, recirculación, humedad, pérdidas y acumulación |
| BAL-T01-E01-04 | Indicadores de desempeño | F húmeda, humedad, ley Au, granulometría y variabilidad por lote |

### T01-E02 — Lavado y deslamado

| Código | Balance requerido | Variables / frontera |
|---|---|---|
| BAL-T01-E02-01 | Masa seca y húmeda | material + agua → fracción lavada + lamas + rechazo grueso |
| BAL-T01-E02-02 | Oro e inventario (si aplica) | Ley y masa de cada corriente aurífera; variación de inventario |
| BAL-T01-E02-03 | Agua y sólidos | Agua fresca, recirculación, humedad, pérdidas y acumulación |
| BAL-T01-E02-04 | Indicadores de desempeño | masa y Au por fracción, agua de lavado, sólidos de lamas |

### T01-E03 — Concentración en canal

| Código | Balance requerido | Variables / frontera |
|---|---|---|
| BAL-T01-E03-01 | Masa seca y húmeda | pulpa → concentrado retenido + colas |
| BAL-T01-E03-02 | Oro e inventario (si aplica) | Ley y masa de cada corriente aurífera; variación de inventario |
| BAL-T01-E03-03 | Agua y sólidos | Agua fresca, recirculación, humedad, pérdidas y acumulación |
| BAL-T01-E03-04 | Indicadores de desempeño | caudal, pendiente, granulometría, rendimiento másico y recuperación Au |

### T01-E04 — Relaves y agua

| Código | Balance requerido | Variables / frontera |
|---|---|---|
| BAL-T01-E04-01 | Masa seca y húmeda | colas + agua → relave dispuesto + agua recuperada |
| BAL-T01-E04-02 | Oro e inventario (si aplica) | Ley y masa de cada corriente aurífera; variación de inventario |
| BAL-T01-E04-03 | Agua y sólidos | Agua fresca, recirculación, humedad, pérdidas y acumulación |
| BAL-T01-E04-04 | Indicadores de desempeño | masa seca, agua, Au residual, densidad y volumen |

### T01-E05 — Servicios transversales

| Código | Balance requerido | Variables / frontera |
|---|---|---|
| BAL-T01-E05-01 | Masa seca y húmeda | electricidad, agua y consumibles → servicios distribuidos y pérdidas |
| BAL-T01-E05-02 | Oro e inventario (si aplica) | Ley y masa de cada corriente aurífera; variación de inventario |
| BAL-T01-E05-03 | Agua y sólidos | Agua fresca, recirculación, humedad, pérdidas y acumulación |
| BAL-T01-E05-04 | Indicadores de desempeño | kWh, m³, disponibilidad, inventarios y consumos; Au solo si hay corrientes auríferas |

## T02 — Jig

### T02-E01 — Recepción y alimentación

| Código | Balance requerido | Variables / frontera |
|---|---|---|
| BAL-T02-E01-01 | Masa seca y húmeda | mineral ROM → mineral alimentado; inventario y humedad |
| BAL-T02-E01-02 | Oro e inventario (si aplica) | Ley y masa de cada corriente aurífera; variación de inventario |
| BAL-T02-E01-03 | Agua y sólidos | Agua fresca, recirculación, humedad, pérdidas y acumulación |
| BAL-T02-E01-04 | Indicadores de desempeño | F húmeda, humedad, ley Au, granulometría y variabilidad por lote |

### T02-E02 — Trituración y cribado

| Código | Balance requerido | Variables / frontera |
|---|---|---|
| BAL-T02-E02-01 | Masa seca y húmeda | ROM → producto cribado + retorno de sobretamaño |
| BAL-T02-E02-02 | Oro e inventario (si aplica) | Ley y masa de cada corriente aurífera; variación de inventario |
| BAL-T02-E02-03 | Agua y sólidos | Agua fresca, recirculación, humedad, pérdidas y acumulación |
| BAL-T02-E02-04 | Indicadores de desempeño | toneladas secas por rama, F80/P80, energía kWh/t y carga circulante |

### T02-E03 — Concentración por jig

| Código | Balance requerido | Variables / frontera |
|---|---|---|
| BAL-T02-E03-01 | Masa seca y húmeda | alimentación clasificada + agua → pesado + liviano |
| BAL-T02-E03-02 | Oro e inventario (si aplica) | Ley y masa de cada corriente aurífera; variación de inventario |
| BAL-T02-E03-03 | Agua y sólidos | Agua fresca, recirculación, humedad, pérdidas y acumulación |
| BAL-T02-E03-04 | Indicadores de desempeño | pulsación, agua, granulometría, masa y Au por producto |

### T02-E04 — Espesamiento, filtrado y despacho de concentrado

| Código | Balance requerido | Variables / frontera |
|---|---|---|
| BAL-T02-E04-01 | Masa seca y húmeda | concentrado húmedo → torta/despacho + filtrado/agua |
| BAL-T02-E04-02 | Oro e inventario (si aplica) | Ley y masa de cada corriente aurífera; variación de inventario |
| BAL-T02-E04-03 | Agua y sólidos | Agua fresca, recirculación, humedad, pérdidas y acumulación |
| BAL-T02-E04-04 | Indicadores de desempeño | humedad, sólidos, Au en torta y agua, inventario |

### T02-E05 — Relaves y agua

| Código | Balance requerido | Variables / frontera |
|---|---|---|
| BAL-T02-E05-01 | Masa seca y húmeda | colas + agua → relave dispuesto + agua recuperada |
| BAL-T02-E05-02 | Oro e inventario (si aplica) | Ley y masa de cada corriente aurífera; variación de inventario |
| BAL-T02-E05-03 | Agua y sólidos | Agua fresca, recirculación, humedad, pérdidas y acumulación |
| BAL-T02-E05-04 | Indicadores de desempeño | masa seca, agua, Au residual, densidad y volumen |

### T02-E06 — Servicios transversales

| Código | Balance requerido | Variables / frontera |
|---|---|---|
| BAL-T02-E06-01 | Masa seca y húmeda | electricidad, agua y consumibles → servicios distribuidos y pérdidas |
| BAL-T02-E06-02 | Oro e inventario (si aplica) | Ley y masa de cada corriente aurífera; variación de inventario |
| BAL-T02-E06-03 | Agua y sólidos | Agua fresca, recirculación, humedad, pérdidas y acumulación |
| BAL-T02-E06-04 | Indicadores de desempeño | kWh, m³, disponibilidad, inventarios y consumos; Au solo si hay corrientes auríferas |

## T03 — Mesa vibratoria

### T03-E01 — Recepción y alimentación

| Código | Balance requerido | Variables / frontera |
|---|---|---|
| BAL-T03-E01-01 | Masa seca y húmeda | mineral ROM → mineral alimentado; inventario y humedad |
| BAL-T03-E01-02 | Oro e inventario (si aplica) | Ley y masa de cada corriente aurífera; variación de inventario |
| BAL-T03-E01-03 | Agua y sólidos | Agua fresca, recirculación, humedad, pérdidas y acumulación |
| BAL-T03-E01-04 | Indicadores de desempeño | F húmeda, humedad, ley Au, granulometría y variabilidad por lote |

### T03-E02 — Molienda y clasificación

| Código | Balance requerido | Variables / frontera |
|---|---|---|
| BAL-T03-E02-01 | Masa seca y húmeda | alimentación fresca + retorno → rebose y descarga clasificada |
| BAL-T03-E02-02 | Oro e inventario (si aplica) | Ley y masa de cada corriente aurífera; variación de inventario |
| BAL-T03-E02-03 | Agua y sólidos | Agua fresca, recirculación, humedad, pérdidas y acumulación |
| BAL-T03-E02-04 | Indicadores de desempeño | F80/P80, potencia, sólidos, densidad, carga circulante y Au por tamaño |

### T03-E03 — Limpieza en mesa vibratoria

| Código | Balance requerido | Variables / frontera |
|---|---|---|
| BAL-T03-E03-01 | Masa seca y húmeda | preconcentrado → concentrado + mixtos + colas |
| BAL-T03-E03-02 | Oro e inventario (si aplica) | Ley y masa de cada corriente aurífera; variación de inventario |
| BAL-T03-E03-03 | Agua y sólidos | Agua fresca, recirculación, humedad, pérdidas y acumulación |
| BAL-T03-E03-04 | Indicadores de desempeño | pendiente, caudal de lavado, carrera, ley y recuperación por corte |

### T03-E04 — Espesamiento, filtrado y despacho de concentrado

| Código | Balance requerido | Variables / frontera |
|---|---|---|
| BAL-T03-E04-01 | Masa seca y húmeda | concentrado húmedo → torta/despacho + filtrado/agua |
| BAL-T03-E04-02 | Oro e inventario (si aplica) | Ley y masa de cada corriente aurífera; variación de inventario |
| BAL-T03-E04-03 | Agua y sólidos | Agua fresca, recirculación, humedad, pérdidas y acumulación |
| BAL-T03-E04-04 | Indicadores de desempeño | humedad, sólidos, Au en torta y agua, inventario |

### T03-E05 — Relaves y agua

| Código | Balance requerido | Variables / frontera |
|---|---|---|
| BAL-T03-E05-01 | Masa seca y húmeda | colas + agua → relave dispuesto + agua recuperada |
| BAL-T03-E05-02 | Oro e inventario (si aplica) | Ley y masa de cada corriente aurífera; variación de inventario |
| BAL-T03-E05-03 | Agua y sólidos | Agua fresca, recirculación, humedad, pérdidas y acumulación |
| BAL-T03-E05-04 | Indicadores de desempeño | masa seca, agua, Au residual, densidad y volumen |

### T03-E06 — Servicios transversales

| Código | Balance requerido | Variables / frontera |
|---|---|---|
| BAL-T03-E06-01 | Masa seca y húmeda | electricidad, agua y consumibles → servicios distribuidos y pérdidas |
| BAL-T03-E06-02 | Oro e inventario (si aplica) | Ley y masa de cada corriente aurífera; variación de inventario |
| BAL-T03-E06-03 | Agua y sólidos | Agua fresca, recirculación, humedad, pérdidas y acumulación |
| BAL-T03-E06-04 | Indicadores de desempeño | kWh, m³, disponibilidad, inventarios y consumos; Au solo si hay corrientes auríferas |

## T04 — Espirales LL

### T04-E01 — Recepción y alimentación

| Código | Balance requerido | Variables / frontera |
|---|---|---|
| BAL-T04-E01-01 | Masa seca y húmeda | mineral ROM → mineral alimentado; inventario y humedad |
| BAL-T04-E01-02 | Oro e inventario (si aplica) | Ley y masa de cada corriente aurífera; variación de inventario |
| BAL-T04-E01-03 | Agua y sólidos | Agua fresca, recirculación, humedad, pérdidas y acumulación |
| BAL-T04-E01-04 | Indicadores de desempeño | F húmeda, humedad, ley Au, granulometría y variabilidad por lote |

### T04-E02 — Molienda y clasificación

| Código | Balance requerido | Variables / frontera |
|---|---|---|
| BAL-T04-E02-01 | Masa seca y húmeda | alimentación fresca + retorno → rebose y descarga clasificada |
| BAL-T04-E02-02 | Oro e inventario (si aplica) | Ley y masa de cada corriente aurífera; variación de inventario |
| BAL-T04-E02-03 | Agua y sólidos | Agua fresca, recirculación, humedad, pérdidas y acumulación |
| BAL-T04-E02-04 | Indicadores de desempeño | F80/P80, potencia, sólidos, densidad, carga circulante y Au por tamaño |

### T04-E03 — Concentración en espirales

| Código | Balance requerido | Variables / frontera |
|---|---|---|
| BAL-T04-E03-01 | Masa seca y húmeda | pulpa → pesado + mixtos + liviano |
| BAL-T04-E03-02 | Oro e inventario (si aplica) | Ley y masa de cada corriente aurífera; variación de inventario |
| BAL-T04-E03-03 | Agua y sólidos | Agua fresca, recirculación, humedad, pérdidas y acumulación |
| BAL-T04-E03-04 | Indicadores de desempeño | caudal por espiral, sólidos, posición de divisores, recuperación |

### T04-E04 — Espesamiento, filtrado y despacho de concentrado

| Código | Balance requerido | Variables / frontera |
|---|---|---|
| BAL-T04-E04-01 | Masa seca y húmeda | concentrado húmedo → torta/despacho + filtrado/agua |
| BAL-T04-E04-02 | Oro e inventario (si aplica) | Ley y masa de cada corriente aurífera; variación de inventario |
| BAL-T04-E04-03 | Agua y sólidos | Agua fresca, recirculación, humedad, pérdidas y acumulación |
| BAL-T04-E04-04 | Indicadores de desempeño | humedad, sólidos, Au en torta y agua, inventario |

### T04-E05 — Relaves y agua

| Código | Balance requerido | Variables / frontera |
|---|---|---|
| BAL-T04-E05-01 | Masa seca y húmeda | colas + agua → relave dispuesto + agua recuperada |
| BAL-T04-E05-02 | Oro e inventario (si aplica) | Ley y masa de cada corriente aurífera; variación de inventario |
| BAL-T04-E05-03 | Agua y sólidos | Agua fresca, recirculación, humedad, pérdidas y acumulación |
| BAL-T04-E05-04 | Indicadores de desempeño | masa seca, agua, Au residual, densidad y volumen |

### T04-E06 — Servicios transversales

| Código | Balance requerido | Variables / frontera |
|---|---|---|
| BAL-T04-E06-01 | Masa seca y húmeda | electricidad, agua y consumibles → servicios distribuidos y pérdidas |
| BAL-T04-E06-02 | Oro e inventario (si aplica) | Ley y masa de cada corriente aurífera; variación de inventario |
| BAL-T04-E06-03 | Agua y sólidos | Agua fresca, recirculación, humedad, pérdidas y acumulación |
| BAL-T04-E06-04 | Indicadores de desempeño | kWh, m³, disponibilidad, inventarios y consumos; Au solo si hay corrientes auríferas |

## T05 — Knelson semicontinuo

### T05-E01 — Recepción y alimentación

| Código | Balance requerido | Variables / frontera |
|---|---|---|
| BAL-T05-E01-01 | Masa seca y húmeda | mineral ROM → mineral alimentado; inventario y humedad |
| BAL-T05-E01-02 | Oro e inventario (si aplica) | Ley y masa de cada corriente aurífera; variación de inventario |
| BAL-T05-E01-03 | Agua y sólidos | Agua fresca, recirculación, humedad, pérdidas y acumulación |
| BAL-T05-E01-04 | Indicadores de desempeño | F húmeda, humedad, ley Au, granulometría y variabilidad por lote |

### T05-E02 — Molienda y clasificación

| Código | Balance requerido | Variables / frontera |
|---|---|---|
| BAL-T05-E02-01 | Masa seca y húmeda | alimentación fresca + retorno → rebose y descarga clasificada |
| BAL-T05-E02-02 | Oro e inventario (si aplica) | Ley y masa de cada corriente aurífera; variación de inventario |
| BAL-T05-E02-03 | Agua y sólidos | Agua fresca, recirculación, humedad, pérdidas y acumulación |
| BAL-T05-E02-04 | Indicadores de desempeño | F80/P80, potencia, sólidos, densidad, carga circulante y Au por tamaño |

### T05-E03 — Concentración Knelson semicontinua

| Código | Balance requerido | Variables / frontera |
|---|---|---|
| BAL-T05-E03-01 | Masa seca y húmeda | pulpa → colas continuas + concentrado por ciclo |
| BAL-T05-E03-02 | Oro e inventario (si aplica) | Ley y masa de cada corriente aurífera; variación de inventario |
| BAL-T05-E03-03 | Agua y sólidos | Agua fresca, recirculación, humedad, pérdidas y acumulación |
| BAL-T05-E03-04 | Indicadores de desempeño | masa por ciclo, agua de fluidización, duración, Au retenido y recuperación |

### T05-E04 — Espesamiento, filtrado y despacho de concentrado

| Código | Balance requerido | Variables / frontera |
|---|---|---|
| BAL-T05-E04-01 | Masa seca y húmeda | concentrado húmedo → torta/despacho + filtrado/agua |
| BAL-T05-E04-02 | Oro e inventario (si aplica) | Ley y masa de cada corriente aurífera; variación de inventario |
| BAL-T05-E04-03 | Agua y sólidos | Agua fresca, recirculación, humedad, pérdidas y acumulación |
| BAL-T05-E04-04 | Indicadores de desempeño | humedad, sólidos, Au en torta y agua, inventario |

### T05-E05 — Relaves y agua

| Código | Balance requerido | Variables / frontera |
|---|---|---|
| BAL-T05-E05-01 | Masa seca y húmeda | colas + agua → relave dispuesto + agua recuperada |
| BAL-T05-E05-02 | Oro e inventario (si aplica) | Ley y masa de cada corriente aurífera; variación de inventario |
| BAL-T05-E05-03 | Agua y sólidos | Agua fresca, recirculación, humedad, pérdidas y acumulación |
| BAL-T05-E05-04 | Indicadores de desempeño | masa seca, agua, Au residual, densidad y volumen |

### T05-E06 — Servicios transversales

| Código | Balance requerido | Variables / frontera |
|---|---|---|
| BAL-T05-E06-01 | Masa seca y húmeda | electricidad, agua y consumibles → servicios distribuidos y pérdidas |
| BAL-T05-E06-02 | Oro e inventario (si aplica) | Ley y masa de cada corriente aurífera; variación de inventario |
| BAL-T05-E06-03 | Agua y sólidos | Agua fresca, recirculación, humedad, pérdidas y acumulación |
| BAL-T05-E06-04 | Indicadores de desempeño | kWh, m³, disponibilidad, inventarios y consumos; Au solo si hay corrientes auríferas |

## T06 — Knelson CVD

### T06-E01 — Recepción y alimentación

| Código | Balance requerido | Variables / frontera |
|---|---|---|
| BAL-T06-E01-01 | Masa seca y húmeda | mineral ROM → mineral alimentado; inventario y humedad |
| BAL-T06-E01-02 | Oro e inventario (si aplica) | Ley y masa de cada corriente aurífera; variación de inventario |
| BAL-T06-E01-03 | Agua y sólidos | Agua fresca, recirculación, humedad, pérdidas y acumulación |
| BAL-T06-E01-04 | Indicadores de desempeño | F húmeda, humedad, ley Au, granulometría y variabilidad por lote |

### T06-E02 — Molienda y clasificación

| Código | Balance requerido | Variables / frontera |
|---|---|---|
| BAL-T06-E02-01 | Masa seca y húmeda | alimentación fresca + retorno → rebose y descarga clasificada |
| BAL-T06-E02-02 | Oro e inventario (si aplica) | Ley y masa de cada corriente aurífera; variación de inventario |
| BAL-T06-E02-03 | Agua y sólidos | Agua fresca, recirculación, humedad, pérdidas y acumulación |
| BAL-T06-E02-04 | Indicadores de desempeño | F80/P80, potencia, sólidos, densidad, carga circulante y Au por tamaño |

### T06-E03 — Concentración Knelson CVD

| Código | Balance requerido | Variables / frontera |
|---|---|---|
| BAL-T06-E03-01 | Masa seca y húmeda | pulpa → concentrado continuo + colas |
| BAL-T06-E03-02 | Oro e inventario (si aplica) | Ley y masa de cada corriente aurífera; variación de inventario |
| BAL-T06-E03-03 | Agua y sólidos | Agua fresca, recirculación, humedad, pérdidas y acumulación |
| BAL-T06-E03-04 | Indicadores de desempeño | caudal de concentrado, rendimiento másico, agua, Au por rama |

### T06-E04 — Espesamiento, filtrado y despacho de concentrado

| Código | Balance requerido | Variables / frontera |
|---|---|---|
| BAL-T06-E04-01 | Masa seca y húmeda | concentrado húmedo → torta/despacho + filtrado/agua |
| BAL-T06-E04-02 | Oro e inventario (si aplica) | Ley y masa de cada corriente aurífera; variación de inventario |
| BAL-T06-E04-03 | Agua y sólidos | Agua fresca, recirculación, humedad, pérdidas y acumulación |
| BAL-T06-E04-04 | Indicadores de desempeño | humedad, sólidos, Au en torta y agua, inventario |

### T06-E05 — Relaves y agua

| Código | Balance requerido | Variables / frontera |
|---|---|---|
| BAL-T06-E05-01 | Masa seca y húmeda | colas + agua → relave dispuesto + agua recuperada |
| BAL-T06-E05-02 | Oro e inventario (si aplica) | Ley y masa de cada corriente aurífera; variación de inventario |
| BAL-T06-E05-03 | Agua y sólidos | Agua fresca, recirculación, humedad, pérdidas y acumulación |
| BAL-T06-E05-04 | Indicadores de desempeño | masa seca, agua, Au residual, densidad y volumen |

### T06-E06 — Servicios transversales

| Código | Balance requerido | Variables / frontera |
|---|---|---|
| BAL-T06-E06-01 | Masa seca y húmeda | electricidad, agua y consumibles → servicios distribuidos y pérdidas |
| BAL-T06-E06-02 | Oro e inventario (si aplica) | Ley y masa de cada corriente aurífera; variación de inventario |
| BAL-T06-E06-03 | Agua y sólidos | Agua fresca, recirculación, humedad, pérdidas y acumulación |
| BAL-T06-E06-04 | Indicadores de desempeño | kWh, m³, disponibilidad, inventarios y consumos; Au solo si hay corrientes auríferas |

## T07 — Wet pan mill

### T07-E01 — Recepción y alimentación

| Código | Balance requerido | Variables / frontera |
|---|---|---|
| BAL-T07-E01-01 | Masa seca y húmeda | mineral ROM → mineral alimentado; inventario y humedad |
| BAL-T07-E01-02 | Oro e inventario (si aplica) | Ley y masa de cada corriente aurífera; variación de inventario |
| BAL-T07-E01-03 | Agua y sólidos | Agua fresca, recirculación, humedad, pérdidas y acumulación |
| BAL-T07-E01-04 | Indicadores de desempeño | F húmeda, humedad, ley Au, granulometría y variabilidad por lote |

### T07-E02 — Trituración y cribado

| Código | Balance requerido | Variables / frontera |
|---|---|---|
| BAL-T07-E02-01 | Masa seca y húmeda | ROM → producto cribado + retorno de sobretamaño |
| BAL-T07-E02-02 | Oro e inventario (si aplica) | Ley y masa de cada corriente aurífera; variación de inventario |
| BAL-T07-E02-03 | Agua y sólidos | Agua fresca, recirculación, humedad, pérdidas y acumulación |
| BAL-T07-E02-04 | Indicadores de desempeño | toneladas secas por rama, F80/P80, energía kWh/t y carga circulante |

### T07-E03 — Molienda húmeda de ruedas

| Código | Balance requerido | Variables / frontera |
|---|---|---|
| BAL-T07-E03-01 | Masa seca y húmeda | mineral triturado + agua → pulpa molida; separación posterior por definir |
| BAL-T07-E03-02 | Oro e inventario (si aplica) | Ley y masa de cada corriente aurífera; variación de inventario |
| BAL-T07-E03-03 | Agua y sólidos | Agua fresca, recirculación, humedad, pérdidas y acumulación |
| BAL-T07-E03-04 | Indicadores de desempeño | granulometría, energía, Au retenido y descarga |

### T07-E04 — Relaves y agua

| Código | Balance requerido | Variables / frontera |
|---|---|---|
| BAL-T07-E04-01 | Masa seca y húmeda | colas + agua → relave dispuesto + agua recuperada |
| BAL-T07-E04-02 | Oro e inventario (si aplica) | Ley y masa de cada corriente aurífera; variación de inventario |
| BAL-T07-E04-03 | Agua y sólidos | Agua fresca, recirculación, humedad, pérdidas y acumulación |
| BAL-T07-E04-04 | Indicadores de desempeño | masa seca, agua, Au residual, densidad y volumen |

### T07-E05 — Servicios transversales

| Código | Balance requerido | Variables / frontera |
|---|---|---|
| BAL-T07-E05-01 | Masa seca y húmeda | electricidad, agua y consumibles → servicios distribuidos y pérdidas |
| BAL-T07-E05-02 | Oro e inventario (si aplica) | Ley y masa de cada corriente aurífera; variación de inventario |
| BAL-T07-E05-03 | Agua y sólidos | Agua fresca, recirculación, humedad, pérdidas y acumulación |
| BAL-T07-E05-04 | Indicadores de desempeño | kWh, m³, disponibilidad, inventarios y consumos; Au solo si hay corrientes auríferas |

## T21 — Falcon

### T21-E01 — Recepción y alimentación

| Código | Balance requerido | Variables / frontera |
|---|---|---|
| BAL-T21-E01-01 | Masa seca y húmeda | mineral ROM → mineral alimentado; inventario y humedad |
| BAL-T21-E01-02 | Oro e inventario (si aplica) | Ley y masa de cada corriente aurífera; variación de inventario |
| BAL-T21-E01-03 | Agua y sólidos | Agua fresca, recirculación, humedad, pérdidas y acumulación |
| BAL-T21-E01-04 | Indicadores de desempeño | F húmeda, humedad, ley Au, granulometría y variabilidad por lote |

### T21-E02 — Molienda y clasificación

| Código | Balance requerido | Variables / frontera |
|---|---|---|
| BAL-T21-E02-01 | Masa seca y húmeda | alimentación fresca + retorno → rebose y descarga clasificada |
| BAL-T21-E02-02 | Oro e inventario (si aplica) | Ley y masa de cada corriente aurífera; variación de inventario |
| BAL-T21-E02-03 | Agua y sólidos | Agua fresca, recirculación, humedad, pérdidas y acumulación |
| BAL-T21-E02-04 | Indicadores de desempeño | F80/P80, potencia, sólidos, densidad, carga circulante y Au por tamaño |

### T21-E03 — Concentración Falcon

| Código | Balance requerido | Variables / frontera |
|---|---|---|
| BAL-T21-E03-01 | Masa seca y húmeda | pulpa → concentrado + colas, según modelo seleccionado |
| BAL-T21-E03-02 | Oro e inventario (si aplica) | Ley y masa de cada corriente aurífera; variación de inventario |
| BAL-T21-E03-03 | Agua y sólidos | Agua fresca, recirculación, humedad, pérdidas y acumulación |
| BAL-T21-E03-04 | Indicadores de desempeño | rendimiento másico, recuperación por tamaño, agua según modelo |

### T21-E04 — Espesamiento, filtrado y despacho de concentrado

| Código | Balance requerido | Variables / frontera |
|---|---|---|
| BAL-T21-E04-01 | Masa seca y húmeda | concentrado húmedo → torta/despacho + filtrado/agua |
| BAL-T21-E04-02 | Oro e inventario (si aplica) | Ley y masa de cada corriente aurífera; variación de inventario |
| BAL-T21-E04-03 | Agua y sólidos | Agua fresca, recirculación, humedad, pérdidas y acumulación |
| BAL-T21-E04-04 | Indicadores de desempeño | humedad, sólidos, Au en torta y agua, inventario |

### T21-E05 — Relaves y agua

| Código | Balance requerido | Variables / frontera |
|---|---|---|
| BAL-T21-E05-01 | Masa seca y húmeda | colas + agua → relave dispuesto + agua recuperada |
| BAL-T21-E05-02 | Oro e inventario (si aplica) | Ley y masa de cada corriente aurífera; variación de inventario |
| BAL-T21-E05-03 | Agua y sólidos | Agua fresca, recirculación, humedad, pérdidas y acumulación |
| BAL-T21-E05-04 | Indicadores de desempeño | masa seca, agua, Au residual, densidad y volumen |

### T21-E06 — Servicios transversales

| Código | Balance requerido | Variables / frontera |
|---|---|---|
| BAL-T21-E06-01 | Masa seca y húmeda | electricidad, agua y consumibles → servicios distribuidos y pérdidas |
| BAL-T21-E06-02 | Oro e inventario (si aplica) | Ley y masa de cada corriente aurífera; variación de inventario |
| BAL-T21-E06-03 | Agua y sólidos | Agua fresca, recirculación, humedad, pérdidas y acumulación |
| BAL-T21-E06-04 | Indicadores de desempeño | kWh, m³, disponibilidad, inventarios y consumos; Au solo si hay corrientes auríferas |
