# Tabla Inicial del Lote Piloto para Notion
## Proyecto: Inventario Vivo IA – AVAT

**Fecha:** 18 de abril de 2026  
**Versión:** 1.0  
**Estado:** vigente para transición entre Sprint 2 y Sprint 3  
**Función:** ofrecer una tabla semilla ya poblada con el lote piloto inicial del inventario para facilitar su copia, carga o traducción a Notion como primera base relacional operativa.

---

## 1. Propósito
Esta tabla inicial toma la **Plantilla Tabular Inicial para Notion / Base Relacional** y la aterriza en un primer conjunto de registros ya listos para trabajo piloto.

Su objetivo es:
- reducir fricción al pasar del diseño a la implementación;
- ofrecer un primer conjunto de entradas consistentes;
- permitir prueba rápida de propiedades, filtros y vistas;
- y servir como base para una futura exportación a CSV o carga manual en Notion.

---

## 2. Alcance de esta tabla
Esta versión incluye el lote piloto inicial recomendado:
- ChatGPT
- Claude
- Gemini
- Perplexity

Grok queda fuera de esta primera ola y se reserva para una segunda ronda de incorporación.

---

## 3. Convenciones de lectura
### Campos incluidos en esta tabla
- Nombre de herramienta
- Proveedor
- Categoría principal dominante
- Categorías asociadas
- Vocación dominante
- Rol dominante dentro del AVAT
- Capacidades principales
- Etiquetas funcionales
- Etiquetas pedagógicas
- Público principal
- Nivel de complejidad de adopción
- Madurez institucional
- Nivel de riesgo general
- Estado de validación
- Nota de reservas
- Fecha de última actualización
- Responsable
- Pendiente crítico
- Decisión de curaduría

### Regla práctica
Esta tabla no sustituye la ficha maestra.  
Es una vista resumida, relacional y navegable.

---

## 4. Tabla inicial del lote piloto

| Nombre de herramienta | Proveedor | Categoría principal dominante | Categorías asociadas | Vocación dominante | Rol dominante dentro del AVAT | Capacidades principales | Etiquetas funcionales | Etiquetas pedagógicas | Público principal | Nivel de complejidad de adopción | Madurez institucional | Nivel de riesgo general | Estado de validación | Nota de reservas | Fecha de última actualización | Responsable | Pendiente crítico | Decisión de curaduría |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| ChatGPT | OpenAI | Plataformas multimodales / asistentes conversacionales de propósito general | productividad/ecosistema; documental persistente; agéntica | motor conversacional generalista | plataforma ancla para conversación, diseño de trabajo y experimentación agéntica | conversación; análisis documental; multimodalidad; proyectos; GPTs; apps conectadas; deep research | conversación; archivos; imagen; voz; projects; memoria; GPTs; apps conectadas; deep research; agent mode | andamiaje; síntesis; comparación crítica; metacognición; diseño de actividades; documentación activa; alfabetización en IA | estudiantes; profesores; investigadores; administradores | inicial a avanzado | alta | medio | en revisión | requiere cierre fino de trazabilidad, accesibilidad y marcado dato/inferencia/recomendación | 2026-04-18 | usuario + asistente | normalizar subbloque final de trazabilidad y evidencia | recomendar |
| Claude | Anthropic | Herramientas documentales, de curación o proyectos persistentes | asistentes conversacionales de propósito general; agéntica | motor documental persistente | plataforma fuerte para documentación profunda, investigación conectada y análisis conceptual | proyectos; artifacts; análisis profundo; archivos; conectores; research; Claude Code | conversación; projects; artifacts; archivos; conectores; research; voz; Claude Code | andamiaje; síntesis; documentación activa; trabajo por proyectos; producción académica; comparación crítica | profesores; investigadores; estudiantes graduados; equipos institucionales | inicial a avanzado | alta | medio | en revisión | requiere ajuste homogéneo de reservas y revisión final local | 2026-04-18 | usuario + asistente | normalizar trazabilidad breve y reservas clave | recomendar |
| Gemini | Google | Herramientas de productividad y ecosistema conectado | asistentes conversacionales de propósito general; investigación conectada; agéntica | motor de productividad/ecosistema | plataforma fuerte para productividad conectada al ecosistema Google | deep research; Canvas; Gems; connected apps; memoria; personalización; archivos; scheduled actions | conversación; deep research; Canvas; Gems; connected apps; memoria; personalización; archivos; scheduled actions | andamiaje; tutoría; organización del aprendizaje; investigación guiada; diseño de actividades; alfabetización en IA | estudiantes; profesores; investigadores; administradores | inicial a avanzado | alta | medio | en revisión | requiere triangulación de cuentas institucionales, actividad y gobernanza local | 2026-04-18 | usuario + asistente | explicitar mejor reservas ligadas a cuentas, actividad y despliegue institucional | recomendar |
| Perplexity | Perplexity | Motores de investigación con búsqueda, citas o verificación | actualidad/monitoreo; agéntica | motor de investigación con citas | capa de investigación con citas y documentación basada en evidencia | búsqueda en tiempo real; citas; Pro Search; Research; archivos; Spaces; conectores; tasks | búsqueda; citas; Pro Search; Research; archivos; Spaces; conectores; tasks; memory; create files and apps | investigación guiada; síntesis; comparación crítica; alfabetización informacional; documentación activa | estudiantes; profesores; investigadores; analistas | inicial a avanzado | alta | medio | en revisión | requiere pilotaje local y cierre de reservas sobre capas avanzadas | 2026-04-18 | usuario + asistente | afinar relevancia local de capas Enterprise y funciones avanzadas | recomendar |

