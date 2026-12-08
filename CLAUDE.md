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
  (`http://localhost:3000`).
- **Node fijo, propio de dictado:** `C:\dictado-runtime\node22\node.exe` (Node 22.23.2, zip oficial verificado con el
  SHA-256 de `SHASUMS256.txt`). No usa el Node del sistema (`C:\Program Files\nodejs`): el 2026-12-07 ese Node se
  actualizó y `dictado-api` quedó caído (502), porque `better-sqlite3` es un módulo nativo compilado para una versión
  (ABI) concreta de Node.
- **El VPS está atrasado respecto del repo** (2026-12-08): corre `master` en `f0fdcd8`, con `better-sqlite3` 9.6.0
  instalado y 2 archivos modificados sin commitear. La 9.6.0 no trae binario para Node 24 ni compila con él (fuerza C++17;
  el V8 de Node 24 pide C++20). El repo ya declara `better-sqlite3` 13.0.2 y `engines.node >= 24`: para alinear producción
  hay que desplegar `master` (resolviendo antes esos 2 archivos) y pasar el servicio a un Node 24 propio.
- **Cambiar de versión de Node:** instalar el Node nuevo en una carpeta propia, recompilar con ese Node
  (`npm rebuild better-sqlite3` con su carpeta primera en el `PATH`), comprobar que carga
  (`node -e "require('better-sqlite3')"`) y recién entonces apuntar el servicio
  (`nssm set dictado-api Application <ruta>\node.exe`) y reiniciarlo. Nunca frenar el servicio antes de comprobar que el
  módulo carga.
