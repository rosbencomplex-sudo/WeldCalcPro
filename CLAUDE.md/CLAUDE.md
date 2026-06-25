# WeldCalc Pro — Contexto del Proyecto

## ¿Qué es WeldCalc Pro?

WeldCalc Pro es una plataforma de estimación de costos para fabricación y montaje industrial (estructuras, piping, estanques, equipos), con foco inicial en soldadura, pintura y montaje.

**No es un software que calcula costos.** Es un software que calcula una **Planta Industrial Digital**: cada proyecto es una representación digital de cómo se va a construir realmente. No es un listado de partidas — es un **Gemelo Digital del Presupuesto** (Digital Estimation Twin).

## Brújula técnica del proyecto

> "Todo lo que WeldCalc Pro calcule debe poder ser explicado, auditado y defendido frente a un cliente, un inspector o un gerente de proyectos."

Reglas derivadas de esta brújula:
- Si una fórmula no puede explicarse, no entra al sistema.
- Si un resultado no puede trazarse hasta su origen, no entra al sistema.
- Si una productividad no tiene fundamento técnico o histórico, debe quedar claramente identificada como una estimación configurable.

## Regla N°1 del proyecto

**No vamos a diseñar Excel. Vamos a diseñar el Modelo de Datos.**

Una vez que el modelo de datos exista, puede implementarse en Excel, Access, SQL Server, PostgreSQL, una app web, Android o iOS. La interfaz cambia. El conocimiento no.

## Regla Fundamental de Diseño

Cada módulo del sistema debe responder únicamente a estas cinco preguntas:

| Pregunta | Ejemplo |
|---|---|
| ¿Qué es? | Viga, spool, estanque |
| ¿Cómo se construye? | Método constructivo |
| ¿Con qué se construye? | Materiales, equipos, cuadrillas |
| ¿Cómo se controla? | QA/QC, END, inspecciones |
| ¿Cuánto cuesta? | HH, equipos, materiales, indirectos |

Si una función no ayuda a responder alguna de esas preguntas, probablemente no pertenece al núcleo del sistema.

## WIM — WeldCalc Information Model

Estándar propio de organización de la información, estilo BIM. Toda nueva función debe encajar en uno de estos dominios. Si no encaja, no se incorpora hasta rediseñarla.

- WIM-100 → Proyectos
- WIM-200 → Activos / Sistemas
- WIM-300 → Objetos Industriales
- WIM-400 → Operaciones
- WIM-500 → Recursos
- WIM-600 → Calidad
- WIM-700 → Costos
- WIM-800 → Reportabilidad
- WIM-900 → Configuración

## Conceptos clave ya definidos

- **Árbol Constructivo**: Proyecto → Activo → Objeto Industrial (recursivo) → Operaciones → Recursos → Costo.
- **Trazabilidad inversa**: no solo preguntar "¿cuánto cuesta esta soldadura?", sino poder preguntar "¿qué soldaduras forman este costo?" — navegación desde el costo total hasta el último cordón de soldadura.
- **ADN del Objeto**: todo objeto industrial (viga, spool, estanque) es la misma entidad desde el punto de vista del software; solo cambia su ADN (geometría, material, norma, método constructivo).
- **Motor de Dependencias**: cambiar un atributo (ej. espesor de una plancha) debe recalcular automáticamente todo lo que depende de él (peso, soldadura, consumibles, HH, equipos, END, pintura, transporte, montaje, costo, plazo).
- **Motor de Restricciones**: el sistema debe bloquear combinaciones inválidas por exigencia normativa (ej. SAW no permitido en montaje de terreno), no por reglas arbitrarias del programador.
- **Motor de Escenarios**: permitir simular "qué pasa si" (cambiar proceso de soldadura, prefabricar más, usar otro equipo) y obtener un nuevo presupuesto con un clic.
- **Biblioteca de Métodos Constructivos (BMC)**: la propiedad intelectual más valiosa del proyecto. Cada Método Constructivo define automáticamente toda la secuencia de operaciones de un objeto (ej. "Esta columna se fabrica mediante el Método Constructivo MC-003" genera toda la secuencia, recursos, HH y costos).
- **Modo Empresa**: el sistema aprende de la base histórica de cada empresa (ej. "nunca has usado GTAW para este tipo de junta, ¿deseas usar el método histórico de tu empresa?").
- **WeldCalc Academy**: módulo de capacitación con casos reales completos (Pipe Rack, Estanque API650, Spool Piping, Cambio de fondo API653...).

## Estado actual del proyecto

✅ **Completado**: WCP-001 — Arquitectura del Modelo de Datos (versión 1.0), validado contra 6 casos reales:
1. Estructura metálica (columna con juntas soldadas)
2. Estanque API 650 (anillos, planchas, boquillas)
3. Spool de piping ASME B31.3 (conexiones soldadas y apernadas)
4. Recubrimientos (pintura líquida, galvanizado, tricapa, vulcanizado)
5. Calidad / END (ciclo rechazo-reparación, pruebas a nivel de sistema)
6. Equipo mecánico (bomba centrífuga)

El documento completo está en `01_Arquitectura/WCP-001_Arquitectura_Modelo_de_Datos.docx`.

### Entidades del modelo de datos (20 entidades — ver WCP-001 para diccionario completo)

PROYECTO, ACTIVO, SISTEMA, SISTEMA_OBJETO, OBJETO_INDUSTRIAL (recursivo), MÉTODO_CONSTRUCTIVO, ESQUEMA_RECUBRIMIENTO, CONEXIÓN (generaliza "junta": soldada/apernada/roscada), OPERACIÓN, RECURSO_MANO_OBRA, RECURSO_EQUIPO, RECURSO_MATERIAL, OPERACION_MANO_OBRA, OPERACION_EQUIPO, OPERACION_MATERIAL, RIESGO_CONSTRUCTIVO, OPERACION_RIESGO, PRODUCTIVIDAD, OPERACION_CALIDAD, COSTO.

### Próximas fases (pendientes, no iniciadas)

- **WCP-002** — Catálogos completos (WPS, materiales, normas) y sus relaciones.
- **WCP-003** — Diseño formal del Motor de Dependencias y Motor de Restricciones (lógica de negocio, no solo estructura de datos).
- **WCP-004** — Reglas Técnicas y Matriz de Restricciones Normativas.
- Mecanismo de versionado de Proyecto y objetos individuales (soporte al Motor de Escenarios).
- Decidir si la Biblioteca de Métodos Constructivos y Esquemas de Recubrimiento son específicos por empresa (Modo Empresa) o compartidos globalmente.

## Cómo trabajar conmigo en este proyecto

- Antes de agregar una entidad o campo nuevo, valida que no contradiga el modelo ya definido en WCP-001.
- Si surge un caso real que el modelo actual no soporta bien, dilo explícitamente como "problema detectado" antes de proponer la solución — así seguimos el mismo método de trabajo que usamos para construir WCP-001 (probar contra casos reales antes de formalizar).
- Mantén la estructura de carpetas del proyecto (00_Visión, 01_Arquitectura, 02_Modelo Matemático, 03_Bibliotecas, 04_Reglas Técnicas, 05_Base de Datos, 06_UI_UX, 07_Validación, 08_Casos Reales, 09_Manual Usuario, 10_Roadmap).
- Cada documento formal debe llevar control de versiones.
