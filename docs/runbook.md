# Runbook – Solicitud de Permisos (v3)

> **Para quién:** alguien que no conoce la app y debe instalarla, desplegarla, revisarla, respaldarla, restaurarla y gestionar accesos **solo con este documento**.
> **Regla de oro:** si te atascas o tienes que preguntarle algo a alguien, **es un hueco del documento**. No se resuelve de palabra: se anota en [`simulacro-y-huecos.md`](./simulacro-y-huecos.md) y se corrige este archivo.

**Leyenda de confianza** (cada afirmación delicada la lleva):

| Marca | Significa |
|---|---|
| ✅ | Probado ejecutándolo (simulacro del 2026-12-02 en un contenedor Linux limpio) |
| 📖 | Deducido leyendo el código/workflow; no ejecutado en el servidor real |
| ❓ | **Desconocido**: el repo no lo dice. Debe completarlo quien administra el servidor |

---

## 0. Mapa del sistema (léelo primero)

```mermaid
flowchart LR
    U[Navegador] -->|HTTPS| P[Proxy inverso ❓]
    P -->|:3047| F[Frontend SvelteKit<br/>PM2: solicitud_permisos_front]
    U -->|API_BASE_URL| B[Backend Go + Fiber<br/>PM2: solicitud_permisos_back<br/>:SERVER_PORT, def. 8080]
    F -. build-time .-> B
    B --> M[(MySQL SolicitudPermisos<br/>lectura/escritura)]
    B --> R[(SQL Server Reportes<br/>solo lectura)]
    B --> E[(SQL Server UnoEE<br/>solo lectura)]
    B --> S3[(AWS S3 adjuntos)]
    B --> H[festivos.com.co API]
    F -->|VITE_API_DESEMPENO_URL| D[Microservicio Desempeño :3040 ❓]
```

| Dato | Valor |
|---|---|
| Repo | `https://github.com/SistemaAlimentadorOriental6/solicitud-permisos-v3` (rama `main`; hoy el repo es **público** ✅) |
| URL producción | `https://solicitud-permisos.sao6.com.co` 📖 (aparece en `vite.config.ts` → `allowedHosts`) |
| Ruta en servidor | `/var/www/operaciones/solicitud-permisos-v3` 📖 |
| Procesos PM2 | `solicitud_permisos_back`, `solicitud_permisos_front` (puerto **3047**) 📖 |
| Runner CI | self-hosted `[Linux, X64]` |
| Docs técnicas | [`backend.md`](./backend.md), [`frontend.md`](./frontend.md) |

> **Importante:** el frontend es **estático en cuanto a configuración**: `VITE_API_BASE_URL` se "hornea" al compilar. Cambiarla en el `.env` sin recompilar **no hace nada**.

### Datos que el repo NO contiene (completar una sola vez) ❓

Mientras esta tabla tenga celdas vacías, el runbook **no es autosuficiente**.

| Dato | Valor |
|---|---|
| Hostname/IP del servidor de producción | |
| Quién tiene SSH y cómo se solicita | |
| Proxy inverso (nginx/IIS/otro): archivo de configuración y certificado TLS | |
| Host/puerto del MySQL `SolicitudPermisos` y quién lo administra | |
| Host de los SQL Server `Reportes` y `UnoEE` y si requieren VPN/red interna | |
| Nombre del bucket S3 y cuenta/IAM AWS | |
| Nombre del servicio del runner de GitHub en el servidor | |
| Dónde viven las contraseñas (gestor de secretos) | |
| URL/repo del microservicio de Desempeño (puerto 3040) | |
| Dónde se guardan los respaldos hoy (si existen) | |

---

## 1. Requisitos

| Herramienta | Versión | Nota |
|---|---|---|
| Node.js | 20 (CI). ✅ también compila con 22 | |
| pnpm | 9 (CI). ✅ funciona con 10 usando `--frozen-lockfile` | El lockfile es v9.0 |
| Go | 1.24 ✅ (probado 1.24.7) | |
| PM2 | cualquiera reciente | Solo en servidor |
| Git | | |
| Cliente MySQL (`mysql`, `mysqldump`) | | Para esquema y respaldos |
| GitHub CLI `gh` | | Para accesos (sección 8) |

Acceso de red necesario: MySQL, los dos SQL Server, AWS S3 (opcional en dev) y `www.festivos.com.co` (opcional).

---

## 2. Instalar el proyecto

