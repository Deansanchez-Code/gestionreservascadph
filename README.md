# Gestión de Ambientes y Reservas CADPH - SENA

Plataforma web institucional y PWA del **Centro Agroempresarial y Desarrollo Pecuario del Huila (CADPH) — SENA** que integra la programación y control de ambientes especiales (`Auditorio 103`, `Subdirección`, `Biblioteca`, `Ambiente 107`, `Ambiente de Cocina`) y ambientes de formación con la mesa de soporte técnico TIC, inventario de activos, gestión de turnos y base de conocimiento.

---

## Funcionalidades Principales

- **Gestión de Ambientes Especiales y Reservas:**
  - 5 espacios especiales configurables (`Auditorio 103`, `Subdirección`, `Biblioteca`, `Ambiente 107`, `Ambiente de Cocina`) más ambientes de formación por área.
  - Flujo de aprobación previa para `Ambiente 107`, `Ambiente de Cocina` y `Biblioteca`, con generación idempotente de ticket consolidado en la mesa de ayuda únicamente cuando la reserva es aprobada (`src/features/reservations/services/reservationTicketService.ts`).
  - Pausas por mantenimiento o remodelación con visibilidad operativa en tiempo real (`PAUSA`), orden configurable de pestañas y asignación dinámica de coordinadores por ambiente.
- **Autenticación Multi-Modo (Kiosko y Staff):**
  - Acceso directo para usuarios estándar `@sena.edu.co` (evitando latencia de correo SMTP corporativo).
  - **PIN numérico de 6 dígitos** (`scrypt` con sal aleatoria y comparación en tiempo constante `timingSafeEqual` en `src/lib/kiosk-pin.ts`) para perfiles VIP, coordinadores y staff técnico.
  - **OTP de 6 dígitos por correo** (TTL de 10 minutos con cookie firmada `kiosk_otp_challenge` en `src/app/api/auth/kiosk-otp/route.ts`) para contratistas y usuarios con dominio externo.
  - Autenticación de personal administrativo y técnico vía Supabase Auth (`/login`, `/dashboard`, `/admin`) con control de roles (`superadmin`, `admin`, `agent`, `coordinator`, `vip`, `contractor`, `user`).
- **Mesa de Soporte Técnico y SLA:**
  - Recepción de solicitudes, tablero Kanban (`src/components/dashboard/KanbanBoard.tsx`), cálculo automático de SLA con calendario laboral y festivos de Colombia (`America/Bogota`, UTC-5 en `src/lib/domain/sla-calculator.ts`), gestión de turnos (`shifts`) y métricas operativas.
- **Activos, Asignaciones y Base de Conocimiento:**
  - Trazabilidad de inventario tecnológico (`src/features/assets`), calendario de asignaciones (`src/features/assignments`), importación/exportación Excel (`read-excel-file`, `write-excel-file`) y repositorio de artículos técnicos (`/dashboard/knowledge`).
- **Notificaciones, Diseño y PWA:**
  - Correos transaccionales renderizados con React Email (`@react-email/components`) mediante Nodemailer (Gmail SMTP) en `src/lib/email/email-service.ts`.
  - Alertas en tiempo real con Supabase Realtime + Sonner.
  - Aplicación web progresiva instalable (`next-pwa`, `public/manifest.json`), sistema de diseño **Swiss GovTech** en 3 capas (`DESIGN.md`, `src/app/globals.css`) y aviso/modal de política de tratamiento de datos personales conforme a la **Ley 1581 de 2012** (`src/components/InstitutionalFooter.tsx`).

---

## Seguridad y Cumplimiento (ISO/IEC 27001:2022)

- **Validación de Entorno:** Esquemas Zod en arranque para variables públicas y de servidor (`src/env.ts`).
- **Proxy y Cabeceras HTTP (`src/proxy.ts`):** CSP con `nonce` dinámico por petición, HSTS en producción, `X-Frame-Options: DENY`, `X-Content-Type-Options: nosniff`, `Referrer-Policy`, `Cross-Origin-Opener-Policy`, `Permissions-Policy` y `poweredByHeader: false` en `next.config.ts`.
- **Base de Datos y Fronteras:** Políticas Row Level Security (RLS) endurecidas en Supabase (`supabase/migrations/20261111_iso27001_security_hardening.sql`), limitación de tasa en memoria (`src/lib/rate-limit.ts`) y sanitización de filtros PostgREST y rutas (`src/lib/security.ts`).

---

## Stack Tecnológico

