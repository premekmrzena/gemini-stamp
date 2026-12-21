# 15 – Odpojení e-shopu (2026-12-21)

E-shop mycreativestamp.com je od **2026-12-21 trvale odpojený**. Kód zůstává jako základ
pro případný budoucí prodej něčeho jiného.

## Aktuální stav

- Vercel (Production): `MAINTENANCE_MODE=true` → každá stránka se přepíše na `/rekonstrukce`
  (200 + `noindex`), `/api/*` vrací 503. Viz `docs/08-pre-launch-gate.md` a `src/proxy.ts`.
- `/sitemap.xml` a `/feed/google-merchant.xml` vrací 404 (PR #15); `robots.txt` při zapnuté
  gate neodkazuje sitemap.
- Výjimky z gate pořád fungují: Stripe a iDoklad webhooky, `/api/site-access`.
- S cookie `site_access` (heslo `SITE_ACCESS_PASSWORD`, platnost 30 dní) je web pro autora
  dál plně funkční. **Ověřovat vždy v anonymním okně.**
- Google Ads kampaně: pozastaveny uživatelem.

## Co žije mimo repozitář (nutné při návratu)

Tajné hodnoty v gitu nejsou (repo je veřejné). Seznam proměnných je v `.env.example`,
hodnoty jsou ve Vercel env (Production) a lokálně v `.env.local` – zálohovat zvlášť
(správce hesel).

| Služba | Co tam je |
|---|---|
| Vercel | hosting, env proměnné, Vercel Blob (obrázky produktů, `editor-orders/`) |
| Supabase | databáze (products, orders, custom_stamps, discount codes…), RLS, RPC |
| Stripe | živý účet, webhook na `/api/stripe-webhook` |
| iDoklad | fakturace, webhook na `/api/idoklad-webhook` |
| Česká pošta nAPI | live smlouva, PostSignum cert |
| Resend | doména mycreativestamp.com, `info@` přes ImprovMX |
| Zonos | celní deklarace USA |
| Google | Ads, Merchant Center, Search Console, GA4, Business Profile |
| Doména | mycreativestamp.com – hlídat obnovu registrace |

## Znovuzprovoznění

1. Ve Vercelu smazat `MAINTENANCE_MODE` (uložení `false` v UI nefungovalo, smazání ano) a redeploy.
2. Ověřit curlem bez cookie: `/`, `/sitemap.xml`, `/feed/google-merchant.xml` → 200.
3. Zkontrolovat platnost klíčů (Stripe, iDoklad, ČP, Resend) a webhooky.
4. Při změně sortimentu: produkty v adminu, šablony v `public/templates/`, texty v `messages/*.json`.
