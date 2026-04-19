# Registro de Incidencias del Piloto de Notion
## Proyecto: Inventario Vivo IA – AVAT

**Fecha:** 18 de abril de 2026  
**Versión:** 1.0  
**Estado:** vigente para transición entre Sprint 2 y Sprint 3  
**Función:** registrar hallazgos, fricciones, errores, ambigüedades y ajustes detectados durante el montaje y prueba del piloto inicial del inventario en Notion.

---

## 1. Propósito
Este registro sirve para documentar lo que ocurra al montar y probar el piloto del inventario en Notion.

Su objetivo es:
- evitar que los problemas queden solo en memoria conversacional;
- registrar incidencias de estructura, propiedades, vistas o carga de datos;
- distinguir entre error técnico, fricción de diseño y mejora metodológica;
- y apoyar ajustes controlados antes de escalar a una implementación mayor.

---

## 2. Principio rector
El piloto no se monta para “demostrar que ya funciona todo”.  
Se monta para aprender dónde la estructura relacional es clara, dónde se traba y qué conviene ajustar antes de crecer.

### Regla práctica
Toda incidencia relevante debe dejar una huella breve, trazable y accionable.

---

## 3. Qué cuenta como incidencia
Se considera incidencia cualquier situación que afecte la claridad, usabilidad, coherencia o funcionamiento del piloto.

### Tipos frecuentes
- error de importación;
- propiedad mal interpretada por Notion;
- multi-select excesivo o confuso;
- pérdida de matices respecto a la ficha maestra;
- campo redundante;
- campo faltante;
- problema en vistas o filtros;
- ambigüedad taxonómica;
- dificultad de lectura para colaboradores;
- tensión entre inventario profundo y tabla relacional.

---

## 4. Tipología de incidencias
### 4.1. Técnica
Problemas de importación, formato, tipos de propiedad, fechas, codificación o estructura de tabla.

### 4.2. Taxonómica
Problemas ligados a categorías, vocaciones dominantes, etiquetas o ambigüedad de clasificación.

### 4.3. Pedagógica
Problemas ligados a la lectura educativa del inventario, etiquetas pedagógicas o navegación por públicos.

### 4.4. Documental
Problemas ligados a pérdida de trazabilidad, falta de enlace con fichas maestras o exceso de simplificación.

### 4.5. De usabilidad
Problemas ligados a comprensión, navegación, filtros, vistas o carga cognitiva del sistema.

### 4.6. De gobernanza
Problemas ligados a mantenimiento, claridad de responsabilidad, actualización o consistencia entre capas del proyecto.

---

## 5. Niveles de prioridad
### Alta
La incidencia impide usar correctamente el piloto o compromete su coherencia básica.

### Media
La incidencia no bloquea el piloto, pero genera fricción importante o ambigüedad relevante.

### Baja
La incidencia no bloquea ni distorsiona de forma severa, pero conviene corregirla para mejorar claridad y calidad.

---

## 6. Estructura mínima de cada registro
Cada incidencia debe incluir:
- identificador;
- fecha;
- tipo de incidencia;
- prioridad;
- componente afectado;
- descripción breve;
- impacto observado;
- acción sugerida;
- estado;
- responsable de seguimiento.

### Estados sugeridos
- abierta;
- en revisión;
- resuelta;
- descartada.

---

## 7. Plantilla de registro
```md
## Incidencia N-AAAA-MM-DD-XX
**Fecha:** 
**Tipo:** técnica / taxonómica / pedagógica / documental / usabilidad / gobernanza
**Prioridad:** alta / media / baja
**Componente afectado:** 

### Descripción breve

### Impacto observado

### Acción sugerida

### Estado

### Responsable de seguimiento
```

---

## 8. Primeras incidencias esperables del piloto
Estas no son incidencias confirmadas todavía.  
Son hipótesis razonables a observar durante el montaje.

### Incidencia posible 1
Los campos multi-select podrían entrar como texto plano y requerir normalización manual.

### Incidencia posible 2
Algunas etiquetas funcionales o pedagógicas podrían resultar demasiado numerosas para una primera vista legible.

### Incidencia posible 3
La columna de “Capacidades principales” podría quedar demasiado cargada y tal vez convenga dividirla o resumirla.

### Incidencia posible 4
La lectura de “categorías asociadas” podría volverse ambigua si no se controla bien el vocabulario.

### Incidencia posible 5
La tabla podría perder matices importantes respecto a la ficha maestra si no se mantiene un enlace claro entre ambas capas.

---

## 9. Reglas de seguimiento
### Regla 1
No registrar incidencias triviales que no afecten la operación o la claridad del piloto.

### Regla 2
No mezclar varias incidencias distintas en un mismo registro si requieren acciones diferentes.

### Regla 3
Toda incidencia alta o media debe tener una acción sugerida y un responsable de seguimiento.

### Regla 4
Si una incidencia obliga a cambiar estructura, taxonomía o plantilla, debe dejar también huella en changelog o decisiones del proyecto.

---

## 10. Relación con otros documentos
Este registro se relaciona especialmente con:
- la Plantilla Tabular Inicial para Notion / Base Relacional;
- la Tabla Inicial del Lote Piloto para Notion;
- la Guía breve de montaje del piloto en Notion;
- la Matriz de Lote Piloto para Notion / Migración;
- y los documentos de gobernanza del proyecto.

### Regla de lectura
- la tabla permite probar;
- la guía permite montar;
- este registro permite aprender y ajustar.

---

## 11. Ubicación recomendada en el repositorio
Este documento debe guardarse en:

```text
04_Segundo_Cerebro_Notion/05_Importacion_y_Sincronizacion/Registro_Incidencias_Piloto_Notion_AVAT.md
```

---

## 12. Cierre operativo
### Logros
- queda definido un registro breve para documentar incidencias del piloto en Notion;
- quedan tipificadas incidencias, prioridades y estados;
- queda establecida una plantilla mínima reutilizable.

### Decisión tomada
Toda incidencia relevante del piloto debe registrarse con trazabilidad mínima en este documento antes de introducir cambios mayores en la estructura relacional.

### Pendiente
Ejecutar la importación real del piloto y registrar las primeras incidencias observadas.

### Siguiente paso
Montar el piloto en Notion y completar la primera ronda de incidencias reales.