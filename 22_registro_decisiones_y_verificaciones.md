# 22 · Registro de decisiones y verificaciones

> Bitácora de validaciones metodológicas y acuerdos de análisis. Sin generar entregables aquí; es el registro que pidió Bri.

## A. Verificación del cálculo del NPS y de la pregunta de experiencia (16-jun-2026)

Se confirmó contra la base que **el NPS se calcula únicamente con las dos preguntas de recomendación**, y que la **calificación de experiencia es una pregunta distinta** que NO entra en el NPS.

| Concepto | Columna en la base | Pregunta (redacción del instrumento) | Escala |
|---|---|---|---|
| NPS IBERO | `QueremosEscucharte_NPSIbero` | «¿Recomendarías a un amigo o amiga estudiar en la IBERO en general?» | 5 opciones: Definitivamente sí / Probablemente sí / No lo sé / Probablemente no / Definitivamente no |
| NPS programa | `QueremosEscucharte_NPSPrograma` | «Si un amigo o amiga quisiera estudiar la misma carrera/programa que tú, ¿le recomendarías hacerlo en la IBERO?» | 5 opciones (igual escala) |
| Experiencia (valoración general) | `QueremosEscucharte_Experiencia` | «¿Cómo calificarías tu experiencia en la universidad este semestre?» | 6 opciones: Excelente / Muy buena / Buena / Algo mala / Mala / Muy Mala |

**Resultado de la verificación:**

- El NPS (optimista y exigente, IBERO y programa) se construye **solo** desde las dos columnas de recomendación. ✔️
- La **experiencia** se reporta por separado (escala de 6 puntos de calificación), **no** se mezcla con el NPS. ✔️
- Son instrumentos distintos: recomendación (5 opc) vs calificación de experiencia (6 opc). No hay contaminación entre ambos en ningún cálculo previo (láminas de panorama, hallazgo central, composición, IBERO vs programa).

Conteos de control (base general, n=9,414): NPS IBERO — Def. sí 5,236 · Prob. sí 3,256 · No lo sé 701 · Prob. no 145 · Def. no 76. NPS programa — 5,312 / 2,861 / 804 / 292 / 145. Experiencia — Excelente 3,352 · Muy buena 3,296 · Buena 2,211 · Algo mala 384 · Mala 94 · Muy Mala 77.

## B. Acuerdo: sumar análisis de NPS por programa (según el universo de cada programa)

Se agregará un análisis de **NPS programa desagregado por carrera**, dimensionado por el universo (n) de cada programa, alineado con las reglas del proyecto ([[06_guia_de_segmentacion_y_cruces]] §3, [[05_guia_de_nps_queremos_escucharte]]): **no como ranking simple**, sino para detectar **alineación / brechas / desacoples** entre la experiencia institucional y la programática, y solo con n suficiente.

**Viabilidad verificada (Licenciatura, 48 programas):**

| Tramo de n | Programas | Tratamiento |
|---|---:|---|
| n ≥ 100 (lectura estable) | 22 | Lectura principal del análisis por programa |
| n 30–99 (exploratorio) | 12 | Mención con advertencia |
| n < 30 (referencial) | 14 | **No se omiten**: se muestran con cautela fuerte. En carreras pequeñas un n bajo puede cubrir buena parte del universo y ser representativo; juzgarlo contra la matrícula del programa (cobertura = respuestas / matrícula). NPS con n bajo es inestable → lectura referencial, no hallazgo. |

Los 22 programas con n≥100 **cubren el 90.8%** de las respuestas de Licenciatura, así que el análisis es representativo de la mayoría sin caer en celdas pequeñas. (Programas más grandes: Arquitectura 1,090 · Psicología 844 · Derecho 788 · Mercadotecnia 622 · Comunicación 566 · Negocios Globales 561 · Finanzas 508 · Administración de Empresas 484 · Ing. Industrial 380…)

**Diseño propuesto del análisis por programa (pendiente de ejecutar):**

