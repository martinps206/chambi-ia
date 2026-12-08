
# Chambi IA
### Asistente inteligente para el análisis y la dirección de edición fotográfica contemporánea inspirado en Martín Chambi.

![Estado](https://img.shields.io/badge/Estado-En%20desarrollo-orange)
![Versión](https://img.shields.io/badge/Versión-0.1.0-blue)
![IA](https://img.shields.io/badge/IA-Generativa-purple)
![Edición](https://img.shields.io/badge/Edición-Snapseed-green)
![Documentación](https://img.shields.io/badge/Documentación-Español-lightgrey)

---

## 1. Descripción del proyecto

**Chambi IA** es un proyecto experimental que investiga cómo utilizar inteligencia artificial generativa para analizar fotografías contemporáneas y transformar principios estéticos, documentales y culturales presentes en la obra del fotógrafo peruano Martín Chambi (1891–1973) en recomendaciones técnicas de edición digital.

El proyecto propone un asistente especializado que interpreta las características visuales de una fotografía, identifica oportunidades de mejora y genera instrucciones de edición que pueden ejecutarse manualmente mediante Snapseed.

La propuesta combina tres áreas de conocimiento:

- **Fotografía:** composición, iluminación, contraste, textura, profundidad y narrativa visual.
- **Investigación cultural:** estudio del lenguaje fotográfico de Martín Chambi y su contexto histórico.
- **Inteligencia artificial:** análisis multimodal, ingeniería de prompts y asistencia a la toma de decisiones.

Chambi IA no pretende reproducir literalmente las fotografías históricas de Martín Chambi ni convertir su obra en un filtro digital. Busca estudiar sus principios visuales y explorar su aplicación en la fotografía contemporánea.

## 2. Problema identificado

Los fotógrafos aficionados y creadores independientes suelen desarrollar sus procesos de edición mediante experimentación, ajustes sucesivos y utilización de filtros o configuraciones genéricas.

Esto puede dificultar:

- Mantener una identidad visual coherente.
- Traducir referencias artísticas en decisiones técnicas.
- Justificar los ajustes realizados.
- Reproducir un procedimiento de edición.
- Evaluar objetivamente los resultados.

Chambi IA propone sistematizar este proceso mediante un asistente que conecte el análisis visual, la interpretación estética y la ejecución técnica.

## 3. Objetivo general

Diseñar y evaluar una prueba de concepto basada en inteligencia artificial generativa que analice fotografías contemporáneas y traduzca principios estéticos inspirados en Martín Chambi en recomendaciones de edición aplicables en Snapseed.

## 4. Funcionamiento general

El flujo de trabajo propuesto es:

1. **Entrada:** el fotógrafo proporciona una fotografía original y describe su intención estética.
2. **Análisis:** el asistente identifica el género fotográfico y las características visuales observables.
3. **Interpretación:** relaciona los elementos de la imagen con principios fotográficos estudiados en la obra de Martín Chambi.
4. **Dirección de edición:** genera recomendaciones técnicas justificadas.
5. **Aplicación:** el fotógrafo ejecuta los ajustes manualmente en Snapseed.
6. **Evaluación:** se compara el resultado con la fotografía original y se documentan los aprendizajes.

## 5. Principios del proyecto

### Fidelidad fotográfica
La fotografía original constituye la referencia principal. No se deben inventar elementos ni alterar arbitrariamente la escena.

### Fundamentación estética
Cada recomendación debe responder a una característica observable y a un criterio fotográfico justificado.

### No automatización indiscriminada
No se aplican automáticamente blanco y negro, sepia, grano, viñetas ni otros efectos retro.

### Control humano
El fotógrafo conserva la decisión final sobre los ajustes y el resultado.

### Trazabilidad
Cada prueba debe documentar la versión del prompt, el diagnóstico, las recomendaciones, los ajustes aplicados y la evaluación.

## 6. Arquitectura documental

| Directorio | Responsabilidad |
|---|---|
| `docs/` | Documentación general, objetivos y arquitectura. |
| `research/` | Investigación sobre Martín Chambi y criterios visuales. |
| `prompts/` | Prompt maestro RCTF y módulos especializados. |
| `snapseed/` | Diccionario de herramientas y procedimientos de edición. |
| `evaluation/` | Metodología, indicadores y rúbricas de evaluación. |
| `practicas/` | Casos de prueba y registros experimentales. |
| `evidence/` | Evidencias documentales de la POC. |

## 7. Tecnologías y herramientas

| Herramienta | Aplicación |
|---|---|
| Inteligencia artificial multimodal | Análisis de fotografías y generación de recomendaciones. |
| Ingeniería de prompts RCTF | Diseño del comportamiento del asistente. |
| Snapseed | Aplicación manual de las recomendaciones. |
| Git y GitHub | Versionado y documentación del proyecto. |
| Markdown | Registro de investigación, metodología y experimentos. |

La implementación inicial no requiere desarrollar un modelo de IA propio ni automatizar directamente Snapseed.

## 8. Prueba de concepto (POC)

La primera versión se validará mediante fotografías propias de diferentes géneros:

- Retrato.
- Paisaje.
- Arquitectura.
- Escena cotidiana y documental.

Cada caso deberá registrar:

- Fotografía original.
- Diagnóstico generado por IA.
- Principios estéticos seleccionados.
- Receta propuesta para Snapseed.
- Ajustes realmente aplicados.
- Fotografía editada.
- Tiempo de ejecución.
- Evaluación humana.

Los resultados se documentarán antes de formular conclusiones sobre productividad o calidad.

## 9. Evaluación

La evaluación utilizará cinco dimensiones:

1. Precisión visual del análisis.
2. Coherencia estética de las recomendaciones.
3. Aplicabilidad técnica en Snapseed.
4. Fidelidad respecto de la fotografía original.
5. Utilidad para el fotógrafo.

Se utilizará una escala de 1 a 5, acompañada de observaciones cualitativas y criterios definidos en la documentación de evaluación.

## 10. Estado actual

**Versión 0.1.0 — Estructuración inicial**

- [x] Definición conceptual del proyecto.
- [x] Identificación del problema.
- [x] Selección de Snapseed como herramienta de edición.
- [x] Diseño inicial del Prompt Maestro RCTF.
- [ ] Documentación de arquitectura.
- [ ] Investigación fotográfica documentada.
- [ ] Construcción de la metodología de evaluación.
- [ ] Validación experimental de la POC.
- [ ] Evaluación de impacto.

Los elementos pendientes no se consideran resultados alcanzados.

## 11. Consideraciones éticas y de uso

- Utilizar fotografías propias o con autorización.
- Proteger los datos personales y metadatos de las imágenes.
- Respetar los derechos de autor de las referencias históricas.
- Distinguir entre documentación histórica e interpretación contemporánea.
- Reconocer las limitaciones del análisis generado por IA.
- Mantener la intervención humana en las decisiones de edición.

## 12. Proyección

Chambi IA se plantea como un proyecto escalable.

**Nivel 1:** asistente de análisis y dirección de edición.

**Nivel 2:** biblioteca documentada de principios y referencias fotográficas.

**Nivel 3:** módulos especializados por género fotográfico.

**Nivel 4:** integración futura con herramientas y flujos de trabajo fotográficos.

La evolución dependerá de los resultados obtenidos durante las pruebas y de la viabilidad técnica de cada etapa.

---

## Propósito

La fotografía no consiste únicamente en capturar una imagen, sino también en interpretar lo que vemos y decidir cómo queremos transmitirlo.

Chambi IA busca acompañar ese proceso mediante la inteligencia artificial, sin sustituir la mirada, la sensibilidad ni las decisiones del fotógrafo.

**Proyecto de investigación y experimentación tecnológica.**

Inspirado en el legado fotográfico de Martín Chambi.
