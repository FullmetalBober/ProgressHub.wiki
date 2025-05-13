<p><strong>adsasdaasd</strong></p><pre><code>  "scripts": {ads
    "dev": "concurrently --raw \"next dev --turbopack\" \"pnpm run dev:ws\"",
    "build": "next build",
    "start": "next start",
    "lint": "next lint",
    "dev:ws": "node --watch --import=tsx --env-file-if-exists=.env express/server.ts",
    "start:ws": "node --import=tsx --env-file-if-exists=.env express/server.ts",
    "lint:ws": "eslint express",
    "db:generate": "prisma generate",
    "db:migrate": "prisma migrate dev",
    "db:studio": "prisma studio",
    "db:reset": "prisma migrate reset",
    "prettier": "prettier --write .",
    "stripe:listen": "stripe listen --forward-to localhost:3000/api/webhooks/stripe",
    "postinstall": "npm run db:generate"
  },</code></pre><table style="min-width: 75px"><colgroup><col style="min-width: 25px"><col style="min-width: 25px"><col style="min-width: 25px"></colgroup><tbody><tr><td colspan="1" rowspan="1"><p>qwe</p></td><td colspan="1" rowspan="1"><p></p></td><td colspan="1" rowspan="1"><p>qwe</p></td></tr><tr><td colspan="1" rowspan="1"><p></p></td><td colspan="1" rowspan="1"><p>qwe</p></td><td colspan="1" rowspan="1"><p></p></td></tr><tr><td colspan="1" rowspan="1"><p>qwe</p></td><td colspan="1" rowspan="1"><p></p></td><td colspan="1" rowspan="1"><p>qwe</p></td></tr></tbody></table><p></p>