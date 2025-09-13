# 📚 Documentación Proyecto Ingeniería de Software II  
**Sistema de Inventario con Depósitos**

Bienvenidos a la Wiki oficial del **Proyecto Integrador de Ingeniería de Software II (UNPAZ)**.  
Este espacio documenta el desarrollo de un sistema web para **gestión de inventario** con control de stock, depósitos y movimientos, construido con **Python, FastAPI, SQLAlchemy y SQLite**.

---

### 👥 Equipo de desarrollo
| Integrante | GitHub |
|------------|--------|
| **Maldonado, Ignacio Leonel** | [@ignacio-leonel](https://github.com/ignacio-leonel) |
| Leiva, Gonzalo Nahuel | [@Gonzalo-Leiva](https://github.com/Gonzalo-Leiva) |
| Aguirre, Sabrina | [@Sabrina-Aguirre](https://github.com/Sabrina-Aguirre) |
| Gonzalez, Samuel Elías | [@hafgagahsamu](https://github.com/hafgagahsamu) |
| Bicerne, Javier Leonardo | [@BicerneJavier](https://github.com/BicerneJavier) |

---

### 🔎 Introducción

El **Sistema de Inventario con Depósitos** permitirá administrar productos distribuidos en varios depósitos físicos, registrando movimientos de entrada y salida, controlando stock y generando alertas cuando los niveles sean críticos.  
El proyecto se centra en **backend + vistas web con Jinja2**, dejando de lado frameworks de frontend avanzados para reforzar los conceptos de arquitectura, pruebas y buenas prácticas de desarrollo.

---

### 🧩 Enunciado general

- **Objetivo general**: Desarrollar una aplicación que permita:
  - Crear, editar y eliminar **productos** con atributos como nombre, SKU, categoría, descripción y unidad de medida.
  - Administrar **depósitos** con ubicación y capacidad.
  - Registrar **movimientos de stock** (entradas, salidas, traslados) por producto y depósito.
  - Configurar **alertas** cuando el stock sea inferior a un nivel mínimo.
  - Gestionar **usuarios y roles** (Administrador y Operador), con autenticación segura (JWT).
  - Consultar el **stock total** por producto o por depósito y generar informes históricos.

- **Requerimientos no funcionales**:
  - API REST documentada (Swagger/OpenAPI).
  - Backend modular y testeable (FastAPI).
  - Base de datos SQLite.
  - CI/CD opcional con GitHub Actions.
  - Despliegue en nube o contenedor Docker.

---

### ⚙️ Tecnologías principales

| Herramienta | Uso |
|-------------|-----|
| **Python 3.10+** | Lenguaje de backend |
| **FastAPI** | API REST y servidor web |
| **SQLAlchemy** | ORM para base de datos |
| **SQLite** | Base de datos de desarrollo |
| **Jinja2** | Plantillas HTML para la interfaz |
| **Git + GitHub** | Control de versiones y colaboración |
| **pytest** | Pruebas unitarias |
| **GitHub Actions** | Integración continua (lint + tests) |
| **Docker (opcional)** | Contenedores y despliegue |

---

### 📂 Estructura Base del Proyecto

```bash
SistemaInventario/
├── backend/                     # Backend desarrollado con FastAPI
│   └── app/
│       ├── api/                 # Rutas organizadas por entidad: productos, depósitos, movimientos, etc.
│       ├── core/                # Configuración general: entorno, seguridad y utilidades centrales
│       ├── db/                  # Modelos, esquemas, sesión y migraciones de base de datos
│       ├── services/            # Lógica de negocio: stock, alertas, reglas de negocio
│       ├── templates/           # Plantillas Jinja2 para vistas web
│       ├── static/              # Archivos estáticos (CSS, JS, imágenes)
│       ├── tests/               # Pruebas unitarias e integración con pytest
│       └── main.py              # Punto de entrada principal de la aplicación FastAPI
│
├── docs/                        # Documentación general, diagramas y entregables semanales
│   └── semana-XX/               # Subcarpetas por semana con entregables docentes
│
├── docker-compose.yml            # Orquestación de contenedores backend / base de datos
├── Dockerfile                    # Contenedor para backend
├── .env                          # Variables de entorno (configuraciones sensibles y puertos)
├── .gitignore                    # Archivos y carpetas ignoradas (entornos, cache, logs, etc.)
├── README.md                     # Descripción general del proyecto y guía de ejecución
└── changelog.md                  # Historial de cambios y versiones por semana
```

---

### 📅 Planificación (12 semanas)

El proyecto se desarrollará en 12 semanas con entregables incrementales.  
Cada semana tiene su propia página en la wiki para detallar objetivos, avances y entregables.

| Semana | Objetivos principales |
|-------|------------------------|
| [Semana 1](./Semana-1) | 🔧 Setup general (VS Code, entorno Python) <br> 🧠 Introducción a Git/GitHub y forks <br> 📋 Análisis del problema y primeros diagramas |
| [Semana 2](./Semana-2) | ⚙️ Diseño del modelo de dominio <br> 📁 Estructura inicial backend (FastAPI + SQLAlchemy + SQLite) <br> 🧪 Primeras pruebas unitarias simples |
| [Semana 3](./Semana-3) | 🔄 CRUD de depósitos y productos <br> 🧱 Validaciones y serialización con Pydantic <br> 📥 Operaciones básicas desde la consola |
| [Semana 4](./Semana-4) | 📈 Gestión de movimientos (entrada/salida) <br> 🔍 Reglas de negocio: stock mínimo, trazabilidad <br> 🧪 Pruebas unitarias con más lógica |
| [Semana 5](./Semana-5) | 🔐 Autenticación y roles (JWT: admin/operador) <br> 🧪 Pruebas de endpoints autenticados <br> 🔐 Middleware y autorización |
| [Semana 6](./Semana-6) | 🧪 Pruebas de integración <br> 📘 Documentación con Swagger <br> 🔄 GitHub Actions para lint + tests |
| [Semana 7](./Semana-7) | 🌐 Integración de Jinja2 para interfaz web <br> 📄 Creación de plantillas y rutas web básicas |
| [Semana 8](./Semana-8) | 💾 Formularios web para movimientos <br> 🧪 Validación y manejo de formularios |
| [Semana 9](./Semana-9) | 📊 Módulo de alertas/reportes (HTML o CSV) <br> ✅ Navegación entre vistas (productos/movimientos/reportes) <br> 🧪 Pruebas backend y formularios |
| [Semana 10](./Semana-10) | 🐳 Dockerización del backend y base de datos <br> 🔁 CI/CD local o simulado con GitHub Actions |
| [Semana 11](./Semana-11) | 🎨 Mejoras UI/UX con CSS y recursos estáticos <br> 📝 Ayuda contextual y navegación sencilla <br> 📘 Refactor técnico |
| [Semana 12](./Semana-12) | 📦 Cierre: documentación, README, video demo opcional <br> 🔄 Retrospectiva y presentación final |

---
### 📖 Recomendación
- Esta Wiki tiene el objetivo de documentar el progreso en equipo del proyecto de IS2.
- Ingresar a cada Semana (1–12) para ver objetivos, entregables y avances.  
- Consultar el Repositorio de referencia [TP-IS2](https://github.com/vhcontre/ingenieria-de-software-2). 
