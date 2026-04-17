# 🏗️ ArquiProject

> Asistente metodológico para formular, revisar, corregir y estructurar proyectos de ingeniería usando una metodología de 4 objetivos.

## Descripción

ArquiProject es una skill de prompt engineering que convierte a un LLM en un mentor-evaluador de proyectos de ingeniería. Trabaja con entradas incompletas (una idea vaga, un borrador de anteproyecto, una lista de objetivos, etc.) y las transforma en una estructura de proyecto coherente con justificación clara.

Fue diseñada para contextos de semillero, clase, laboratorio, trabajo de grado e investigación.

## ¿Qué hace?

- Diagnostica el nivel de madurez de un proyecto (idea → borrador parcial → estructurado → avanzado)
- Detecta el enfoque de entrada: **problema → solución** o **tecnología → aplicación**
- Estructura objetivos específicos siguiendo la secuencia: exploración → diseño → desarrollo → evaluación
- Genera la cadena de trazabilidad: objetivo → fase → actividades → productos → tiempo
- Evalúa la calidad de actividades, productos y cronograma
- Repara proyectos incompletos o débiles
- Ofrece 3 modos de respuesta: Mentor, Exigente y Constructor

## Tecnologías

| Tecnología | Propósito |
|------------|-----------|
| Prompt Engineering | Instrucciones del sistema para LLMs |
| YAML | Configuración del agente (OpenAI compatible) |
| Markdown | Documentación y referencias metodológicas |

## Requisitos Previos

- [ ] Acceso a un LLM compatible (ChatGPT, Gemini, Claude, etc.)
- [ ] Conocer el flujo básico de un proyecto de ingeniería

## Instalación y Uso

No requiere instalación de software. Para usar la skill:

### Opción 1 — Copiar el prompt

1. Abre el archivo [`SKILL.md`](SKILL.md)
2. Copia todo el contenido después del frontmatter YAML (`---`)
3. Pégalo como **instrucciones del sistema** o **prompt personalizado** en tu LLM favorito

### Opción 2 — Agente OpenAI / Custom GPT

1. Usa la configuración de [`agents/openai.yaml`](agents/openai.yaml) como base
2. Pega el contenido de `SKILL.md` como las instrucciones del agente
3. Agrega `references/metodologia.md` como archivo de conocimiento

### Opción 3 — Como skill de Gemini/Antigravity

1. Copia la carpeta `arquiproject/` al directorio de skills de tu asistente
2. El archivo `SKILL.md` será leído automáticamente por el framework

## Ejemplo Rápido

**Entrada del usuario:**
```
Quiero hacer una app con IA para monitorear cultivos
```

**Respuesta esperada de ArquiProject:**

```markdown
## Diagnóstico del proyecto
- Enfoque detectado: tecnología → aplicación
- Nivel de madurez: idea
- Lectura general: necesita formulación completa

## Objetivos específicos
1. Exploración: Caracterizar las necesidades de monitoreo agrícola...
2. Diseño: Definir la arquitectura del sistema de monitoreo...
3. Desarrollo: Implementar el prototipo funcional...
4. Evaluación: Validar el sistema en condiciones controladas...

## Estructura por fases
...
```

## Estructura de Archivos

```
arquiproject/
├── README.md                  # Esta documentación
├── SKILL.md                   # Prompt principal del asistente
├── agents/
│   └── openai.yaml            # Configuración para agentes OpenAI
└── references/
    └── metodologia.md         # Referencia compacta de la metodología
```

## Archivos Clave

| Archivo | Qué contiene |
|---------|-------------|
| [`SKILL.md`](SKILL.md) | Prompt completo con reglas, metodología, formatos de salida y modos |
| [`agents/openai.yaml`](agents/openai.yaml) | Nombre y descripción para configurar como agente |
| [`references/metodologia.md`](references/metodologia.md) | Resumen compacto de la metodología de 4 objetivos |

## Autor(es)

| Nombre | Rol | Contacto |
|--------|-----|----------|
| Semillero WorkInn Lab | Equipo | [GitHub](https://github.com/workinnlab) |

## Estado

> **🟢 Completa**

---

*Skill desarrollada en el Semillero de Investigación — [WorkInn Lab](https://github.com/workinnlab)*
