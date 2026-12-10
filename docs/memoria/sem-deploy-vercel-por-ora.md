---
name: sem-deploy-vercel-por-ora
description: Fase de dev é só local; projeto Vercel foi removido e o redeploy só acontece quando o Mário der o toque
metadata: 
  type: project
---

Em 14/08/2026 o Mário decidiu que, nesta fase de desenvolvimento, o visita-sam22 roda **só na versão dev local** (`npm run dev`, http://localhost:5173). O projeto na Vercel foi **removido** (`npx vercel remove visita-sam22 --yes`, time zero-um-sd) — o site https://visita-sam22.vercel.app está fora do ar de propósito.

**Why:** o greybox ainda está cru; ele prefere polir antes de ter qualquer coisa pública no ar.

**How to apply:** não fazer deploy na Vercel nem sugerir isso até o Mário pedir explicitamente ("te dou o toque pra refazer o deploy"). Quando pedir, `npx vercel deploy --prod --yes` recria o projeto — pode ser preciso re-vincular, pois o `.vercel/` local aponta pro projeto apagado. O `vercel.json` com o buildCommand (`npm run check && npm run test && npm run build`) continua no repo, pronto.
