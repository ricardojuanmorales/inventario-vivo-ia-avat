# Convención breve de cartapacios internos de 02_Inventario
## Proyecto: Inventario Vivo IA – AVAT

**Fecha:** 18 de abril de 2026  
**Versión:** 1.0  
**Estado:** vigente para Sprint 2  
**Función:** formalizar una estructura interna breve, clara y reutilizable para el cartapacio `02_Inventario`, de modo que el núcleo documental del inventario vivo mantenga orden, trazabilidad y preparación para validación, taxonomía y migración.

---

## 1. Propósito
El cartapacio `02_Inventario` debe funcionar como el núcleo documental del sistema.

Aquí no solo viven fichas.  
También deben vivir:
- plantillas;
- validación y estados;
- lotes de migración;
- fuentes y validación;
- y taxonomía/categorías.

La meta de esta convención es evitar que el inventario se convierta en una colección desordenada de archivos sueltos.

---

## 2. Fundamento metodológico
El proyecto reconoce `02_Inventario` como el núcleo documental, incluyendo:
- plantilla genérica V1.1;
- fichas maestras;
- taxonomía;
- lotes de migración;
- fuentes y validación.  
fileciteturn0file0

Además, el mapa sistémico ubica la arquitectura del inventario como un frente propio, con:
- taxonomía;
- plantilla;
- validación;
- lotes de migración;
- criterios de curaduría;
- y estados de madurez.  
fileciteturn0file2

Por eso la estructura interna de `02_Inventario` debe reflejar esa lógica, y no limitarse a guardar fichas completas.

---

## 3. Estructura recomendada de 02_Inventario
```text
02_Inventario/
├── 01_Plantillas/
├── 02_Fichas_Maestras/
├── 03_Validacion_y_Estados/
├── 04_Lotes_de_Migracion/
├── 05_Fuentes_y_Validacion/
└── 06_Taxonomia_y_Categorias/
```

---

## 4. Función de cada subcartapacio

### 01_Plantillas
Guarda la plantilla maestra del inventario y variantes operativas derivadas.

### Debe contener
- plantilla genérica V1.1;
- versiones futuras de plantilla;
- plantillas tabulares o equivalencias para Excel/Notion, cuando existan.

### Ejemplos
```text
02_Inventario/01_Plantillas/Plantilla_generica_V1_1_AVAT.md
02_Inventario/01_Plantillas/Plantilla_tabular_V1_AVAT.csv
```

---

### 02_Fichas_Maestras
Guarda las fichas completas de herramientas o plataformas del inventario.

### Debe contener
- fichas piloto;
- fichas nuevas ya documentadas;
- revisiones mayores de fichas cuando se mantenga una sola versión viva por herramienta.

### Ejemplos
```text
02_Inventario/02_Fichas_Maestras/Ficha_Maestra_ChatGPT_V1_Completada.md
02_Inventario/02_Fichas_Maestras/Ficha_Maestra_Claude_V1_Completada.md
```

---

### 03_Validacion_y_Estados
Guarda documentos de control metodológico sobre el estado del inventario y de sus fichas.

### Debe contener
- criterios mínimos de validación;
- matrices de estado;
- rúbricas breves;
- revisiones por lote;
- documentos que indiquen si una ficha está en borrador, en revisión o validada.

### Ejemplos
```text
02_Inventario/03_Validacion_y_Estados/Criterio_Minimo_Validacion_Fichas_Piloto_AVAT.md
02_Inventario/03_Validacion_y_Estados/Matriz_Estado_Cinco_Fichas_Piloto_AVAT.md
```

---

### 04_Lotes_de_Migracion
Guarda los paquetes o selecciones de fichas que serán movidas a una siguiente fase operativa.

### Debe contener
- matrices de lote piloto;
- listas de priorización;
- secuencias de migración;
- control de qué entra y qué no entra a Notion, tablas o AVAT.

### Ejemplos
```text
02_Inventario/04_Lotes_de_Migracion/Matriz_Lote_Piloto_Notion_AVAT.md
02_Inventario/04_Lotes_de_Migracion/Lote_01_Fichas_Prioritarias_AVAT.md
```

---

### 05_Fuentes_y_Validacion
Guarda soportes de evidencia, criterios de fuente, registros de triangulación y materiales de respaldo metodológico ligados al inventario.

### Debe contener
- criterios de evidencia;
- listas de fuentes oficiales;
- registros de triangulación;
- observaciones de validación documental;
- compilaciones breves de enlaces o evidencias cuando no convenga incrustarlos dentro de cada ficha.

