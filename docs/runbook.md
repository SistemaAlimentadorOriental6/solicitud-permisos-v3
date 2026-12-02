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
| GitHub CLI `gh` | | Para accesos (§8). Autenticar con `gh auth login`; para §8 el token necesita scope `admin:org` (`gh auth refresh -s admin:org`) y ser **owner** de la organización |
| `openssl`, `nc` | | Para generar `JWT_SECRET` (§2.3) y probar puertos (§9). Sin `nc`: `bash -c '</dev/tcp/HOST/PUERTO' && echo abierto` |
| AWS CLI | | Solo para respaldo/restauración de S3 (§6.3, §7.2); necesita credenciales IAM ❓ |
| Sistema operativo | | Servidor y desarrollo: Linux/macOS. En Windows usa WSL; los `.exe` del repo no se usan (G-07) ❓ confirmar |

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
| `VITE_API_BASE_URL` | **Producción: sí** (se hornea al compilar). Desarrollo: opcional (por defecto `http://localhost:8080`) | URL pública del backend Go ❓ (valor de producción: ver §0) |
| `VITE_API_DESEMPENO_URL` | Sí si usas Desempeño (por defecto `http://localhost:3040`) | **No está en `.env.example` ni en el CI** (hueco G-02) |

### 2.3 Variables de entorno del backend (`backend/.env`)

Crea el archivo **`backend/.env`** (dentro de `backend/`, no en la raíz: son dos `.env` distintos, el de la raíz es solo del frontend). Los valores reales los entrega el administrador del servidor por canal seguro ❓ (nunca por chat abierto ni por el repo). **Usa estos nombres exactos** (los que lee `internal/config/config.go`):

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
# OJO: el puerto de MySQL se llama SP_PORT (sí, con prefijo SP_), el resto DBPERMISOS_*
DBPERMISOS_HOST=
SP_PORT=3306
DBPERMISOS_NAME=
DBPERMISOS_USER=
DBPERMISOS_PASSWORD=

# Genera uno con: openssl rand -hex 32   (los comentarios van en línea aparte)
JWT_SECRET=
JWT_EXPIRATION_HOURS=24

