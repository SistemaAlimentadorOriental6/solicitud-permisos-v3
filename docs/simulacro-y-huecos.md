# Simulacro del empleado nuevo y bitácora de huecos

## 1. Para qué sirve

Probar que **alguien que no conoce la app puede desplegarla solo con [`runbook.md`](./runbook.md)**. Si no puede, el problema es el documento, no la persona.

## 2. Protocolo del simulacro

**Participantes:** quien ejecuta (persona nueva, sin contexto) y un/a observador/a.

**Reglas**

1. Quien ejecuta recibe **solo** el enlace al runbook y un entorno **de pruebas** (nunca producción).
2. El observador **no ayuda, no explica, no señala**. Solo cronometra y anota.
3. Un **atasco** es cualquiera de: parar >2 minutos, preguntar algo, adivinar, ejecutar un comando que falla, o pedir un dato que el documento no da.
4. Cada atasco se registra en la tabla de §4 **en el momento**, con el paso del runbook donde ocurrió.
5. Al terminar (o a los 90 min), se corrige el documento. **Nunca** se cierra un hueco con "ya se lo expliqué": solo con un cambio en el runbook, workflow o código, y se cita el commit.
6. Se repite el simulacro con **otra** persona hasta que se complete con **0 atascos nuevos**.

**Qué debe lograr** (criterio de éxito, medible)

- [ ] Instala dependencias y compila (§2).
- [ ] Levanta el sistema contra BD de pruebas (§2.5).
- [ ] Despliega al entorno de prueba (§3.3).
- [ ] Ejecuta la verificación completa (§4) y la interpreta.
- [ ] Hace un respaldo y lo restaura (§6.2, §7.1).
- [ ] Da y quita un acceso de prueba (§8).
- Tiempo objetivo: ____ min · Tiempo real: ____ min

**Plantilla de registro de una sesión**

| Fecha | Ejecuta | Observa | Tiempo | Atascos | ¿Éxito? |
|---|---|---|---|---|---|
| | | | | | |

## 3. Simulacro #0 (ejecutado el 2026-12-02)

No es el simulacro humano que exige §2 (todavía **falta hacerlo**), sino el primer paso: un lector sin contexto —una IA— siguió el repo desde cero en un contenedor Linux limpio y leyó el runbook buscando pasos ambiguos o faltantes.

**Lo ejecutado ✅:** `pnpm install --frozen-lockfile`, `pnpm run build`, `pnpm run check`, `go build`, `go vet`, arranque del binario sin `.env` y con `.env` incompleto.
**Lo que no se pudo ejecutar:** despliegue real con PM2, conexión a las BD y a S3, runner de GitHub, `pnpm test` (requiere Playwright/Chromium), CI. Todo eso quedó marcado 📖 o ❓ en el runbook.

### Prompt para repetir la revisión con IA (lector nuevo)

> Actúa como una persona **nueva** que no conoce este proyecto. Lee `docs/runbook.md` y sigue los pasos literalmente, sin usar conocimiento que el documento no dé. Para cada sección dime: (1) qué pasos faltan, (2) qué es ambiguo (dos lectores razonables harían cosas distintas), (3) qué comando o valor no puedo ejecutar sin pedir información a alguien, (4) qué suposiciones no escritas hay. Devuélvelo como tabla con: sección, problema, qué hueco del documento lo causa y cómo corregirlo. No lo arregles tú: primero lista.

## 4. Bitácora de huecos

Estado: **Abierto** = falta decisión/dato del equipo · **Corregido en doc** = el runbook ya lo explica · **Cerrado** = arreglado en código/workflow y verificado.

