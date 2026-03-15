# Baro - Status del Proyecto

**Version actual:** 0.20.0
**Ultima actualizacion:** 2026-02-23
**Repositorio:** github.com/kevinzuniga/baro

---

## Resumen

Baro es una plataforma de remesas internacionales para enviar dinero a Latinoamerica. Permite a usuarios registrarse, verificar su identidad (KYC), agregar beneficiarios y realizar transferencias de dinero.

---

## Versiones

| Version | Descripcion |
|---------|-------------|
| v0.1 | Setup inicial del proyecto |
| v0.2 | Base de datos y tipos TypeScript |
| v0.3 | Dependencias y stores de Zustand |
| v0.4 - v0.9 | Auth, dashboard, beneficiarios, transacciones |
| v0.10 | Panel de administrador |
| v0.11 | Panel de operador |
| v0.12 | Sistema de notificaciones |
| v0.13 | Perfil y configuracion |
| v0.14 | Landing page |
| v0.15 | Sistema de emails |
| v0.16 | Recibos PDF descargables |
| v0.17 | KYC obligatorio para transacciones |
| v0.18 | Simplificar configuracion |
| v0.19 | Fix carga infinita en paginas |
| v0.20 | USDT como destino crypto, fix logout, actualizar landing |

---

## Funcionalidades Implementadas

### Autenticacion
- [x] Registro de usuarios
- [x] Login con email/password
- [x] Recuperar contrasena
- [x] Sesiones persistentes con Supabase Auth
- [x] Middleware de proteccion de rutas
- [x] Logout server-side (API route /api/auth/signout)
- [ ] Login con Google OAuth (boton existe, falta configurar Google provider en Supabase)
- [ ] ~~Login con Apple~~ (remover boton - no se va a implementar)
- [ ] Autenticacion de dos factores (2FA)

### KYC (Verificacion de Identidad)
- [x] Subida de documento de identidad (frente)
- [x] Subida de documento de identidad (reverso)
- [x] Subida de selfie con documento
- [x] Estados: pendiente, enviado, aprobado, rechazado
- [x] Bloqueo de envios sin KYC aprobado
- [ ] ~~Comprobante de domicilio~~ (removido - no necesario)

### Beneficiarios
- [x] Crear beneficiarios
- [x] Editar beneficiarios
- [x] Eliminar beneficiarios (soft delete)
- [x] Marcar favoritos
- [x] Busqueda por nombre/banco/cuenta
- [x] Paises soportados: Venezuela, Colombia, Mexico, Peru, España, USA
- [x] USDT (Tether TRC-20) como destino crypto

### Transacciones
- [x] Crear transaccion (wizard de 4 pasos)
- [x] Calculadora de tasas en tiempo real
- [x] Subida de comprobante de pago
- [x] Estados: pendiente, esperando pago, en revision, procesando, completado, rechazado, cancelado
- [x] Historial de transacciones
- [x] Detalle de transaccion
- [x] Recibo PDF descargable

### Panel de Operador
- [x] Dashboard con estadisticas
- [x] Lista de transacciones pendientes
- [x] Aprobar transacciones
- [x] Rechazar transacciones con motivo
- [x] Marcar como completada
- [x] Verificacion de documentos KYC
- [x] Aprobar/rechazar KYC de usuarios

### Panel de Administrador
- [x] Dashboard con metricas
- [x] Gestion de usuarios
- [x] Gestion de tasas de cambio
- [ ] Reportes (UI existe, sin funcionalidad)
- [ ] Configuracion del sistema (UI existe, sin funcionalidad)

### Notificaciones
- [x] Sistema de notificaciones in-app
- [x] Dropdown de notificaciones en navbar
- [x] Pagina de notificaciones
- [x] Marcar como leidas
- [ ] Push notifications (no implementado)

### Emails
- [x] Email de bienvenida
- [x] Email de transaccion creada
- [x] Email de transaccion aprobada
- [x] Email de transaccion completada
- [x] Email de transaccion rechazada
- [x] Plantillas HTML con React Email

### Configuracion de Usuario
- [x] Tema claro/oscuro/sistema
- [x] Modo compacto
- [x] Notificaciones por email (on/off)
- [x] Alertas de transacciones (on/off)
- [x] Emails de marketing (on/off)
- [x] Mostrar/ocultar saldos
- [ ] ~~Selector de idioma~~ (removido - solo espanol)
- [ ] ~~Selector de moneda~~ (removido - USD default)
- [ ] ~~2FA~~ (removido - no implementado)
- [ ] ~~Eliminar cuenta~~ (removido - no implementado)

### UI/UX
- [x] Diseno responsive (mobile/desktop)
- [x] Tema oscuro
- [x] Sidebar colapsable
- [x] Loading skeletons
- [x] Mensajes de error amigables

---

## Stack Tecnologico

| Categoria | Tecnologia |
|-----------|------------|
| Framework | Next.js 16 (App Router, Turbopack) |
| Lenguaje | TypeScript |
| UI | Tailwind CSS v4 + shadcn/ui |
| Estado | Zustand (persist middleware) |
| Auth | Supabase Auth |
| Base de datos | Supabase (PostgreSQL) |
| Storage | Supabase Storage |
| Emails | Resend + React Email |
| PDF | @react-pdf/renderer |