# Opcionales (si faltan, esa función se desactiva)
AWS_ACCESS_KEY_ID=
AWS_SECRET_ACCESS_KEY=
AWS_STORAGE_BUCKET_NAME=
AWS_S3_REGION_NAME=
FESTIVOS_API_KEY=
```

> ⚠️ **Cuidado con los nombres de MySQL.** El código lee `DBPERMISOS_HOST/NAME/USER/PASSWORD` y `SP_PORT`, pero el workflow de CI escribe `SP_HOST/SP_DATABASE/SP_USER/SP_PASSWORD` 📖. Ver hueco **G-01**. Hasta resolverlo, verifica el `.env` real del servidor (sección 4.4).

**Qué variable apunta a qué base:**

| Prefijo | Base de datos | Tipo |
|---|---|---|
| `DB_*` | **Reportes** (el nombre no lo dice) | SQL Server, solo lectura |
| `UNOEE_*` | UnoEE | SQL Server, solo lectura |
| `DBPERMISOS_*` y `SP_PORT` | SolicitudPermisos | MySQL, lectura/escritura |

**Reglas de carga (✅ verificadas con `godotenv` v1.5.1):** si una variable ya existe en el entorno del proceso, **gana sobre el `.env`**; si una variable aparece dos veces en el `.env`, **gana la última**.

Obligatorias para arrancar según `config.go`: `DB_HOST, DB_DATABASE, DB_USER, DB_PASSWORD, UNOEE_HOST, UNOEE_DATABASE, UNOEE_USER, UNOEE_PASSWORD, JWT_SECRET`. Sin ellas: `variable de entorno requerida 'DB_HOST' no está definida` ✅. **`DBPERMISOS_*` no está en esa lista pero es obligatoria de hecho**: sin ellas el backend termina en `Error inicializando bases de datos` (§2.5).

### 2.4 Base de datos MySQL

Necesitas un usuario MySQL con `CREATE`, `ALTER`, `INDEX`, `INSERT`, `SELECT` sobre la base (pídelo al administrador de MySQL ❓). Si el volcado de esquema/datos de producción (G-03) **ya contiene** las tablas `fechas_*`, `anuncios_*` y `cierre_solicitudes`, **no ejecutes los scripts de `backend/sql/`**: solo restaura el volcado (§7.1).

Si partes de cero, crea la base y aplica los scripts de `backend/sql/` **en este orden**:

```bash
mysql -h <host> -u <user> -p -e "CREATE DATABASE SolicitudPermisos CHARACTER SET utf8mb4;"
mysql -h <host> -u <user> -p SolicitudPermisos < backend/sql/fechas_config.sql
mysql -h <host> -u <user> -p SolicitudPermisos < backend/sql/fechas_solicitudes.sql
mysql -h <host> -u <user> -p SolicitudPermisos < backend/sql/cierre_solicitudes.sql
```

`backend/sql/anuncios.sql`: su `CREATE TABLE` ya incluye la columna `tipo`, pero luego hace `ALTER ... ADD COLUMN tipo`, que **falla en una base nueva** (columna duplicada) 📖. En instalación limpia ejecuta solo hasta el final de `anuncios_vistas`, es decir, quita las dos sentencias del final con `ALTER`/`CREATE INDEX`:

```bash
mysql -h <host> -u <user> -p SolicitudPermisos < <(grep -v -E '^(ALTER TABLE anuncios_video ADD COLUMN tipo|CREATE INDEX idx_tipo)' backend/sql/anuncios.sql)
```

`backend/sql/alter_fechas_area.sql` es una **migración histórica** para bases viejas. **No la ejecutes** en una instalación nueva 📖.

El backend crea solo al arrancar `anuncios_historial_activo` y las columnas `documento_url`/`documento_activo` ✅ (ver `db/db.go`).

> ❌ **Faltan los scripts de 3 tablas:** `usuarios`, `solicitudes_permisos` y `respuestas_rapidas` no tienen DDL en el repo (hueco **G-03**). Una instalación limpia **no es posible** sin un volcado de esquema. Mientras tanto: obtén un `mysqldump --no-data` de producción (sección 6) y aplícalo **antes** de los scripts anteriores.

#### Primer usuario administrador

Sin al menos un admin no puedes entrar al panel. Elige un `codigo` **de la lista fija** de `backend/handlers/auth.go` (`9999, 0000, 1303, 0101, 7654, 6666, 5090`) y crea la fila; la **contraseña es la cédula** (`documento`):

```sql
INSERT INTO usuarios (codigo, usuario, nombre_completo, documento, cargo, area)
VALUES ('9999', 'admin.prueba', 'Admin de Prueba', '<cedula-de-prueba>', 'Administrador', 'operaciones');
```

(`area`: `operaciones` o `mantenimiento` 📖; columnas según `docs/backend.md §7`, el esquema real está pendiente en G-03.) Los **empleados no se crean aquí**: salen de SQL Server (`UnoEE`/`Reportes`), de solo lectura.

### 2.5 Arrancar en local

```bash
# Terminal 1 – backend (exige conexión REAL a MySQL + 2 SQL Server; si falla alguna, se detiene)
cd backend && go run ./cmd/main.go

# Terminal 2 – frontend
pnpm run dev
```

Comprobación:
- `curl http://localhost:8080/health` → `{"status":"ok"}`. ✅ **Esto solo prueba que el proceso escucha** (el handler devuelve `ok` fijo, no consulta las bases).
- Abre la URL que imprime `pnpm run dev` (normalmente `http://localhost:5173`). En el login escribe `codigo` y `cedula`: un login correcto es la prueba real de que las bases responden.
- El aviso `Archivo .env no encontrado` solo es aceptable si las variables llegan por el entorno del proceso; en desarrollo normal significa que **no estás en `backend/`**.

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

1. **build** (en el runner): `pnpm install`, `pnpm run build`, `go build`. Solo **valida**: su resultado no se usa después.
2. **deploy** (mismo runner): actualiza `/var/www/operaciones/solicitud-permisos-v3` con `git reset --hard origin/main`, **añade al final de ambos `.env` los valores de GitHub Secrets** (`>>`, no los reescribe: el archivo crece en cada deploy; como gana la última aparición ✅, el valor nuevo se impone, pero una variable que quites del workflow **sigue en el `.env`**), reinstala, **vuelve a compilar** y reinicia PM2.

