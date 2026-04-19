# Convención breve de cartapacios internos de 04_Segundo_Cerebro_Notion
## Proyecto: Inventario Vivo IA – AVAT

**Fecha:** 18 de abril de 2026  
**Versión:** 1.0  
**Estado:** vigente para Sprint 2  
**Función:** formalizar una estructura interna breve, clara y reutilizable para el cartapacio `04_Segundo_Cerebro_Notion`, respetando los cartapacios ya existentes y organizando la capa relacional, colaborativa y de implementación del segundo cerebro del proyecto.

---

## 1. Propósito
El cartapacio `04_Segundo_Cerebro_Notion` debe funcionar como la capa operativa y colaborativa del proyecto.

Aquí no viven las fichas maestras completas ni la gobernanza general del proyecto.  
Aquí viven:
- la arquitectura relacional de Notion;
- el modelo de datos;
- las vistas y flujos de trabajo;
- las plantillas o estructuras tabulares de entrada;
- y el onboarding de implementación para colaboradores.

La meta de esta convención es evitar que la capa relacional quede dispersa entre documentos técnicos, tablas sueltas y guías de implementación sin un mapa común.

---

## 2. Fundamento metodológico
El proyecto reconoce `04_Segundo_Cerebro_Notion` como una capa operativa y colaborativa con:
- bases de datos relacionales;
- vistas;
- flujos;
- plantillas CSV;
- y guía de montaje.  
fileciteturn0file0

Además, el mapa sistémico ubica el segundo cerebro como una capa específica del sistema, con:
- Notion como sistema relacional;
- bases de datos enlazadas;
- vistas por rol y flujo;
- colaboración y seguimiento.  
fileciteturn0file2

Por eso la estructura interna de `04_Segundo_Cerebro_Notion` debe reflejar esa lógica y no limitarse a almacenar archivos de importación.

---

## 3. Estructura recomendada de 04_Segundo_Cerebro_Notion
```text
04_Segundo_Cerebro_Notion/
├── 01_Modelo_de_Datos/
├── 02_Plantillas_y_Estructuras/
├── 03_Vistas_y_Flujos/
├── 04_Onboarding_Collaborators/
└── 05_Importacion_y_Sincronizacion/
```

---

## 4. Regla importante de compatibilidad
Esta convención **conserva** los cartapacios ya existentes que indicaste:
- `01_Modelo_de_Datos`
- `03_Vistas_y_Flujos`
- `04_Onboarding_Collaborators`

Y añade solo dos componentes que ayudan a cerrar mejor la capa relacional:
- `02_Plantillas_y_Estructuras`
- `05_Importacion_y_Sincronizacion`

### Razón
Sin `02_Plantillas_y_Estructuras`, las plantillas tabulares, estructuras mínimas o equivalencias CSV/Notion quedan flotando.  
Sin `05_Importacion_y_Sincronizacion`, los procesos de carga, prueba, ajuste o paso desde archivos al entorno relacional quedan mezclados con vistas o onboarding.

---

## 5. Función de cada subcartapacio

### 01_Modelo_de_Datos
Guarda la arquitectura relacional conceptual del sistema en Notion.

### Debe contener
- modelo relacional;
- descripción de bases de datos;
- relaciones entre bases;
- propiedades principales;
- lógica de estructura del sistema.

### Subestructura interna sugerida
```text
04_Segundo_Cerebro_Notion/01_Modelo_de_Datos/
├── 01_Bases_de_Datos_Relacionales/
└── 02_Modelo_Relacional/
```

### Ejemplos
```text
04_Segundo_Cerebro_Notion/01_Modelo_de_Datos/01_Bases_de_Datos_Relacionales/Bases_Datos_Relacionales_Notion_AVAT.md
04_Segundo_Cerebro_Notion/01_Modelo_de_Datos/02_Modelo_Relacional/Modelo_Relacional_Notion_AVAT.md
```

---

### 02_Plantillas_y_Estructuras
Guarda plantillas tabulares, estructuras mínimas y esquemas de campos para entrada o prueba de la base relacional.

### Debe contener
- plantilla tabular inicial;
- equivalencias entre ficha maestra y tabla relacional;
- estructuras mínimas de propiedades;
- borradores de tablas de prueba;
- plantillas CSV o formatos de carga intermedios.

### Ejemplos
```text
04_Segundo_Cerebro_Notion/02_Plantillas_y_Estructuras/Plantilla_Tabular_Inicial_Notion_Base_Relacional_AVAT.md
04_Segundo_Cerebro_Notion/02_Plantillas_y_Estructuras/Equivalencia_Ficha_a_Campos_Notion_AVAT.md
```

---

### 03_Vistas_y_Flujos
Guarda cómo se visualiza y se usa el segundo cerebro, no cómo se modela internamente.

### Debe contener
- vistas por rol;
- vistas por fase;
- flujos de uso;
- rutas de trabajo;
- secuencias de navegación interna;
- documentos que expliquen cómo se mueve una persona dentro del sistema.

### Ejemplos
```text
04_Segundo_Cerebro_Notion/03_Vistas_y_Flujos/Vistas_Por_Rol_Notion_AVAT.md
04_Segundo_Cerebro_Notion/03_Vistas_y_Flujos/Flujos_Trabajo_Notion_AVAT.md
```

---

### 04_Onboarding_Collaborators
Guarda la guía paso a paso para implementación y uso por parte de colaboradores o equipos.

### Debe contener
- instrucciones de montaje;
- onboarding por perfil;
- checklist de implementación;
- guías breves para nuevos colaboradores;
- pasos para cargar, revisar y usar el sistema.