### 2.1 Clonar e instalar dependencias ✅

```bash
git clone https://github.com/SistemaAlimentadorOriental6/solicitud-permisos-v3.git
cd solicitud-permisos-v3
pnpm install --frozen-lockfile
cd backend && go mod download && cd ..
```

### 2.2 Variables de entorno del frontend

```bash
cp .env.example .env
```

| Variable | Obligatoria | Uso |
|---|---|---|
| `VITE_API_BASE_URL` | Sí (por defecto `http://localhost:8080`) | URL del backend Go |
| `VITE_API_DESEMPENO_URL` | Sí si usas Desempeño (por defecto `http://localhost:3040`) | **No está en `.env.example` ni en el CI** (hueco G-02) |

### 2.3 Variables de entorno del backend (`backend/.env`)

Crea `backend/.env`. **Usa estos nombres exactos** (los que lee `internal/config/config.go`):

```dotenv
SERVER_HOST=0.0.0.0
SERVER_PORT=8080

# SQL Server "Reportes" (solo lectura)
DB_HOST=
DB_PORT=1433
DB_DATABASE=
DB_USER=
DB_PASSWORD=

# SQL Server "UnoEE" (solo lectura)
UNOEE_HOST=
UNOEE_PORT=1433
UNOEE_DATABASE=
UNOEE_USER=
UNOEE_PASSWORD=

# MySQL "SolicitudPermisos" (lectura/escritura)
DBPERMISOS_HOST=
SP_PORT=3306
DBPERMISOS_NAME=
DBPERMISOS_USER=
DBPERMISOS_PASSWORD=

JWT_SECRET=            # largo y aleatorio: openssl rand -hex 32
JWT_EXPIRATION_HOURS=24

# Opcionales (si faltan, esa función se desactiva)
AWS_ACCESS_KEY_ID=
AWS_SECRET_ACCESS_KEY=
AWS_STORAGE_BUCKET_NAME=
AWS_S3_REGION_NAME=
FESTIVOS_API_KEY=
```

> ⚠️ **Cuidado con los nombres de MySQL.** El código lee `DBPERMISOS_HOST/NAME/USER/PASSWORD` y `SP_PORT`, pero el workflow de CI escribe `SP_HOST/SP_DATABASE/SP_USER/SP_PASSWORD` 📖. Ver hueco **G-01**. Hasta resolverlo, verifica el `.env` real del servidor (sección 4.4).

Obligatorias para arrancar: `DB_HOST, DB_DATABASE, DB_USER, DB_PASSWORD, UNOEE_HOST, UNOEE_DATABASE, UNOEE_USER, UNOEE_PASSWORD, JWT_SECRET`. Sin ellas: `variable de entorno requerida 'DB_HOST' no está definida` ✅.

### 2.4 Base de datos MySQL

Crea la base y aplica los scripts de `backend/sql/` **en este orden**:

```bash
mysql -h <host> -u <user> -p -e "CREATE DATABASE SolicitudPermisos CHARACTER SET utf8mb4;"
mysql -h <host> -u <user> -p SolicitudPermisos < backend/sql/fechas_config.sql
mysql -h <host> -u <user> -p SolicitudPermisos < backend/sql/fechas_solicitudes.sql
mysql -h <host> -u <user> -p SolicitudPermisos < backend/sql/cierre_solicitudes.sql
```

`backend/sql/anuncios.sql`: su `CREATE TABLE` ya incluye la columna `tipo`, pero luego hace `ALTER ... ADD COLUMN tipo`, que **falla en una base nueva** (columna duplicada) 📖. En instalación limpia ejecuta solo los dos `CREATE TABLE` (`anuncios_video`, `anuncios_vistas`) y omite el `ALTER`/`CREATE INDEX idx_tipo` del final.

`backend/sql/alter_fechas_area.sql` es una **migración histórica** para bases viejas. **No la ejecutes** en una instalación nueva 📖.

El backend crea solo al arrancar `anuncios_historial_activo` y las columnas `documento_url`/`documento_activo` ✅ (ver `db/db.go`).

> ❌ **Faltan los scripts de 3 tablas:** `usuarios`, `solicitudes_permisos` y `respuestas_rapidas` no tienen DDL en el repo (hueco **G-03**). Una instalación limpia **no es posible** sin un volcado de esquema. Mientras tanto: obtén un `mysqldump --no-data` de producción (sección 6) y aplícalo **antes** de los scripts anteriores.

