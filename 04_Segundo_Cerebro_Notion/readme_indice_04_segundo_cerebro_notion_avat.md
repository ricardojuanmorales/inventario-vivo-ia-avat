# README / Índice breve de 04_Segundo_Cerebro_Notion
## Proyecto: Inventario Vivo IA – AVAT

**Fecha:** 18 de abril de 2026  
**Versión:** 1.0  
**Estado:** vigente para Sprint 2  
**Función:** ofrecer una guía rápida de navegación del cartapacio `04_Segundo_Cerebro_Notion` y enlazar su estructura interna con la gobernanza documental y la arquitectura relacional del proyecto.

---

## 1. Propósito
El cartapacio `04_Segundo_Cerebro_Notion` funciona como la capa operativa y colaborativa del proyecto en su dimensión relacional.

Aquí viven las piezas relacionadas con:
- el modelo de datos en Notion;
- las estructuras mínimas para bases relacionales;
- las vistas y flujos de trabajo;
- el onboarding de implementación para colaboradores;
- y los procesos de importación o sincronización de información.

Este índice busca facilitar orientación rápida y evitar que la capa relacional se disperse entre modelos, plantillas, vistas y pruebas de carga.

---

## 2. Estructura interna vigente
```text
04_Segundo_Cerebro_Notion/
├── 01_Modelo_de_Datos/
├── 02_Plantillas_y_Estructuras/
├── 03_Vistas_y_Flujos/
├── 04_Onboarding_Collaborators/
└── 05_Importacion_y_Sincronizacion/
```

---

## 3. Función de cada subcartapacio
### 01_Modelo_de_Datos
Guarda la arquitectura conceptual y relacional del sistema en Notion.

### 02_Plantillas_y_Estructuras
Guarda plantillas tabulares, estructuras mínimas, equivalencias de campos y esquemas de entrada para la base relacional.

### 03_Vistas_y_Flujos
Guarda cómo se visualiza, se recorre y se usa el sistema en Notion por roles, fases o tareas.

### 04_Onboarding_Collaborators
Guarda las instrucciones paso a paso para montaje, implementación y uso por parte de colaboradores.

### 05_Importacion_y_Sincronizacion
Guarda los lotes de importación, pruebas de carga, incidencias y ajustes de sincronización entre capas del sistema.

---

## 4. Regla rápida de ubicación
Si un archivo responde a...

- **cómo se relacionan las bases y propiedades** → `01_Modelo_de_Datos`
- **qué estructura mínima o plantilla se usará** → `02_Plantillas_y_Estructuras`
- **cómo se ve o se usa el sistema** → `03_Vistas_y_Flujos`
- **cómo se monta o aprende a usar** → `04_Onboarding_Collaborators`
- **cómo entra o se sincroniza información en Notion** → `05_Importacion_y_Sincronizacion`

---

## 5. Relación con gobernanza
La estructura interna de `04_Segundo_Cerebro_Notion` no se gobierna desde esta carpeta misma, sino desde las convenciones del proyecto.

### Documento de referencia principal
La convención breve que regula la estructura interna de este cartapacio vive en:

```text
00_Gobernanza/06_Protocolos_y_Convenciones/Convencion_Cartapacios_04_Segundo_Cerebro_Notion_AVAT.md
```

### Regla práctica
- `04_Segundo_Cerebro_Notion` guarda contenido relacional y de implementación en Notion.
- `00_Gobernanza` guarda reglas, protocolos y convenciones sobre cómo se organiza y mantiene ese contenido.

---

## 6. Relación con otras capas del proyecto
### Relación con 02_Inventario
`02_Inventario` guarda el núcleo documental del inventario vivo: plantillas, fichas, validación, taxonomía y lotes.

`04_Segundo_Cerebro_Notion` no reemplaza ese núcleo.  
Lo traduce a una capa más navegable, relacional y colaborativa.

### Relación con 00_Gobernanza
`00_Gobernanza` conserva las reglas, decisiones, bitácora, changelog y convenciones del sistema.

### Regla de lectura
- El inventario profundo vive en `02_Inventario`.
- La estructura relacional vive en `04_Segundo_Cerebro_Notion`.
- La organización del sistema vive en `00_Gobernanza`.

---

## 7. Archivos estructurales ya asociados a esta etapa
### Modelo de datos
```text
04_Segundo_Cerebro_Notion/01_Modelo_de_Datos/01_Bases_de_Datos_Relacionales/Bases_Datos_Relacionales_Notion_AVAT.md
04_Segundo_Cerebro_Notion/01_Modelo_de_Datos/02_Modelo_Relacional/Modelo_Relacional_Notion_AVAT.md
```

### Plantillas y estructuras
```text
04_Segundo_Cerebro_Notion/02_Plantillas_y_Estructuras/Plantilla_Tabular_Inicial_Notion_Base_Relacional_AVAT.md
```

### Vistas y flujos
```text
04_Segundo_Cerebro_Notion/03_Vistas_y_Flujos/Vistas_Por_Rol_Notion_AVAT.md
04_Segundo_Cerebro_Notion/03_Vistas_y_Flujos/Flujos_Trabajo_Notion_AVAT.md
```

### Onboarding
```text
04_Segundo_Cerebro_Notion/04_Onboarding_Collaborators/Guia_Implementacion_Paso_a_Paso_Notion_AVAT.md
```

### Importación y sincronización
```text
04_Segundo_Cerebro_Notion/05_Importacion_y_Sincronizacion/Matriz_Lote_Piloto_Notion_Migracion_AVAT.md
```

---

## 8. Regla para evitar duplicación
No duplicar aquí documentos cuyo hogar principal sea:
- la gobernanza global del proyecto;
- o el inventario documental profundo.

### En cambio
- se guarda aquí la pieza relacional, tabular o de implementación en Notion;
- se referencia el documento fuente cuando sea necesario;
- y se mantiene trazabilidad mínima en gobernanza cuando el cambio sea relevante.

### Ejemplos
- la **Taxonomía Base del Inventario** vive en `02_Inventario`, aunque alimente campos o filtros de Notion;
- la **Convención de cartapacios de 04_Segundo_Cerebro_Notion** vive en `00_Gobernanza`, aunque oriente esta carpeta;
- la **Plantilla Tabular Inicial** sí vive aquí, porque su función principal es estructurar la base relacional.

---

## 9. Cierre operativo
### Logros
- queda definido un índice breve para `04_Segundo_Cerebro_Notion`;
- queda visible su estructura interna vigente;
- queda enlazada su relación con la gobernanza y con el inventario documental del proyecto.

### Decisión tomada
`04_Segundo_Cerebro_Notion` se utilizará como capa relacional y colaborativa del proyecto, con referencia explícita a su convención interna ubicada en gobernanza.

### Pendiente
Seguir poblando de forma ordenada los subcartapacios con las piezas ya definidas para modelo relacional, plantillas, vistas y piloto de importación.

### Siguiente paso
Preparar la **Tabla Inicial del Lote Piloto para Notion** o, si prefieres cerrar primero la capa conceptual, revisar el contenido existente del modelo de datos y sus relaciones.

