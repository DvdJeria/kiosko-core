# Guía de Contribución - Kioskore

Este documento define las convenciones de trabajo, nomenclatura de ramas y formato de commits para mantener el repositorio ordenado y trazable.

## Flujo de Trabajo

* La rama **`main`** representa siempre el estado estable y documentado del proyecto.
* La estructuración inicial de carpetas y documentación base puede realizarse directamente en `main`.
* Para nuevas funcionalidades, correcciones, cambios de esquema o documentación extensa posterior, se debe crear una rama específica desde `main` y realizar la integración mediante Pull Request (PR).

## Convención de Ramas

Las ramas siguen el formato `prefijo/descripcion` en *kebab-case* (minúsculas y guiones):

* **`docs/<descripcion>`** — Documentación, roadmap, ADRs o diagramas.
  * Ejemplo: `docs/architecture`, `docs/db-schema`, `docs/api-contracts`
* **`feat/<modulo>-<descripcion>`** — Nuevas funcionalidades.
  * Ejemplo: `feat/backend-products-crud`, `feat/desktop-pos-screen`
* **`fix/<modulo>-<descripcion>`** — Corrección de errores.
  * Ejemplo: `fix/backend-stock-calculation`
* **`chore/<descripcion>`** — Configuración, estructura de carpetas, dependencias, Docker o scripts.
  * Ejemplo: `chore/init-spring-boot`, `chore/setup-supabase-migrations`
* **`refactor/<modulo>-<descripcion>`** — Mejoras internas de código sin alterar el comportamiento funcional.
  * Ejemplo: `refactor/backend-repository-layer`

## Convención de Commits

Se utiliza el estándar **Conventional Commits** con el formato `tipo: descripción breve en imperativo` (en inglés o español de forma consistente):

* **`feat:`** incorporación de una nueva funcionalidad.
* **`fix:`** corrección de un error o comportamiento inesperado.
* **`docs:`** cambios o adiciones únicamente en documentación.
* **`chore:`** tareas de mantenimiento, configuración inicial o dependencias.
* **`refactor:`** reestructuración de código sin cambios en la lógica externa.
* **`test:`** creación o actualización de pruebas.

Ejemplos:

* `chore: initialize repository structure and base documentation`
* `docs: add initial MVP roadmap`
* `feat: add product catalog endpoints in spring boot`
* `fix: prevent negative stock deduction on concurrent sales`