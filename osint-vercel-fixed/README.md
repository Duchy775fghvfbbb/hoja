# OSINT Hub - Vercel

Corrected version for deployment.

- public/index.html is served at root `/`
- api/phone.js, api/vehicle.js, api/upi.js are serverless functions
- vercel.json has no extra routes, so static + API both work

## Deploy steps

1. Import this repo/zip into Vercel.
2. Set environment variables in project settings:
   - PHONE_API_URL=https://flipcartstore.serv00.net/INFO.php
   - PHONE_API_KEY=chxInfo
3. Deploy and open site.
