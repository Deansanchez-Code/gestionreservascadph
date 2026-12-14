# Arquitectura del Proyecto — Gestión de Ambientes y Reservas CADPH - SENA

## Stack Tecnológico

- **Framework:** Next.js `16.4.6` (App Router, Turbopack, `src/proxy.ts`).
- **UI y Renderizado:** React `19.2.5`, TypeScript `6.0.2` (`strict: true`), Tailwind CSS `4.2.2`, Lucide React, Radix UI Alert Dialog, `@dnd-kit/*`, Recharts, Sonner y soporte PWA (`next-pwa`).
- **Backend y Base de Datos:** Supabase (`@supabase/supabase-js`, `@supabase/ssr`) sobre PostgreSQL con Row Level Security (RLS), Auth, Storage y Realtime.
- **Estado y Validación:** TanStack React Query `5.99.0` y Zod `4.6.7` (incluyendo validación de entorno en `src/env.ts`).
- **Comunicaciones y Utilidades:** Nodemailer (Gmail SMTP) + React Email (`@react-email/components`), `date-fns` (`America/Bogota`, UTC-5), `read-excel-file` y `write-excel-file`.
- **Pruebas y Calidad:** Vitest `4.1.4` + Testing Library, Playwright `1.58.2`, ESLint `9.39.4`, Prettier, Husky y lint-staged.
- **Despliegue:** Vercel.

## Estructura de Directorios

- `src/app/`: Páginas App Router (`/`, `/login`, `/dashboard`, `/dashboard/knowledge`, `/admin`, `/test-email`) y Route Handlers (`/api/*`).
- `src/features/`: Lógica modular organizada por 13 dominios (`assets`, `assignments`, `audit`, `auth`, `contractors`, `dashboard`, `knowledge`, `monitoring`, `requests`, `reservations`, `shifts`, `tickets`, `users`).
- `src/components/`: Componentes reutilizables (`ui/`, `dashboard/`, `providers/`, `shared/`, `AuthGuard.tsx`, `InstitutionalFooter.tsx`).
- `src/lib/`: Clientes Supabase, lógica de dominio (cálculo de SLA y festivos de Colombia), plantillas React Email, utilidades criptográficas de PIN (`kiosk-pin.ts`), rate limiting (`rate-limit.ts`) y sanitización (`security.ts`).
- `src/env.ts` y `src/proxy.ts`: Validación tipada de variables de entorno y proxy de sesión + cabeceras CSP/ISO 27001.
- `supabase/migrations/` y `database/`: Migraciones SQL incrementales, políticas RLS, funciones de SLA y semillas.
- `tests/e2e/`: Pruebas End-to-End con Playwright (pruebas unitarias y de integración colocadas junto al código fuente en `src/**/*.test.ts`).

## Patrones y Controles Clave

- **Feature-Based Architecture:** Separación por dominios funcionales en `src/features/*` (acciones de servidor, servicios, componentes, hooks y esquemas).
- **Domain Logic Separation:** Reglas críticas desacopladas de la UI (cálculo de SLA laboral colombiano en `src/lib/domain/`, generación idempotente de tickets al aprobar reservas en `src/features/reservations/services/reservationTicketService.ts`).
- **Seguridad por Capas (ISO/IEC 27001:2022):**
  - `src/proxy.ts` aplica actualización de sesión, CSP estricta por `nonce`, HSTS en producción, `X-Frame-Options: DENY`, `Permissions-Policy` y `X-Content-Type-Options: nosniff`.
  - Autenticación multi-modo en kiosko: acceso directo para usuarios estándar `@sena.edu.co`, PIN numérico de 6 dígitos con `scrypt` + `timingSafeEqual` para VIP/coordinadores/staff y OTP de 6 dígitos con cookie firmada para contratistas/externos.
  - Políticas RLS endurecidas en Supabase (`supabase/migrations/20261111_iso27001_security_hardening.sql`) y sanitización de filtros PostgREST.
- **Sistema de Diseño Semántico:** Tokens CSS de 3 capas (`Primitive → Semantic → Component`) definidos en `src/app/globals.css` y documentados en `DESIGN.md`, usando diálogos nativos `<dialog>`.
