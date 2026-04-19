# Instrucciones para la Creación del Asistente AIVA-AVAT — V1

## Objetivo
Implementar el asistente AIVA-AVAT como asistente personalizado listo para operar sobre el inventario vivo del AVAT.

## Componentes del paquete
1. **Identidad digital maestra** en JSON  
2. **JSON builder-ready**  
3. **Módulos de conocimiento en MD**  
4. **Documento maestro del asistente** ya existente en el proyecto  
5. **Registros de trazabilidad** actualizados

## Orden recomendado de implementación

### Paso 1. Revisar la identidad maestra
Archivo:
`identidad_digital/IDENTIDAD_DIGITAL_MASTER_AIVA_AVAT_V1.json`

Validar:
- nombre;
- misión;
- públicos;
- roles;
- principios;
- política de mantenimiento.

### Paso 2. Revisar el JSON builder-ready
Archivo:
`builder_ready/AIVA_AVAT_BUILDER_READY_V1.json`

Validar:
- nombre visible;
- descripción corta;
- descripción larga;
- instrucciones de sistema;
- iniciadores de conversación;
- lista de módulos de conocimiento.

### Paso 3. Cargar conocimiento compartamentalizado
Cargar los módulos `K01` a `K07` como conocimiento base del asistente.

### Paso 4. Vincular con el documento maestro
Usar el documento maestro del componente como referencia estratégica.
No reemplaza los módulos; los organiza.

### Paso 5. Activar reglas de comportamiento
Confirmar que el asistente:
- identifique público, objetivo, fase y producto esperado;
- use andamiaje progresivo;
- distinga dato, inferencia y recomendación;
- cierre con trazabilidad.

### Paso 6. Probar con 5 escenarios mínimos
1. estudiante universitario explorando una categoría;
2. estudiante graduado comparando herramientas;
3. profesor diseñando integración didáctica;
4. investigador curando un lote;
5. administrador evaluando adopción.

### Paso 7. Registrar cambios
Toda modificación debe reflejarse en:
- changelog,
- registro de decisiones,
- bitácora maestra.

## Recomendación de mantenimiento
- cambiar primero instrucciones y protocolos;
- cambiar después builder-ready si hay cambios visibles de comportamiento;
- actualizar identidad maestra solo cuando cambie misión, públicos, roles o arquitectura.

## Producto final esperado
Un asistente personalizado listo para implementarse, probarse y traducirse luego a:
- Notion,
- WordPress,
- flujos del AVAT.
