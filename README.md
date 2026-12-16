# Time-locked student app

The app opens automatically at 9:45 AM IST on 17 Dec 2026. Before that, anyone opening the link sees a countdown page. The server checks the time, so changing a phone's clock does not help.

## Deploy
1. `npm i -g vercel`
2. In this folder run `vercel --prod`
3. Copy the `https://....vercel.app` link and share it on WhatsApp.

## Change the opening time
Vercel dashboard > Project > Settings > Environment Variables: add `UNLOCK_AT` = `2026-12-17T09:45:00+05:30` (any ISO time with offset), then redeploy.
Default if not set: 17 Dec 2026, 9:45 AM IST.