> ⚠️ El deploy hace `pm2 delete` **antes** de `pm2 start`. Si algo falla entre ambos, **producción queda caída** sin proceso. Si pasa: sección 3.3 para levantarlo a mano y §5 si el problema es el commit.
> ⚠️ El CI usa `pnpm install` sin `--frozen-lockfile`; tu máquina (§2.1) sí lo usa. Un `pnpm-lock.yaml` desactualizado pasa en el CI y falla en local.

**Cómo se llega a `main`:** rama de trabajo → Pull Request → revisión de otra persona → *merge*. El *merge* **es** el push que despliega. (Que `main` esté protegido para obligar esto es G-11 ❓; si no lo está, el push directo también despliega.)

**Antes de hacer push a `main`:**
- [ ] `pnpm run build` y `go build` pasan en tu máquina.
- [ ] Si agregaste una variable nueva: añádela como **Secret** en GitHub **y** como línea `echo ... >> .env` en el workflow (si no, producción no la recibe).
- [ ] Si hay cambio de BD: aplícalo **antes** (el deploy no corre migraciones).
- [ ] Para **no** desplegar (solo docs): incluye `[skip ci]` en el mensaje del commit (en un merge de PR, en el mensaje del *merge commit*).

**Seguir el despliegue:** pestaña *Actions* del repo, o:

```bash
gh run list --repo SistemaAlimentadorOriental6/solicitud-permisos-v3 --limit 5
gh run watch --repo SistemaAlimentadorOriental6/solicitud-permisos-v3
```

**Reintentar** un deploy fallido: en *Actions* → run → *Re-run failed jobs*. Ojo: el job hace `git reset --hard origin/main`, así que **despliega el `main` de ahora, no el commit de ese run**. (No hagas commits vacíos.)

### 3.2 GitHub Secrets requeridos 📖

Settings → Secrets and variables → Actions. El workflow consume:

`VITE_API_BASE_URL`, `SERVER_HOST`, `SERVER_PORT`, `DB_HOST`, `DB_PORT`, `DB_DATABASE`, `DB_USER`, `DB_PASSWORD`, `UNOEE_HOST`, `UNOEE_PORT`, `UNOEE_DATABASE`, `UNOEE_USER`, `UNOEE_PASSWORD`, `SP_HOST`, `SP_PORT`, `SP_DATABASE`, `SP_USER`, `SP_PASSWORD`, `JWT_SECRET`, `JWT_EXPIRATION_HOURS`, `AWS_ACCESS_KEY_ID`, `AWS_SECRET_ACCESS_KEY`, `AWS_STORAGE_BUCKET_NAME`, `AWS_S3_REGION_NAME`, `FESTIVOS_API_KEY`.

Son **repository secrets** (Settings → Secrets and variables → Actions). Los valores **no se pueden leer** una vez guardados: consulta el gestor de contraseñas ❓.

Falta `VITE_API_DESEMPENO_URL` (G-02). **Mientras G-01 no se resuelva, crea los dos juegos** (`SP_HOST/DATABASE/USER/PASSWORD` para el workflow y asegúrate de que `DBPERMISOS_*` llegue al `.env` del servidor por otra vía) y verifica con §4.4.

El clon del servidor usa el `GITHUB_TOKEN` automático de la ejecución (se guarda en el `.git/config` del servidor); si el repo pasa a privado, ese token necesita permiso de lectura.

### 3.3 Despliegue manual (si Actions no está disponible) 📖

En el servidor (acceso SSH ❓, §0), **como el mismo usuario que creó los procesos PM2** (otro usuario vería la lista vacía). Necesitas antes los dos `.env` creados según §2.2 y §2.3 (el de la raíz y `backend/.env`):

```bash
cd /var/www/operaciones/solicitud-permisos-v3
git fetch origin main && git reset --hard origin/main   # descarta cambios locales sin avisar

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
pm2 save                      # guarda también el front arrancado antes
# Una sola vez por servidor: pm2 startup  (imprime un comando con sudo: cópialo y ejecútalo)
```

Este procedimiento **difiere a propósito del CI** en el directorio de arranque del backend (G-04).

> El backend carga `.env` **relativo a su directorio de trabajo** (`config.LoadConfig(".env")`). Si PM2 lo arranca desde la raíz del repo leerá el `.env` del frontend y fallará (G-04).

---

## 4. Revisar que todo funciona (post-despliegue)

Hazlo siempre tras un deploy. Todo debe pasar. Si algo falla: §9 para el síntoma y §5 si el culpable es el último commit; avisa a ❓ (anota aquí a quién).

