# Matriz Taxonómica Resumida del Bloque Piloto
## Inventario Vivo IA – AVAT

**Fecha:** 18 de abril de 2026  
**Versión:** 1.0  
**Estado:** vigente para Sprint 2  
**Función:** traducir la Taxonomía Base del Inventario V1 a una matriz compacta y operativa para el bloque piloto, facilitando comparación, validación y futura migración a entorno relacional.

---

## 1. Propósito
Esta matriz resume la lectura taxonómica de las cinco fichas piloto del inventario:
- ChatGPT
- Claude
- Gemini
- Grok
- Perplexity

Su función es:
- condensar la clasificación en una sola vista;
- facilitar comparación entre plataformas;
- preparar filtros y campos para Notion o tablas;
- y servir como puente entre la taxonomía base y las fichas maestras.

---

## 2. Ejes usados en esta matriz
La matriz resume, de forma breve, estos ejes taxonómicos:
- categoría principal dominante;
- categorías asociadas;
- vocación dominante;
- etiquetas funcionales clave;
- etiquetas pedagógicas clave;
- público principal sugerido;
- complejidad de adopción;
- madurez institucional;
- nivel de riesgo general;
- estado de validación de la ficha.

---

## 3. Matriz taxonómica resumida

| Herramienta | Categoría principal dominante | Categorías asociadas | Vocación dominante | Etiquetas funcionales clave | Etiquetas pedagógicas clave | Público principal sugerido | Complejidad de adopción | Madurez institucional | Riesgo general | Estado de validación |
|---|---|---|---|---|---|---|---|---|---|---|
| ChatGPT | Plataformas multimodales / asistentes conversacionales de propósito general | productividad/ecosistema, documental persistente, agéntica | motor conversacional generalista | conversación, archivos, imagen, voz, projects, memoria, GPTs, apps conectadas, deep research, agent mode | andamiaje, síntesis, comparación crítica, metacognición, diseño de actividades, documentación activa, alfabetización en IA | estudiantes, profesores, investigadores, administradores | inicial a avanzado | alta | medio | en revisión con reservas |
| Claude | Herramientas documentales, de curación o proyectos persistentes | asistentes conversacionales de propósito general, agéntica | motor documental persistente | conversación, projects, artifacts, archivos, conectores, research, voz, Claude Code | andamiaje, síntesis, documentación activa, trabajo por proyectos, producción académica, comparación crítica | profesores, investigadores, estudiantes graduados, equipos institucionales | inicial a avanzado | alta | medio | en revisión con reservas |
| Gemini | Herramientas de productividad y ecosistema conectado | asistentes conversacionales de propósito general, investigación conectada, agéntica | motor de productividad/ecosistema | conversación, deep research, Canvas, Gems, connected apps, memoria, personalización, archivos, scheduled actions | andamiaje, tutoría, organización del aprendizaje, investigación guiada, diseño de actividades, alfabetización en IA | estudiantes, profesores, investigadores, administradores | inicial a avanzado | alta | medio | en revisión con reservas |
| Grok | Herramientas de actualidad, monitoreo o tiempo real | asistentes conversacionales de propósito general, investigación conectada, agéntica | motor de actualidad/tiempo real | conversación, búsqueda, actualidad, monitoreo, voz, imagen, x_search, tool use, API | exploración, comparación crítica, alfabetización informacional, reflexión ética, resolución de problemas | investigadores, profesores, estudiantes graduados, equipos de innovación | inicial a avanzado | media a alta | medio | en revisión con reservas |
| Perplexity | Motores de investigación con búsqueda, citas o verificación | actualidad/monitoreo, agéntica | motor de investigación con citas | búsqueda, citas, Pro Search, Research, archivos, Spaces, conectores, tasks, memory, create files and apps | investigación guiada, síntesis, comparación crítica, alfabetización informacional, documentación activa | estudiantes, profesores, investigadores, analistas | inicial a avanzado | alta | medio | en revisión con reservas |

---

## 4. Lectura transversal del bloque piloto
### Distribución dominante del bloque piloto
El bloque piloto cubre, al menos, cinco de las seis categorías principales base:

- asistentes conversacionales de propósito general;
- motores de investigación con citas o verificación;
- productividad y ecosistema conectado;
- documentación/proyectos persistentes;
- actualidad y monitoreo en tiempo real;
- además de una dimensión agéntica transversal presente en todas las plataformas, aunque con distinto grado.

### Interpretación
Esto significa que el bloque piloto no es redundante.  
Funciona como un conjunto comparativo bastante equilibrado para ensayar la arquitectura del inventario vivo.

---

## 5. Lectura de complementariedad
### ChatGPT
Cumple función de plataforma ancla generalista.

### Claude
Aporta fortaleza documental, proyectos persistentes y artifacts.

### Gemini
Aporta integración fuerte con ecosistema productivo y académico Google.

### Grok
Aporta observación de actualidad, monitoreo y contraste rápido.

### Perplexity
Aporta capa fuerte de investigación con citas y verificación.

### Resultado del conjunto
El bloque piloto ofrece una cobertura funcional complementaria, no solo un grupo de herramientas parecidas.

---

## 6. Lectura operativa para futura base relacional
Esta matriz sugiere que una futura base de datos del inventario debería incluir, como mínimo, estos campos estructurados:

- nombre;
- categoría principal dominante;
- categorías asociadas;
- vocación dominante;
- etiquetas funcionales;
- etiquetas pedagógicas;
- público principal;
- complejidad de adopción;
- madurez institucional;
- nivel de riesgo general;
- estado de validación.

### Ventaja
Con estos campos, el inventario podrá filtrarse por:
- rol dentro del AVAT;
- uso pedagógico;
- nivel de riesgo;
- madurez institucional;
- o tipo de experiencia que potencia.

---

## 7. Recomendación de uso inmediato
Esta matriz puede usarse desde ahora para:
- resumen ejecutivo del bloque piloto;
- revisión comparativa rápida;
- preparación de matriz relacional en Notion;
- discusión sobre priorización de herramientas;
- y apoyo a diseño de rutas pedagógicas o colecciones.

### Regla de uso
La matriz no sustituye las fichas maestras.  
Funciona como vista resumida y puente taxonómico.

---

## 8. Ubicación recomendada en el repositorio
Este documento debe guardarse en:

```text
02_Inventario/06_Taxonomia_y_Categorias/Matriz_Taxonomica_Resumida_Bloque_Piloto_AVAT.md
```

---

## 9. Cierre operativo
### Logros
- queda traducida la taxonomía base del inventario a una matriz resumida del bloque piloto;
- queda visible la complementariedad funcional de las cinco plataformas;
- queda facilitada la futura traducción a entorno relacional.

### Decisión tomada
El bloque piloto se utilizará no solo como conjunto de fichas, sino también como bloque taxonómico comparativo para apoyar la siguiente fase del inventario.

### Pendiente
Definir la matriz de lote piloto para Notion/migración y, más adelante, la tabla base del inventario.

### Siguiente paso
Preparar la **Matriz de Lote Piloto para Notion/Migración**.

