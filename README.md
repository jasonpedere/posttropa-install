# I-install ang PostTropa

Mga 30 minuto ito. Kailangan mo ng license key (nasa `LICENSE-KEY.txt` ng kit mo), ng email, ng Facebook account na admin ng Page mo, at ng card para sa Render (mga US$7 kada buwan).

## 1. Gumawa ng database sa Supabase (libre)

1. Pumunta sa [supabase.com](https://supabase.com) at mag-sign up.
2. Pindutin ang **New project**.
   - Name: kahit ano, halimbawa `posttropa`
   - Database password: pindutin ang **Generate a password**, tapos **kopyahin at itago** ito. Kakailanganin mo ito sa hakbang 2.
   - Region: **Southeast Asia (Singapore)**
3. Pindutin ang **Create new project** at maghintay ng mga 2 minuto.

## 2. Kopyahin ang apat na value

Buksan ang isang notepad at ilagay doon ang apat na ito:

| Pangalan | Saan makikita sa Supabase |
| --- | --- |
| `SUPABASE_URL` | **Project Settings → Data API**: ang **Project URL** (nagsisimula sa `https://`) |
| `SUPABASE_PUBLISHABLE_KEY` | **Project Settings → API Keys**: ang **Publishable key** (nagsisimula sa `sb_publishable_`) |
| `SUPABASE_SECRET_KEY` | Parehong page: ang **Secret key** (nagsisimula sa `sb_secret_`). Huwag itong ibibigay kahit kanino. |
| `DATABASE_URL` | Pindutin ang **Connect** sa itaas, piliin ang **Session pooler**, at kopyahin ang connection string. Palitan ang `[YOUR-PASSWORD]` ng password mula sa hakbang 1. |

## 3. I-deploy sa Render

1. Pindutin ito:

   [![Deploy to Render](https://render.com/images/deploy-to-render-button.svg)](https://render.com/deploy?repo=https://github.com/jasonpedere/posttropa-install)

2. Mag-sign up sa Render (puwede gamit ang Google).
3. I-paste ang apat na value mula sa notepad mo, saka pindutin ang **Deploy Blueprint**. Hihingan ka ng card para sa Starter plan.
4. Maghintay ng mga 5 minuto hanggang **Live** na ang nakasulat. Sa unang takbo, ang app na mismo ang mag-aayos ng database.

## 4. Buksan ang PostTropa mo

1. Sa Render, pindutin ang link na nagtatapos sa `.onrender.com`.
2. Pindutin ang **Create account**. Ang unang account ang magiging may-ari ng system, kaya gawin ito agad.
3. Sundan ang **Setup Wizard**: license key, Claude API key, Facebook Page, at Brand Kit. Ang license key ay para sa isang Facebook Page lang: ang unang Page na i-connect mo.

## Mga update

Kapag may bagong bersyon: sa Render, buksan ang service at pindutin ang **Manual Deploy → Deploy latest reference**. Hindi mawawala ang mga post at settings mo, nasa Supabase ang lahat.

## Kapag may mali

- **"The bots are paused until your license is active"**: buksan ang **Setup Wizard** at tingnan ang hakbang 1. Kung lilipat ka ng Facebook Page, kontakin ang PostTropa support para mailipat ang license.

- **"The Supabase settings are missing"**: sa Render, buksan ang **Environment** at tingnan kung kumpleto ang apat na value.
- **"The database isn't set up yet"**: kadalasan mali ang `DATABASE_URL`. Siguraduhing **Session pooler** ang kinopya mo at napalitan ang `[YOUR-PASSWORD]`. Pagkatapos ayusin, pindutin ang **Manual Deploy → Restart service**.

## Mga lisensya

Gumagamit ang Video Maker ng FFmpeg para gumawa ng mga reel. Libreng software ang FFmpeg sa ilalim ng GNU GPL. Nasa [`THIRD-PARTY-NOTICES.md`](THIRD-PARTY-NOTICES.md) ang buong detalye at kung saan makukuha ang source code nito.