El puerto del backend es `SERVER_PORT` del `backend/.env` (defecto 8080); lo ves con `grep '^SERVER_PORT' backend/.env`.

### 4.1 Procesos

```bash
pm2 status                                  # ambos "online", ↺ (reinicios) sin crecer
pm2 describe solicitud_permisos_back        # mira "exec cwd" y "script path" (G-04)
pm2 logs solicitud_permisos_back --lines 50 --nostream
```

### 4.2 Salud

```bash
curl -fsS http://localhost:8080/health      # {"status":"ok"}  → SOLO prueba que el proceso escucha, no las bases
curl -fsSI http://localhost:3047 | head -1  # HTTP/1.1 200 OK  ✅ (con otro Host da 403: es normal, ver allowedHosts)
```

### 4.3 Humo funcional (2 minutos)

1. Abre `https://solicitud-permisos.sao6.com.co` → carga el login.
2. Inicia sesión como **admin** (campos del login: `codigo` y `cedula`) → ves el panel `/admin`. Usa un usuario admin de prueba dedicado ❓.
3. Inicia sesión como **empleado** de prueba ❓ (un empleado real activo en UnoEE) → ves el dashboard y el formulario de permisos.
4. Admin → *Fechas*: aparecen las fechas de la semana.
5. Solo si hay un usuario de pruebas dedicado: crea una solicitud con un adjunto pequeño (verifica S3). En producción esto crea datos reales visibles para quien gestiona las solicitudes: avisa antes y bórrala desde el panel admin (botón eliminar de la solicitud 📖) o con `DELETE FROM solicitudes_permisos WHERE id=<id>`.

### 4.4 Verificar la configuración real del servidor (resuelve G-01/G-04)

```bash
cd /var/www/operaciones/solicitud-permisos-v3/backend
cut -d= -f1 .env | grep -E '^[A-Z0-9_]+$' | sort | uniq -c   # solo NOMBRES, nunca valores; un 2 o más = línea duplicada
```

Por el `>>` del workflow (§3.1) es normal ver nombres repetidos: gana la última. Debe contener `DBPERMISOS_HOST`, `DBPERMISOS_NAME`, `DBPERMISOS_USER`, `DBPERMISOS_PASSWORD`. Si solo hay `SP_*`, el backend no conectará a MySQL, **salvo** que `DBPERMISOS_*` esté en el entorno del proceso PM2 (`pm2 env <id>` lo muestra), porque el entorno gana sobre el archivo ✅.

### 4.5 Señales de arranque correcto en los logs

Sin `Error cargando configuración`, `Error inicializando bases de datos` ni `Error inicializando S3`. Mensaje esperable y no grave: `FESTIVOS_API_KEY no configurada…`. **Ojo:** `Archivo .env no encontrado…` en producción **no** es normal: indica que PM2 arrancó el backend desde un directorio sin `.env` (G-04); solo es aceptable si todas las variables vienen del entorno de PM2.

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
| `backend/.env` y `.env` del servidor | servidor | Alta | los secretos viven en GitHub Secrets (no legibles) y en el gestor ❓; el workflow **añade** al `.env` en cada deploy (§3.1), así que el archivo del servidor puede tener líneas históricas |
| Código | GitHub | Media | cada clon es copia; considerar espejo |
| Estado PM2 | servidor | Baja | `pm2 save` (guarda lista de procesos) |
| SQL Server `Reportes`/`UnoEE` | sistemas corporativos | — | **No es nuestro**; solo lectura. Lo respalda su dueño |

### 6.2 MySQL

Para que sea automático, guarda las credenciales en un archivo de opciones (nada de `-p` interactivo), solo legible por su dueño:

```bash
install -m 600 /dev/null ~/.mysql-backup.cnf
cat > ~/.mysql-backup.cnf <<'EOF'
[client]
host=<host>
user=<usuario-con-SELECT,SHOW VIEW,TRIGGER,EVENT>
password=<contraseña>
EOF
```

