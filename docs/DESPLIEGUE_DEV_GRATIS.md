# Guía de Despliegue Gratis para Pruebas de Equipo (Dev / Demo)

> **Nota:** La guía original de tu compañero (Tailscale en clínica y servidor VPS propio) sigue intacta en [DESPLIEGUE.md](./DESPLIEGUE.md).  
> Esta guía está pensada específicamente para **desplegar ya a costo \$0**, compartir **una sola base de datos persistente** entre todas las máquinas del equipo y **poder inspeccionar todo como desarrolladores** (logs, base de datos, endpoints y todos los roles).

---

## Arquitectura (\$0 / mes)

```
https://TU-APP.vercel.app                   ← Vercel (Hobby, gratis): Frontend React + Proxy /api
   ├── /api/auth/*  → Render (Free): blissens-auth (Node / Better Auth)
   └── /api/*       → Render (Free): blissens-api  (Python / FastAPI + /docs)
                             └── Ambos conectados a la misma BD PostgreSQL en Neon (Free)
```

- **Por qué Vercel + Render + Neon:**
  - `vercel.json` reenvía `/api/*` y `/api/auth/*` a Render bajo **un solo dominio**, evitando problemas de CORS y cookies de sesión entre dominios.
  - **Neon** da PostgreSQL gratuito permanente (a diferencia del Postgres gratuito de Render que expira a los 30 días), así los datos persisten entre reinicios y en todas las máquinas del equipo.
  - **Importante (plan Free de Render):** si nadie usa la app durante ~15 minutos, los servicios se suspenden y la primera petición tarda **30–60 s** en despertar.

---

## 0. Checklist previo (antes de abrir las plataformas)

