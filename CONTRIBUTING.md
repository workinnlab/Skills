# Guía de Contribución

¡Gracias por contribuir al repositorio de Skills del semillero! Esta guía te explica cómo agregar una nueva skill de forma estandarizada.

## Cómo agregar una nueva Skill

### 1. Crea una rama

```bash
git checkout -b skill/nombre-de-tu-skill
```

### 2. Copia la plantilla

```bash
cp -r TEMPLATE/ skills/nombre-de-tu-skill
```

> **Convención de nombres:** usa `kebab-case` (minúsculas separadas por guiones).
> Ejemplos: `python-web-scraping`, `arduino-sensor-temperatura`, `react-dashboard`.

### 3. Completa la documentación

Abre `skills/nombre-de-tu-skill/README.md` y llena todas las secciones de la plantilla:

- **Nombre y descripción** — Sé claro y conciso
- **¿Qué hace?** — Lista las funcionalidades principales
- **Tecnologías** — Stack utilizado con versiones
- **Instalación y uso** — Pasos reproducibles
- **Ejemplo rápido** — Entrada y salida esperada
- **Autor(es)** — Nombre, rol y contacto

### 4. Agrega los archivos de tu skill

Organiza los archivos dentro de tu carpeta basándote en la estructura del asistente/skill:

```
skills/nombre-de-tu-skill/
├── README.md       # Documentación (obligatorio)
├── SKILL.md        # Prompt principal o instrucciones (si aplica)
├── agents/         # Configuraciones de agente YAML/JSON (opcional)
└── references/     # Archivos metodológicos o de soporte
```

### 5. Actualiza el README principal

Agrega tu skill a la tabla del `README.md` en la raíz del repositorio.

### 6. Haz tu Pull Request

```bash
git add .
git commit -m "feat: agregar skill nombre-de-tu-skill"
git push origin skill/nombre-de-tu-skill
```

Abre un PR en GitHub con una descripción breve de tu skill.

## Checklist antes del PR

- [ ] La carpeta sigue la convención `kebab-case`
- [ ] El `README.md` de la skill tiene todas las secciones de la plantilla
- [ ] El código tiene al menos un ejemplo funcional
- [ ] Actualicé la tabla en el `README.md` principal
- [ ] El código no contiene credenciales ni datos sensibles

## Convenciones

| Aspecto | Convención |
|---------|------------|
| Nombres de carpeta | `kebab-case` |
| Commits | `feat: ...`, `fix: ...`, `docs: ...` |
| Ramas | `skill/nombre-de-la-skill` |
| Documentación | Español |
