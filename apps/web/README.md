# MindSense Web

Premium React + TypeScript + Vite frontend foundation.

## Run locally

```bash
cd apps/web
npm install
npm run dev
```

Build and type-check:

```bash
npm run typecheck
npm run build
```

## Current status

This is an interactive frontend foundation. The voice screen uses browser speech recognition where available and keeps an editable transcript. Journal entries are held in component memory only. No backend persistence, emotion inference, model serving, authentication, or production privacy guarantees are connected yet. Do not use real sensitive journal content in this preview.

The next integration step is to connect versioned API contracts and replace browser-only state with authenticated backend services.
