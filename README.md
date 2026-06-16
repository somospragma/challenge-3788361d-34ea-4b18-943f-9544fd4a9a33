# Diseño de Sistema de Gestión de Biblioteca con Patrones GRASP

El sistema de gestión de biblioteca necesita ser eficiente y mantener un alto nivel de cohesión. Deberás aplicar los patrones GRASP de Experto en Información y Alta Cohesión para diseñar un sistema que permita la gestión de libros, préstamos y usuarios.

## Informacion General

| Campo | Valor |
|-------|-------|
| **Tema** | Patrones GRASP |
| **Nivel** | junior-l2 |
| **Tipo** | practical |
| **Tiempo estimado** | 3-4 horas |

## Fases del Reto

### Fase 0: Configuración del Proyecto

**Objetivo:** Obtener el proyecto base funcional enviando el Código Base a un asistente de IA, que lo analizará, corregirá errores y generará un ZIP listo para usar.

**Tiempo estimado:** 15-30 minutos

**Instrucciones:**

- Asegúrate de tener instalado para ejecutar el proyecto: Un IDE o editor de código.
- Copia todo el contenido del campo **Código Base** de este reto — incluyendo el texto de instrucciones que aparece al inicio.
- Abre un asistente de IA (Claude en claude.ai, ChatGPT o Gemini — se recomienda Claude), pega el contenido copiado en el chat y envíalo.
- El asistente analizará los archivos, corregirá errores y generará un archivo ZIP descargable. Descárgalo y extráelo en la carpeta donde quieras trabajar.
- Verifica que el proyecto arranca sin errores.

**Entregable:** El proyecto compila/arranca sin errores.

<details>
<summary>Pistas de conocimiento</summary>

- Copia el Código Base completo incluyendo el texto de instrucciones al inicio — esas instrucciones le indican al asistente exactamente qué hacer con los archivos.
- Si el asistente no genera el ZIP automáticamente al terminar el análisis, escríbele: "genera el ZIP ahora".
- Si el proyecto tiene errores al arrancar, comparte el mensaje de error con el mismo asistente para que lo corrija.

</details>

### Fase 1: Identificación de Entidades y Relaciones

**Objetivo:** Definir las entidades y relaciones clave del sistema.

**Tiempo estimado:** 1 hora

**Instrucciones:**

- Identifica las entidades principales del sistema (libros, usuarios, préstamos).
- Establece las relaciones entre estas entidades.

**Entregable:** Diagrama conceptual del sistema con entidades y relaciones.

<details>
<summary>Pistas de conocimiento</summary>

- Piensa en cómo cada entidad debe contener la información que maneja.
- Reflexiona sobre cómo mantener la cohesión dentro de cada entidad.

</details>

### Fase 2: Aplicación del Patrón Experto en Información

**Objetivo:** Aplicar el patrón Experto en Información para manejar la información de las entidades.

**Tiempo estimado:** 1 hora

**Instrucciones:**

- Decide qué entidad será experta en manejar la información de cada atributo.
- Implementa la lógica para que cada entidad maneje su propia información.

**Entregable:** Descripción de cómo se aplica el patrón Experto en Información en el sistema.

<details>
<summary>Pistas de conocimiento</summary>

- Recuerda que la entidad experta debe ser la única responsable de manejar su información.
- Evalúa si hay atributos que podrían ser manejados por más de una entidad.

</details>

### Fase 3: Aplicación del Patrón Alta Cohesión

**Objetivo:** Aplicar el patrón Alta Cohesión para mantener la cohesión dentro de las entidades.

**Tiempo estimado:** 1 hora

**Instrucciones:**

- Revisa las responsabilidades de cada entidad y asegúrate de que estén relacionadas.
- Refactoriza el código para mantener una alta cohesión dentro de cada entidad.

**Entregable:** Descripción de cómo se aplica el patrón Alta Cohesión en el sistema.

<details>
<summary>Pistas de conocimiento</summary>

- La cohesión se logra cuando las responsabilidades de una entidad están estrechamente relacionadas.
- Evalúa si hay responsabilidades que podrían ser trasladadas a otra entidad para mejorar la cohesión.

</details>

## Dimensiones Evaluadas

- **queEs**: ¿Qué son los patrones GRASP y por qué son importantes en el diseño de sistemas?
- **paraQueSirve**: ¿Para qué sirve aplicar el patrón Experto en Información en nuestro sistema de biblioteca?
- **comoSeUsa**: ¿Cómo se aplica el patrón Alta Cohesión en las entidades del sistema?

## Criterios de Evaluacion

- Identificación correcta de entidades y relaciones.
- Aplicación del patrón Experto en Información.
- Aplicación del patrón Alta Cohesión.

---

*Reto generado automaticamente por Challenge Generator - Pragma*
