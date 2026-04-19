# Registro de decisiones AVAT
## Proyecto: Inventario Vivo IA – AVAT

**Estado:** vigente  
**Función:** registrar decisiones que alteran ruta, criterio, prioridad, gobernanza, fases o reglas de operación del proyecto.

---

## Cómo usar este registro
Registrar aquí solo decisiones reales con efecto sobre la operación del proyecto.

Cada entrada debe incluir, como mínimo:
- identificador;
- título;
- decisión;
- alcance;
- fundamento;
- consecuencia práctica;
- estado;
- revisión futura sugerida.

### Regla práctica
No usar este registro para discusiones abiertas o ideas preliminares.  
Su función es dejar constancia de decisiones que ya entran en vigor o que guían el trabajo del proyecto.

---

# Entradas

## Decisión D-2026-04-18-01
**Título:** activación formal de Sprint 2 y consolidación de AIVA-AVAT como núcleo operativo

### Decisión
Se decide usar este Project como sede activa de continuidad operativa y declarar Sprint 2 como sprint activo, enfocado en la consolidación de AIVA-AVAT y de la gobernanza mínima del proyecto.

### Alcance
Aplica al trabajo actual del Inventario Vivo IA – AVAT dentro de este Project y a la organización inmediata de la siguiente fase operativa.

### Fundamento
El proyecto ya cuenta con base documental suficiente, pero todavía no conviene escalar a migración amplia sin cerrar continuidad, criterios y control mínimo.

### Consecuencia práctica
Antes de abrir Sprint 3, deben quedar al menos estas condiciones:
- documento maestro AIVA-AVAT consolidado;
- corte operativo base establecido;
- paquete mínimo de gobernanza activo;
- criterio preliminar para validación de fichas;
- revisión corta de preparación para Notion y migración piloto.

### Estado
Activa.

### Revisión futura sugerida
Revisar esta decisión al cerrar la matriz de estado de fichas piloto y antes de mover el primer lote a entorno relacional.

---

## Decisión D-2026-04-18-02
**Título:** adopción de versiones V2 alineadas para el modelo relacional de Notion

### Decisión
Se decide conservar las versiones V1 de `BASES_DE_DATOS_RELACIONALES` y `MODELO_RELACIONAL_NOTION` como referencia histórica y adoptar las versiones V2 alineadas como marco operativo vigente para la capa relacional en Notion.

### Alcance
Aplica a la estructura metodológica de `04_Segundo_Cerebro_Notion` y al diseño del piloto relacional del inventario.

### Fundamento
La V1 fue útil para imaginar la arquitectura general del segundo cerebro, pero la fase actual requiere una implementación más ajustada al piloto real, a la taxonomía, a la validación y a la gobernanza ya consolidadas.

### Consecuencia práctica
- la implementación en Notion debe partir del núcleo mínimo definido en la V2;
- el crecimiento a nuevas bases relacionales debe ocurrir por fases;
- la documentación futura debe referenciar la V2 como marco vigente.

### Estado
Activa.

### Revisión futura sugerida
Revisar esta decisión después del piloto inicial en Notion y del primer registro de incidencias reales.

---

## Decisión D-2026-04-18-03
**Título:** continuidad por sesiones con primer de arranque y cierre limpio de conversación

### Decisión
Se decide operar el proyecto con una conversación por sesión de trabajo y cerrar cada sesión con un primer de continuidad que permita reiniciar el trabajo en una conversación nueva sin perder contexto crítico.

### Alcance
Aplica a la dinámica de trabajo dentro del Project y al modo de transferencia entre sesiones futuras.

### Fundamento
La continuidad por sesiones reduce sobrecarga cognitiva, evita hilos excesivamente largos y mejora la trazabilidad operativa si cada sesión deja huella documental suficiente en gobernanza, compendio y documentación técnica breve.

### Consecuencia práctica
- cada cierre de sesión debe actualizar bitácora, changelog y decisiones;
- cada sesión relevante debe dejar un primer breve de continuidad;
- la próxima conversación debe arrancar con ese primer como documento base inmediato;
- la conversación continua deja de ser el contenedor principal del proceso.

### Estado
Activa.

### Revisión futura sugerida
Revisar esta decisión después de dos o tres sesiones cerradas con este nuevo esquema, para evaluar si reduce carga y mejora continuidad real.

---

## Plantilla para nuevas entradas
```md
## Decisión D-AAAA-MM-DD-XX
**Título:**

### Decisión

### Alcance

### Fundamento

### Consecuencia práctica
-
-
-

### Estado

### Revisión futura sugerida
```

