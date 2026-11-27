# Configuración y Estándares de la Organización (`Transporte-Intermunicipal`)

Este repositorio centraliza las plantillas, normas de colaboración y documentación compartida que aplican automáticamente a todos los repositorios de **Trans-Inter** (`Trans-Inter-backend`, `Trans-Inter-frontend` y `Trans-Inter-infra`).

## ¿Para qué sirve este repositorio?

En GitHub, un repositorio llamado exactamente `.github` funciona como la configuración base de toda la organización:

* **Herencia automática:** Cada vez que alguien abre un *Issue* o un *Pull Request* en cualquiera de los repositorios del proyecto, GitHub carga por defecto las plantillas definidas aquí (a menos que un repositorio tenga su propia versión local).
* **Reglas unificadas:** Mantiene en un solo lugar las convenciones de ramas (`main` / `develop`), formato de *commits* (*Conventional Commits*), flujo de revisión de PRs y normas de seguridad para evitar duplicar archivos en cada proyecto.
* **Portada pública:** El archivo `profile/README.md` se muestra como presentación principal en la página de inicio de la organización en GitHub.

## Estructura del repositorio

```text
.github/
├── .github/
│   ├── ISSUE_TEMPLATE/
│   └── pull_request_template.md
├── profile/
│   └── README.md
├── CODE_OF_CONDUCT.md
├── CONTRIBUTING.md
└── README.md

```

## Contenido principal

* **`.github/ISSUE_TEMPLATE/`**: Plantillas estandarizadas para reportar errores (`bug_report.md`) y proponer funcionalidades (`feature_request.md`).
* **`.github/pull_request_template.md`**: Lista de verificación y formato que aparece automáticamente al crear un *Pull Request*.
* **`profile/README.md`**: Portada general del proyecto **Trans-Inter** visible en el perfil de la organización.
* **`CONTRIBUTING.md`**: Guía de flujo de trabajo en Git, nomenclatura de ramas, estándar de *commits* y reglas de *merge*.
* **`CODE_OF_CONDUCT.md`**: Normas de convivencia y colaboración del equipo.

## Cómo actualizar estas reglas

Si necesitas proponer un cambio en las plantillas o en las normas de contribución:

1. Crea una rama desde `main` con el prefijo `docs/` (por ejemplo: `docs/actualizar-plantilla-pr`).
2. Realiza el ajuste y abre un *Pull Request* describiendo el cambio.
3. Una vez fusionado a `main`, el cambio aplicará automáticamente a todos los repositorios de la organización.