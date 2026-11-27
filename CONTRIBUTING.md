# Guía de contribución

Gracias por colaborar. Estas reglas aplican a los tres repositorios de la organización: `trans-inter-backend`, `trans-inter-frontend` y `trans-inter-infra`.

## 1. Flujo de trabajo

1. Toda tarea nace de un **issue**.
2. Crea una rama desde `develop`.
3. Haz commits pequeños siguiendo la convención.
4. Abre un Pull Request hacia `develop`.
5. Espera la revisión y el visto bueno de otra persona.
6. Tras el merge, borra la rama.

## 2. Ramas

| Rama | Propósito |
|---|---|
| `main` | Código estable, el que se despliega |
| `develop` | Integración del trabajo en curso |
| `feature/*` | Nuevas funcionalidades |
| `fix/*` | Corrección de errores |
| `docs/*` | Documentación |
| `chore/*` | Mantenimiento, dependencias, configuración |

- Nombres en minúsculas, con guiones y cortos: `feature/login-usuario`.
- Una rama por tarea, de vida corta.
- Nunca se hace push directo a `main` ni a `develop`.
- `develop` se fusiona a `main` mediante Pull Request cuando hay una versión estable.

## 3. Commits (Conventional Commits)

Formato: `tipo(alcance opcional): descripción en imperativo`

| Tipo | Uso |
|---|---|
| `feat` | Nueva funcionalidad |
| `fix` | Corrección de un bug |
| `docs` | Cambios en documentación |
| `refactor` | Cambio de código sin alterar el comportamiento |
| `test` | Pruebas |
| `chore` | Tareas de mantenimiento |
| `ci` | Integración continua |

Ejemplos:
- `feat(auth): agrega endpoint de login`
- `fix: corrige validación de email`
- `docs: actualiza instrucciones del README`

Reglas: un commit hace una sola cosa, mensaje claro y en minúsculas, sin punto final.

## 4. Pull Requests

- El título sigue el mismo formato que los commits.
- Enlaza el issue con `Closes #número`.
- Mantén los PRs pequeños y enfocados.
- Completa la plantilla del PR.
- Nadie aprueba su propio PR.
- Se necesita al menos **1 aprobación** antes de hacer merge.
- Resuelve todos los comentarios antes de fusionar.
- Método de merge hacia `develop`: **Squash and merge**.

## 5. Issues

- Usa las plantillas disponibles (bug o funcionalidad).
- Etiquetas principales: `bug`, `feature`, `docs`, `backend`, `frontend`, `infra`.
- Asigna el issue a la persona responsable.

## 6. Seguridad

- **Nunca** subas contraseñas, tokens, claves ni archivos `.env`. Solo se versiona `.env.example`.
- Si se sube un secreto por accidente, **rota la credencial de inmediato**; borrar el commit no es suficiente.
- Toda configuración sensible va en variables de entorno.

## 7. Reglas específicas

**Backend**
- Todo cambio en los modelos que afecte la base de datos incluye su **migración de Alembic** en el mismo PR.
- No se editan migraciones ya fusionadas; se crea una nueva.

**Frontend**
- La URL del backend se configura con variables de entorno (`VITE_API_URL`).

**Infra**
- Las imágenes de Docker llevan versión fija (`postgres:16`, no `latest`).
- Todo cambio en la forma de levantar el proyecto se refleja en el README en el mismo PR.

## 8. Antes de abrir un PR

- [ ] Probé los cambios localmente.
- [ ] Mi rama está actualizada con `develop`.
- [ ] No hay secretos en el código.
- [ ] Actualicé la documentación si hacía falta.

## 9. Código de conducta

Al participar aceptas cumplir nuestro [Código de Conducta](CODE_OF_CONDUCT.md).