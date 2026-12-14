# Alcance del Proyecto — Gestión de Ambientes y Reservas CADPH - SENA

## Resumen Ejecutivo

Plataforma web institucional y PWA del **Centro Agroempresarial y Desarrollo Pecuario del Huila (CADPH) — SENA** orientada a centralizar la programación, disponibilidad y aprobación de ambientes especiales y espacios de formación, integrada con la mesa de soporte técnico TIC, el inventario de activos tecnológicos, la gestión de turnos y la base de conocimiento.

## Objetivos

- Centralizar la programación, control de disponibilidad y visibilidad en tiempo real de ambientes especiales (`Auditorio 103`, `Subdirección`, `Biblioteca`, `Ambiente 107`, `Ambiente de Cocina`) y ambientes de formación por área.
- Aplicar flujos de aprobación previa en ambientes regulados (`Ambiente 107`, `Ambiente de Cocina`, `Biblioteca`), generando tickets consolidados de soporte únicamente tras la aprobación.
- Gestionar solicitudes de soporte técnico TIC con cálculo automático de SLA ajustado al calendario laboral y festivos de Colombia (`America/Bogota`, UTC-5).
- Controlar el ciclo de vida y trazabilidad de activos tecnológicos, asignaciones y turnos operativos.
- Garantizar cumplimiento normativo institucional bajo **Ley 1581 de 2012** (Habeas Data) y controles de seguridad de la información **ISO/IEC 27001:2022**.

## Usuarios y Roles

- **Funcionario / Instructor (`user`, `instructor`):** Consulta disponibilidad, solicita reservas de ambientes y radica solicitudes de soporte.
- **Contratista / Externo (`contractor`):** Se registra y autentica mediante código OTP de 6 dígitos por correo para gestionar reservas y solicitudes.
- **VIP / Coordinador de Ambiente (`vip`, `coordinator`):** Autenticación reforzada mediante PIN numérico de 6 dígitos (`scrypt`), con facultades de coordinación, aprobación de reservas y gestión de asignaciones.
- **Agente de Soporte (`agent`):** Gestiona el tablero Kanban de tickets, comentarios, pausas de SLA, turnos y base de conocimiento en `/dashboard`.
- **Administrador / SuperAdmin (`admin`, `superadmin`):** Administra usuarios, PINs VIP, pausas por mantenimiento/remodelación de espacios, coordinadores por ambiente, inventario de activos, auditoría y métricas globales en `/admin`.

## Módulos Principales

1. **Portal Kiosko y Reservas de Ambientes (`/`):** Acceso multi-modo, consulta de eventos del día en tiempo real, reserva de ambientes especiales, aprobaciones pendientes y gestión de pausas por remodelación.
2. **Mesa de Ayuda y Panel de Agentes (`/dashboard`):** Tablero Kanban, gestión de tickets con SLA colombiano, gestión de turnos y alertas en tiempo real.
3. **Panel Administrativo (`/admin`):** Gestión centralizada de usuarios, contratistas, PINs VIP, configuración de ambientes especiales, coordinadores, inventario de activos, auditoría y métricas KPI.
4. **Base de Conocimiento (`/dashboard/knowledge`):** Repositorio institucional de guías y soluciones técnicas.
5. **Notificaciones Transaccionales:** Envío automatizado de confirmaciones, OTP, aprobaciones, recordatorios y avisos de mantenimiento mediante React Email y Gmail SMTP.
