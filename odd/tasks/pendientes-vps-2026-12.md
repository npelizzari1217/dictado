# pendientes-vps-2026-12

Pendientes que quedaron en dictado después del trabajo hecho desde la sesión de webspotcity el 2026-12-07/08 (dictado
comparte el VPS Windows `educandow-vps` con otros proyectos). Nada de esto está empezado: se retoma desde este repo.

## Estado al 2026-12-08

- Producción corre `master` en `1d7fa34` con Node 24.20.0 propio (`C:\dictado-runtime\node24\node.exe`) y
  `better-sqlite3` 13.0.2. Verificado: servicio `dictado-api` Running, `/` 200, `/api/modelos` devuelve filas de la base.
- Respaldos del cambio: base en `C:\dictado-runtime\backups\20261208-104216\` (`dictado.db`, `-shm`, `-wal`) y el
  `node_modules` anterior en `C:\dictado\node_modules.prev-20261208-104216`.
- Documentación del runtime y del procedimiento de deploy: `CLAUDE.md` § Producción (PR #7, este documento va en la misma
  rama).

## Tasks

- T1 — Revisar y mergear el PR #7 (documentación del runtime de producción y este documento).
- T2 — Confirmar que dictado funciona bien con Node 24 en uso real (dictado por voz, ABM de modelos, proveedores).
- T3 — Una vez confirmado T2, borrar en el VPS `C:\dictado\node_modules.prev-20261208-104216` y
  `C:\dictado-runtime\node22` (runtime intermedio que ya no usa nadie). Conservar o rotar los backups de la base.
- T4 — Ordenar las ramas: la rama por defecto del remoto es `master`, pero también existe `origin/main`. El `main` local
  tiene 4 commits que no están en `origin/main` (`9080e97`, `f98a98d`, `3422d78`, `535926b`, incluido el merge del PR #5) y
  le faltan 2 de `origin/main` (`6c7c70d`, `148104d`, PR #6). Decidir una sola rama principal y reconciliar.
- T5 — Definir el procedimiento de deploy de dictado (hoy no hay script: el VPS hace `git pull` a mano). `web.config` e
  `install-cert.ps1` viven en `C:\dictado` sin versionar: decidir si se versionan.
- T6 — `npm ci` en el VPS con npm 11 avisa que no corre los scripts de instalación (`better-sqlite3`: `node-gyp rebuild`);
  hoy funciona porque la 13.0.2 trae binario precompilado. Revisar `npm install-scripts approve better-sqlite3` antes de
  subir de versión.

## Log

- L1 (dueño, 2026-12-08, desde webspotcity): "quiero que se lo dejes marcado como tarea pendiente a ese proyecto y que
  desde ahora trabajemos en el nuestro".