### 2.5 Arrancar en local

```bash
# Terminal 1 – backend (exige conexión REAL a MySQL + 2 SQL Server; si falla alguna, se detiene)
cd backend && go run ./cmd/main.go

# Terminal 2 – frontend
pnpm run dev
```

Comprobación: `curl http://localhost:8080/health` → `{"status":"ok"}` 📖.

Si el backend se detiene con `lookup <host>: no such host` o `error conectando a Reportes` ✅: no tienes red hacia esa base (¿VPN? ❓).

### 2.6 Verificar que compila (sin necesidad de bases) ✅

```bash
VITE_API_BASE_URL=http://localhost:8080 pnpm run build   # termina en "✔ done"
cd backend && go build -o /tmp/backend ./cmd/main.go      # sin errores
```

Notas verificadas:
- El build muestra *"Could not detect a supported production environment"* (adapter-auto). **Es normal**: producción usa `vite preview`, no un adapter.
- `pnpm run check` hoy **falla con ~24 errores de tipos** ✅ (p. ej. falta `@types/node`, tipos de iconos). El CI **no** lo ejecuta, así que no bloquea el despliegue (hueco G-05).
- Los `.exe` versionados en `backend/` (`main.exe`, `cmd.exe`, `bin/server.exe`) **no se usan** en Linux; ignóralos (G-07).

---

## 3. Desplegar

### 3.1 Despliegue normal (automático)

Cada `push` a `main` ejecuta [`.github/workflows/ci-cd.yml`](../.github/workflows/ci-cd.yml):

1. **build** (en el runner): `pnpm install`, `pnpm run build`, `go build`.
2. **deploy** (mismo runner): actualiza `/var/www/operaciones/solicitud-permisos-v3` con `git reset --hard origin/main`, **regenera ambos `.env` desde GitHub Secrets**, reinstala, recompila y reinicia PM2.

**Antes de hacer push a `main`:**
- [ ] `pnpm run build` y `go build` pasan en tu máquina.
- [ ] Si agregaste una variable nueva: añádela como **Secret** en GitHub **y** como línea `echo ... >> .env` en el workflow (si no, producción no la recibe).
- [ ] Si hay cambio de BD: aplícalo **antes** (el deploy no corre migraciones).
- [ ] Para **no** desplegar (solo docs): incluye `[skip ci]` en el mensaje del commit.

**Seguir el despliegue:** pestaña *Actions* del repo, o:

```bash
gh run list --repo SistemaAlimentadorOriental6/solicitud-permisos-v3 --limit 5
gh run watch --repo SistemaAlimentadorOriental6/solicitud-permisos-v3
```

**Reintentar** un deploy fallido: en *Actions* → run → *Re-run failed jobs*. (No hagas commits vacíos.)

### 3.2 GitHub Secrets requeridos 📖

Settings → Secrets and variables → Actions. El workflow consume:

`VITE_API_BASE_URL`, `SERVER_HOST`, `SERVER_PORT`, `DB_HOST`, `DB_PORT`, `DB_DATABASE`, `DB_USER`, `DB_PASSWORD`, `UNOEE_HOST`, `UNOEE_PORT`, `UNOEE_DATABASE`, `UNOEE_USER`, `UNOEE_PASSWORD`, `SP_HOST`, `SP_PORT`, `SP_DATABASE`, `SP_USER`, `SP_PASSWORD`, `JWT_SECRET`, `JWT_EXPIRATION_HOURS`, `AWS_ACCESS_KEY_ID`, `AWS_SECRET_ACCESS_KEY`, `AWS_STORAGE_BUCKET_NAME`, `AWS_S3_REGION_NAME`, `FESTIVOS_API_KEY`.

Falta `VITE_API_DESEMPENO_URL` (G-02). Ver también G-01 (`SP_*` vs `DBPERMISOS_*`).

### 3.3 Despliegue manual (si Actions no está disponible) 📖

En el servidor, como el usuario dueño de PM2:

```bash
cd /var/www/operaciones/solicitud-permisos-v3
git fetch origin main && git reset --hard origin/main

# Frontend
pnpm install --frozen-lockfile
VITE_API_BASE_URL=<url-del-backend> VITE_API_DESEMPENO_URL=<url-desempeno> pnpm run build
pm2 delete solicitud_permisos_front || true
pm2 start "pnpm run preview" --name solicitud_permisos_front

# Backend (¡arrancar DESDE backend/ para que lea backend/.env!)
cd backend
mkdir -p bin && go build -o ./bin/backend ./cmd/main.go
pm2 delete solicitud_permisos_back || true
pm2 start ./bin/backend --interpreter none --name solicitud_permisos_back
pm2 save
```