| Capa                           | Tecnologías y Versiones (`package.json`)                                                                                                                                                                           |
| :----------------------------- | :----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Core**                       | Next.js `16.4.6` (App Router, Turbopack, `src/proxy.ts`), React `19.2.5`, TypeScript `6.0.2` (`strict: true`)                                                                                                      |
| **UI y Estilos**               | Tailwind CSS `4.2.2`, Lucide React `1.8.0`, Radix UI Alert Dialog `1.1.15`, `@dnd-kit/core` `6.3.1` / `@dnd-kit/sortable` `10.0.0`, Recharts `3.8.1`, Sonner `2.0.7`, `react-qr-code` `2.0.18`, `next-pwa` `5.6.0` |
| **Datos, Estado y Validación** | `@supabase/supabase-js` `2.103.0`, `@supabase/ssr` `0.8.0`, TanStack React Query `5.99.0`, Zod `4.6.7`                                                                                                             |
| **Correo, Fechas y Excel**     | Nodemailer `10.5.0`, `@react-email/components` `1.0.8`, `@react-email/render` `2.0.4`, `date-fns` `4.1.0`, `read-excel-file` `9.3.15`, `write-excel-file` `4.1.1`                                                  |
| **Calidad y Documentación**    | Vitest `4.1.4`, Testing Library, Playwright `1.58.2`, ESLint `9.39.4`, Prettier `3.8.2`, Husky `9.1.7`, lint-staged `16.4.0`, TypeDoc `0.28.19`                                                                    |

---

## Estructura del Proyecto

```text
├── src/
│   ├── app/                    # Rutas App Router (/, /login, /dashboard, /dashboard/knowledge, /admin, /test-email) y API routes (/api/*)
│   ├── components/             # Componentes compartidos (ui/, dashboard/, providers/, shared/, AuthGuard, InstitutionalFooter)
│   ├── context/                # Contextos globales (NotificationContext)
│   ├── features/               # Lógica modular por dominio:
│   │   ├── assets/             # Inventario e historial de activos
│   │   ├── assignments/        # Programación y calendario de asignaciones
│   │   ├── audit/              # Registros de auditoría
│   │   ├── auth/               # Hooks de perfil y monitoreo de sesión
│   │   ├── contractors/        # Gestión de contratistas
│   │   ├── dashboard/          # Panel operativo de soporte
│   │   ├── knowledge/          # Editor y buscador de base de conocimiento
│   │   ├── monitoring/         # Métricas y notificaciones
│   │   ├── requests/           # Portal de solicitudes y botón de pánico
│   │   ├── reservations/       # Reservas, aprobaciones, pausas y coordinadores
│   │   ├── shifts/             # Gestión de turnos de agentes
│   │   ├── tickets/            # Mesa de ayuda, SLA y códigos QR
│   │   └── users/              # Gestión de usuarios, staff y agentes
│   ├── hooks/                  # Hooks transversales (notificaciones y alertas de reserva)
│   ├── lib/                    # Clientes Supabase, domain (SLA/festivos), email (React Email), kiosk-pin, rate-limit, security
│   ├── env.ts                  # Validación Zod de variables de entorno
│   └── proxy.ts                # Proxy Next.js 16 (sesión Supabase, nonce CSP y cabeceras de seguridad)
├── public/                     # Manifiesto PWA (manifest.json) e iconos institucionales SENA
├── supabase/migrations/        # Migraciones SQL vigentes y hardening ISO 27001
├── database/                   # Esquemas históricos, funciones SLA (sla_logic.sql) y semillas
├── scripts/                    # Scripts de respaldo, sincronización de tipos y mantenimiento
├── tests/e2e/                  # Pruebas End-to-End con Playwright
└── docs/                       # Documentación técnica y salida TypeDoc (docs/api)
```

---

## Requisitos Previos y Variables de Entorno

### Requisitos

- **Node.js** 20+
- **pnpm** 9+ (repositorio configurado con `pnpm-lock.yaml` y `pnpm-workspace.yaml`)

### Variables de Entorno

Definidas y validadas en `src/env.ts`:

| Variable                        | Alcance    | Requerida                       | Descripción                                                                      |
| :------------------------------ | :--------- | :------------------------------ | :------------------------------------------------------------------------------- |
| `NEXT_PUBLIC_SUPABASE_URL`      | Público    | Sí                              | URL del proyecto Supabase (forzada a `https://` fuera de `localhost`)            |
| `NEXT_PUBLIC_SUPABASE_ANON_KEY` | Público    | Sí                              | Clave pública `anon` de Supabase                                                 |
| `SUPABASE_SERVICE_ROLE_KEY`     | Servidor   | Recomendada / Operaciones admin | Clave de servicio para rutas administrativas, OTP/PIN y aprobaciones server-side |
| `SMTP_USER`                     | Servidor   | Sí en producción                | Cuenta Gmail remitente para Nodemailer                                           |
| `SMTP_PASS`                     | Servidor   | Sí en producción                | Contraseña de aplicación de Google para SMTP                                     |
| `SKIP_ENV_VALIDATION`           | Build / CI | Opcional (`true`/`1`)           | Omite validación estricta de SMTP durante compilaciones en CI/Vercel             |

