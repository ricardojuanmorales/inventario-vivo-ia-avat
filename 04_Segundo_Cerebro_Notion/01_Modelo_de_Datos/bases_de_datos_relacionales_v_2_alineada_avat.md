# Bases de Datos Relacionales de Notion — V2 alineada
## Proyecto: Inventario Vivo IA – AVAT

**Fecha:** 18 de abril de 2026  
**Versión:** 2.0 alineada  
**Estado:** vigente para transición entre Sprint 2 y Sprint 3  
**Función:** redefinir la arquitectura de bases de datos relacionales de Notion de acuerdo con la metodología actual del proyecto, priorizando una implementación mínima robusta, trazable y escalable.

---

## 1. Propósito
Esta versión alinea el diseño relacional de Notion con el estado actual del proyecto.

Su objetivo es:
- respetar el enfoque de inventario vivo;
- diferenciar claramente entre núcleo mínimo y expansión futura;
- traducir la taxonomía, la validación y la curaduría del inventario a una capa relacional usable;
- y evitar abrir demasiadas bases desde el inicio.

Esta V2 no sustituye el valor histórico de la V1.  
La reorganiza según la metodología vigente.

---

## 2. Principio rector
Notion no es la memoria maestra del proyecto.  
Es la capa relacional, colaborativa y navegable del sistema.

### Regla de diseño
El segundo cerebro debe comenzar con pocas bases, bien relacionadas, y crecer solo cuando el piloto demuestre necesidad real.

### Fórmula operativa
**mínimo robusto primero, expansión después**

---

## 3. Unidad central del piloto actual
En esta etapa, la unidad central operativa del sistema relacional es:

## **la herramienta del inventario leída a través de una ficha resumida, taxonomizada, validada y enlazada a su documentación maestra**

Eso significa que el piloto debe centrarse en:
- herramienta;
- clasificación taxonómica;
- estado de validación;
- trazabilidad mínima;
- y enlace a ficha maestra.

---

## 4. Bases de datos núcleo del piloto
### 4.1. Herramientas
Es la base central del piloto relacional.

### Función
Servir como tabla principal del inventario navegable.

### Propiedades mínimas sugeridas
- Nombre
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
- Ficha maestra (relación o URL)

### Observación
Esta base debe comenzar con el lote piloto inicial:
- ChatGPT
- Claude
- Gemini
- Perplexity

---

### 4.2. Categorías / Taxonomía
Base para sostener la arquitectura conceptual del inventario dentro de Notion.

### Función
Evitar que la clasificación quede incrustada solo como texto suelto en la base de herramientas.

### Propiedades mínimas sugeridas
- Nombre de categoría
- Tipo (principal / subcategoría / emergente / vocación)
- Descripción breve
- Herramientas relacionadas
- Estado
- Observaciones taxonómicas
- Responsable

### Observación
Puede comenzar en versión muy simple, incluso como base auxiliar pequeña.

---

### 4.3. Fichas
Base para enlazar el inventario relacional con la documentación estructurada profunda.

### Función
No duplicar la ficha completa en Notion, sino mantener una puerta de acceso ordenada a la documentación maestra.

### Propiedades mínimas sugeridas
- Título de ficha
- Herramienta asociada
- Tipo de ficha
- Versión
- Estado
- Documento fuente en repositorio
- Fecha de creación
- Última actualización
- Responsable
- Pendiente crítico

### Observación
Esta base puede arrancar con una sola entrada por cada ficha maestra piloto.

---

### 4.4. Fuentes y evidencias
Base de apoyo para trazabilidad documental mínima.

### Función
Sostener evidencia, triangulación y validación sin sobrecargar la tabla principal.

### Propiedades mínimas sugeridas
- Título
- Tipo de fuente
- URL o referencia
- Herramientas asociadas
- Fichas asociadas
- Nivel de evidencia
- Fecha de revisión
- Observaciones

### Observación
Si el piloto necesita simplificación extrema, esta base puede empezar después de la carga inicial de herramientas.

---

## 5. Bases de datos de segunda fase
Estas bases no son prioritarias para el primer piloto, pero sí forman parte de la expansión razonable del sistema.

### 5.1. Colecciones
Para agrupar herramientas por propósito, curso, disciplina o necesidad.

### 5.2. Casos de uso
Para modelar aplicaciones pedagógicas, investigativas, administrativas o documentales.

### 5.3. Públicos
Para sostener vistas más refinadas por perfil de usuario.

### 5.4. Riesgos y salvaguardas
Para ampliar la lectura ética y de gobernanza.

### 5.5. Proyectos / Sprints
Para seguimiento operativo más fino dentro de Notion.

### 5.6. Asistentes y protocolos
Para relacionar AIVA-AVAT, modos, protocolos y acompañamientos con el sistema relacional.

### 5.7. Marcos y competencias
Para una futura capa de lectura pedagógica y competencial más rica.

---

## 6. Secuencia recomendada de implementación
### Etapa 1. Núcleo mínimo
Crear solo:
1. Herramientas
2. Categorías / Taxonomía
3. Fichas
4. Fuentes y evidencias

### Etapa 2. Consolidación del piloto
Revisar:
- ambigüedades de campos;
- calidad de relaciones;
- necesidad real de nuevas bases;
- carga cognitiva del sistema.

### Etapa 3. Expansión controlada
Añadir gradualmente:
- Colecciones
- Casos de uso
- Riesgos y salvaguardas
- Públicos

### Etapa 4. Ecosistema avanzado
Añadir, si el proyecto madura lo suficiente:
- Proyectos / Sprints
- Asistentes y protocolos
- Marcos y competencias

---

## 7. Relaciones mínimas recomendadas en el piloto
- una **herramienta** se relaciona con una o más **categorías**;
- una **herramienta** se relaciona con una o más **fichas**;
- una **ficha** puede enlazar a varias **fuentes y evidencias**;
- una **categoría** puede agrupar varias **herramientas**.

### Regla de prudencia
No abrir más relaciones de las necesarias en la primera implementación.

---

## 8. Relación con la metodología actual
Esta V2 queda alineada con:
- el inventario como sistema vivo;
- la taxonomía base del inventario;
- el criterio mínimo de validación de fichas;
- la matriz de estado del bloque piloto;
- el lote piloto inicial para Notion;
- la plantilla tabular inicial;
- y la separación entre inventario documental, gobernanza y segundo cerebro.

---

## 9. Riesgos que esta V2 busca evitar
- abrir demasiadas bases demasiado pronto;
- mezclar documentación profunda con vista relacional resumida;
- perder trazabilidad entre ficha maestra y tabla;
- cargar el sistema con relaciones inmaduras;
- duplicar en Notion lo que ya vive mejor en el repositorio.

---

## 10. Ubicación recomendada en el repositorio
Este documento debe guardarse en:

```text
04_Segundo_Cerebro_Notion/01_Modelo_de_Datos/01_Bases_de_Datos_Relacionales/BASES_DE_DATOS_RELACIONALES_V2_ALINEADA_AVAT.md
```

---

## 11. Cierre operativo
### Logros
- queda redefinida la arquitectura de bases de datos relacionales de Notion en una versión alineada con la metodología actual;
- queda diferenciada la base núcleo del piloto frente a la expansión futura;
- queda reducida la complejidad inicial del segundo cerebro.

### Decisión tomada
La implementación relacional en Notion debe comenzar con un núcleo mínimo de bases y expandirse solo después de validar el piloto.

### Pendiente
Revisar el modelo relacional global para alinear relaciones, capas y secuencia de crecimiento.

### Siguiente paso
Usar esta V2 junto con un modelo relacional igualmente actualizado y alineado.