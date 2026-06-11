# Sri Success Precast — Website

TanStack Start + React + Tailwind site for Sri Success Precast, Namakkal.

## Deploy to Vercel

1. Push this folder to a GitHub repo (or use `vercel` CLI).
2. Import the repo in Vercel — no special settings needed:
   - Install Command: `npm install`
   - Build Command: `npm run build`
   - The build outputs directly to `.vercel/output` (Build Output API), which Vercel picks up automatically.
3. Deploy.

## Local development

```bash
npm install
npm run dev
```

## Product images

The product photos currently load from external URLs (set at the top of
`src/routes/index.tsx`). To use your own photos, place them in `public/images/`
as `precast-rcc-room.png`, `sump-tank.png`, `u-drain.png`, `security-cabin.png`
and change the constants to `/images/<filename>`.
