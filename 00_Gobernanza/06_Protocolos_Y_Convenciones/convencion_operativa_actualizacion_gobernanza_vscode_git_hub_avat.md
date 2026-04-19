# Convención operativa de actualización de gobernanza para VS Code y GitHub
## Proyecto: Inventario Vivo IA – AVAT

**Fecha:** 18 de abril de 2026  
**Versión:** 1.0  
**Estado:** vigente para continuidad operativa  
**Función:** establecer una convención breve, clara y reusable para actualizar los archivos de gobernanza del proyecto y articular su flujo de trabajo entre ChatGPT Project, VS Code y GitHub.

---

## 1. Propósito
Esta convención busca evitar tres problemas frecuentes:
- dispersión documental;
- cambios importantes sin rastro;
- acumulación de archivos en el repositorio sin integración al flujo real de trabajo.

Su objetivo es convertir cada avance importante del proyecto en un cambio gobernable, rastreable y versionable.

---

## 2. Principio rector
El proyecto se rige por una lógica de **documentación activa con trazabilidad mínima obligatoria**.

Eso significa que:
- ningún avance importante debe quedar solo en la conversación;
- ningún cambio estructural debe entrar al repositorio sin huella de gobernanza;
- y ningún archivo de gobernanza debe actualizarse por inercia si no hay cambio real que registrar.

---

## 3. Arquitectura de trabajo
La operación del proyecto se apoya en tres capas complementarias:

### Capa 1. Project en ChatGPT
Funciona como espacio activo de pensamiento, borrador, conversación guiada y producción inicial de artefactos.

### Capa 2. Repositorio local en VS Code
Funciona como espacio de organización estructural, edición técnica, control de ubicación, revisión de nombres, consistencia interna y preparación del versionado.

### Capa 3. Git y GitHub
Funcionan como memoria versionada, historial auditable y mecanismo de respaldo y continuidad técnica.

### Regla de integración
- ChatGPT ayuda a pensar y producir.
- VS Code ayuda a ordenar, revisar y estabilizar.
- GitHub ayuda a conservar historia verificable.

---

## 4. Regla general de actualización
Todo artefacto nuevo o cambio relevante debe entrar al flujo con esta pregunta:

## **¿Qué huella mínima de gobernanza necesita este cambio?**

La respuesta puede ser una o varias de estas piezas:
- bitácora;
- changelog;
- registro de decisiones;
- acta o corte operativo;
- paquete de gobernanza;
- actualización de historial dentro de una ficha o documento.

### Regla práctica
No siempre hay que actualizar todo.  
Sí hay que dejar rastro suficiente para reconstruir qué cambió, por qué y cuál es su estado.

---

## 5. Archivos de gobernanza y cuándo se actualizan
### 5.1. Bitácora
Se actualiza cuando hay una sesión o bloque de trabajo con avance real.

### Registra
- qué se trabajó;
- qué se observó;
- qué se produjo;
- qué quedó pendiente;
- cuál es el siguiente paso.

### No debe usarse para
- microcambios irrelevantes;
- simples correcciones tipográficas sin impacto;
- duplicar todo el changelog.

---

### 5.2. Changelog
Se actualiza cuando cambia algo en:
- la estructura del proyecto;
- los documentos base;
- los criterios metodológicos;
- los artefactos principales;
- o el estado de un componente relevante.

### Registra
- qué cambió;
- cuándo cambió;
- por qué cambió;
- impacto esperado del cambio.

### No debe usarse para
- narrar la sesión completa;
- sustituir la bitácora;
- registrar reflexiones extensas.

---

### 5.3. Registro de decisiones
Se actualiza cuando se toma una decisión que altera:
- ruta;
- criterio;
- prioridad;
- estado;
- gobernanza;
- o reglas del sistema.

### Registra
- decisión;
- alcance;
- fundamento;
- consecuencia práctica;
- estado;
- revisión futura sugerida.

### Regla fuerte
Si una decisión cambia el modo de operar el proyecto, debe quedar aquí.

---

### 5.4. Actas o cortes operativos
Se actualizan cuando:
- se abre o cierra una etapa;
- se activa un sprint;
- se hace un reencuadre;
- o se necesita congelar el estado del proyecto en un momento clave.

### Función
Dejar una fotografía operativa del sistema en un punto determinado.

