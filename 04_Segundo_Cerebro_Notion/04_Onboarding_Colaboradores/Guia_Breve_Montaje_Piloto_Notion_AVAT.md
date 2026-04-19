# Guía breve de montaje del piloto en Notion
## Proyecto: Inventario Vivo IA – AVAT

**Fecha:** 18 de abril de 2026  
**Versión:** 1.0  
**Estado:** vigente para transición entre Sprint 2 y Sprint 3  
**Función:** orientar el montaje rápido del piloto inicial del inventario en Notion a partir del CSV semilla del lote piloto.

---

## 1. Propósito
Esta guía sirve para montar una primera prueba funcional en Notion sin intentar todavía desplegar el sistema completo.

El objetivo del piloto es:
- probar la tabla principal del inventario;
- revisar si los campos son legibles y útiles;
- verificar filtros, etiquetas y vistas básicas;
- detectar ambigüedades antes de escalar.

---

## 2. Alcance del piloto
Este piloto trabaja solo con el lote inicial:
- ChatGPT
- Claude
- Gemini
- Perplexity

Grok queda para una segunda ola, luego de cerrar mejor sus vacíos de triangulación.

---

## 3. Archivo de entrada
Usar como archivo base:

`Tabla_Inicial_Lote_Piloto_Notion_AVAT.csv`

---

## 4. Ubicación recomendada en el repositorio
### CSV de importación
`04_Segundo_Cerebro_Notion/05_Importacion_y_Sincronizacion/Tabla_Inicial_Lote_Piloto_Notion_AVAT.csv`

### Esta guía
`04_Segundo_Cerebro_Notion/04_Onboarding_Collaborators/Guia_Breve_Montaje_Piloto_Notion_AVAT.md`

---

## 5. Pasos de montaje en Notion
### Paso 1. Crear la base
En Notion, crear una base de datos tipo tabla en una página nueva del proyecto.

Nombre sugerido:
**Inventario Vivo IA – AVAT | Piloto**

### Paso 2. Importar el CSV
Importar el archivo CSV del lote piloto.

Revisar que los encabezados entren como propiedades separadas y que los caracteres especiales en español se vean correctamente.

### Paso 3. Revisar tipos de propiedades
Ajustar manualmente, si hace falta:
- `Nombre de herramienta` → Title
- `Proveedor` → Select o Text
- `Categoría principal dominante` → Select
- `Categorías asociadas` → Multi-select
- `Vocación dominante` → Select
- `Rol dominante dentro del AVAT` → Text
- `Capacidades principales` → Text o Multi-select
- `Etiquetas funcionales` → Multi-select
- `Etiquetas pedagógicas` → Multi-select
- `Público principal` → Multi-select
- `Nivel de complejidad de adopción` → Select
- `Madurez institucional` → Select
- `Nivel de riesgo general` → Select
- `Estado de validación` → Select
- `Nota de reservas` → Text
- `Fecha de última actualización` → Date
- `Responsable` → Text
- `Pendiente crítico` → Text
- `Decisión de curaduría` → Select

### Paso 4. Normalizar multi-select
En los campos que lleguen como texto con separadores `;`, convertir sus valores a multi-select si Notion no lo hace automáticamente.

Campos clave:
- Categorías asociadas
- Etiquetas funcionales
- Etiquetas pedagógicas
- Público principal

### Paso 5. Crear vistas mínimas
Crear al menos estas vistas:
- **Inventario general**
- **Por categoría principal**
- **Por estado de validación**
- **Por público principal**
- **Por riesgo general**

### Paso 6. Verificación rápida
Comprobar:
- que no falten columnas;
- que no haya encabezados duplicados;
- que los valores de select y multi-select sean consistentes;
- que la fecha esté reconocida como fecha;
- que las filas representen bien las cuatro herramientas.

---

## 6. Qué observar durante el piloto
Durante la prueba, revisar especialmente:
- si la taxonomía se entiende bien en tabla;
- si las etiquetas son demasiadas o suficientes;
- si los campos de reservas y pendientes ayudan o estorban;
- si hace falta dividir alguna columna demasiado cargada;
- si las vistas realmente ayudan a navegar.

---

## 7. Incidencias a registrar
Si aparece algún problema, registrarlo en un documento de incidencias del piloto.

Ejemplos:
- campo ambiguo;
- propiedad innecesaria;
- multi-select demasiado granular;
- dificultad para filtrar;
- pérdida de matices importantes respecto a la ficha maestra.

---

## 8. Criterio de éxito del piloto
El piloto se considera útil si permite:
- navegar las cuatro herramientas con claridad;
- compararlas sin abrir todavía las fichas completas;
- sostener filtros básicos por categoría, público, riesgo y estado;
- y detectar qué campos conviene mantener, ajustar o eliminar antes de escalar.

---

## 9. Siguiente paso sugerido
Después del montaje, conviene producir uno de estos dos artefactos:
- **Registro de incidencias del piloto de Notion**
- **Ajuste V1.1 de la plantilla tabular relacional**

---

## 10. Cierre operativo
### Logros
- queda definida una guía breve de montaje del piloto en Notion;
- queda identificado el CSV de entrada;
- quedan fijados pasos mínimos de verificación.

### Decisión tomada
El piloto en Notion debe comenzar con una carga controlada y revisión manual de propiedades antes de automatizar procesos mayores.

### Pendiente
Ejecutar la importación y registrar incidencias reales del piloto.

### Siguiente paso
Montar el piloto en Notion y producir un registro breve de incidencias.