1. Calcular, por programa (n≥100), **NPS programa optimista y exigente**, reportando n de cada uno.
2. Calcular la **brecha = NPS programa − NPS IBERO** por programa, para identificar dónde el programa se recomienda notablemente más o menos que la institución (desacoples), no para rankear.
3. Marcar programas con n 30–99 como exploratorios; omitir n<30.
4. Mantener foco en Licenciatura; Posgrado por separado (su n por programa será mucho menor y mayormente <30 — validar antes).
5. Cruzar lecturas con los comentarios abiertos del NPS programa ([[21_analisis_preguntas_abiertas]] B1) donde aporte.

## C. Pendiente de diseño: hacer el deck más autoexplicativo

Observación de Bri: el deck «debería poder presentarse solo» (menos críptico). Pendiente: reforzar títulos-conclusión y los insights explícitos para que cada lámina se entienda sin narración en vivo. (Ya se avanzó con insights explícitos y la línea «Reactivo:» por lámina; seguir en esa dirección.)

## D. Pendientes abiertos

- Validar temas de [[21_analisis_preguntas_abiertas]] para sumar 1–2 citas anonimizadas por bloque (láminas 8 y 10).
- ~~Ejecutar el análisis por programa (sección B)~~ → **hecho** en [[23_nps_por_division_y_programa]] (NPS IBERO y programa por división + por carrera con n; experiencia por división). Falta decidir cuántas láminas suma al deck. Nota: el tablero compartido era ilustrativo y de otro ciclo; sus cifras no se compararon con p2026.
- Actualizar [[19_discapacidad_seguridad_lectura_general]] con el desglose de tipos de violencia ya incorporado al deck (consistencia entre MD y PPT).
- No se generan PPTs hasta nueva indicación.

## E. Pendientes para la próxima sesión (acordado 16-jun, retomar después)

1. ~~Crear un MD de precisiones metodológicas del PPT~~ → **hecho** en [[24_precisiones_metodologicas_ppt]] (encuadre, glosario de métricas/escalas, precisión por lámina con reactivo/base/n/cautela, cautelas transversales para sala).
2. ~~Decidir si el análisis por división/programa entra al deck~~ → **sí, decidido**: entra al cuerpo (son los resultados a presentar al comité). Incorporado al deck **v3** como láminas 8 (NPS por división) y 9 (NPS programa por carrera con n). → `QE_p2026_Resultados_v3.pptx` (19 láminas).
3. ~~Citas anonimizadas de abiertas~~ → **hecho**: citas seleccionadas en [[21_analisis_preguntas_abiertas]]; integradas al deck v3 en la lámina 7 (B1) y la lámina 12 (B3/B4).
4. ~~Sincronizar [[19_discapacidad_seguridad_lectura_general]]~~ → **hecho**: desglose de tipos de violencia (conteos) ya en el MD 19 y en la lámina 14 del deck.
5. Pendiente menor: versión de NPS por programa para **Posgrado** solo donde el n lo permita (probablemente agregado por división).

## F. Matrícula y cobertura (18-jun, integrado)

Se recibió «Matricula por programa P26.xlsx» (Licenciatura). Verificado:
- **Es Licenciatura**; total real **9,389** (coincide con el marco del cuestionario → levantamiento **casi censal**, **94.5% de respuesta**). No incluye Posgrado.
- **Datos que sobran en el archivo:** fila «TOTAL» mezclada en Sheet1 (sumar daba 18,778, el doble); Ciencias Teológicas duplicada (21+50=71); Sheet2 (46 registros individuales sensibles) y Sheet3 (pivote cambio carrera) no se usan.
- Cobertura por programa: la mayoría >90%; solo 3 carreras <70% (matrícula diminuta). → valida la lectura referencial de programas chicos. Detalle en [[26_cobertura_matricula]].
- **Integrado al deck (v8):** banda «Casi un censo: 94.5%» en Contexto; nota de cobertura en la lámina de NPS por carrera. Criterio actualizado en [[03_reglas_metodologicas_para_analisis]] §6.