> El backend carga `.env` **relativo a su directorio de trabajo** (`config.LoadConfig(".env")`). Si PM2 lo arranca desde la raíz del repo leerá el `.env` del frontend y fallará (G-04).

---

## 4. Revisar que todo funciona (post-despliegue)

Hazlo siempre tras un deploy. Todo debe pasar:

### 4.1 Procesos

```bash
pm2 status                                  # ambos "online", ↺ (reinicios) sin crecer
pm2 describe solicitud_permisos_back        # mira "exec cwd" y "script path" (G-04)
pm2 logs solicitud_permisos_back --lines 50 --nostream
```

### 4.2 Salud

```bash
curl -fsS http://localhost:8080/health      # {"status":"ok"}   (usa SERVER_PORT si es otro)
curl -fsSI http://localhost:3047 | head -1  # HTTP/1.1 200 OK
```

### 4.3 Humo funcional (2 minutos)

1. Abre `https://solicitud-permisos.sao6.com.co` → carga el login.
2. Inicia sesión como **admin** → ves el panel `/admin`.
3. Inicia sesión como **empleado** → ves el dashboard y el formulario de permisos.
4. Admin → *Fechas*: aparecen las fechas de la semana.
5. Adjunta un archivo pequeño en una solicitud de prueba (verifica S3). Bórrala después.

### 4.4 Verificar la configuración real del servidor (resuelve G-01/G-04)

```bash
cd /var/www/operaciones/solicitud-permisos-v3/backend
grep -oE '^[A-Z_]+' .env | sort          # solo NOMBRES, nunca valores
```

Debe contener `DBPERMISOS_HOST`, `DBPERMISOS_NAME`, `DBPERMISOS_USER`, `DBPERMISOS_PASSWORD`. Si solo hay `SP_*`, el backend no conectará a MySQL.

### 4.5 Señales de arranque correcto en los logs

Sin `Error cargando configuración`, `Error inicializando bases de datos` ni `Error inicializando S3`. Mensajes esperables y no graves: `Archivo .env no encontrado…`, `FESTIVOS_API_KEY no configurada…`.

---

## 5. Volver atrás (rollback) 📖

El deploy siempre despliega `origin/main`, así que **revertir = publicar un commit que deshace**:

```bash
git revert <sha-malo>          # o: git revert -m 1 <sha-del-merge>
git push origin main           # dispara el deploy automático
```

Rollback manual urgente (servidor, sin esperar CI):

```bash
cd /var/www/operaciones/solicitud-permisos-v3
git reset --hard <sha-bueno>   # luego repite 3.3
```

Después deja `main` coherente con lo que corre (haz el `git revert` real), o el siguiente deploy reintroduce el fallo.

**Cambios de BD no se revierten con git.** Antes de cualquier migración haz un respaldo (sección 6).

---

## 6. Respaldar

> **Estado actual ❓:** el repo no contiene evidencia de respaldos automáticos. Confirma con quien administra MySQL/AWS. Lo siguiente es el procedimiento **propuesto**; una vez aplicado, anota dónde vive y marca la tabla de la sección 0.

### 6.1 Qué respaldar

| Activo | Dónde está | Criticidad | Cómo |
|---|---|---|---|
| MySQL `SolicitudPermisos` | servidor MySQL ❓ | **Alta** (única fuente de verdad de solicitudes, anuncios, fechas) | `mysqldump` (6.2) |
| Adjuntos | bucket S3 ❓ | Alta | versionado S3 + copia (6.3) |
| `backend/.env` y `.env` del servidor | servidor | Alta | los secretos viven en GitHub Secrets y en el gestor ❓; el `.env` se regenera en cada deploy |
| Código | GitHub | Media | cada clon es copia; considerar espejo |
| Estado PM2 | servidor | Baja | `pm2 save` (guarda lista de procesos) |
| SQL Server `Reportes`/`UnoEE` | sistemas corporativos | — | **No es nuestro**; solo lectura. Lo respalda su dueño |

### 6.2 MySQL

