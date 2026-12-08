# CLAUDE.md — dictado

> Las reglas universales (SDD, tabla de modelos, persistencia, commits, rama+PR, TDD,
> delegación, estándares de código) están en `~/proyectos/CLAUDE.md`. Este archivo contiene
> solo lo específico de este proyecto.

---

## [Overrides]

Este proyecto se aparta del global en dos puntos, y los dos salen de la misma causa: es
JavaScript plano y no tiene test runner.

- **ANULA:** "Prohibido `any` en TypeScript" y "los miembros exportados llevan tipos
  explícitos" — **Motivo:** este proyecto es JavaScript plano por decisión. No hay
  compilador de tipos que sostenga la regla, así que exigirla es pedir algo que no se
  puede verificar.
  **REEMPLAZA POR:** JSDoc con `@param` y `@returns` tipados en toda función exportada y
  en todo helper no obvio. Es el sustituto verificable por lectura.

- **ANULA:** TDD como bloqueante — **Motivo:** no hay test runner configurado
  (`package.json` solo define `start`), así que no existe el paso RED.
  **REEMPLAZA POR:** no bloquea el cambio. Pero todo cambio que agregue lógica no trivial
  (un formato de proveedor nuevo, reglas de validación, la transacción de activación)
  obliga a proponer la configuración de Vitest antes de cerrar.
  **Al configurarlo, esta anulación se borra** y rige el TDD global.

---

## Qué es

App de dictado por voz con ABM de modelos de IA. El frontend usa la Web Speech API
(`SpeechRecognition`) en el navegador; el backend resguarda las API keys de los
proveedores de IA para que nunca lleguen al cliente.

## Stack

JS vanilla (sin framework, sin build, sin TypeScript) · Express 4 · better-sqlite3
(síncrono) · SQLite (`server/dictado.db`)

Sin test runner configurado: `package.json` solo define `start`.

## Invariante de seguridad — no negociable

Todo el diseño server-side existe para que las API keys nunca lleguen al navegador. Toda
decisión de código se subordina a esto. `server/dictado.db` contiene las keys en texto
plano y está gitignoreado — tiene que seguir así.

## Sin frameworks

JavaScript plano, sin framework, sin bundler y sin build por decisión. No sugerir
adoptarlos: está fuera del alcance.

## Comandos

`npm start` (= `node server/server.js`)

## Producción (VPS Windows)

- Servicio NSSM `dictado-api` (`server\server.js`, directorio `C:\dictado`), detrás del sitio IIS `dictado`
  (`http://localhost:3000`). `web.config` e `install-cert.ps1` viven en `C:\dictado` sin versionar.
- **Node fijo, propio de dictado:** `C:\dictado-runtime\node24\node.exe` (Node 24.20.0, zip oficial verificado con el
  SHA-256 de `SHASUMS256.txt`), con `better-sqlite3` 13.0.2. No usa el Node del sistema (`C:\Program Files\nodejs`): el
  2026-12-07 ese Node se actualizó y `dictado-api` quedó caído (502), porque `better-sqlite3` es un módulo nativo compilado
  para una versión (ABI) concreta de Node.
- **Historia (2026-12-08):** el VPS corría `master` en `f0fdcd8` con `better-sqlite3` 9.6.0, que no soporta Node 24. Se
  fijó primero a `C:\dictado-runtime\node22` y después se desplegó `master` (`1d7fa34`) con Node 24: copia preparada aparte
  (`npm ci` + verificación de carga), corte de segundos, backup de `server\dictado.db*` en
  `C:\dictado-runtime\backups\<fecha>` y el `node_modules` anterior conservado como `node_modules.prev-<fecha>` para volver
  atrás.
- **Cambiar de versión de Node o desplegar:** preparar en una carpeta aparte (`npm ci` con el Node nuevo primero en el
  `PATH`), comprobar que carga (`node -e "require('better-sqlite3')"`) y recién entonces frenar el servicio, respaldar la
  base, avanzar `C:\dictado` (`git merge --ff-only`), cambiar `node_modules`, apuntar el servicio
  (`nssm set dictado-api Application <ruta>\node.exe`) y arrancarlo. Nunca frenar el servicio antes de comprobar que el
  módulo carga.