---

### 5.5. Paquetes mínimos de gobernanza
Se crean cuando hace falta agrupar en una sola pieza:
- bitácora;
- changelog;
- decisión;
- matriz o criterio breve;
- y elementos de transición entre fases.

### Regla
No deben usarse para todo.  
Se reservan para momentos bisagra o sprints clave.

---

## 6. Ubicación recomendada en el repositorio
La gobernanza debe vivir en:

## **00_Gobernanza**

### Estructura sugerida
```text
00_Gobernanza/
├── 01_Actas_y_Cortes/
├── 02_Bitacora/
├── 03_Changelog/
├── 04_Registro_de_Decisiones/
├── 05_Paquetes_de_Gobernanza/
├── 06_Protocolos_y_Convenciones/
└── 07_Plan_de_Accion/
```

### Ubicaciones inmediatas sugeridas
```text
00_Gobernanza/01_Actas_y_Cortes/Acta_Estado_Actual_Corte_Operativo_AVAT.md
00_Gobernanza/05_Paquetes_de_Gobernanza/Paquete_Minimo_Gobernanza_Sprint_2_AVAT.md
00_Gobernanza/06_Protocolos_y_Convenciones/Convencion_Operativa_Actualizacion_Gobernanza_VSCode_GitHub_AVAT.md
00_Gobernanza/02_Bitacora/Bitacora_AVAT.md
00_Gobernanza/03_Changelog/Changelog_AVAT.md
00_Gobernanza/04_Registro_de_Decisiones/Decisiones_AVAT.md
```

---

## 7. Flujo operativo estándar
### Paso 1. Producción inicial
El trabajo nace en el Project de ChatGPT como conversación, borrador o artefacto nuevo.

### Paso 2. Conversión a archivo
Cuando el contenido ya tiene valor reusable, se convierte en archivo del repositorio.

### Paso 3. Revisión en VS Code
Antes de versionarlo, se revisa:
- nombre de archivo;
- cartapacio correcto;
- encabezado con fecha, versión y estado;
- coherencia mínima con la estructura del proyecto;
- necesidad de huella de gobernanza.

### Paso 4. Actualización de gobernanza
Se actualiza la pieza mínima necesaria:
- bitácora;
- changelog;
- decisión;
- o combinación de estas.

### Paso 5. Commit
Se registra el cambio en Git con mensaje claro, específico y legible.

### Paso 6. Push
Se sincroniza el repositorio con GitHub como memoria versionada del proyecto.

---

## 8. Regla de huella mínima de gobernanza
Todo cambio importante debe dejar **al menos una huella mínima**.

### Ejemplos
#### Caso A. Se crea un documento maestro
Actualizar:
- changelog;
- y bitácora.

#### Caso B. Se cambia un criterio metodológico
Actualizar:
- changelog;
- registro de decisiones;
- y, si corresponde, bitácora.

#### Caso C. Se corrige una ficha de forma sustantiva
Actualizar:
- historial de la ficha;
- y, si el cambio afecta el sistema o el lote, changelog o bitácora.

#### Caso D. Se abre un nuevo sprint o transición de fase
Actualizar:
- acta o corte operativo;
- bitácora;
- y registro de decisión si cambió la ruta.

### Regla práctica
Si el cambio no deja rastro y luego no puede explicarse con claridad, el flujo quedó incompleto.

---

## 9. Regla de nombres y encabezados
Todo archivo nuevo relevante debe incluir en su encabezado:
- título;
- proyecto;
- fecha;
- versión;
- estado;
- función del documento.

### Estado sugerido
- borrador;
- vigente;
- en revisión;
- archivado.

### Convención de nombres sugerida
Usar nombres claros, sin ambigüedad, con guion bajo y una lógica estable.

Ejemplos:
- `Acta_Estado_Actual_Corte_Operativo_AVAT.md`
- `Paquete_Minimo_Gobernanza_Sprint_2_AVAT.md`
- `Convencion_Operativa_Actualizacion_Gobernanza_VSCode_GitHub_AVAT.md`

---

## 10. Regla de commits
Los commits deben funcionar como mini-actas técnicas.

### Deben ser
- específicos;
- legibles;
- vinculados a un cambio real;
- y suficientemente informativos para entender el movimiento sin abrir todo el repo.