| ID | Dónde aparece | Hueco / atasco | Cómo se detectó | Corrección | Estado |
|---|---|---|---|---|---|
| G-01 | Runbook §2.3, §3.2, §4.4 | **El workflow escribe `SP_HOST/SP_DATABASE/SP_USER/SP_PASSWORD` pero `config.go` lee `DBPERMISOS_HOST/NAME/USER/PASSWORD`** (solo `SP_PORT` coincide). Si el servidor no define las `DBPERMISOS_*` por otra vía, MySQL no conecta. | Lectura de `ci-cd.yml` vs `internal/config/config.go` | Runbook usa los nombres del código y añade verificación §4.4. **Falta decidir cuál nombre es el correcto y alinear workflow o código.** | **Abierto** (decisión + cambio de código) |
| G-02 | §2.2, §3.2 | `VITE_API_DESEMPENO_URL` se usa en `api.ts` pero no está en `.env.example` ni en el CI. En producción cae a `http://localhost:3040`. | Búsqueda en `src/` | Documentada en §2.2. **Falta** añadir el Secret y la línea en el workflow, y confirmar la URL real. | **Abierto** |
| G-03 | §2.4 | No existe DDL para `usuarios`, `solicitudes_permisos` ni `respuestas_rapidas`: instalación limpia imposible. | Comparar `docs/backend.md §7` con `backend/sql/` | Runbook indica obtener `mysqldump --no-data`. **Falta** versionar `backend/sql/00_esquema_base.sql`. | **Abierto** |
| G-04 | §3.3, §4.1, §9 | El backend carga `.env` relativo al directorio de trabajo, pero el workflow lo arranca con PM2 desde la **raíz** del repo (`./bin/backend`), mientras compila en `backend/bin/backend` y escribe su `.env` en `backend/`. 📖 Por lectura no cuadra; en producción debe de funcionar de otro modo. | Lectura del workflow + `godotenv.Load(".env")` | Runbook manual arranca desde `backend/`; §4.1 pide `pm2 describe` para ver `exec cwd`. **Falta** confirmar qué pasa realmente en el servidor y alinear el workflow. | **Abierto** (verificar en servidor) |
| G-05 | §2.6 | `pnpm run check` falla con ~24 errores de tipos (falta `@types/node`, tipos de `@hugeicons`). CI no lo ejecuta. | Ejecución ✅ | Documentado. **Falta** arreglar y/o añadir `check` al CI. | **Abierto** (deuda) |
| G-06 | §1 | CI usa pnpm 9 y Node 20; no está fijado en el repo (`engines`/`packageManager`). Compila con pnpm 10 y Node 22 ✅. | Ejecución | Versiones documentadas. | Corregido en doc |
| G-07 | §2.6 | Hay binarios `.exe` de Windows versionados (`backend/main.exe`, `cmd.exe`, `bin/server.exe`, ~58 MB) que no se usan en Linux y no están en `.gitignore`. | `git ls-files` | Runbook indica ignorarlos. **Falta** retirarlos del repo y del `.gitignore`. | **Abierto** (limpieza) |
| G-08 | §2.5 | El backend **no arranca** sin conexión real a las 3 bases (`log.Fatal`); no hay modo local ni mocks. Un nuevo no puede probar sin red/VPN. | Ejecución ✅ (`no such host`) | Documentado en §2.5. **Falta** decidir si se ofrece BD de desarrollo o docker-compose. | **Abierto** (decisión) |
| G-09 | §0, §3, §7.3 | El repo no dice nada de: servidor, proxy inverso/TLS, SSH, MySQL/AWS, `pm2 startup`, dónde están los respaldos. Sin eso un nuevo no puede reconstruir el servidor. | Revisión como lector nuevo | Tabla "Datos que el repo NO contiene" en §0 con ❓. **Falta** que el equipo la llene. | **Abierto** (datos) |
| G-10 | §8.4, §8.6 | Repo **público** y los códigos de administrador (`codigosAdmin`) están en el código fuente en claro (`auth.go`, 2 lugares). Alta de admin requiere deploy. | `gh api` + lectura | Documentado en §8.4/8.6. **Falta** decidir si mover la lista a BD/variable de entorno y si el repo debe ser privado. | **Abierto** (decisión de seguridad) |
| G-11 | §3.1, §8.4 | No está documentado si `main` tiene protección de rama. Un push directo despliega a producción. | Revisión como lector nuevo | Marcado ❓ en §8.4. **Falta** verificar Settings → Branches. | **Abierto** |
| G-12 | §6 | No hay evidencia de respaldos automáticos de MySQL ni versionado de S3. | Revisión como lector nuevo | Procedimiento propuesto §6; marcado ❓. **Falta** confirmar y programar (cron/servicio gestionado). | **Abierto** |
| G-13 | §2.4 | `anuncios.sql` falla en base nueva (`ALTER ... ADD COLUMN tipo` duplicada) y `alter_fechas_area.sql` es migración histórica; los scripts no indican orden ni cuándo usarlos. | Lectura de `backend/sql/` | Orden y advertencias en §2.4. **Falta** renombrar/numerar los scripts. | Corregido en doc |
| G-14 | Runbook §3.1, §6.1 | El runbook decía que el CI "regenera" los `.env`, pero el workflow usa `>>` (añade): el archivo crece en cada deploy y las variables eliminadas del workflow permanecen. Gana la última aparición (✅ verificado) y el entorno del proceso gana sobre el archivo. | Revisión por lector nuevo (IA #2) | Texto corregido en §3.1/§4.4/§6.1. **Falta** decidir si el workflow debe usar `>` para regenerar. | Corregido en doc / abierto en workflow |
| G-15 | §4 | `/health` devuelve `ok` fijo sin consultar bases; el `grep` de nombres cortaba variables con dígitos (`AWS_S3_…`). | Lector nuevo (IA #2) | Comandos y criterios corregidos. **Falta** hacer que `/health` verifique las 3 bases. | Corregido en doc / abierto en código |
| G-16 | §2.4, §8.6 | No había cómo crear el primer admin ni qué es la contraseña (la cédula). | Lector nuevo (IA #2) | `INSERT` de ejemplo y reglas de login añadidos. | Corregido en doc |
| G-17 | §6, §7 | Respaldo no automatizable (`-p` interactivo, sin `pipefail`, sin cron, sin comando de restore exacto). | Lector nuevo (IA #2) | Scripts y comandos exactos añadidos. Siguen ❓ destino y responsable. | Corregido en doc |
| G-18 | §8 | Faltaba: invitaciones pendientes, equipos, 2FA, requisito de ser owner, riesgo de que `write` exponga Secrets sin protección de rama, y registro de accesos en un repo público. | Lector nuevo (IA #2) | Añadido en §8. | Corregido en doc |

## 5. Revisión "como lector nuevo" – ambigüedades que quedaban en el borrador (lista de la IA)

Revisión aplicada al primer borrador del runbook. Cada punto se corrigió en el documento salvo indicación:

| Punto ambiguo detectado | Corrección hecha |
|---|---|
| "Crea el `.env`" sin decir qué variables ni dónde | §2.2/2.3 listan variables, archivo (`backend/.env` vs raíz) y obligatorias |
| "Despliega" sin decir si es manual o automático | §3.1 (automático, qué dispara) y §3.3 (manual) separados |
| "Comprueba que funciona" sin criterio | §4 con comandos y salida esperada |
| "Haz un respaldo" sin comando ni destino | §6.2 con comando, frecuencia, y aviso de que el destino ❓ |
| "Da acceso" sin decir qué rol ni qué más hay que revocar | §8.1 roles y §8.3 lista de accesos fuera de GitHub |
| Se asumía saber qué es PM2, el proxy y el runner | Mapa §0; **sigue ❓ el proxy y el servidor** |
| No se decía qué hacer si algo falla | §9 tabla de síntomas y §5 rollback |
| Faltaba aclarar que el front se "hornea" al compilar | Nota destacada en §0 |

**Pendiente de cerrar por el equipo:** G-01, G-02, G-03, G-04, G-09, G-11, G-12 (necesitan datos o acceso al servidor/GitHub que esta revisión no tiene). Hasta entonces el simulacro humano **fallará** en esos puntos, y eso es lo esperado: es justo lo que la bitácora debe capturar.

### Segunda revisión como lector nuevo (agente independiente, sin contexto previo)

Un agente que no vio la redacción original simuló el runbook y devolvió ~90 observaciones. **Se verificaron contra el repo antes de aplicarlas**: la mayoría eran válidas (G-14…G-18 y las correcciones de §1–§8), pero **dos eran incorrectas y no se aplicaron**:

| Afirmación del agente | Verificación | Resultado |
|---|---|---|
| Con líneas duplicadas en `.env` "gana la primera" | Prueba con `godotenv` v1.5.1 | **Falsa**: gana la última; el entorno del proceso gana sobre el archivo |
| `curl localhost:3047` daría 403 por `allowedHosts` | `vite preview` real | **Falsa**: da 200; solo un `Host` ajeno da 403 |

Lección: el lector nuevo encuentra huecos, pero **sus hallazgos también se comprueban**; no se aplican de palabra.