Ejemplo de archivo `.env.local` (usar credenciales reales únicamente de forma local; nunca versionar):

```env
NEXT_PUBLIC_SUPABASE_URL=https://tu-proyecto.supabase.co
NEXT_PUBLIC_SUPABASE_ANON_KEY=tu-anon-key
SUPABASE_SERVICE_ROLE_KEY=tu-service-role-key
SMTP_USER=notificaciones@ejemplo.com
SMTP_PASS=tu-app-password
```

---

## Instalación, Ejecución y Scripts

### Instalación y Arranque Local

```bash
pnpm install --frozen-lockfile
pnpm dev
```

Compilación y ejecución en modo producción:

```bash
pnpm build
pnpm start
```

### Scripts y Comandos Disponibles

| Comando                     | Descripción                                                               |
| :-------------------------- | :------------------------------------------------------------------------ |
| `pnpm dev`                  | Inicia el servidor de desarrollo Next.js                                  |
| `pnpm build`                | Compila la aplicación para producción                                     |
| `pnpm start`                | Ejecuta el servidor compilado en producción                               |
| `pnpm lint`                 | Ejecuta ESLint sobre el proyecto                                          |
| `pnpm exec tsc --noEmit`    | Verifica tipos de TypeScript en modo estricto                             |
| `pnpm test`                 | Ejecuta Vitest en modo interactivo                                        |
| `pnpm test:all`             | Ejecuta toda la suite unitaria y de integración con Vitest (`vitest run`) |
| `pnpm exec playwright test` | Ejecuta las pruebas E2E definidas en `tests/e2e/`                         |
| `pnpm audit`                | Audita vulnerabilidades de dependencias con pnpm                          |
| `pnpm db:dump`              | Ejecuta `scripts/db-backup.js` usando el binario local de Supabase CLI    |
| `pnpm types:sync`           | Ejecuta `scripts/types-sync.js` para regenerar tipos desde Supabase       |
| `pnpm docs:generate`        | Genera documentación Markdown de APIs y módulos en `docs/api` con TypeDoc |

---

## Base de Datos y Migraciones

- **`supabase/migrations/`**: Contiene las migraciones incrementales activas, incluyendo restricciones de estado pendiente (`20260306_add_pending_status_constraint.sql`), políticas VIP/configuración/storage y el endurecimiento de seguridad RLS (`20261111_iso27001_security_hardening.sql`).
- **`database/`**: Agrupa migraciones históricas, semillas iniciales (`seed_categories.sql`, `20251224_seed_environments.sql`), esquema de turnos (`06_shifts_and_sessions.sql`, `07_shift_presets.sql`) y lógica SQL de SLA (`database/functions/sla_logic.sql`).

---

## CI/CD y Documentación Adicional

- **CI/CD:** Definido en `.github/workflows/ci.yml` para eventos `push` y `pull_request` sobre las ramas `main` y `developer` (ejecuta lint, `tsc --noEmit` y `test:all`).
- **Documentación del Proyecto:**
  - `DESIGN.md`: Contrato visual **Swiss GovTech & Bento Modular**, tokens en 3 capas y primitivas web nativas.
  - `ARCHITECTURE.md`: Resumen de arquitectura y patrones del sistema.
  - `PROJECT_SCOPE.md`: Alcance funcional y roles del proyecto.
  - `DECISIONS_LOG.md`: Registro histórico de decisiones técnicas.
  - `docs/`: Guías operativas (`API.md`, `BACKUP.md`, `FUNCTIONALITY.md`, `MAINTENANCE.md`) y referencia generada en `docs/api/`.

---

## Autoría y Cumplimiento Normativo

- **Autoría y Desarrollo:** **Ing. Deivis Andrés Sánchez H.** — [Dashdev.dev](https://dashdev.dev)
- **Marco Normativo:** Cumplimiento de autorización y finalidad de tratamiento de datos personales conforme a la **Ley 1581 de 2012** (Habeas Data — Colombia) y controles de seguridad de la información alineados con **ISO/IEC 27001:2022**.
