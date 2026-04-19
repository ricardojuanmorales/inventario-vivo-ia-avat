# Nota breve de transición V1 → V2 del modelo Notion
## Proyecto: Inventario Vivo IA – AVAT

**Fecha:** 18 de abril de 2026  
**Versión:** 1.0  
**Estado:** vigente para documentación de cambio metodológico  
**Función:** dejar constancia breve y trazable del paso desde las versiones V1 del diseño relacional de Notion hacia versiones V2 alineadas con la metodología actual del proyecto.

---

## 1. Propósito
Esta nota documenta la transición metodológica entre:
- `BASES_DE_DATOS_RELACIONALES_V1.md`
- `MODELO_RELACIONAL_NOTION_V1.md`

y sus nuevas versiones alineadas:
- `BASES_DE_DATOS_RELACIONALES_V2_ALINEADA_AVAT.md`
- `MODELO_RELACIONAL_NOTION_V2_ALINEADO_AVAT.md`

Su función es preservar trazabilidad y explicar por qué no se sobrescribieron las versiones anteriores.

---

## 2. Lectura del cambio
### Estado de las V1
Las versiones V1 siguen siendo valiosas como referencia histórica.

Recogen una visión amplia y ambiciosa del segundo cerebro en Notion, especialmente útil para entender la arquitectura pensada antes de la consolidación metodológica actual.

### Necesidad de V2
Sin embargo, el proyecto ya no está en la misma fase.

Ahora existe una metodología más estabilizada, con:
- gobernanza mínima activa;
- criterio mínimo de validación de fichas;
- taxonomía base del inventario;
- matriz de estado del bloque piloto;
- lote piloto para Notion;
- plantilla tabular inicial;
- y una lógica explícita de mínimo robusto antes de expansión.

Por eso fue necesario producir versiones V2 alineadas con la fase actual.

---

## 3. Cambios conceptuales principales
### En la V2 de bases de datos relacionales
- se distingue entre bases núcleo del piloto y bases de expansión futura;
- se reduce la complejidad inicial del sistema;
- se prioriza el núcleo mínimo:
  - Herramientas
  - Categorías / Taxonomía
  - Fichas
  - Fuentes y evidencias
- se alinea la capa relacional con taxonomía, validación y curaduría.

### En la V2 del modelo relacional
- se explicita mejor la relación entre capas del sistema;
- se ubica a Notion como capa operativa y colaborativa, no como sustituto del inventario profundo ni de la gobernanza;
- se define una unidad central del piloto más ajustada a la fase actual;
- se adopta crecimiento por fases, no expansión total desde el inicio.

---

## 4. Decisión metodológica
### Decisión principal
Las versiones V1 no se eliminan ni se sobrescriben.

### Regla adoptada
- **V1** queda como referencia histórica de una fase anterior.
- **V2 alineada** pasa a ser la referencia operativa vigente para la etapa actual.

### Justificación
Esto preserva trazabilidad y permite mostrar la evolución metodológica real del proyecto sin borrar huellas del proceso.

---

## 5. Texto breve sugerido para changelog
```md
## Entrada C-2026-04-18-02
**Fecha:** 18 de abril de 2026

### Cambios incorporados
- se crean versiones V2 alineadas de `BASES_DE_DATOS_RELACIONALES` y `MODELO_RELACIONAL_NOTION`;
- las V2 reorganizan el diseño del segundo cerebro en Notion según la metodología actual del proyecto;
- se distingue entre núcleo mínimo del piloto y expansión futura;
- se conserva la V1 como referencia histórica y la V2 como referencia operativa vigente.

### Justificación
La arquitectura original de Notion seguía siendo valiosa, pero estaba parcialmente desacoplada de la fase actual del proyecto, que ya cuenta con taxonomía base, criterio de validación, lote piloto, plantilla tabular inicial y gobernanza mínima activa.

### Impacto esperado
- mejor alineación entre inventario, gobernanza y segundo cerebro en Notion;
- menor complejidad inicial del piloto relacional;
- mayor coherencia metodológica para el paso a Sprint 3.
```

---

## 6. Texto breve sugerido para registro de decisiones
```md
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
```

---

## 7. Ubicación recomendada en el repositorio
Este documento debe guardarse en:

```text
00_Gobernanza/06_Protocolos_y_Convenciones/Nota_Transicion_V1_a_V2_Modelo_Notion_AVAT.md
```

### Nota de uso
También puede servir como fuente breve para actualizar:
- `00_Gobernanza/03_Changelog/Changelog_AVAT.md`
- `00_Gobernanza/04_Registro_de_Decisiones/Decisiones_AVAT.md`

---

## 8. Cierre operativo
### Logros
- queda documentada la transición metodológica entre V1 y V2 del modelo Notion;
- queda preservada la trazabilidad entre fases del proyecto;
- quedan listos textos breves para changelog y decisiones.

### Decisión tomada
La V2 alineada será la referencia vigente para el diseño relacional de Notion en esta etapa del proyecto.

### Pendiente
Actualizar el changelog y el registro de decisiones con esta transición.

### Siguiente paso
Integrar esta nota al repositorio y reflejar el cambio en los documentos de gobernanza activos.