---

## Estructura de Rutas

```
/ .......................... Landing page (publica)
/login ..................... Login
/register .................. Registro
/forgot-password ........... Recuperar contrasena
/auth/reset-password ....... Resetear contrasena
/auth/callback ............. Callback de auth

/dashboard ................. Dashboard principal (usuario)
/send ...................... Enviar dinero (wizard)
/beneficiaries ............. Gestion de beneficiarios
/transactions .............. Historial de transacciones
/transactions/[id] ......... Detalle de transaccion
/documents ................. Verificacion KYC
/profile ................... Perfil de usuario
/notifications ............. Notificaciones
/settings .................. Configuracion

/operator .................. Dashboard operador
/operator/transactions ..... Transacciones pendientes
/operator/kyc .............. Verificacion de documentos

/admin ..................... Dashboard admin
/admin/users ............... Gestion de usuarios
/admin/rates ............... Tasas de cambio
/admin/reports ............. Reportes (placeholder)
/admin/settings ............ Config sistema (placeholder)
```

---

## Roles de Usuario

| Rol | Acceso |
|-----|--------|
| `user` | Dashboard, enviar dinero, beneficiarios, transacciones, documentos |
| `operator` | Todo de user + panel de operador (aprobar transacciones, verificar KYC) |
| `admin` | Todo de operator + panel de admin (usuarios, tasas, reportes) |

---

## Base de Datos (Tablas Principales)

- `profiles` - Usuarios (extension de auth.users)
- `beneficiaries` - Destinatarios de remesas
- `transactions` - Transacciones de remesas
- `receipts` - Comprobantes de pago subidos
- `documents` - Documentos KYC
- `exchange_rates` - Tasas de cambio
- `notifications` - Notificaciones in-app
- `transaction_notes` - Notas de operadores

---

## Variables de Entorno Requeridas

```env
NEXT_PUBLIC_SUPABASE_URL=
NEXT_PUBLIC_SUPABASE_ANON_KEY=
RESEND_API_KEY=
```

---

## Comandos

```bash
npm run dev         # Servidor de desarrollo
npm run build       # Build de produccion
npm run start       # Servidor de produccion
npm run lint        # Linter
npm run format      # Formatear codigo
npm run typecheck   # Verificar tipos
```

---

## Bugs Conocidos Resueltos

| Version | Bug | Solucion |
|---------|-----|----------|
| v0.17 | Paginas cargaban lento al acceder directamente | Optimizar auth flow en layouts |
| v0.17 | Operador aprobar/rechazar no funcionaba | Agregar RLS policies + fix try/catch |
| v0.18 | Logout no redirigía | Cambiar redirect a `/` |
| v0.18 | Version en consola incorrecta | Actualizar APP_VERSION |
| v0.19 | Paginas se quedaban cargando infinitamente | setIsLoading(false) cuando user.id no existe |
| v0.20 | Logout no cerraba sesion realmente | API route server-side para limpiar cookies HttpOnly |

---

## Corredores Activos

| Origen | Destinos |
|--------|----------|
| US (USD) | VE, CO, MX, ES, PE, USDT |
| PE (PEN) | VE, US, ES, CO, USDT |
| ES (EUR) | VE, CO, US, MX, PE, USDT |
| MX (MXN) | VE, USDT |

**USDT:** Todos los origenes pueden enviar a USDT con 3% de comision. Rate ~1:1 para USD, ajustado para otras monedas.

---

## Configuracion Pendiente (Importante)

### Google OAuth (LOGIN CON GOOGLE)
El boton de "Google" en login ya existe y tiene el codigo implementado, pero falta la configuracion en Supabase:

1. **Google Cloud Console:**
   - Crear proyecto en console.cloud.google.com (o usar existente)
   - Habilitar Google Identity / OAuth 2.0
   - Crear credenciales OAuth 2.0 (Web Application)
   - Agregar redirect URI: `https://<SUPABASE_PROJECT_REF>.supabase.co/auth/v1/callback`
   - Copiar Client ID y Client Secret

2. **Supabase Dashboard:**
   - Ir a Authentication > Providers > Google
   - Habilitar Google provider
   - Pegar Client ID y Client Secret
   - Guardar

3. **Callback route:** Ya existe en `src/app/auth/callback/route.ts`

### Boton de Apple (REMOVER)
El boton de "Apple" en la pagina de login esta deshabilitado (`disabled`). Se debe remover ya que no se va a implementar Sign in with Apple.
- Archivo: `src/app/(auth)/login/page.tsx` lineas 207-209
- Cambiar grid de 2 columnas a boton unico de Google

---

## Pendiente / Roadmap

- [ ] **Configurar Google OAuth en Supabase** (ver seccion arriba)
- [ ] **Remover boton Apple del login** y dejar solo Google
- [ ] Autenticacion de dos factores (2FA)
- [ ] Push notifications
- [ ] Reportes funcionales en admin
- [ ] Integracion con proveedores de pago reales
- [ ] Integracion con APIs de bancos destino
- [ ] Multi-idioma (i18n)
- [ ] App movil (React Native)

---

## Contacto

Desarrollado por Kevin Zuniga
Asistido por Claude (Anthropic)
