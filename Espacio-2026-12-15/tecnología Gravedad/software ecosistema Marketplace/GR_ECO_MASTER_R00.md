# GR-ECO-MASTER-R00 — Ecosistema OROTECH Marketplace B2B

**Estado:** anteproyecto conceptual | **Revisión:** R00 | **Fuente declarada:** GR-MASTER-001 R00, texto aportado en el chat. Carpeta fuente indicada: [Tecnología Gravedad](https://chatgpt.com/library/d/6b1afa690a608191a60d43b01c99a6f8). No se pudo acceder al archivo maestro original (403) ni verificar la carpeta compartida; esta edición es una consolidación de la conversación, no copia íntegra de la tesis fuente.

## Cifras originales declaradas
15 Markdown, 8 eBooks, 46 etapas, 222 registros de activos, 5 listados maestros, 16 archivos incluido ZIP, capacidad referencial 500 t/d. No equivalen a inventario instalado ni rendimiento industrial. Las rutas son alternativas, no una cadena obligatoria; T07 es preparación mineral. Híbridos gravedad + flotación/CIP/CIL fuera de alcance.

## Índice doctoral
1. Núcleo: problema, objetivos, hipótesis, metodología, arquitectura funcional, arquitectura tecnológica, resultados esperados, gobernanza documental.
2. Capítulos tecnológicos (ocho eBooks de síntesis en carpeta 02).
3. Arquitectura funcional; referencias funcionales y diseño gráfico; categorías tecnológicas; Home; perfiles; backlog; catálogo; WMS; arquitectura tecnológica.

## 01 Núcleo doctoral — propuesta consolidada
Problema: integración y trazabilidad insuficientes entre documentación técnica, activos y suministro, hipótesis de diagnóstico a validar. Objetivo general: diseñar y evaluar un ecosistema B2B que vincule tecnología, etapa, activo, documento y adquisición. Objetivos específicos: modelar el dominio, diseñar arquitectura, implementar prototipo y evaluar búsqueda, completitud, trazabilidad, usabilidad e interoperabilidad. Hipótesis: el prototipo mejora estos indicadores respecto a una línea base por medir. Metodología propuesta: investigación aplicada, enfoque mixto, Design Science Research; diagnóstico, diseño, implementación, validación y evaluación. Resultados esperados: modelo, arquitecturas, prototipo, integración documental y evaluación; no resultados obtenidos.

## 02 Arquitectura funcional
Home y buscador global → acceso público (tecnologías, catálogo, documentos públicos, proveedores) / acceso B2B registrado (RFQ, ofertas, compras, contratos) / planta privada (activos, mantenimiento, WMS, laboratorio, balances, dashboards) / administración (roles, permisos, auditoría, revisiones). Trazabilidad técnica: tecnología → etapa → TAG → documento → revisión. Suministro: SKU → proveedor → RFQ → compra → WMS. Relación TAG-SKU no necesariamente uno a uno.

## 03 Referencias funcionales y diseño gráfico
Inspiración en catálogo B2B industrial, no copia de una interfaz existente. Navegación cruzada por tecnología, TAG (identificador de activo), SKU (referencia comercial). Filtros por etapa dependiente de tecnología, proveedor, documento, revisión; combinación AND, limpieza, estados vacío/carga/error. UI modular: tarjetas, tablas ordenables, filtros, paginación, CTA principal cotizar, secundario ver ficha, terciario consultar documento. Paleta propuesta de lámina dedicada: #075B57, #B58B13, #F1F4F5, #FFFFFF, #163534. Variaciones gráficas de otras láminas no son estándares aprobados. Iconografía técnica: equipos, procesos, documentos, revisión; texto junto al icono; contraste pendiente de validación. Enfoque industrial: estructuras, equipos, tuberías, seguridad. Responsive: escritorio ≥1200 px, tablet 768–1199 px, móvil <768 px como propuesta; filtros plegables, tablas adaptadas, CTA táctiles. Lenguaje visual: jerarquía H1/H2/H3, códigos visibles, estados con texto e icono, consistencia.

## 04 Categorías tecnológicas
| Código original | Categoría propuesta | Tecnología | Etapas |
|---|---|---|---:|
| T01 | GR-01 | Lavado aluvial | 5 |
| T02 | GR-02 | Concentración por Jig | 6 |
| T03 | GR-03 | Mesa vibratoria | 6 |
| T04 | GR-04 | Espirales LL | 6 |
| T05 | GR-05 | Knelson semicontinuo | 6 |
| T06 | GR-06 | Knelson CVD | 6 |
| T07 | GR-07 | Wet Pan Mill | 5 |
| T21 | GR-08 | Concentrador Falcon | 6 |

## 05–10 Extensión de diseño (propuesta, no infografías confirmadas)
Home: navegación, buscador, categorías, fichas, proveedores, acceso a Mi planta. Perfiles: visitante, comprador, proveedor, ingeniería, laboratorio, mantenimiento, compras, gestor documental, TI, gerencia, administrador. Backlog inicial: épicas catálogo, búsqueda, documentos, activos, RFQ, compras, WMS, seguridad; historias y tareas en GR_ECO_BACKLOG_R00.md. Catálogo: referencias candidatas de proveedores, sin precios ni homologación. WMS: recepción, ubicación, existencias, reserva, entrega, devoluciones, inventario y auditoría; vínculo SKU/TAG/OT. Arquitectura tecnológica: portal responsive, servicios de aplicación, API REST, integración ERP/CMMS/EAM/LIMS/DMS/BI, base relacional, búsqueda y repositorio, ambientes dev/test/prod; SSO, MFA, RBAC, cifrado, respaldo, auditoría. Todo pendiente de diseño detallado y validación.

## Gobernanza documental
Originales declarados: GR_MASTER_001_R00.md, GR_TECNOLOGIA_R00.md, GR_INF_R00.md, GR_PL_R00.md, GR_ACT_R00.md, GR_BAL_R00.md, GR_LAB_R00.md, ebook_T01.md a ebook_T07.md y ebook_T21.md, GRAVEDAD_R00.zip. No se reemplazan ni se inventan contenidos de estos archivos. Metadatos propuestos: código, título, tecnología, etapa, TAG, revisión, estado, responsable, fecha, fuente. Ciclo: elaboración, revisión, aprobación, publicación, cambio controlado, histórico. Las láminas R00 pueden contener errores de rotulación y ejemplos ficticios; no son planos certificados. La nueva carpeta es una recopilación separada; no se cambió la compartición de la fuente.
