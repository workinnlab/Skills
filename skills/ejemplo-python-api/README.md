# 🐍 API REST con FastAPI

> Skill para crear una API REST básica usando FastAPI con documentación automática.

## Descripción

Esta skill enseña cómo construir una API REST funcional utilizando FastAPI, un framework moderno de Python. Sirve como base para proyectos del semillero que necesiten exponer endpoints HTTP para consumo de datos.

## ¿Qué hace?

- Crear un servidor HTTP con endpoints GET y POST
- Generar documentación interactiva automática (Swagger UI)
- Validar datos de entrada con Pydantic
- Manejar errores con respuestas HTTP estandarizadas

## Tecnologías

| Tecnología | Versión | Propósito |
|------------|---------|-----------|
| Python     | 3.11+   | Lenguaje principal |
| FastAPI    | 0.110+  | Framework web |
| Uvicorn    | 0.29+   | Servidor ASGI |
| Pydantic   | 2.0+    | Validación de datos |

## Requisitos Previos

- [ ] Python 3.11 o superior instalado
- [ ] pip o uv como gestor de paquetes

## Instalación

```bash
# Clona el repositorio
git clone https://github.com/workinnlab/Skills.git
cd Skills/skills/ejemplo-python-api

# Crea un entorno virtual
python -m venv venv
source venv/bin/activate  # Linux/Mac

# Instala dependencias
pip install fastapi uvicorn
```

## Uso

```bash
# Ejecuta el servidor
uvicorn src.main:app --reload

# Abre la documentación interactiva
# http://localhost:8000/docs
```

## Ejemplo Rápido

```python
from fastapi import FastAPI

app = FastAPI()

@app.get("/saludo/{nombre}")
def saludar(nombre: str):
    return {"mensaje": f"¡Hola, {nombre}! Bienvenido al semillero."}
```

```
# Petición
GET http://localhost:8000/saludo/Eddy

# Respuesta
{"mensaje": "¡Hola, Eddy! Bienvenido al semillero."}
```

## Estructura de Archivos

```
ejemplo-python-api/
├── README.md          # Esta documentación
├── src/               # Código fuente
│   └── main.py        # Aplicación FastAPI
└── examples/          # Ejemplos de uso
    └── requests.http  # Peticiones de ejemplo
```

## Autor(es)

| Nombre | Rol | Contacto |
|--------|-----|----------|
| Semillero WorkInn Lab | Equipo | [GitHub](https://github.com/workinnlab) |

## Estado

> **🟢 Completa**

---

*Skill desarrollada en el Semillero de Investigación — [WorkInn Lab](https://github.com/workinnlab)*