### Ejemplos
```text
02_Inventario/05_Fuentes_y_Validacion/Criterios_Fuentes_Oficiales_AVAT.md
02_Inventario/05_Fuentes_y_Validacion/Registro_Triangulacion_Bloque_Piloto_AVAT.md
```

---

### 06_Taxonomia_y_Categorias
Guarda la arquitectura conceptual del inventario.

### Debe contener
- taxonomía base;
- categorías principales;
- subcategorías;
- etiquetas funcionales y pedagógicas;
- categorías emergentes;
- relaciones entre grupos de herramientas;
- criterios para abrir, fusionar o depurar categorías.

### Importancia
Este cartapacio es clave porque evita que el inventario crezca como archipiélago sin mapa.  
Aquí se define cómo se organiza y cómo evoluciona la lógica del sistema.

### Ejemplos
```text
02_Inventario/06_Taxonomia_y_Categorias/Taxonomia_Base_Inventario_V1.md
02_Inventario/06_Taxonomia_y_Categorias/Categorias_Emergentes_AVAT.md
02_Inventario/06_Taxonomia_y_Categorias/Criterios_Apertura_Fusion_Depuracion_Categorias_AVAT.md
```

---

## 5. Regla de ubicación rápida
Para decidir dónde guardar un archivo nuevo dentro de `02_Inventario`, usar esta pregunta:

### Si el archivo responde a...
- **cómo documentar** → `01_Plantillas`
- **qué herramienta está fichada** → `02_Fichas_Maestras`
- **en qué estado está una ficha o lote** → `03_Validacion_y_Estados`
- **qué va a pasar a la siguiente fase** → `04_Lotes_de_Migracion`
- **con qué evidencia o criterios se sostiene** → `05_Fuentes_y_Validacion`
- **cómo se organiza conceptualmente el inventario** → `06_Taxonomia_y_Categorias`

---

## 6. Regla para evitar duplicación
No duplicar archivos completos entre subcartapacios.

### En cambio
- el archivo vive en su cartapacio principal;
- si hace falta, se referencia desde otro documento;
- y la gobernanza deja rastro del cambio en bitácora o changelog cuando sea relevante.

### Ejemplo
La matriz de estado de fichas piloto no debe ir también en `00_Gobernanza` y en `02_Inventario`.  
Su casa principal está en `03_Validacion_y_Estados`, aunque tenga huella mínima en la gobernanza del proyecto.

---

## 7. Implementación inmediata sugerida
En esta etapa conviene crear o formalizar como mínimo estos archivos dentro de `02_Inventario`:

```text
02_Inventario/01_Plantillas/Plantilla_generica_V1_1_AVAT.md
02_Inventario/03_Validacion_y_Estados/Criterio_Minimo_Validacion_Fichas_Piloto_AVAT.md
02_Inventario/03_Validacion_y_Estados/Matriz_Estado_Cinco_Fichas_Piloto_AVAT.md
02_Inventario/06_Taxonomia_y_Categorias/Taxonomia_Base_Inventario_V1.md
```

Y luego, cuando corresponda:

```text
02_Inventario/04_Lotes_de_Migracion/Matriz_Lote_Piloto_Notion_AVAT.md
```

---

## 8. Decisión práctica para el caso actual
### La matriz de estado de las cinco fichas piloto
Debe guardarse en:

```text
02_Inventario/03_Validacion_y_Estados/Matriz_Estado_Cinco_Fichas_Piloto_AVAT.md
```

### La taxonomía base del inventario
Debe vivir en:

```text
02_Inventario/06_Taxonomia_y_Categorias/
```

### Regla de lectura
La taxonomía no es un anexo decorativo.  
Es una pieza estructural del inventario vivo y debe tener cartapacio propio.

---

## 9. Cierre operativo
### Logros
- queda formalizada una convención breve de cartapacios internos para `02_Inventario`;
- queda incorporado explícitamente `06_Taxonomia_y_Categorias`;
- queda aclarado dónde vive validación, migración, evidencia y taxonomía;
- queda fijada la ubicación de la matriz de estado de fichas piloto.

### Decisión tomada
`02_Inventario` operará con seis subcartapacios mínimos, incluyendo `06_Taxonomia_y_Categorias` como componente estructural del inventario vivo.

### Pendiente
Formalizar la primera versión de la taxonomía base del inventario.

### Siguiente paso
Preparar el documento **Taxonomía Base del Inventario V1** como siguiente pieza estructural de `02_Inventario`.