```bash
# Esquema + datos, consistente, sin bloquear (requiere tablas InnoDB para --single-transaction)
set -o pipefail   # si mysqldump falla, el comando falla (si no, queda un .gz vacío "válido")
F=/ruta/respaldos/solicitudpermisos_$(date +%Y%m%d_%H%M).sql.gz
mysqldump --defaults-extra-file=$HOME/.mysql-backup.cnf --single-transaction --routines --triggers \
  --default-character-set=utf8mb4 SolicitudPermisos | gzip > "$F" && gzip -t "$F" && echo OK

# Retención 30 días, y ejemplo de crontab (diario 02:00):  0 2 * * * /ruta/backup.sh >> /var/log/backup-permisos.log 2>&1
find /ruta/respaldos -name 'solicitudpermisos_*.sql.gz' -mtime +30 -delete

# Solo esquema (necesario para G-03 / instalaciones limpias)
mysqldump --defaults-extra-file=$HOME/.mysql-backup.cnf --no-data SolicitudPermisos > /ruta/FUERA-DEL-REPO/esquema.sql
```

Frecuencia propuesta: diario, retención 30 días, **más** uno manual antes de cada migración. Guarda copias **fuera del servidor** de la app. Los volcados contienen datos personales (cédulas, descripciones de permisos): nunca en el repo (es público), con acceso restringido y, idealmente, cifrados. El host de MySQL está en `DBPERMISOS_HOST` del `backend/.env` del servidor (§4.4).

### 6.3 S3

Activa el versionado (requiere AWS CLI e IAM con permiso sobre el bucket): `aws s3api put-bucket-versioning --bucket <bucket> --versioning-configuration Status=Enabled`. Si procede añade replicación o copia con replicación o `aws s3 sync s3://<bucket> <destino>` (destino cifrado y restringido: son adjuntos de permisos, posiblemente médicos). Prefijos usados 📖: `permisos/{cedula}/…` y `anuncios/{cedula}/…`.

### 6.4 Probar el respaldo

Un respaldo que nunca se restauró **no cuenta**. Una vez al mes, **la persona responsable del respaldo ❓ (anotar nombre)** ejecuta 7.1 en una base de prueba. Éxito = los conteos de `solicitudes_permisos` y `usuarios` coinciden con los de producción en la fecha del respaldo.

---

## 7. Restaurar

### 7.1 MySQL (siempre a una base nueva primero)

```bash
mysql -h <host> -u <user> -p -e "CREATE DATABASE SolicitudPermisos_restore CHARACTER SET utf8mb4;"
gunzip -c solicitudpermisos_YYYYMMDD_HHMM.sql.gz | mysql -h <host> -u <user> -p SolicitudPermisos_restore
mysql -h <host> -u <user> -p SolicitudPermisos_restore -e "SELECT COUNT(*) FROM solicitudes_permisos; SELECT COUNT(*) FROM usuarios;"
```

Para sustituir producción: acuerda una **ventana con quien gestiona las solicitudes ❓** (la app queda sin API) y avisa a los usuarios. **No hagas push a `main` durante la restauración**: el deploy haría `pm2 delete` + `start` y reiniciaría el backend a mitad del proceso.

1. `pm2 stop solicitud_permisos_back`
2. Respaldo del estado actual (6.2) — por si el restaurado es peor.
3. Restaura (recrea la base para no dejar tablas posteriores al respaldo):
   ```bash
   mysql --defaults-extra-file=$HOME/.mysql-backup.cnf -e "DROP DATABASE SolicitudPermisos; CREATE DATABASE SolicitudPermisos CHARACTER SET utf8mb4;"
   gunzip -c solicitudpermisos_YYYYMMDD_HHMM.sql.gz | mysql --defaults-extra-file=$HOME/.mysql-backup.cnf --default-character-set=utf8mb4 SolicitudPermisos
   ```
   (Necesita un usuario con `DROP`/`CREATE`. En un MySQL gestionado esto puede estar prohibido ❓: entonces restaura a una base nueva y cambia el nombre de base en el `.env`.)
4. `pm2 start solicitud_permisos_back` y repite la sección 4.

Alternativa sin tocar la base original: restaura en `SolicitudPermisos_restore`, cambia **`DBPERMISOS_NAME`** en `backend/.env` y `pm2 restart solicitud_permisos_back --update-env`. Para que el cambio sobreviva al siguiente deploy, actualiza también el Secret que alimenta ese valor (hoy `SP_DATABASE`, ver G-01).

### 7.2 S3