```bash
# Esquema + datos, consistente, sin bloquear
mysqldump -h <host> -u <user> -p --single-transaction --routines --triggers \
  --default-character-set=utf8mb4 SolicitudPermisos \
  | gzip > solicitudpermisos_$(date +%Y%m%d_%H%M).sql.gz

# Solo esquema (necesario para G-03 / instalaciones limpias)
mysqldump -h <host> -u <user> -p --no-data SolicitudPermisos > esquema.sql
```

Frecuencia propuesta: diario, retención 30 días, **más** uno manual antes de cada migración. Guarda copias **fuera del servidor** de la app.

### 6.3 S3

Activa *Bucket Versioning* y, si procede, replicación o `aws s3 sync s3://<bucket> <destino>`. Prefijos usados: `permisos/{cedula}/…` y `anuncios/{cedula}/…`.

### 6.4 Probar el respaldo

Un respaldo que nunca se restauró **no cuenta**. Una vez al mes ejecuta 7.1 en una base de prueba.

---

## 7. Restaurar

### 7.1 MySQL (siempre a una base nueva primero)

```bash
mysql -h <host> -u <user> -p -e "CREATE DATABASE SolicitudPermisos_restore CHARACTER SET utf8mb4;"
gunzip -c solicitudpermisos_YYYYMMDD_HHMM.sql.gz | mysql -h <host> -u <user> -p SolicitudPermisos_restore
mysql -h <host> -u <user> -p SolicitudPermisos_restore -e "SELECT COUNT(*) FROM solicitudes_permisos; SELECT COUNT(*) FROM usuarios;"
```

Para sustituir producción (ventana acordada):
1. `pm2 stop solicitud_permisos_back`
2. Respaldo del estado actual (6.2) — por si el restaurado es peor.
3. Restaura sobre `SolicitudPermisos` (o cambia `DBPERMISOS_NAME` y redeploya).
4. `pm2 start solicitud_permisos_back` y repite la sección 4.

### 7.2 S3

Con versionado: restaura la versión previa del objeto (consola AWS o `aws s3api list-object-versions` / `copy-object`).

### 7.3 Servidor perdido (reconstrucción total) 📖

1. Servidor Linux con Node 20, pnpm 9, Go 1.24, PM2, Git ❓ (+ proxy/TLS ❓).
2. Registrar el runner self-hosted en el repo (Settings → Actions → Runners → *New self-hosted runner*; etiquetas `Linux`, `X64`).
3. Restaurar MySQL (7.1). Los SQL Server y S3 no cambian.
4. Verificar que los **Secrets** siguen en GitHub (sección 3.2).
5. Hacer un push a `main` (o *Re-run*) → el deploy clona, construye y arranca.
6. `pm2 startup` y `pm2 save` para que sobreviva a reinicios del servidor ❓ (el workflow solo hace `pm2 save`).
7. Sección 4 completa.

---

## 8. Dar y quitar accesos

Organización GitHub: `SistemaAlimentadorOriental6`. **Principio:** mínimo privilegio y un solo dueño por acceso; todo alta/baja se anota en el registro (8.5).

### 8.1 Roles

| Rol | Permiso en repo | Para quién |
|---|---|---|
| `read` | Ver código/issues | Auditoría, consulta |
| `triage` | Gestionar issues | Soporte |
| `write` (`push`) | Push a ramas (ver 8.4: `main` despliega) | Desarrolladores |
| `maintain` | Gestionar repo sin ajustes sensibles | Líder técnico |
| `admin` | Todo, incl. **Secrets**, runners y colaboradores | 2 personas máximo |

### 8.2 Dar acceso (GitHub)

```bash
# 1. Invitar a la organización (si aún no es miembro)
gh api -X PUT orgs/SistemaAlimentadorOriental6/memberships/<usuario> -f role=member

# 2. Dar permiso en el repo
gh api -X PUT repos/SistemaAlimentadorOriental6/solicitud-permisos-v3/collaborators/<usuario> -f permission=push

# 3. Verificar
gh api repos/SistemaAlimentadorOriental6/solicitud-permisos-v3/collaborators --jq '.[] | "\(.login)\t\(.role_name)"'
```

Alternativa por UI: repo → Settings → Collaborators and teams → *Add people*. La persona debe **aceptar la invitación** (correo) y tener **2FA activo**.

### 8.3 Quitar acceso (ante salida de la persona: mismo día)