### Ejemplos
```text
04_Segundo_Cerebro_Notion/04_Onboarding_Collaborators/Guia_Implementacion_Paso_a_Paso_Notion_AVAT.md
04_Segundo_Cerebro_Notion/04_Onboarding_Collaborators/Checklist_Montaje_Notion_AVAT.md
```

---

### 05_Importacion_y_Sincronizacion
Guarda materiales específicamente ligados al paso de información hacia Notion o entre capas del sistema.

### Debe contener
- lotes de importación a Notion;
- pruebas de carga;
- CSV de prueba o definitivos;
- registros de incidencias de importación;
- documentación de sincronización manual o semiautomatizada;
- ajustes de estructura detectados durante el piloto.

### Ejemplos
```text
04_Segundo_Cerebro_Notion/05_Importacion_y_Sincronizacion/Matriz_Lote_Piloto_Notion_Migracion_AVAT.md
04_Segundo_Cerebro_Notion/05_Importacion_y_Sincronizacion/Registro_Incidencias_Piloto_Notion_AVAT.md
04_Segundo_Cerebro_Notion/05_Importacion_y_Sincronizacion/Lote_Piloto_Notion_AVAT.csv
```

---

## 6. Regla de ubicación rápida
Para decidir dónde guardar un archivo nuevo dentro de `04_Segundo_Cerebro_Notion`, usar esta pregunta:

### Si el archivo responde a...
- **cómo se relacionan las bases y propiedades** → `01_Modelo_de_Datos`
- **qué estructura mínima o plantilla se usará** → `02_Plantillas_y_Estructuras`
- **cómo se ve o se usa el sistema** → `03_Vistas_y_Flujos`
- **cómo se monta o aprende a usar** → `04_Onboarding_Collaborators`
- **cómo entra o se sincroniza información en Notion** → `05_Importacion_y_Sincronizacion`

---

## 7. Regla para evitar duplicación
No duplicar dentro de `04_Segundo_Cerebro_Notion` documentos cuyo hogar principal sea:
- el inventario documental (`02_Inventario`),
- o la gobernanza global (`00_Gobernanza`).

### En cambio
- el archivo vive en su cartapacio principal;
- en Notion se guarda la pieza que corresponde a la capa relacional o de implementación;
- y se referencia el documento fuente cuando haga falta.

### Ejemplos
- la **Taxonomía Base del Inventario** vive en `02_Inventario`, aunque pueda alimentar propiedades o vistas en Notion;
- la **Convención operativa de gobernanza** vive en `00_Gobernanza`, aunque oriente cómo se actualiza la capa relacional;
- la **Plantilla Tabular Inicial para Notion** sí vive en `04_Segundo_Cerebro_Notion` porque su función principal es relacional.

---

## 8. Implementación inmediata sugerida
En esta etapa conviene crear o consolidar, como mínimo, estos archivos dentro de `04_Segundo_Cerebro_Notion`:

```text
04_Segundo_Cerebro_Notion/01_Modelo_de_Datos/01_Bases_de_Datos_Relacionales/Bases_Datos_Relacionales_Notion_AVAT.md
04_Segundo_Cerebro_Notion/01_Modelo_de_Datos/02_Modelo_Relacional/Modelo_Relacional_Notion_AVAT.md
04_Segundo_Cerebro_Notion/02_Plantillas_y_Estructuras/Plantilla_Tabular_Inicial_Notion_Base_Relacional_AVAT.md
04_Segundo_Cerebro_Notion/03_Vistas_y_Flujos/Vistas_Por_Rol_Notion_AVAT.md
04_Segundo_Cerebro_Notion/04_Onboarding_Collaborators/Guia_Implementacion_Paso_a_Paso_Notion_AVAT.md
04_Segundo_Cerebro_Notion/05_Importacion_y_Sincronizacion/Matriz_Lote_Piloto_Notion_Migracion_AVAT.md
```

---

## 9. Decisión práctica para el caso actual
### La Plantilla Tabular Inicial para Notion / Base Relacional
Debe guardarse en:

```text
04_Segundo_Cerebro_Notion/02_Plantillas_y_Estructuras/Plantilla_Tabular_Inicial_Notion_Base_Relacional_AVAT.md
```

### La Matriz de Lote Piloto para Notion / Migración
Debe guardarse en:

```text
04_Segundo_Cerebro_Notion/05_Importacion_y_Sincronizacion/Matriz_Lote_Piloto_Notion_Migracion_AVAT.md
```

### Regla de lectura
Lo que define estructura relacional estable va en `02_Plantillas_y_Estructuras`.  
Lo que ejecuta o prueba la entrada de información al sistema va en `05_Importacion_y_Sincronizacion`.

---

## 10. Cierre operativo
### Logros
- queda formalizada una convención breve de cartapacios internos para `04_Segundo_Cerebro_Notion`;
- se preservan los cartapacios ya existentes;
- se añaden dos cartapacios funcionales para cerrar la capa relacional;
- queda aclarado dónde viven modelo, estructura, vistas, onboarding e importación.

### Decisión tomada
`04_Segundo_Cerebro_Notion` operará con cinco subcartapacios mínimos, respetando la estructura ya iniciada y añadiendo `02_Plantillas_y_Estructuras` y `05_Importacion_y_Sincronizacion`.

### Pendiente
Preparar un índice breve de `04_Segundo_Cerebro_Notion` y, más adelante, traducir esta estructura a una implementación práctica en Notion.

### Siguiente paso
Preparar el **README / Índice breve de 04_Segundo_Cerebro_Notion** o, si prefieres avanzar directo, una **Tabla Inicial del Lote Piloto para Notion**.

