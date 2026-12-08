# AGENTS.md — 11-websockets

Servidor WebSocket con `ws` que retransmite mensajes.

## Stack

- TypeScript 5.8.3
- ws 8.18.2

## Comandos

Gestor de paquetes: `npm`.

| Comando | Ejecuta |
|---|---|
| `npm run dev` | `tsnd --respawn --clear src/app.ts` |
| `npm run build` | `rimraf ./dist && tsc` |
| `npm start` | `npm run build && node dist/app.js` |

## Estructura

| Ruta | Contenido |
|---|---|
| `src/app.ts` | Servidor completo |

## Arquitectura

- Broadcast a todos los clientes excepto el emisor; puerto 3000.

## Convenciones

- Mensajes JSON `{ type, payload }`.

## Precauciones

- Cliente de prueba: `Node/12-websockets-front`.

Más detalle en [README.md](./README.md).