```bash
gh api -X DELETE repos/SistemaAlimentadorOriental6/solicitud-permisos-v3/collaborators/<usuario>
gh api -X DELETE orgs/SistemaAlimentadorOriental6/memberships/<usuario>   # si sale de la organización
```

Y además, porque GitHub no es el único acceso:

- [ ] **Servidor:** quitar su clave SSH de `~/.ssh/authorized_keys` y su usuario ❓.
- [ ] **PM2/runner:** si tuvo acceso al servidor, ya vio los `.env`.
- [ ] **Si tuvo `admin` o acceso al servidor → rotar** `JWT_SECRET`, contraseñas de BD (MySQL, SQL Server, UnoEE) y claves AWS/Festivos. Actualiza los **Secrets** y redeploya (esto invalida las sesiones activas).
- [ ] **AWS:** desactivar su usuario/clave IAM ❓.
- [ ] **MySQL / SQL Server:** quitar su usuario de BD ❓.
- [ ] Revocar sus PAT/claves SSH personales de GitHub (ya no entran al repo, pero verifica *Settings → Deploy keys* y *Actions → Runners*).
- [ ] Anotar la baja en 8.5.

### 8.4 Reglas del repo ⚠️

- `main` **despliega a producción al hacer push** 📖. Recomendado: *branch protection* en `main` (PR obligatorio + 1 aprobación) — comprobar si existe: Settings → Branches ❓.
- El repo es **público** ✅: el código es visible para cualquiera. Los Secrets no, **pero** nunca pegues credenciales en código/commits. Las claves de admin del login (`codigosAdmin` en `backend/handlers/auth.go`) **sí están expuestas** en el código (G-10).
- Solo `admin` ve y edita Secrets.

### 8.5 Registro de accesos

| Fecha | Persona | Acción (alta/baja/cambio de rol) | Rol/recursos | Autorizó | Hecho por |
|---|---|---|---|---|---|
| | | | | | |

### 8.6 Administradores de la aplicación (no es GitHub)

El login de admin depende de **dos** cosas: el `codigo` en la lista `codigosAdmin` del código **y** una fila en la tabla MySQL `usuarios` 📖. Agregar un administrador requiere un **cambio de código + deploy** y un `INSERT` en `usuarios` (columnas: `codigo, usuario, nombre_completo, documento, cargo, area`). Quitar uno: borrar/inactivar su fila en `usuarios` (efecto inmediato) y quitar el código de la lista en el siguiente deploy.

---

## 9. Problemas frecuentes

| Síntoma | Causa probable | Qué hacer |
|---|---|---|
| Backend no arranca: `variable de entorno requerida 'X'` ✅ | Falta variable en `backend/.env`, o PM2 arrancó desde otro directorio | 4.4; relanzar desde `backend/` |
| `error conectando a Reportes/UNOEE/SolicitudPermisos` ✅ | Sin red/credenciales a esa BD | `telnet`/`nc` al host:puerto desde el servidor; revisar Secrets |
| MySQL falla pero SQL Server no | Nombres `SP_*` vs `DBPERMISOS_*` (G-01) | 4.4 |
| Frontend llama a `localhost:8080` en producción | `VITE_API_BASE_URL` no estaba al compilar | Recompilar con la variable (3.3) |
| Pantalla de desempeño vacía / error | `VITE_API_DESEMPENO_URL` no definida → `localhost:3040` (G-02) | Definirla y recompilar |
| 401 en todas las llamadas tras un deploy | `JWT_SECRET` cambió | Normal: reiniciar sesión |
| No se pueden subir adjuntos | Faltan claves AWS (S3 se desactiva en silencio) | Revisar `AWS_*` |
| `Blocked request. This host is not allowed` en el front | Dominio nuevo no está en `preview.allowedHosts` (`vite.config.ts`) | Añadirlo y redeploy |
| Deploy rojo en "Reiniciar con PM2" | Binario no encontrado (G-04) | `pm2 describe` y 3.3 |
| Fechas de la semana no se generan | El cron corre cada minuto en zona `America/Bogota`; revisar `fechas_config` | Logs del backend |

---

## 10. Cómo mantener este documento

1. Cada vez que alguien se atasque → fila nueva en [`simulacro-y-huecos.md`](./simulacro-y-huecos.md).
2. Se corrige **este archivo** (o el workflow/código) y la fila pasa a *Cerrado* con la fecha y el commit.
3. Cada trimestre, o tras cambios de infraestructura: repetir el simulacro con alguien nuevo.
