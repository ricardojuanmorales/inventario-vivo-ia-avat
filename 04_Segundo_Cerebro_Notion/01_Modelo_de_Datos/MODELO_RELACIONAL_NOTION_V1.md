# Modelo Relacional del Segundo Cerebro en Notion — V1

## Propósito
Diseñar un segundo cerebro colaborativo para el proyecto del inventario vivo del AVAT usando bases de datos relacionales en Notion.

## Principio rector
El segundo cerebro no sustituye la documentación maestra en GitHub/VS Code.  
Funciona como capa de:
- organización operativa,
- colaboración humana,
- seguimiento de trabajo,
- visualización de relaciones,
- y acceso práctico al inventario vivo.

## Unidad central del sistema
La unidad central no es la “herramienta aislada”, sino la relación entre:
- herramienta o plataforma,
- categoría,
- ficha,
- colección,
- evidencia,
- público,
- uso pedagógico,
- riesgo,
- decisión,
- y estado de documentación.

## Bases de datos núcleo
### 1. Herramientas
Registro principal de herramientas o plataformas del inventario.

### 2. Categorías
Taxonomía principal y subcategorías del inventario.

### 3. Fichas
Documentación estructurada de cada herramienta o plataforma.

### 4. Colecciones
Conjuntos curados de herramientas para un propósito, disciplina, curso o necesidad.

### 5. Casos de uso
Aplicaciones pedagógicas, investigativas, administrativas o documentales.

### 6. Públicos
Perfiles de usuario: estudiantes, graduados, profesores, investigadores, administradores.

### 7. Marcos y competencias
Relación con PROEMA, OVAT/OVAt, DUA, QM, Bloom, SAMR, DigComp y marco holístico.

### 8. Riesgos y salvaguardas
Registro de riesgos éticos, de privacidad, acceso, dependencia, sostenibilidad y gobernanza.

### 9. Bitácora
Seguimiento cronológico de decisiones, cambios, hallazgos y pendientes.

### 10. Proyectos / Sprints
Trabajo operativo por fase, iteración o frente del proyecto.

### 11. Fuentes y evidencias
Fuentes oficiales, secundarias, notas de validación, pilotaje y triangulación.

### 12. Asistentes y protocolos
Modelado del asistente del inventario, sus módulos, protocolos y modos de acompañamiento.

## Relaciones clave
- una **herramienta** pertenece a una o más **categorías**;
- una **herramienta** puede tener una o más **fichas**;
- una **ficha** se relaciona con uno o más **casos de uso**;
- un **caso de uso** puede servir a uno o más **públicos**;
- una **herramienta** puede estar en varias **colecciones**;
- una **herramienta** puede tener varios **riesgos** y **salvaguardas**;
- una **ficha** debe enlazar con **fuentes y evidencias**;
- toda actualización relevante debe reflejarse en la **bitácora**;
- un **proyecto o sprint** puede afectar muchas herramientas, colecciones o fichas;
- el **asistente** puede enlazarse a públicos, protocolos, competencias y colecciones.

## Regla de diseño
Si una pieza de información puede reutilizarse en varios lugares, debe vivir en una base de datos propia y enlazarse, no duplicarse.

## Regla de sincronización
Notion es la capa operativa y colaborativa.  
GitHub/VS Code sigue siendo la capa maestra de control de versiones y archivo estructurado.
