# Postbot — web client

Next.js chat UI for Postbot. It connects to the chat server over WebSocket and streams answers token by token, with links to the cited Il Post articles.

See the [root README](../README.md) for the overall architecture and how to run the backend.

## Run locally

Requirements: Node.js 18+ and the chat server running (default `ws://localhost:8000/chat`).

```bash
npm install
npm run dev
```

Then open http://localhost:3000.

## Configuration

| Variable | Default | Purpose |
|---|---|---|
| `NEXT_PUBLIC_WS_URL` | `ws://localhost:8000/chat` | WebSocket endpoint of the chat server |

Set it in `client/.env.local` if your chat server runs elsewhere. Remember to add the client's origin to `ALLOWED_ORIGINS` in the root `.env`.

## Code

The whole UI lives in `app/components/Chat.tsx`; `app/page.tsx` just renders it.