Con versionado: `aws s3api list-object-versions --bucket <bucket> --prefix permisos/<cedula>/` para ver versiones. Si el objeto fue borrado, existe un *delete marker*: bórralo con `aws s3api delete-object --bucket <bucket> --key <key> --version-id <id-del-marker>`. Si fue sobrescrito, `aws s3api copy-object --bucket <bucket> --key <key> --copy-source "<bucket>/<key>?versionId=<id-bueno>"`.

### 7.3 Servidor perdido (reconstrucción total) 📖

1. Servidor Linux con Node 20, pnpm 9, Go 1.24, PM2, Git ❓ (+ proxy/TLS ❓).
2. Crear `/var/www/operaciones` con permisos de escritura para el usuario del runner, y DNS/TLS/proxy ❓. Registrar el runner self-hosted en el repo (Settings → Actions → Runners → *New self-hosted runner*; etiquetas `Linux`, `X64`).
3. Restaurar MySQL desde el **volcado** (7.1 con base vacía), **no** con los scripts de `backend/sql/`. Los SQL Server y S3 no cambian. Prioridad: BD primero, luego app. Objetivos de recuperación (RPO/RTO) ❓ a definir por el negocio.
4. Verificar que los **Secrets** siguen en GitHub (sección 3.2).
5. Hacer un push a `main` (o *Re-run*) → el deploy clona, construye y arranca.
6. `pm2 startup` (imprime un comando con `sudo`: cópialo y ejecútalo) y luego `pm2 save` para que sobreviva a reinicios del servidor ❓ (el workflow solo hace `pm2 save`).
7. Sección 4 completa.

---

## 8. Dar y quitar accesos

Organización GitHub: `SistemaAlimentadorOriental6`. **Principio:** mínimo privilegio y un solo dueño por acceso; todo alta/baja se anota en el registro (8.5).

### 8.1 Roles

| Rol | Permiso en repo | Para quién |
|---|---|---|
| `read` (API: `pull`) | Ver código/issues | Auditoría, consulta |
| `triage` | Gestionar issues | Soporte |
| `write` (API: `push`) | Push a ramas (ver 8.4: `main` despliega) | Desarrolladores |
| `maintain` | Gestionar repo sin ajustes sensibles | Líder técnico |
| `admin` | Todo, incl. **Secrets**, runners y colaboradores | 2 personas máximo |

### 8.2 Dar acceso (GitHub)

Requisito: ser **owner** de la organización y tener `gh` con scope `admin:org` (§1). Quién autoriza cada rol: ❓ (anótalo en §8.5).

```bash
# 1. Invitar a la organización (si aún no es miembro)
gh api -X PUT orgs/SistemaAlimentadorOriental6/memberships/<usuario> -f role=member

# 2. Dar permiso en el repo
gh api -X PUT repos/SistemaAlimentadorOriental6/solicitud-permisos-v3/collaborators/<usuario> -f permission=push

# 3. Verificar (la invitación pendiente NO sale en /collaborators hasta que la acepten)
gh api repos/SistemaAlimentadorOriental6/solicitud-permisos-v3/invitations --jq '.[] | "\(.invitee.login)\t\(.permissions)"'
gh api repos/SistemaAlimentadorOriental6/solicitud-permisos-v3/collaborators --jq '.[] | "\(.login)\t\(.role_name)"'
```

Alternativa por UI: repo → Settings → Collaborators and teams → *Add people*. La persona debe **aceptar la invitación** (correo) y tener **2FA activo**. Comprobar quién NO lo tiene: `gh api 'orgs/SistemaAlimentadorOriental6/members?filter=2fa_disabled' --jq '.[].login'`. El paso 1 se omite si ya es miembro.

El alta de un desarrollador también implica accesos fuera de GitHub (SSH al servidor, usuario MySQL, IAM de AWS, gestor de secretos ❓): pídelos al responsable de cada uno y regístralos en §8.5. Esos accesos se quitan con la lista de §8.3.

### 8.3 Quitar acceso (ante salida de la persona: mismo día)

