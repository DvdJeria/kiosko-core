# Roadmap - Kioskore

Sistema de punto de venta (POS) y gestión de inventario diseñado para operar de forma **local** en el equipo del negocio, con persistencia y sincronización en **Supabase**, backend en **Java Spring Boot** y cliente de escritorio en **C# / .NET** para Windows 11.

---

## Visión del Producto

Ofrecer una solución genérica, estable y escalable para comercios de barrio y pymes que operan principalmente con un solo computador en caja, permitiendo crecer desde un MVP funcional hasta una plataforma completa con operación *offline-first*, alertas móviles, panel web de reportes e integración con terminales de pago.

---

## Fase 1: MVP (Ejecución Local + Nube)

Objetivo: Cerrar el ciclo completo de venta, stock y consulta básica con una arquitectura limpia y desacoplada.

- [ ] **Estructura del repositorio**
  - Separación de proyectos: `backend/`, `desktop-win/`, `database/`, `docs/`.
  - Documentación de arquitectura y decisiones técnicas (ADR).
- [ ] **Base de datos (Supabase / PostgreSQL)**
  - Esquema base: `productos`, `categorias`, `ventas`, `detalle_ventas`, `movimientos_inventario`, `configuracion_negocio`.
  - Índices, restricciones de integridad y scripts SQL versionados en `database/`.
  - Políticas de seguridad (RLS) básicas.
- [ ] **Backend local (Java + Spring Boot)**
  - Arquitectura por capas (`controller`, `service`, `repository`, `dto`, `config`).
  - API REST ejecutándose localmente (`localhost`) en el equipo del cliente.
  - Endpoints base: productos, registro de ventas, descuento automático de stock y health check (`/actuator/health`).
  - Contratos de repositorio desacoplados para facilitar la futura capa SQLite.
- [ ] **Cliente de escritorio (C# / .NET - Windows 11)**
  - Interfaz de caja rápida (búsqueda/escaneo de productos, carrito, cálculo de total y vuelto).
  - Gestión básica de inventario (alta, edición, ajuste de stock).
  - Indicador de estado del servicio local (consulta al endpoint de salud).

---

## Fase 2: Operación Offline-First y Empaquetado Windows

Objetivo: Garantizar continuidad operativa sin internet y una instalación sencilla para el cliente final.

- [ ] **Persistencia local (SQLite)**
  - Base de datos SQLite integrada en el backend Java.
  - Cola de sincronización bidireccional hacia Supabase con control de idempotencia (UUID generados en el origen).
  - Manejo de reconexión automática al recuperar internet.
- [ ] **Servicio de Windows e Instalador**
  - Empaquetado del backend con JRE embebido (`jlink` o runtime reducido).
  - Registro como servicio de Windows con inicio automático junto al SO.
  - Control desde el frontend en C#: validar estado, iniciar y reiniciar el servicio.
  - Generación de instalador único descargable para Windows 11.

---

## Fase 3: Alertas Móviles y Automatización (Supabase)

Objetivo: Mantener informado al dueño del negocio sin necesidad de estar frente al computador.

- [ ] **Notificaciones de stock bajo**
  - Triggers o consultas de umbral mínimo en PostgreSQL.
  - Implementación de **Supabase Edge Functions** para envío de alertas a teléfonos celulares (push, correo o mensajería según requerimiento).
- [ ] **Bitácora y auditoría**
  - Registro de ajustes manuales de inventario, anulaciones y cierres de caja.

---

## Fase 4: Panel Web y Reportes (Ionic / Angular)

Objetivo: Habilitar visualización remota y gestión administrativa desde cualquier dispositivo.

- [ ] **Aplicación web / móvil (`web-ionic-angular`)**
  - Dashboard de ventas diarias, semanales y mensuales.
  - Reportes de stock crítico y rotación de productos.
  - Módulo futuro de libro de contabilidad / ingresos y egresos.
  - Autenticación por roles (administrador / cajero).

---

## Fase 5: Integración con POS de Pago (En Descubrimiento)

Objetivo: Evitar doble digitación enviando el monto total directamente desde caja hacia el terminal de pago.

- [ ] **Levantamiento de requerimientos en terreno**
  - Entrevista con comercios objetivo para identificar qué terminales usan realmente (Transbank/Redcompra, Mercado Pago, SumUp, Getnet, etc.).
  - Validación técnica de integración disponible por proveedor (API local, SDK, serial/USB o enlace vía red/nube).
- [ ] **Capa de abstracción de pagos**
  - Diseño de interfaz común (`PaymentTerminalAdapter`) para conectar distintos proveedores sin acoplar la lógica de ventas.
  - Flujo de confirmación de pago (aprobado, rechazado, tiempo de espera) y conciliación automática con la venta.

---

## Estructura del Repositorio

```text
kiosko-core/
├── backend/                  # API REST local en Java Spring Boot
├── desktop-win/              # Aplicación de escritorio en C# / .NET (Windows 11)
├── database/                 # Migraciones SQL, seeds y políticas RLS de Supabase
├── docs/                     # Arquitectura, ADRs, roadmap y levantamiento
└── web-ionic-angular/        # (Futuro) Panel web de reportes y contabilidad