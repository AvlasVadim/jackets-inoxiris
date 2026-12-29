# InOxiris — RU brochure draft

Vite + React site for embroidered kids’ winter jumpsuits & sets (Витебск, РБ).

## Preview

```bash
npm install
npm run dev
```

http://127.0.0.1:5173/

## Notes

- Orders: form → `POST /api/order` (Vite middleware in `server/telegramOrderPlugin.ts`; on Vercel `api/order.mjs`) → Telegram `sendMessage` / `sendPhoto` with inline Approve/Reject.
- **Anti-spam (no database):** honeypot field `website` (also rejects filled `company`) — filled → soft `200` and no Telegram. In-memory IP rate limit (`x-forwarded-for` / `x-real-ip`): max 5 requests / 10 minutes → `429` with a RU message. Helpers live in `server/orderAntiSpam.ts` (Vite); the same rules are mirrored in `api/order.mjs`. Serverless memory is **per instance** — good enough for Vercel Hobby; not a perfect cluster-wide limit across cold starts / multiple instances. No extra Vercel dashboard settings or env secrets required.
- **Local:** callbacks via `getUpdates` polling. Requires `.env.local` (see `.env.example`).
- **Prod (Vercel):** Telegram must `setWebhook` to `https://jackets-inoxiris.vercel.app/api/telegram/webhook` (`api/telegram/webhook.mjs`). Without that URL registered, Approve/Reject buttons spin forever. Register/verify:
  ```bash
  TELEGRAM_BOT_TOKEN='…' node scripts/set-telegram-webhook.mjs
  TELEGRAM_BOT_TOKEN='…' node scripts/set-telegram-webhook.mjs --info
  ```
  Or: `curl -sS "https://api.telegram.org/bot<TOKEN>/setWebhook" -d "url=https://jackets-inoxiris.vercel.app/api/telegram/webhook" -d 'allowed_updates=["callback_query"]'`. Token never ships to the browser; keep it only in Vercel env / local shell.
- Copy / i18n: `src/i18n/messages.ts` (RU live; EN scaffold hidden).
- Product photos are Instagram placeholders in `public/products/`.

<img width="525" height="875" alt="image" src="https://github.com/user-attachments/assets/678a709d-9dcb-46e8-bc8b-2c1e1de5bece" />
<img width="1247" height="832" alt="Фасад" src="https://github.com/user-attachments/assets/be186b22-ab28-47e5-9cd9-44b83228417f" />