```bash
# Si la invitación seguía pendiente, el DELETE de arriba NO la cancela:
gh api repos/SistemaAlimentadorOriental6/solicitud-permisos-v3/invitations --jq '.[] | "\(.id)\t\(.invitee.login)"'
gh api -X DELETE repos/SistemaAlimentadorOriental6/solicitud-permisos-v3/invitations/<id>
# Si su acceso venía por un equipo de la organización:
gh api orgs/SistemaAlimentadorOriental6/teams --jq '.[].slug'
gh api -X DELETE orgs/SistemaAlimentadorOriental6/teams/<slug>/memberships/<usuario>
gh api -X DELETE repos/SistemaAlimentadorOriental6/solicitud-permisos-v3/collaborators/<usuario>
gh api -X DELETE orgs/SistemaAlimentadorOriental6/memberships/<usuario>   # si sale de la organización (404 = no era miembro, solo colaborador externo: es normal)
```

Y además, porque GitHub no es el único acceso:

- [ ] **Servidor:** quitar su clave SSH de `~/.ssh/authorized_keys` **en cada cuenta del servidor** a la que tuviera acceso (incluida la que ejecuta PM2/el runner) y su usuario ❓.
- [ ] **Quién pudo ver secretos:** quien tuvo `admin`, acceso al servidor (ve los `.env`) **o `write` sin protección de rama** (puede editar el workflow y exponer los Secrets al disparar un deploy). Para esas personas, **rotar**: `JWT_SECRET`, contraseñas de MySQL, claves AWS y `FESTIVOS_API_KEY`. Orden: (1) cambiar la contraseña/clave en el sistema de origen, (2) actualizar el **Secret**, (3) redeployar, (4) verificar con §4.4 y `pm2 restart solicitud_permisos_back --update-env`. Cambiar `JWT_SECRET` invalida las sesiones activas. Las contraseñas de los SQL Server (`DB_*`, `UNOEE_*`) las rota **su dueño**, no el equipo ❓.
- [ ] **Administrador de la app:** si la persona era admin de la aplicación, aplica §8.6.
- [ ] **AWS:** desactivar su usuario/clave IAM ❓.
- [ ] **MySQL / SQL Server:** quitar su usuario de BD ❓.
- [ ] En el repo revisa: *Settings → Deploy keys*, *Webhooks*, *GitHub Apps* y *Actions → Runners*. Sus PAT y claves SSH personales las gestiona la persona, pero al quitarla del repo dejan de servir para él; en la org, un owner ve los PAT con acceso en *Org Settings → Personal access tokens*.
- [ ] Anotar la baja en 8.5.

### 8.4 Reglas del repo ⚠️

- `main` **despliega a producción al hacer push** 📖. Recomendado: *branch protection* en `main` (PR obligatorio + 1 aprobación) — comprobar si existe: Settings → Branches ❓.
- El repo es **público** ✅: el código es visible para cualquiera. Los Secrets no, **pero** nunca pegues credenciales en código/commits. Las claves de admin del login (`codigosAdmin` en `backend/handlers/auth.go`) **sí están expuestas** en el código (G-10).
- Solo `admin` ve y edita Secrets, **pero** quien tiene `write` puede cambiar el workflow en una rama y, si `main` no está protegido, hacer que un deploy los exponga. Por eso el rol `write` **exige** protección de rama en `main`: Settings → Branches → regla para `main` con PR obligatorio y al menos 1 aprobación. Un *fork* + PR de un tercero no recibe los Secrets.

### 8.5 Registro de accesos

> ⚠️ Este repositorio es público: **no anotes aquí nombres de personas**. Lleva este registro en un lugar privado ❓ (anota cuál) con estas columnas:

| Fecha | Persona | Acción (alta/baja/cambio de rol) | Rol/recursos | Autorizó | Hecho por |
|---|---|---|---|---|---|
| | | | | | |

### 8.6 Administradores de la aplicación (no es GitHub)

El login de admin depende de **dos** cosas: el `codigo` en la lista `codigosAdmin` del código **y** una fila en la tabla MySQL `usuarios` 📖. Agregar un administrador requiere un `codigo` **de la lista fija** y que la fila en `usuarios` tenga ese mismo `codigo` (`/api/me` busca solo por `codigo`; el login también acepta `usuario`, pero un admin con `codigo` distinto entraría y luego `/api/me` fallaría). La **contraseña del admin es su cédula** (`documento`). Ver el `INSERT` de ejemplo en §2.4. Agregar un administrador requiere un **cambio de código + deploy** y un `INSERT` en `usuarios` (columnas: `codigo, usuario, nombre_completo, documento, cargo, area`). Quitar uno: borrar/inactivar su fila en `usuarios` (efecto inmediato) y quitar el código de la lista en el siguiente deploy.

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
