# Rogério Baleki Violinista — Vite + React

Site convertido de TanStack Start para Vite + React puro (SPA estática).

## Rodar

```bash
npm install
npm run dev      # http://localhost:5173
npm run build    # gera dist/
npm run preview  # serve o build
```

## Deploy

- **Vercel**: `vercel` (framework Vite detectado automaticamente). `vercel.json` já configurado.
- **Netlify**: build `npm run build`, publish `dist`. `public/_redirects` já configurado.
- **Qualquer hospedagem estática**: suba o conteúdo de `dist/`.

## Stack

- Vite 5 + React 18
- Tailwind CSS v4 (via `@tailwindcss/vite`)
- lucide-react (ícones)
- Sem TanStack Start, sem dependências privadas do Lovable.
