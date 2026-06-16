# 10 · Diagnóstico de base — Queremos Escucharte p2026

> **Resultados preliminares p2026.** El cuestionario sigue abierto, por lo que los resultados pueden ajustarse al cierre del levantamiento.

Documento de diagnóstico inicial de estructura y calidad de datos. Verifica supuestos antes de cualquier hallazgo sustantivo. Relacionado con [[07_notas_sobre_la_base_y_variables]] y [[03_reglas_metodologicas_para_analisis]].

## Estructura del archivo

El archivo Excel contiene **10,055 filas × 160 columnas** en dos hojas:

- `QueremosEscucharteP2026` — base principal (10,055 × 160).
- `RecienteIngreso.OpcionesUnivers` — tabla auxiliar (468 × 4) con carreras/instituciones previas de estudiantes de reciente ingreso. Es complementaria.

De las 10,055 filas, **9,414 son respuestas válidas** (`Entry_Status = "Respondido"`) y **641 están "Por responder"** (registros abiertos sin completar). Las 641 incompletas se excluyen de todo cálculo. La base de trabajo es de **9,414 registros**, idéntica a la cifra preliminar conocida.

Sin duplicados por `DatosControl_Cuenta` ni por `QueremosEscucharteP2026_Id`.

## Variables de segmentación detectadas

**Nivel (Licenciatura vs Posgrado):** `DatosControl_Nivel`, valores `LICENCIATURA` y `POSGRADO`. Clasificación **directa**, sin faltantes. No fue necesario derivarla.

**Corto/general vs versión extensa:** `Experiencia_RespuestaEfectiva` (`Sí`/`No`/vacío). El valor `Sí` identifica exactamente **1,414 registros** = versión extensa conocida. Validada cruzándola contra las matrices `Section_*`: 1,389 de esos 1,414 tienen las matrices respondidas; están vacías en todos los registros con `No`.

## Composición de la base

| Base | n | % |
|---|---:|---:|
| Total preliminar (respondidos) | 9,414 | 100% |
| Versión extensa | 1,414 | 15.0% |
| Solo versión corta | 8,000 | 85.0% |

| Nivel | n total | % del total | n extensa | % dentro de extensa | % del nivel en extensa |
|---|---:|---:|---:|---:|---:|
| Licenciatura | 8,871 | 94.2% | 1,214 | 85.9% | 13.7% |
| Posgrado | 543 | 5.8% | 200 | 14.1% | 36.8% |
| **Total** | **9,414** | **100%** | **1,414** | **100%** | **15.0%** |

**Hallazgo metodológico clave:** Posgrado está sobrerrepresentado en la versión extensa (36.8% de sus respondientes llegó a ella, frente a 13.7% en Licenciatura). En la submuestra extensa, 1 de cada 7 respuestas es de Posgrado, muy por encima de su peso real (5.8%). Cualquier resultado de la versión extensa que no se desagregue por nivel estará sesgado hacia Posgrado.

## Columnas clave mapeadas

- **Valoración general** (base general, sin faltantes): `QueremosEscucharte_Experiencia`.
- **Motivos de experiencia no mejor** (multirrespuesta): `QueremosEscucharte_ExperienciaMala` (2,813 con respuesta).
- **NPS IBERO:** `QueremosEscucharte_NPSIbero` (+ `_Value` 1–5), sin faltantes.
- **NPS programa:** `QueremosEscucharte_NPSPrograma` (+ `_Value`), sin faltantes.
- **Módulos extensos (n=1,414):** matrices `Section_AspectosAcadémicos_*`, `Section_VidaUniversitaria_*`, `Section_TrámitesInfraestructuraYServicios_*`, `Section_Seguridad_*`, más Intercambio, Servicio Social, Pre-egreso y Reciente Ingreso (subpoblaciones).
- **Discapacidad/neurodivergencia (sensible):** `DiscapacidadRegistro` (No 8,277 · Prefiero no responder 750 · Sí 387) y detalle `Discapacidad_*`. Solo lectura agregada.
- **Abiertas:** `QuieresContarnosMásAlRespecto` (442), `QuéFueLoQueMásEnriquecióTuExperiencia` (6,673), `ComentariosNPSPrograma` (415), comentario final a responsables, más comentarios de módulos.
- **Sensibles adicionales:** seguridad/violencia (`Section_Seguridad_*`, n bajo), nacionalidad, datos de contacto.

## Nota de correspondencia con el diccionario

El [[02_diccionario_analitico_del_instrumento]] lista "Nuevo Cubo" en trámites/servicios, pero ese reactivo **no aparece** en la base. Los reactivos reales de trámites/infraestructura son: instalaciones, WiFi, trámites en línea, becas, IberoMóvil, cafeterías, limpieza, seguridad, estacionamiento, Iberobús y biblioteca.
