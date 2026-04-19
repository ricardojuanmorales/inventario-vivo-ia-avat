# README / Índice breve de 02_Inventario
## Proyecto: Inventario Vivo IA – AVAT

**Fecha:** 18 de abril de 2026  
**Versión:** 1.0  
**Estado:** vigente para Sprint 2  
**Función:** ofrecer una guía rápida de navegación del cartapacio `02_Inventario` y enlazar su estructura interna con la gobernanza documental del proyecto.

---

## 1. Propósito
El cartapacio `02_Inventario` funciona como núcleo documental del inventario vivo.

Aquí viven las piezas directamente relacionadas con:
- cómo se documentan las herramientas;
- cuáles fichas existen;
- en qué estado se encuentran;
- cómo se preparan para migración;
- con qué evidencia se sostienen;
- y cómo se organiza conceptualmente el inventario.

Este índice busca facilitar orientación rápida y evitar dispersión.

---

## 2. Estructura interna vigente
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

## 3. Función de cada subcartapacio
### 01_Plantillas
Guarda las plantillas base del inventario.

### 02_Fichas_Maestras
Guarda las fichas completas de herramientas o plataformas.

### 03_Validacion_y_Estados
Guarda criterios de validación, matrices de estado y control metodológico del inventario.

### 04_Lotes_de_Migracion
Guarda selecciones, matrices y secuencias de paso a siguientes fases o entornos.

### 05_Fuentes_y_Validacion
Guarda criterios de evidencia, triangulación y materiales de respaldo documental.

### 06_Taxonomia_y_Categorias
Guarda la arquitectura conceptual del inventario: taxonomía base, categorías, subcategorías y reglas de evolución taxonómica.

---

## 4. Regla rápida de ubicación
Si un archivo responde a...

- **cómo documentar** → `01_Plantillas`
- **qué herramienta está fichada** → `02_Fichas_Maestras`
- **en qué estado está una ficha o lote** → `03_Validacion_y_Estados`
- **qué va a pasar a la siguiente fase** → `04_Lotes_de_Migracion`
- **con qué evidencia o criterios se sostiene** → `05_Fuentes_y_Validacion`
- **cómo se organiza conceptualmente el inventario** → `06_Taxonomia_y_Categorias`

---

## 5. Relación con gobernanza
La estructura interna de `02_Inventario` no se gobierna desde esta carpeta misma, sino desde las convenciones del proyecto.

### Documento de referencia principal
La convención breve que regula la estructura interna de este cartapacio vive en:

```text
00_Gobernanza/06_Protocolos_y_Convenciones/Convencion_Cartapacios_02_Inventario_AVAT.md
```

### Regla práctica
- `02_Inventario` guarda contenido del inventario.
- `00_Gobernanza` guarda reglas, protocolos y convenciones sobre cómo se organiza y mantiene ese contenido.

---

## 6. Archivos estructurales ya asociados a esta etapa
### Plantilla
```text
02_Inventario/01_Plantillas/Plantilla_generica_V1_1_AVAT.md
```

### Validación y estados
```text
02_Inventario/03_Validacion_y_Estados/Criterio_Minimo_Validacion_Fichas_Piloto_AVAT.md
02_Inventario/03_Validacion_y_Estados/Matriz_Estado_Cinco_Fichas_Piloto_AVAT.md
```

### Taxonomía
```text
02_Inventario/06_Taxonomia_y_Categorias/Taxonomia_Base_Inventario_V1.md
02_Inventario/06_Taxonomia_y_Categorias/Matriz_Taxonomica_Resumida_Bloque_Piloto_AVAT.md
```

---

## 7. Regla para evitar duplicación
No duplicar aquí documentos de gobernanza o protocolos completos.

Si un documento establece una convención, criterio o regla general de organización, su lugar principal suele estar en `00_Gobernanza`, aunque aquí se lo referencie.

---

## 8. Cierre operativo
### Logros
- queda definido un índice breve para `02_Inventario`;
- queda visible su estructura interna vigente;
- queda enlazada su relación con la gobernanza del proyecto.

### Decisión tomada
`02_Inventario` se utilizará como núcleo documental del inventario vivo, con referencia explícita a la convención de cartapacios ubicada en gobernanza.

### Pendiente
Seguir poblando de manera ordenada los subcartapacios con los documentos ya creados en esta etapa.

### Siguiente paso
Preparar la **Matriz de Lote Piloto para Notion/Migración** o, si prefieres, comenzar la normalización final de las fichas prioritarias.

