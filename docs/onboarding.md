# Plan de incorporación – Solicitud de Permisos

Objetivo: que una persona nueva pase de "no conozco la app" a **desplegar y operar con autonomía en 30 días**, usando solo documentación.

- **Mentor/a:** una persona asignada que revisa y desbloquea. Si desbloquea con una explicación verbal, **debe anotarla en [`simulacro-y-huecos.md`](./simulacro-y-huecos.md)** y corregir el documento (regla "cada atasco es un hueco").
- Cada punto lleva un **criterio de "listo"** verificable. Sin criterio cumplido, no se marca.

---

## Antes del día 1 (lo prepara el equipo)

- [ ] Cuenta GitHub de la persona + 2FA; alta con [`runbook.md` §8.2](./runbook.md) (rol `write`, **no** `admin`).
- [ ] Alta en registro de accesos (§8.5).
- [ ] Equipo con Node 20, pnpm, Go 1.24, Git, `gh`, cliente MySQL.
- [ ] Acceso de red/VPN a una base **de pruebas** (nunca producción para empezar) ❓.
- [ ] Un `.env` de desarrollo entregado por canal seguro (no por chat abierto ni correo).

## Día 1 – Entender y arrancar

| # | Tarea | Listo cuando |
|---|---|---|
| 1 | Leer [`runbook.md`](./runbook.md) §0 (mapa) y el README | Dibuja de memoria el flujo front → back → 3 BD + S3 |
| 2 | Clonar e instalar (runbook §2.1–2.3) | `pnpm install` y `go mod download` sin errores |
| 3 | Compilar (§2.6) | `pnpm run build` termina en `✔ done`; `go build` sin errores |
| 4 | Levantar backend + frontend en local contra BD de pruebas (§2.5) | `curl localhost:8080/health` → `ok`, y ve el login en el navegador |
| 5 | Iniciar sesión como empleado y como admin de pruebas | Crea una solicitud y la responde desde `/admin` |
| 6 | Anotar **cada** atasco | Lista de huecos entregada al mentor al final del día |

> El día 1 **no** se toca producción ni se hace push a `main`.

## Semana 1 – Entender el código y el despliegue

| # | Tarea | Listo cuando |
|---|---|---|
| 1 | Leer [`backend.md`](./backend.md) y [`frontend.md`](./frontend.md) | Explica qué hace `handlers/`, `services/`, `domains/` |
| 2 | Recorrer el login (admin / operador / mantenimiento): `backend/handlers/auth.go` | Dice qué BD consulta cada tipo de usuario |
| 3 | Leer `.github/workflows/ci-cd.yml` línea por línea | Explica los 2 jobs, de dónde salen los `.env` y qué hace PM2 |
| 4 | Un cambio **pequeño** (texto, etiqueta) en una rama y PR | PR aprobado por el mentor; el CI pasa |
| 5 | Observar un despliegue real con el mentor (runbook §3.1 y §4) | Ejecuta por sí misma/o la verificación posterior completa (§4.1–4.3) |
| 6 | Ensayar rollback con el mentor (runbook §5) | Describe qué comando usaría y por qué |
| 7 | Revisión de huecos de la semana | Cada hueco = documento corregido |

## Mes 1 – Operar con autonomía

| # | Tarea | Listo cuando |
|---|---|---|
| 1 | **Simulacro de despliegue en solitario** (protocolo en [`simulacro-y-huecos.md`](./simulacro-y-huecos.md)) | Despliega a un entorno de prueba usando solo el runbook, sin ayuda verbal |
| 2 | Hacer y **restaurar** un respaldo MySQL en una base de prueba (§6.2, §7.1) | Conteos de tablas coinciden |
| 3 | Dar y quitar un acceso de prueba en GitHub (§8.2–8.3) con su registro (§8.5) | Acceso verificado con `gh api … /collaborators` |
| 4 | Resolver un incidente simulado de la tabla §9 | Diagnostica con logs y `pm2`, no a ojo |
| 5 | Entregar 1 mejora real (funcional o de deuda técnica: ver G-01…G-10) | Mergeada y desplegada con verificación §4 |
| 6 | Revisión a los 30 días con el mentor | Lista de huecos cerrados; decisión de dar `maintain` o no |

## Qué NO puede hacer sola/o antes de cumplir el mes

- Push directo a `main` sin PR.
- Tocar Secrets, rotar credenciales, o gestionar accesos (solo `admin`).
- Ejecutar migraciones SQL en producción sin un respaldo previo verificado.