---

## 5. Lectura operativa de la tabla
### Qué prueba esta primera tabla
Permite ensayar en Notion, desde el inicio:
- categorías dominantes;
- vocaciones dominantes;
- filtros por público;
- filtros por riesgo;
- filtros por estado de validación;
- y lectura comparativa entre plataformas de lógicas distintas.

### Qué no intenta probar todavía
No intenta capturar todavía:
- la ficha completa;
- todas las fuentes;
- todos los planes y privilegios;
- todos los matices de memoria, integración o gobernanza;
- ni toda la narrativa pedagógica de cada herramienta.

---

## 6. Recomendación de carga en Notion
### Opción 1. Carga manual controlada
Crear la tabla en Notion con estos campos y copiar cada fila manualmente.

### Opción 2. Conversión a CSV
Convertir esta tabla a CSV una vez confirmados los nombres finales de propiedades en Notion.

### Recomendación
Para la primera prueba, conviene usar carga manual o revisión semimanual antes de automatizar, para verificar que:
- los nombres de campos funcionan;
- los multi-select no generan ruido;
- las categorías son legibles;
- y la tabla se comporta bien en vistas y filtros.

---

## 7. Ubicación recomendada en el repositorio
Este documento debe guardarse en:

```text
04_Segundo_Cerebro_Notion/05_Importacion_y_Sincronizacion/Tabla_Inicial_Lote_Piloto_Notion_AVAT.md
```

### Nota complementaria
Si luego conviertes esta tabla a CSV, el archivo derivado puede vivir en el mismo cartapacio, por ejemplo:

```text
04_Segundo_Cerebro_Notion/05_Importacion_y_Sincronizacion/Tabla_Inicial_Lote_Piloto_Notion_AVAT.csv
```

---

## 8. Cierre operativo
### Logros
- queda creada una tabla semilla del lote piloto para Notion;
- quedan integradas las cuatro herramientas seleccionadas para la primera ola;
- queda facilitado el paso del diseño conceptual a la prueba relacional.

### Decisión tomada
La primera carga piloto en Notion debe comenzar con esta tabla resumida y no con la ficha completa.

### Pendiente
Confirmar nombres finales de propiedades en Notion y decidir si el primer ingreso será manual o por CSV.

### Siguiente paso
Preparar una **Guía breve de montaje del piloto en Notion** o, si prefieres, un **CSV inicial del lote piloto** listo para importar.