### Fórmula sugerida
`<área>: <acción principal> + <alcance>`

### Ejemplos
```bash
git add .
git commit -m "gobernanza: agrega convención operativa de actualización para VS Code/GitHub"
git commit -m "sprint-2: consolida documento maestro AIVA-AVAT y paquete mínimo de gobernanza"
git commit -m "inventario: normaliza criterio mínimo de validación de fichas piloto"
```

### Regla de prudencia
No hacer commits gigantes con demasiados cambios heterogéneos si pueden dividirse con sentido.

---

## 11. Regla de sincronización entre conversación y repositorio
El Project no reemplaza al repositorio.  
El repositorio no reemplaza la conversación guiada.

### Regla de continuidad
- La conversación sirve para construir y orientar.
- El repositorio sirve para fijar y sostener.

### Traducción práctica
Cuando una conversación produzca algo importante, debe preguntarse:

## **¿Esto ya merece entrar al repo?**

Si la respuesta es sí, debe integrarse al cartapacio correcto y dejar huella mínima de gobernanza.

---

## 12. Regla de actualización por frecuencia
### Bitácora
Frecuencia sugerida: por sesión significativa o bloque de avance.

### Changelog
Frecuencia sugerida: por cambio sustantivo, no necesariamente en cada sesión.

### Registro de decisiones
Frecuencia sugerida: solo cuando hay decisión real.

### Actas
Frecuencia sugerida: al abrir/cerrar etapa o sprint.

### Paquetes de gobernanza
Frecuencia sugerida: solo en transiciones clave.

---

## 13. Roles en el flujo
### AIVA-AVAT
- ayuda a producir artefactos;
- identifica necesidad de huella de gobernanza;
- propone dónde guardar cada pieza;
- ayuda a convertir conversaciones en documentos reutilizables.

### Gestión documental
- mantiene bitácora, changelog y decisiones;
- revisa nombres, cartapacios y consistencia;
- asegura trazabilidad mínima.

### Soporte técnico
- vela por estructura del repo;
- controla VS Code, Git y GitHub;
- ayuda a integrar cambios y mantener orden técnico.

---

## 14. Checklist mínimo antes de hacer commit
Antes de subir cambios, revisar:

- ¿El archivo está en el cartapacio correcto?
- ¿Tiene encabezado básico completo?
- ¿Su nombre es claro y consistente?
- ¿El cambio importante dejó huella mínima de gobernanza?
- ¿Se actualizó historial si correspondía?
- ¿El commit describe bien lo que cambió?

---

## 15. Regla para evitar sobrecarga
La gobernanza debe dar claridad, no burocracia.

### Por eso
- no se actualizan todos los archivos por reflejo;
- no se duplica la misma información en cinco lugares;
- no se convierte cada microcambio en ceremonia;
- se usa solo la huella mínima suficiente para sostener continuidad.

### Principio operativo
**máxima trazabilidad viable con mínima fricción innecesaria**

---

## 16. Implementación inmediata recomendada
Para estabilizar esta convención, se recomienda crear o mantener estos archivos base:

```text
00_Gobernanza/02_Bitacora/Bitacora_AVAT.md
00_Gobernanza/03_Changelog/Changelog_AVAT.md
00_Gobernanza/04_Registro_de_Decisiones/Decisiones_AVAT.md
00_Gobernanza/06_Protocolos_y_Convenciones/Convencion_Operativa_Actualizacion_Gobernanza_VSCode_GitHub_AVAT.md
```

Y usarlos desde ahora como columna vertebral del flujo.

---

## 17. Cierre operativo
### Logros
- queda definida una convención operativa para actualizar gobernanza;
- queda articulado el flujo entre Project, VS Code y GitHub;
- queda establecida la lógica de huella mínima de gobernanza;
- queda sugerida la estructura concreta de cartapacios y archivos.

### Decisión tomada
El proyecto actualizará gobernanza mediante una lógica de documentación activa con trazabilidad mínima obligatoria.

### Pendiente
Aplicar esta convención a los archivos reales del repositorio y normalizar su uso en el trabajo cotidiano.

### Siguiente paso
Crear o actualizar en el repo local los archivos base de gobernanza y preparar la matriz de estado de las cinco fichas piloto.

