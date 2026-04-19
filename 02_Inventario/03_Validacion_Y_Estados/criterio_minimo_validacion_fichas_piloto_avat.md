# Criterio mínimo de validación de fichas piloto
## Inventario Vivo IA – AVAT

**Fecha:** 18 de abril de 2026  
**Versión:** 1.0  
**Estado:** vigente para Sprint 2  
**Función:** establecer un criterio mínimo y práctico para clasificar, revisar y validar fichas piloto del inventario vivo antes de su paso a Notion, migración piloto o uso más amplio.

---

## 1. Propósito del documento
Este criterio busca reducir ambigüedad en el estado de las fichas piloto.

Su función es:
- fijar umbrales mínimos de calidad documental;
- normalizar el uso de estados;
- distinguir entre ficha usable, ficha en revisión y ficha validada;
- y evitar migrar al siguiente entorno materiales todavía demasiado inestables.

No pretende cerrar la evolución de las fichas.  
Su objetivo es ofrecer una base de control suficiente para una fase de consolidación.

---

## 2. Principio rector
Una ficha no se valida solo por estar extensa.  
Se valida por ser **trazable, suficientemente sustentada, metodológicamente clara y operativamente usable**.

---

## 3. Estados oficiales de ficha
Se adoptan tres estados oficiales, alineados con la Plantilla V1.1:

### 1. Borrador
La ficha existe, pero aún no cumple el umbral mínimo de integridad documental o claridad metodológica.

### 2. En revisión
La ficha ya es funcional y usable para trabajo interno, pero todavía requiere verificación, triangulación o normalización antes de validarse.

### 3. Validada
La ficha cumple el umbral mínimo completo, tiene trazabilidad suficiente y puede usarse como referencia interna sólida para el inventario, sin dejar de seguir siendo actualizable.

---

## 4. Regla complementaria
Además del estado oficial, cada ficha puede llevar una nota de condición:

- **sin reservas**;
- **con reservas**.

### Uso de esta nota
La nota “con reservas” se usa cuando la ficha está suficientemente trabajada, pero persisten vacíos relevantes de evidencia, accesibilidad, pilotaje local, gobernanza o actualización crítica.

Esto evita forzar un falso blanco o negro entre “validada” y “no útil”.

---

## 5. Umbral mínimo para considerar una ficha funcional
Una ficha se considera **funcional** cuando contiene, al menos, los campos mínimos obligatorios definidos por la Plantilla V1.1:

- nombre;
- proveedor;
- descripción ejecutiva;
- rol dominante dentro del AVAT;
- categoría principal;
- vocación dominante de la plataforma;
- capacidades principales;
- planes y privilegios;
- tareas;
- destrezas;
- memoria;
- agentes y automatización;
- integraciones e interoperabilidad;
- colaboración y gobernanza;
- valor pedagógico;
- fortalezas y debilidades;
- riesgos y ética;
- fuentes;
- historial básico.

### Condición adicional
Además de esos campos, debe existir un mínimo de:
- coherencia interna;
- legibilidad;
- utilidad comparativa;
- y trazabilidad básica.

---

## 6. Criterio para estado “borrador”
Una ficha queda en **borrador** si ocurre una o más de estas condiciones:

- faltan varios campos mínimos obligatorios;
- el historial es inexistente o demasiado débil;
- las fuentes son insuficientes o muy vagas;
- no distingue con claridad entre dato, inferencia y recomendación;
- tiene información extensa pero todavía desordenada o poco usable;
- no permite todavía comparación razonable con otras fichas.

### Decisión operativa
Las fichas en borrador:
- no deben pasar a migración piloto;
- no deben tratarse como base sólida de decisión;
- sí pueden usarse como semilla de trabajo interno.

---

## 7. Criterio para estado “en revisión”
Una ficha queda en **en revisión** cuando:

- cumple sustancialmente con los campos mínimos;
- tiene estructura utilizable y coherente;
- posee fuentes suficientes para sostener una lectura preliminar seria;
- incluye historial básico;
- ya permite comparación con otras herramientas;
- pero aún mantiene vacíos que requieren ajuste antes de validarse.

### Vacíos típicos de una ficha en revisión
- URLs finales por verificar;
- ausencia de pilotaje local;
- accesibilidad todavía no triangulada;
- límites o planes aún pendientes de afinar;
- distinción dato / inferencia / recomendación todavía no normalizada visualmente;
- pendientes abiertos en historial y trazabilidad.

### Decisión operativa
Las fichas en revisión:
- sí pueden usarse para análisis comparativo interno;
- sí pueden servir de base para preparar migración;
- pero no deben marcarse todavía como referencia plenamente consolidada.

---

## 8. Criterio para estado “validada”
Una ficha se marca como **validada** cuando cumple todas estas condiciones mínimas:

### Integridad documental
- contiene todos los campos mínimos obligatorios o sus equivalentes claramente cubiertos;
- mantiene estructura clara y consistente con la plantilla;
- presenta redacción suficientemente estable para uso interno.

### Trazabilidad
- tiene historial básico claro;
- registra fecha de actualización;
- registra responsables;
- incluye pendientes identificados;
- y permite entender qué se sabe y qué falta.

