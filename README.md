# Kioskore

Sistema de punto de venta (POS) y gestión de inventario diseñado para operar de forma **local** en el equipo del negocio, con persistencia en **Supabase (PostgreSQL)**, backend REST en **Java Spring Boot** y cliente de escritorio en **C# / .NET** para Windows 11.

## Problema y Solución

Muchos comercios de barrio y pymes operan con un único computador en caja y conexiones a internet inestables. **Kioskore** resuelve esta necesidad desacoplando la operación diaria de la dependencia total de la nube: la API corre localmente en la máquina del punto de venta, manteniendo contratos de datos preparados para operar en modo *offline-first* (SQLite) y sincronizar hacia Supabase cuando exista conexión.

El proyecto está concebido como un producto escalable y genérico, con una arquitectura pensada para crecer hacia alertas móviles de stock, reportería web e integración con terminales de pago.

## Arquitectura (MVP)

Flujo de comunicación en la primera versión:

1. **Cliente de escritorio (C# / .NET en Windows 11):** interfaz orientada a caja rápida (escaneo/búsqueda de productos, cálculo de ventas, control de stock) e indicador de estado del servicio local mediante HTTP REST (`localhost`).
2. **Backend local (Java / Spring Boot):** API REST estructurada bajo arquitectura por capas (`controller`, `service`, `repository`, `dto`, `config`), preparada para empaquetarse posteriormente como un servicio de Windows con JRE embebido.
3. **Persistencia en la nube (Supabase / PostgreSQL):** base de datos relacional centralizada para el MVP, diseñada con identificadores UUID desde el origen para garantizar idempotencia en la futura sincronización bidireccional con SQLite.

## Decisiones Técnicas Clave

* **Desacoplamiento de persistencia:** la capa de servicios en Spring Boot opera sobre interfaces de repositorio, permitiendo cambiar o complementar Supabase con SQLite local en fases posteriores sin reescribir la lógica de negocio.
* **Control de salud del servicio:** exposición de *endpoints* de monitoreo (`/actuator/health`) para que el cliente de escritorio verifique, inicie o reinicie el servicio local de forma transparente para el usuario final.
* **Enfoque modular (Monorepo):** separación estricta de responsabilidades entre backend, cliente de escritorio, base de datos y documentación para facilitar el mantenimiento y la evolución de cada componente.

## Stack Tecnológico

* **Backend:** Java, Spring Boot, REST API, Arquitectura por capas
* **Cliente de escritorio:** C#, .NET (Windows 11)
* **Base de datos y servicios cloud:** Supabase (PostgreSQL, Row-Level Security, Edge Functions)
* **Persistencia local (Fase 2):** SQLite
* **Panel web / móvil (Fase 4):** Ionic / Angular

## Estructura del Repositorio

* **backend/:** API REST local en Java Spring Boot
* **desktop-win/:** Aplicación de escritorio en C# / .NET para Windows 11
* **database/:** Scripts de migración SQL, seeds y políticas RLS de Supabase
* **docs/:** Documentación de arquitectura, decisiones técnicas y roadmap
* **web-ionic-angular/:** (Futuro) Panel web de reportes de ventas, stock y contabilidad
* **CONTRIBUTING.md:** Guía de flujo de trabajo, ramas y convenciones de commits
* **LICENSE:** Aviso de derechos de autor

## Estado del Proyecto y Roadmap

Actualmente en **Fase 1 (MVP)** — estructuración base, diseño de esquema de datos y definición de contratos del backend local.

El detalle completo de hitos y fases futuras (operación *offline-first*, empaquetado como servicio de Windows, alertas mediante Edge Functions, panel web e integración con POS de pago) se encuentra en [`docs/roadmap.md`](./docs/roadmap.md).

## Contribución

Las convenciones de ramas, mensajes de commit y flujo de trabajo están definidas en [`CONTRIBUTING.md`](./CONTRIBUTING.md).

## Autor

**David Esteban Jeria Rojas** — Desarrollador de Software

## Licencia

Copyright © 2026 David Esteban Jeria Rojas. Todos los derechos reservados. Ver archivo [`LICENSE`](./LICENSE) para más detalles.