1. **Cuentas gratuitas** (ninguna pide tarjeta):
   - **GitHub** (con acceso a los repositorios del backend y del frontend).
   - **Neon**: [neon.tech](https://neon.tech)
   - **Render**: [render.com](https://render.com)
   - **Vercel**: [vercel.com](https://vercel.com)
2. **Subir cambios pendientes a GitHub:**
   Render y Vercel solo despliegan lo que ya está en GitHub. Verifica en tu máquina:
   ```powershell
   # En la carpeta backend/ (rama dev)
   git status
   git push origin dev

   # En la carpeta blissens/ (rama main)
   git status
   git push origin main
   ```
3. **Node.js 22+** instalado en tu PC (solo para correr una única vez la migración de tablas hacia Neon).
4. **Datos de prueba:** usa los 4 Excel **anonimizados** (sin datos reales de pacientes).

---

## 1. Base de datos compartida en Neon (PostgreSQL)

1. Entra a [neon.tech](https://neon.tech) → **Create Project** (plan Free, nombre p. ej. `blissens-dev`).
2. En **Connection Details**, copia la cadena de conexión (termina en `?sslmode=require`).
3. Ten a la mano **dos versiones** de esa misma cadena:

| Servicio | Formato de `DATABASE_URL` |
|---|---|
| Migración local y `blissens-auth` (Node) | `postgresql://USUARIO:CLAVE@HOST/neondb?sslmode=require` |
| `blissens-api` (FastAPI / SQLAlchemy) | `postgresql+psycopg://USUARIO:CLAVE@HOST/neondb?sslmode=require` |

---

## 2. Crear tablas de cuentas y usuario administrador (una sola vez desde tu PC)

> **Importante:** Haz esto **antes** de encender `blissens-api` en Render. En PostgreSQL, FastAPI verifica que existan las tablas de Better Auth (`user`, `session`, `account`, `verification`) y se detiene si faltan.

Abre una terminal PowerShell dentro de `blissens/`:

```powershell
# 1. Apuntar temporalmente a Neon
$env:DATABASE_URL="postgresql://USUARIO:CLAVE@HOST/neondb?sslmode=require"

# 2. Crear las tablas de Better Auth en Neon
npx @better-auth/cli@1.4.21 migrate --config auth/auth.ts -y
```

Ahora crea la cuenta principal de **gerencia (`direccion`)** para poder entrar y ver absolutamente todos los módulos (y crear cuentas de prueba para el resto del equipo):

```powershell
$env:ADMIN_CLAVE = Read-Host "Clave de administrador (8+ caracteres)"
npx tsx --env-file-if-exists=.env auth/crear-admin.ts tu-correo@dominio.com "Admin Dev"
```

Al terminar, limpia las variables de esa terminal para que tu entorno local siga usando SQLite:

```powershell
Remove-Item Env:DATABASE_URL, Env:ADMIN_CLAVE
```

---

## 3. Desplegar los dos servicios en Render (plan Free)

Primero genera un secreto compartido de 32+ caracteres (debe ser **exactamente el mismo** en `blissens-api` y `blissens-auth`):

```powershell
# En PowerShell (o usa: openssl rand -base64 32)
[Convert]::ToBase64String((1..32 | ForEach-Object { Get-Random -Maximum 256 }))
```

### 3.1 Servicio `blissens-api` (Backend Python)
En Render → **New → Web Service** → conecta el repositorio del **backend**, rama **`dev`**:

| Campo | Valor |
|---|---|
| **Name** | `blissens-api` |
| **Runtime** | `Python 3` |
| **Plan** | `Free` |
| **Build Command** | `pip install .` |
| **Start Command** | `uvicorn app.main:app --host 0.0.0.0 --port $PORT` |
| **Health Check Path** | `/health` |

**Variables de entorno (`Environment Variables`) en `blissens-api`:**

| Variable | Valor | Notas dev |
|---|---|---|
| `PYTHON_VERSION` | `3.12.0` | Igual que en `render.yaml` |
| `DATABASE_URL` | `postgresql+psycopg://USUARIO:CLAVE@HOST/neondb?sslmode=require` | Con `+psycopg` |
| `BETTER_AUTH_SECRET` | `<tu-secreto-generado>` | Mismo que en `blissens-auth` |
| `AUTH_HABILITADA` | `true` | Valida sesiones reales |
| `CORS_ORIGENES` | `["https://TU-APP.vercel.app"]` | **Debe ir como arreglo JSON con corchetes y comillas dobles** |
| `WHATSAPP_MODO` | `simulacion` | Permite probar envíos sin API de Meta |
| `CARGA_AUTOMATICA` | `false` | Se cargan los Excel desde el panel |
| `FECHA_CORTE` | `2026-11-12` | Usa `2026-11-12` para ver el dataset de prueba Ago–Nov 2026; déjalo vacío si usarás fechas de hoy |

### 3.2 Servicio `blissens-auth` (Auth Node)
En Render → **New → Web Service** → conecta el repositorio del **panel (`blissens`)**, rama **`main`**:

| Campo | Valor |
|---|---|
| **Name** | `blissens-auth` |
| **Runtime** | `Node` |
| **Plan** | `Free` |
| **Build Command** | `npm ci` |
| **Start Command** | `npx tsx auth/servidor.ts` |

**Variables de entorno en `blissens-auth`:**

| Variable | Valor |
|---|---|
| `NODE_VERSION` | `22` |
| `DATABASE_URL` | `postgresql://USUARIO:CLAVE@HOST/neondb?sslmode=require` |
| `BETTER_AUTH_SECRET` | `<el-mismo-secreto>` |
| `BETTER_AUTH_URL` | `https://TU-APP.vercel.app` |

Anota las dos URLs que te asigna Render:
- `https://blissens-api-XXXX.onrender.com`
- `https://blissens-auth-XXXX.onrender.com`

---

## 4. Conectar `vercel.json` y desplegar Frontend en Vercel

1. En `blissens/vercel.json`, reemplaza los dos placeholders por tus URLs reales de Render:
   ```json
   {
     "source": "/api/auth/:path*",
     "destination": "https://blissens-auth-XXXX.onrender.com/api/auth/:path*"
   },
   {
     "source": "/api/:path*",
     "destination": "https://blissens-api-XXXX.onrender.com/api/:path*"
   }
   ```
2. Haz commit y `git push origin main` en `blissens/`.
3. Ve a [vercel.com](https://vercel.com) → **Add New → Project** → importa el repositorio `blissens` (Vercel detecta Vite automáticamente y usa `npm run build` → `dist`).
4. **Si Vercel te da una URL distinta** a la que pusiste como `https://TU-APP.vercel.app`:
   - Actualiza `BETTER_AUTH_URL` en `blissens-auth` (Render).
   - Actualiza `CORS_ORIGENES` en `blissens-api` (Render), manteniendo `["https://..."]`.
   - Haz **Manual Deploy** en ambos servicios de Render.

---

## 5. Cómo probar y "mirar todo" como desarrolladores

### 5.1 Primer ingreso y carga de datos
1. Abre `https://TU-APP.vercel.app` (si Render estaba dormido, espera ~40 s en el primer intento).
2. Inicia sesión con la cuenta de **gerencia** creada en el paso 2.
3. Ve a **Cargar agenda** y sube los 4 archivos Excel anonimizados (quedan guardados en Neon para todo el equipo).
4. Ve a **Equipo** y crea cuentas de prueba para tus compañeros (p. ej. roles `direccion`, `auxiliar`, `especialista`).

### 5.2 Verificar persistencia entre máquinas
- Pídele a un compañero que abra `https://TU-APP.vercel.app` desde su computador e inicie sesión con su cuenta: deberá ver exactamente la misma agenda, citas y cambios que tú guardaste.

### 5.3 Herramientas de inspección para desarrolladores
| Qué quieres revisar | Dónde mirarlo |
|---|---|
| **Estado del backend** | `https://blissens-api-XXXX.onrender.com/health` |
| **Documentación interactiva (Swagger API)** | `https://blissens-api-XXXX.onrender.com/docs` |
| **Logs de FastAPI (errores 500, SQL, ETL)** | Render → `blissens-api` → **Logs** |
| **Logs de autenticación (sesiones, login)** | Render → `blissens-auth` → **Logs** |
| **Tablas y datos reales en PostgreSQL** | Neon → tu proyecto → **Tables** o **SQL Editor** |
| **Build y rutas del frontend** | Vercel → tu proyecto → **Deployments → Logs** |

---

## 6. Errores frecuentes al desplegar

| Síntoma | Causa más probable y solución |
|---|---|
| `blissens-api` falla al arrancar con error de `cors_origenes` | Falta el formato de arreglo JSON. Debe ser `["https://TU-APP.vercel.app"]`. |
| `blissens-api` dice *"Faltan las tablas de cuentas"* | No corriste el paso 2 (`migrate`) contra Neon antes de encender Render. |
| Puedes iniciar sesión pero las peticiones dan `401` | `BETTER_AUTH_SECRET` no coincide entre `blissens-api` y `blissens-auth`, o `BETTER_AUTH_URL` no coincide con tu dominio `.vercel.app`. |
| Error `502` o *"El servidor de datos no responde"* | El servicio gratuito en Render estaba dormido o la URL en `vercel.json` tiene un error de escritura. |
| El panel carga vacío tras subir Excel | Revisa `FECHA_CORTE`: si subiste el dataset de prueba 2026, asegúrate de tener `FECHA_CORTE=2026-11-12` en `blissens-api`. |
