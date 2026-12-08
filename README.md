# 11-websockets

Servidor WebSocket con `ws` que retransmite mensajes.

## Stack

- TypeScript 5.8.3
- ws 8.18.2

## Arquitectura

- Broadcast a todos los clientes excepto el emisor; puerto 3000.

### Estructura

| Ruta | Contenido |
|---|---|
| `src/app.ts` | Servidor completo |

## Puesta en marcha

```bash
npm install
npm run dev
```

## Scripts

| Comando | Ejecuta |
|---|---|
| `npm run dev` | `tsnd --respawn --clear src/app.ts` |
| `npm run build` | `rimraf ./dist && tsc` |
| `npm start` | `npm run build && node dist/app.js` |

## Notas

- Cliente de prueba: `Node/12-websockets-front`.