### Evidencia
- cuenta con fuentes oficiales o evidencia explícita suficientes para sostener sus afirmaciones centrales;
- cuando hay inferencias o recomendaciones, estas aparecen separables del dato comprobado.

### Utilidad operativa
- la ficha permite comparación real con otras del inventario;
- puede alimentar una base relacional o una hoja tabular sin rehacerse casi desde cero;
- puede sostener discusión interna, curaduría y priorización.

### Revisión ética y pedagógica mínima
- la sección de riesgos y ética está trabajada;
- la sección pedagógica es usable;
- se identifican límites, reservas y necesidad de supervisión humana cuando aplica.

---

## 9. Criterio para “validada con reservas”
Una ficha puede quedar como **validada con reservas** cuando:
- cumple el umbral de validación mínima;
- pero todavía persisten incertidumbres relevantes que no invalidan la ficha completa;
- esas incertidumbres están explícitamente registradas.

### Casos típicos
- falta pilotaje local;
- faltan pruebas de accesibilidad o inclusión;
- persisten detalles finos de planes, precios o límites cambiantes;
- la herramienta evoluciona demasiado rápido y exige revisión cercana.

### Regla práctica
“Validada con reservas” no reemplaza el estado oficial.  
Funciona como etiqueta complementaria a “validada”.

---

## 10. Regla de marcado dato / inferencia / recomendación
Para reducir ambigüedad, toda ficha debe usar, al menos de forma simple, una de estas convenciones:

### Opción mínima recomendada
Añadir una nota breve al final de la sección de evidencias o al inicio de la ficha con esta lógica:
- **Dato comprobado:** información sustentada por fuente o evidencia explícita.
- **Inferencia:** lectura analítica derivada de varios datos.
- **Recomendación metodológica:** propuesta de uso, cautela o decisión sugerida.

### Opción mejorada
Cuando una sección sea especialmente sensible, marcar internamente frases o bloques con etiquetas como:
- `[Dato comprobado]`
- `[Inferencia]`
- `[Recomendación metodológica]`

### Regla operativa
No es necesario etiquetar cada línea.  
Sí es necesario que el lector pueda distinguir sin confusión qué parte está sustentada, qué parte es lectura analítica y qué parte es orientación metodológica.

---

## 11. Regla de paso a Notion o migración piloto
Una ficha solo debe entrar al lote piloto cuando esté, al menos, en estado:

## **en revisión**

y además cumpla estas condiciones:
- estructura suficientemente estable;
- campos mínimos cubiertos;
- historial básico presente;
- fuentes identificadas;
- y vacíos principales explícitos.

### Recomendación adicional
Para el primer lote, es mejor priorizar fichas que ya estén prácticamente en el umbral de “validada”.

---

## 12. Lectura del bloque piloto actual
### Diagnóstico metodológico preliminar
Las cinco fichas piloto actuales no parecen fichas débiles ni incompletas.  
Más bien se comportan como:

## **fichas en revisión avanzada, cercanas a validación mínima**

### Razón
Ya muestran:
- amplitud documental;
- historial básico;
- estructura consistente;
- fuentes y observaciones;
- trazabilidad inicial;
- y uso metodológico explícito.

### Lo que todavía les falta para pasar con más claridad a validación
- normalizar visualmente dato / inferencia / recomendación;
- cerrar algunos vacíos de URLs, accesibilidad o pilotaje local;
- unificar criterio de estado;
- y revisar si habrá una breve rúbrica final de validación por lote.

---

## 13. Rúbrica mínima de revisión rápida
Para revisar una ficha sin sobrecarga, se propone este chequeo rápido de cinco preguntas:

1. ¿Cubre los campos mínimos esenciales?
2. ¿Tiene fuentes y trazabilidad básicas?
3. ¿Permite comparación real con otras fichas?
4. ¿Expone riesgos, límites y supervisión humana?
5. ¿Deja claros sus pendientes o reservas?

### Regla de decisión
- si responde “no” a varias preguntas clave → **borrador**;
- si responde “sí” a casi todas pero aún tiene vacíos relevantes → **en revisión**;
- si responde “sí” de forma suficientemente sólida y trazable → **validada**.

---

## 14. Decisión metodológica sugerida para esta etapa
Para no endurecer demasiado pronto el sistema, se recomienda:

- mantener una validación mínima, no maximalista;
- usar “en revisión” como estado normal del trabajo vivo;
- reservar “validada” para fichas ya suficientemente estables;
- y usar “con reservas” como etiqueta de prudencia cuando haga falta.

---

## 15. Cierre operativo
### Logros
- queda definido un criterio mínimo de validación de fichas piloto;
- quedan normalizados los estados oficiales;
- queda establecida una regla práctica para distinguir dato, inferencia y recomendación;
- queda fijada una condición mínima para pasar a Notion o a migración piloto.

### Decisión tomada
El proyecto usará los estados **borrador**, **en revisión** y **validada**, con posibilidad de nota complementaria **con reservas**.

### Pendiente
Aplicar este criterio a las cinco fichas piloto y registrar su estado de forma homogénea.

### Siguiente paso
Producir una **matriz de estado de las cinco fichas piloto** usando este criterio mínimo de validación.