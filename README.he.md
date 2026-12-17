# 🚨 צפיר — Tzafir | ניטור אזעקות פיקוד העורף בזמן אמת

> מפת דרכים / Roadmap: [ROADMAP.md](ROADMAP.md)

<div align="center">

**מערכת ניטור אזעקות בזמן אמת עם מפה אינטראקטיבית**
**Real-time alert monitoring with interactive map**
*(לשעבר "מפת אזעקות ישראל" / israel-alert-map — אותו פרויקט, מיתוג חדש)*

[![Node.js](https://img.shields.io/badge/Node.js-18%2B-green?logo=node.js)](https://nodejs.org/)
[![Zero Dependencies](https://img.shields.io/badge/Core_Dependencies-Zero-blue)]()
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)
[![Docker](https://img.shields.io/badge/Docker-Ready-2496ED?logo=docker)](Dockerfile)
[![PWA](https://img.shields.io/badge/PWA-Installable-5A0FC8)]()
[![PRs Welcome](https://img.shields.io/badge/PRs-welcome-brightgreen.svg)](.github/CONTRIBUTING.md)
[![Ko-fi](https://img.shields.io/badge/Ko--fi-Support-FF5E5B?logo=kofi&logoColor=white)](https://ko-fi.com/solvaris1)
[![Buy Me a Coffee](https://img.shields.io/badge/Buy_Me_a_Coffee-Support-FFDD00?logo=buymeacoffee&logoColor=000)](https://buymeacoffee.com/solvaris)
[![Patreon](https://img.shields.io/badge/Patreon-Support-FF424D?logo=patreon&logoColor=white)](https://www.patreon.com/c/Solvaris)

[English](README.md) · עברית

**🌐 [גרסה חיה — solvaris-studio.github.io/RedAlert](https://solvaris-studio.github.io/RedAlert/)**

> ⚠️ **האתר הזה אינו מקבל אזעקות אמיתיות.** פיקוד העורף חוסם בקשות מחוץ לישראל, ו-Vercel פועל מחו"ל — מאז v1.6.4 הוא מציג באנר אזהרה "אין חיבור למקור הנתונים" במקום "הכל שקט". להתראות אמיתיות הריצו את השרת מכתובת IP ישראלית (ראו [פריסה](#vercel-בשימוש-בפועל--זו-הגרסה-החיה-למעלה-ללא-אזעקות-אמיתיות)).

</div>

<p align="center"><img src="docs/screenshot.jpg" alt="מסך ראשי של צפיר — מפת אזעקות בזמן אמת" width="800"></p>

> ⚠️ **מערכת זו למטרות מידע בלבד ואינה מחליפה הנחיות פיקוד העורף.**

> 🤖 הפרויקט נבנה בעזרת AI ונבדק בידי המפתח.

---

## 🎯 מה זה?

אפליקציית ווב בזמן אמת שמציגה אזעקות פיקוד העורף על מפה אינטראקטיבית. שרת Node.js proxy + SSE, ללא תלויות חיצוניות (core), עם PWA להתקנה כאפליקציה.

## 🚀 הפעלה מהירה

```bash
git clone https://github.com/solvaris-studio/RedAlert.git tzafir
cd tzafir
node server.js
# → http://localhost:3000
```

### עם Docker

```bash
docker-compose up -d
```

### עם תוספות אופציונליות

```bash
npm install                    # web-push (Telegram bot אין לו תלויות — ראו למטה)
ADMIN_PASS=secret node server.js
```

---

## ✨ תכונות (30+)

### מפה וויזואליזציה
- 🗺️ **מפה אינטראקטיבית** — Leaflet.js עם dark/light tiles
- 📍 **מרקרים אנימטיביים** — פעימה אדומה לאזעקות פעילות, אפור להיסטוריה
- 🧲 **Marker Clustering** — קיבוץ מרקרים אוטומטי בזום רחוק
- 🔥 **מפת חום** — שכבה ויזואלית לאזורים עם ריכוז אזעקות
- 🏛️ **מקלטים ציבוריים** — שכבת מקלטים על המפה, כולל ניווט (Waze/Google Maps) מכל מרקר. נתונים אמיתיים לתל אביב-יפו, ירושלים וחיפה; שאר הערים illustrative (ראה `SHELTERS_URL`)
- 📍 **המיקום שלי** — GPS + מרחק בק"מ מכל אזעקה
- 🛰️ **תצוגת לוויין** — שכבת Esri World Imagery חינמית (ללא מפתח API), toggle בכפתור 🛰️

### אזעקות ומידע
- ⏱️ **זמן מיגון** — לכל ישוב (~57 ישובים מובנים) לפי נתוני פיקוד העורף
- ⏳ **ספירה לאחור חיה** — "נותרו 23 שניות" על כל אזעקה פעילה
- 🛡️ **הנחיות התגוננות** — פאנל ירוק עם הנחיות + countdown מרכזי
- 🔍 **Fuzzy city matching** — "תל אביב - יפו" מוצא "תל אביב"
- 🔎 **סינון וחיפוש** — לפי אזור, סוג אזעקה, טווח זמן, וחיפוש חופשי לפי שם יישוב
- 📜 **טאב היסטוריה** — כל האזעקות שנשמרו ב-IndexedDB (לא רק האחרונות בזיכרון), עם טווח תאריכים (היום/אתמול/שבוע/חודש/הכל) וחיפוש

### התראות
- 🔔 **Push Notifications** — התראות מערכת (Browser Notification API)
- 📡 **Web Push** — VAPID keys + Service Worker (עם `npm i web-push`); ⭐ מועדפות עוברות לשרת ומסננות את הפושים אוטומטית
- 🗣️ **TTS הכרזה קולית** — הקראת שמות הערים בהתרעה, בכל אחת מ-14 השפות הנתמכות; כל הערים החדשות באותו batch נקראות יחד בקריאה אחת
- 📢 **לולאת צופר** — סירנה ישראלית (400-900Hz) בזמן אזעקה פעילה
- 🌙 **מצב שקט (DND)** — ללא צליל בין 23:00-07:00
- ⭐ **ערים מועדפות** — Push רק על ערים שבחרת
- 📢 **Discord webhook** — שליחת embed לערוץ Discord על כל אזעקה אמיתית חדשה (`DISCORD_WEBHOOK_URL`)

### סטטיסטיקה
- 📊 **ציר זמן 24 שעות** — גרף Canvas בזמן אמת
- 📈 **השוואה היסטורית** — היום vs אתמול vs ממוצע שבועי (IndexedDB)
- 📥 **ייצוא CSV/JSON** — עם BOM לעברית ב-Excel

### נגישות ורב-לשוניות
- 🌐 **14 שפות** — עברית, אנגלית, ערבית, רוסית, אמהרית, תיגרינית, תאילנדית, טאגלוג, אוקראינית, צרפתית, ספרדית, רומנית, הינדי, סינית + RTL/LTR אוטומטי (נבחרו לפי קהילות משמעותיות בישראל — עולים, עובדים זרים ומבקשי מקלט; תרגומי אמהרית/תיגרינית הם best-effort ומומלץ אימות ע״י דובר native)
- 🕐 **שעון דיגיטלי** — שעון 24 שעות עם שניות בכותרת
- ♿ **ARIA** — roles, aria-live, sr-only, keyboard navigation
- 🔲 **ניגודיות גבוהה** — מצב high contrast לכבדי ראייה
- 🎬 **Reduced motion** — כיבוד `prefers-reduced-motion`
- 🌙 **Auto dark mode** — `prefers-color-scheme` + זיהוי שעת לילה

### מובייל ו-PWA
- 🆕 **טאב "עדכונים"** — רשימת השינויים האחרונים בתוך האפליקציה עצמה, כולל פופאפ "מה חדש" חד-פעמי אחרי כל עדכון גרסה
- 📱 **Bottom navigation** — סרגל ניווט תחתון למובייל עם bottom sheet
- 📲 **PWA** — ניתן להתקנה ממובייל ודסקטופ ("הוסף למסך הבית")
- 🔄 **Service Worker** — network-first + cache fallback
- 📵 **Offline** — זיהוי אוטומטי + טעינה מ-IndexedDB

### שרת ו-Operations
- ⚡ **SSE** — Server-Sent Events, fallback ל-polling
- 📦 **Gzip** — דחיסה אוטומטית לכל תוכן > 1KB
- 🛡️ **CSP + Security** — Content-Security-Policy, X-Frame-Options, rate limiting
- 🔄 **Fallback** — מעבר אוטומטי למקור גיבוי אחרי 5 כשלונות OREF
- 📡 **Health webhook** — POST לכל URL כשהמערכת degrade
- 🛡️ **Admin dashboard** — `/admin` עם 12 מטריקות בזמן אמת
- 📄 **File logging** — רוטציה 10MB × 5 קבצים
- 💾 **IndexedDB** — היסטוריה מקומית ששורדת רענון

---

## 📁 מבנה הפרויקט

```
tzafir/
├── server.js              # שרת Node.js — proxy, SSE, API, PWA, admin, snapshot
├── index.html             # קליינט — מפה, UI, כל הלוגיקה (טוען lib.js)
├── lib.js                 # מקור-אמת יחיד: data + פונקציות פניניות (UMD; קליינט + טסטים)
├── package.json           # Metadata + npm scripts
├── Dockerfile             # Docker image + healthcheck
├── docker-compose.yml     # One-click deployment
├── fly.toml               # Fly.io deployment config
├── telegram-bot.js        # בוט טלגרם (עצמאי)
├── test/
│   ├── unit.js             # בדיקות יחידה (node:test) ל-lib.js
│   ├── integration.js      # אינטגרציה ברמת API: mock OREF → server → SSE
│   └── e2e.js               # E2E בדפדפן אמיתי (Playwright)
├── scripts/
│   ├── release-banner.mjs  # מייצר את הבאנר הממותג לכל release
│   └── smoke.mjs           # בדיקת smoke לאתר פרוס (חובה לפני תיוג release)
├── docs/
│   ├── openapi.yaml        # OpenAPI 3.0.3 spec (מוגש ב-/api/spec)
│   ├── ARCHITECTURE.md     # Technical depth (English; Hebrew: ARCHITECTURE.he.md)
│   └── screenshot.jpg      # תמונת ה-README
├── release-banners/        # באנר ממותג לכל גרסה (vX.Y.Z.png)
├── .github/                # CI + deploy workflows, CONTRIBUTING.md, SECURITY.md, Dependabot, issue/PR templates
├── AGENTS.md               # הוראות עבודה לסוכני קוד (Codex/Grok/Cursor/...) — מקור האמת
├── CLAUDE.md               # הפניה ל-AGENTS.md (Claude Code)
├── CHANGELOG.md            # היסטוריית גרסאות
├── README.he.md            # אתה פה (English: README.md)
├── LICENSE                 # MIT
└── .gitignore              # logs, secrets, snapshot, node_modules
```

> 🗺️ **דיוק מיקום:** אזעקה לעיר שאינה במאגר הקואורדינטות (`lib.js` → `CITIES`) **לא מוצבת במיקום אקראי על המפה** — היא מופיעה ברשימה עם תווית "מיקום לא ידוע". זו אפליקציית בטיחות; מרקר במקום שגוי מטעה יותר ממרקר חסר.

---

## 🏗️ ארכיטקטורה

```mermaid
flowchart LR
  OREF["פיקוד העורף<br/>alerts.json"] -->|polling כל 2s| SRV["server.js"]
  SRV -->|SSE /api/stream| CLIENT["index.html"]
  SRV -->|REST /api/*| CLIENT
  SRV --> STORE[("store בזיכרון<br/>עד 5000")]
  STORE -.snapshot.-> SNAP[".store-snapshot.json"]
  SRV -.אופציונלי.-> DISCORD["Discord webhook"]
  SRV -.אופציונלי.-> PUSH["Web Push subscribers"]
  SRV -.אחרי 5 כשלונות.-> FALLBACK["FALLBACK_ALERT_URL(S)"]
  BOT["telegram-bot.js"] -->|polling עצמאי| SRV
  ADMIN["/admin dashboard"] -->|Basic Auth| SRV
  CLIENT --> IDB[("IndexedDB<br/>היסטוריה ארוכת-טווח")]
  CLIENT --> MAP["Leaflet<br/>+ לוויין/שמות מקומות"]
```

---

## 🔌 API Endpoints

| Endpoint | תיאור |
|---|---|
| `GET /` | דף ראשי (HTML) |
| `GET /api/alerts` | אזעקות פעילות |
| `GET /api/history?limit=200` | היסטוריה |
| `GET /api/stream` | SSE זמן אמת |
| `GET /api/stats` | סטטיסטיקות |
| `GET /api/health` | Health check |
| `GET /api/config` | קונפיג שזמין לקליינט (`shelters_url`, `web_push`) |
| `GET /api/shelters/tel-aviv` | מקלטים אמיתיים בתל אביב-יפו (proxy מטומן ~24h לשכבת ה-GIS העירונית) |
| `GET /api/shelters/jerusalem` | מקלטים אמיתיים בירושלים (מספר מקלט בלבד, ללא כתובת — proxy מטומן ~24h) |
| `GET /api/shelters/haifa` | מקלטים ומיגוניות אמיתיים בחיפה, עם כתובת וסוג (proxy מטומן ~24h) |
| `POST /api/client-error` | דיווח שגיאת JS מהקליינט (`window.onerror`/`unhandledrejection`) — נרשם ל-`logs/client-errors.log`, לא שירות tracking מלא |
| `GET /api/spec` | OpenAPI 3.0.3 spec (YAML) |
| `GET /api/logs` | צפייה בלוג |
| `GET /api/v1/*` | Alias לכל endpoint תחת `/api/*` — מומלץ לאינטגרציות יציבות |
| `GET /api/oref/live` | Proxy ל-OREF |
| `GET /api/oref/history` | היסטוריה מ-OREF |
| `GET /api/push/vapid-key` | VAPID public key |
| `POST /api/push/subscribe` | הרשמה ל-Push |
| `POST /api/push/unsubscribe` | ביטול Push |
| `GET /admin` | Admin dashboard (basic auth) |
| `GET /api/admin/metrics` | מטריקות מפורטות (JSON) |
| `GET /metrics` | Prometheus exposition (basic auth) |
| `GET /manifest.json` | PWA manifest |
| `GET /sw.js` | Service Worker |
| `GET /icon.svg` / `/favicon.ico` | App icon |
| `GET /embed.js` | Embed widget loader |

---

## ⚙️ משתני סביבה

| משתנה | ברירת מחדל | תיאור |
|---|---|---|
| `PORT` | `3000` | פורט השרת |
| `ADMIN_USER` | `admin` | שם משתמש לאדמין |
| `ADMIN_PASS` | *(אקראי)* | סיסמת אדמין. אם לא מוגדרת — השרת **מגריל סיסמה חזקה בהפעלה** ומדפיס אותה פעם אחת ללוג (משתנה בכל restart עד שתגדיר ערך קבוע). |
| `ADMIN_TOTP_SECRET` | (ריק) | סוד TOTP (base32) ל-2FA אופציונלי על `/admin`+`/metrics`. כשמוגדר — הסיסמה ב-Basic Auth היא `ADMIN_PASS` + קוד בן 6 ספרות מכל אפליקציית authenticator תואמת. |
| `FALLBACK_ALERT_URL` | (ריק) | URL חלופי לאזעקות (יחיד, legacy) |
| `FALLBACK_ALERT_URLS` | (ריק) | רשימת URLs מופרדת בפסיק — sequence של mirrors. אם הראשון נכשל 5 פעמים השרת מסתובב לבא בתור |
| `HEALTH_WEBHOOK` | (ריק) | URL ל-POST כשהמערכת degraded |
| `DISCORD_WEBHOOK_URL` | (ריק) | Webhook של ערוץ Discord (Channel Settings → Integrations → Webhooks בדיסקורד) — שולח embed על כל batch אזעקות אמיתי חדש |
| `OREF_URL_OVERRIDE` | (ריק) | החלף את URL של פיקוד העורף (לטסטים בלבד) |
| `OREF_HIST_OVERRIDE` | (ריק) | החלף את URL של ההיסטוריה (לטסטים בלבד) |
| `DATA_DIR` | תיקיית הריפו | היכן נכתבים קבצי ה-runtime (`logs/`, `.store-snapshot.json`, `.vapid-keys.json`, `.push-subs.json`). הטסטים מצביעים עליו לתיקייה זמנית כדי לא לכתוב אזעקות מדומות להיסטוריה שלכם |
| `RATE_LIMIT_PER_MIN` | `120` | מגבלת בקשות לדקה לכל IP (override קיים לטסטי E2E בלבד) |
| `SHELTERS_URL` | (ריק) | URL חיצוני ל-JSON של מקלטים אמיתיים (למשל מ-API של הרשות המקומית שלך). הקליינט מאחה אם זמין; אחרת fallback ל-~34 דוגמאות illustrative |
| `TELEGRAM_TOKEN` | (ריק) | Bot token לטלגרם |
| `TELEGRAM_CHANNEL` | (ריק) | Channel ID לטלגרם |

### ⚠️ לגבי דיוק נתוני המקלטים

ה-`SHELTERS_DEFAULT` המובנה (~34 נקודות, אחת לכל עיר גדולה, מסומנות "לדוגמה") הוא **illustrative בלבד** — נקודת מרכז-עיר גסה, לא כתובת מקלט מאומתת. בדקנו: **אין ב-data.gov.il מאגר CKAN פתוח וניתן-לשליפה** של מקלטים ציבוריים (שאילתת API רשמית מחזירה 0 תוצאות); המידע קיים כשכבת GovMap פנימית ללא API מתועד ומאוחד ארצי.

**עדכון (2026-07 עד 2026-08):** מצאנו שלושה מקורות אמיתיים עד כה:
- **תל אביב-יפו** — `gisn.tel-aviv.gov.il`, שכבה 592, ~374 מקלטים עם כתובת, סוג וסטטוס כשירות אמיתיים ([opendata.tel-aviv.gov.il](https://opendata.tel-aviv.gov.il/)).
- **ירושלים** — `jerusalem.datacity.org.il`, ~215 מקלטים (מספר מקלט בלבד, ללא כתובת — זה כל מה שהמקור הרשמי מפרסם).
- **חיפה** — `opendata.haifa.muni.il`, ~276 רשומות מיגון (מקלטים + מיגוניות), עם כתובת וסוג מלאים — השכבה העשירה ביותר מבין השלוש.

האפליקציה שולפת ומטמיעה את שלושתן אוטומטית (`GET /api/shelters/{tel-aviv,jerusalem,haifa}`, מטמון 24 שעות בצד השרת) **רק כשלא הוגדר `SHELTERS_URL`** — הן מחליפות את הדוגמאות הכלליות של אותן ערים במרקרים אמיתיים. **שאר הערים בארץ עדיין illustrative בלבד.** נבדקו גם ראשון לציון ופתח תקווה — לשתיהן אין שכבת GIS פתוחה וניתנת-לשליפה למקלטים (רק PDF/דף סטטי); לבאר שבע יש רישום קטלוגי אמיתי ב-ArcGIS Hub (`gis-beer-sheva.opendata.arcgis.com`, ~81 רשומות) אך ה-endpoint בפועל (`opendatagis.br7.org.il`) לא הגיב מכאן — כנראה חסום מחוץ לישראל — ולכן לא חובר עדיין. אם יש לעירייה שלכם שכבת GIS פתוחה דומה (ArcGIS REST / WFS / CSV), אפשר להצביע אליה דרך `SHELTERS_URL` ולקבל את אותה רמת דיוק. דיוק מזויף מסוכן יותר מהיעדר דיוק באפליקציית בטיחות — לכן ההבחנה בין "אמיתי" ל"לדוגמה" נשארת חדה ומתועדת.

### פורמט `SHELTERS_URL`

JSON עם מערך אובייקטים: `[{lat: number, lng: number, n: string}, ...]`. `n` הוא שם המקלט (יתחתך ל-120 תווים). מקסימום 5000 פריטים. ה-API נקרא פעם אחת בטעינת הקליינט וזמין דרך `GET /api/config`. דוגמה:

```json
[
  {"lat": 32.0850, "lng": 34.7820, "n": "מקלט דיזנגוף 99"},
  {"lat": 31.7683, "lng": 35.2137, "n": "מקלט יפו 25"}
]
```

---

## 🔗 חיבור ל-OREF

המערכת מתחברת ל-API הפתוח של פיקוד העורף — **ללא צורך ב-signup או מפתחות**:

- **Endpoint:** `https://www.oref.org.il/WarningMessages/alert/alerts.json`
- **Polling:** כל 2 שניות
- **Headers נדרשים:** Accept-Language: he, X-Requested-With: XMLHttpRequest, Referer
- **קטגוריות:** cat=1 רקטות, cat=2 כטב"מ, cat=3 רעידת אדמה, cat=6 צונאמי

---

## 🐳 Docker

```bash
# Build & Run
docker-compose up -d

# עם משתני סביבה
ADMIN_PASS=mypass HEALTH_WEBHOOK=https://hooks.slack.com/xxx docker-compose up -d

# Logs
docker-compose logs -f
```

---

## ☁️ פריסה

### Vercel (בשימוש בפועל — זו הגרסה החיה למעלה, **ללא אזעקות אמיתיות**)

הריפו מחובר ל-Vercel דרך אינטגרציית ה-GitHub שלה (Import Project ב-[vercel.com/new](https://vercel.com/new), zero-config — Vercel מזהה `"framework":"node"` אוטומטית, אין `vercel.json` בריפו). כל `git push` ל-`main` פורס ל-production; כל branch/PR מקבל preview deployment נפרד עם URL משלו. אין setup נוסף מעבר לחיבור הראשוני של הריפו לפרויקט ב-Vercel dashboard.

**⚠️ מגבלה ידועה (אומתה ב-2026-10-16)**: פיקוד העורף (Akamai) מחזיר "Access Denied" לבקשות ממרכזי נתונים מחוץ לישראל, ו-Vercel פועל מפרנקפורט/וושינגטון — השרת שם **אף פעם לא הצליח למשוך אזעקה אחת** (`last_poll_ago: null` ב-`/api/health`). עד v1.6.2 זה היה שקט לגמרי: `/api/health` החזיר `ok` והאפליקציה הציגה "מחובר" + "הכל שקט". מ-v1.6.4 `/api/health` מחזיר `status: "degraded"` + `upstream_ok: false` והלקוח מציג באנר אזהרה. כדי לקבל אזעקות אמיתיות צריך להריץ את השרת מכתובת IP ישראלית (מחשב בית, VPS ישראלי) ו/או להגדיר `FALLBACK_ALERT_URL`.

**שים לב**: השרת בנוי כתהליך ארוך-חיים אחד (`http.createServer` + `setInterval` polling כל 2s + store בזיכרון + חיבורי SSE ארוכים ב-`/api/stream`) — לא ארכיטקטורת serverless קלאסית. הוא אכן רץ כתהליך יציב ב-Vercel (ה-`uptime` עולה), אבל אם ייתקלו בבעיות ייחודיות ל-serverless (state שמתאפס בין invocations, timeouts על SSE ארוך) — זו הסיבה.

### Fly.io (מוכן אך לא מחובר כרגע)

הריפו גם כולל [fly.toml](fly.toml) ו-[.github/workflows/deploy.yml](.github/workflows/deploy.yml) שמיועדים לפרוס אוטומטית ל-Fly.io בכל push ל-`main` — **אבל ה-workflow הזה כשל בכל ריצה עד כה** (`FLY_API_TOKEN` לא הוגדר מעולם כ-secret ב-GitHub, כך ש-`flyctl deploy` נכשל מיד עם "no access token available"). `https://red-alert.fly.dev` לא פנוי כרגע. ההוראות למטה עדיין תקפות אם תרצו להשלים את ה-setup בעצמכם (או כאלטרנטיבה/גיבוי ל-Vercel) — פשוט לא הושלמו.

### setup חד-פעמי (3 דקות)

```bash
# 1. התקנת CLI + יצירת חשבון (חינמי, אישור באמצעות כרטיס בלי חיוב)
curl -L https://fly.io/install.sh | sh     # macOS/Linux
# או: iwr https://fly.io/install.ps1 -useb | iex   # Windows PowerShell
flyctl auth signup

# 2. יצירת האפליקציה ב-Fly (השם חייב להיות גלובלית-ייחודי; ערוך את fly.toml בהתאם)
flyctl apps create red-alert        # → https://red-alert.fly.dev

# 3. הגדרת secrets (לא ב-fly.toml — אלה מוצפנים)
flyctl secrets set ADMIN_PASS="$(openssl rand -hex 16)"
flyctl secrets set FALLBACK_ALERT_URLS=""    # אופציונלי
flyctl secrets set HEALTH_WEBHOOK=""         # אופציונלי (Slack/Discord)

# 4. יצירת deploy token לשימוש ב-GitHub Actions
flyctl tokens create deploy -x 99999h
# העתק את הפלט.

# 5. ב-GitHub: Settings → Secrets and variables → Actions → New repository secret
#    Name:  FLY_API_TOKEN
#    Value: <ה-token מצעד 4>

# 6. דחיפה ראשונה
git push origin main
```

אם כל 6 הצעדים הושלמו נכון, ה-workflow ירוץ ב-Actions tab, יבנה Docker image מ-`Dockerfile`, ידחוף ל-Fly, ויאמת `/api/health` — וה-URL (`https://red-alert-<app-name>.fly.dev`, לפי השם שנבחר בצעד 2) יעלה. בדקו ב-Actions tab שהריצה באמת ירוקה — secret חסר/שגוי נכשל בשקט מבחינת המשתמש (ה-push עצמו מצליח, רק ה-deploy נכשל).

### למה Fly ולא Render/Railway/Heroku?

- **SSE עובד מעולה** — חיבורים ארוכים, לא נחתכים
- **`auto_stop_machines = false`** — ה-VM לא נרדם → אזעקות בזמן אמת
- **HTTPS אוטומטי** — Web Push דורש זאת
- **Frankfurt region** — ~80ms לישראל
- **Free tier**: 3 VMs קטנים + 160GB egress/חודש (מספיק לטרפיק רגיל)

### post-deploy hardening

```bash
# הגדל זיכרון לעומסים גדולים (default 256MB מספיק עד ~500 SSE clients):
flyctl scale memory 512

# פרוס בכמה regions:
flyctl regions add waw ams        # Warsaw + Amsterdam
flyctl scale count 2 --region fra # 2 VMs ב-Frankfurt

# מעקב בזמן אמת:
flyctl logs                       # streaming logs
flyctl status                     # מצב VMs + checks
flyctl dashboard                  # פותח את ה-UI ב-Fly
```

### Persistent volume (אופציונלי) — שמירת VAPID keys בין deploys

ללא volume, בכל deploy ה-VAPID keys נוצרים מחדש → push subscribers ישנים מתנתקים בשקט. לפרודקשן מומלץ:

```bash
flyctl volumes create alertmap_data --region fra --size 1
# ערוך fly.toml — בטל הערה ב-[mounts] בלוק
# עדכן server.js שיכתוב VAPID + push-subs ל-/app/data
```

---

## 🔒 HTTPS (נדרש ל-Web Push)

הדפדפן **לא מאפשר Web Push ב-HTTP** (חוץ מ-`localhost`). לפריסה ציבורית — שים reverse proxy מול השרת ב-`:3000`.

### אופציה 1 — Caddy (קל ביותר, HTTPS אוטומטי)

`Caddyfile`:
```
alertmap.example.com {
  reverse_proxy localhost:3000 {
    flush_interval -1   # חיוני ל-SSE: מבטל בוצרינג של תגובות
  }
}
```

```bash
caddy run --config Caddyfile
```

### אופציה 2 — nginx + certbot

`/etc/nginx/sites-enabled/alertmap`:
```nginx
server {
  listen 443 ssl http2;
  server_name alertmap.example.com;
  ssl_certificate /etc/letsencrypt/live/alertmap.example.com/fullchain.pem;
  ssl_certificate_key /etc/letsencrypt/live/alertmap.example.com/privkey.pem;

  location / {
    proxy_pass http://127.0.0.1:3000;
    proxy_http_version 1.1;
    proxy_set_header Connection "";
    proxy_buffering off;            # חיוני ל-SSE
    proxy_read_timeout 24h;         # SSE לא מתנתק
    proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
  }
}
```

```bash
sudo certbot --nginx -d alertmap.example.com
```

### אופציה 3 — Cloudflare Tunnel (ללא פתיחת פורט)

```bash
cloudflared tunnel --url http://localhost:3000
```

---

## 🤖 Telegram Bot

```bash
TELEGRAM_TOKEN=123:ABC TELEGRAM_CHANNEL=@my_channel node telegram-bot.js
```

ללא תלויות — קריאה ל-Telegram Bot API (`sendMessage`) דרך `https` גולמי, אין יותר `npm install`.

---

## 🧪 בדיקות + CI

```bash
node test/unit.js           # node:test runner — 100+ unit tests (incl. full i18n key-parity)
node test/integration.js    # API-level integration: mock OREF → server → SSE (16 assertions, incl. dead feed → degraded)
node test/e2e.js            # real-browser E2E via Playwright (needs Chrome/Edge installed locally)
npm run test:all            # כל השלושה
npm run lint                # ESLint (flat config, devDependency)
```

CI ב-[.github/workflows/test.yml](.github/workflows/test.yml) — מריץ unit + integration על Node 18/20/22 (Ubuntu) + Node 20 (Windows + macOS), ועוד job נפרד ל-E2E על Chrome המובנה של ה-runner. Dependabot ב-[.github/dependabot.yml](.github/dependabot.yml) — שבועי ל-npm, חודשי ל-GitHub Actions ול-Docker.

`test/unit.js` משתמש ב-`node:test` המובנה (Node 18+) ובודק פונקציות פניניות (escapeHtml, formatShelter, shelterClass, distanceKm, isDND, fuzzyMatch, isRTL) וכן ששלל 14 השפות ב-`LN` חולקות בדיוק את אותו סט מפתחות. `test/integration.js` מקים שרת mock של OREF, מצביע אליו דרך `OREF_URL_OVERRIDE`, ובודק שאזעקה זורמת ל-`/api/alerts`, ל-SSE, ול-`/api/health` (12 assertions) — הכל ברמת API, בלי דפדפן. `test/e2e.js` מריץ Chrome אמיתי דרך Playwright (`channel:'chrome'`, לא מוריד דפדפן bundled) ובודק רגרסיות UI קונקרטיות מהיסטוריית הפרויקט (פוקוס בחיפוש, שימור טאב, רוחב ניווט מובייל, תוויות מקלטים, צבעי option).

קונפיג ESLint ב-[eslint.config.js](eslint.config.js) (flat config) — מינימלי, מתמקד בחיפוש באגים אמיתיים (`no-unused-vars`, `no-undef`, `no-redeclare`, `eqeqeq`); לא אכפתי לסגנון בכוונה כי הקוד דחוס במכוון.

---

## 📊 Prometheus / Observability

`GET /metrics` (admin-authed, פורמט exposition 0.0.4) — מתאים לסקרייפר Prometheus. מציין:
- `alertmap_uptime_seconds`, `alertmap_memory_rss_bytes`, `alertmap_memory_heap_used_bytes`
- `alertmap_requests_total`, `alertmap_alerts_total`
- `alertmap_oref_polls_total`, `alertmap_oref_errors_total`, `alertmap_oref_latency_ms`
- `alertmap_active_alerts`, `alertmap_sse_clients`
- `alertmap_push_subscribers`, `alertmap_push_sent_total`, `alertmap_push_errors_total`
- `alertmap_fallback_active`

```yaml
# prometheus.yml
scrape_configs:
  - job_name: alertmap
    metrics_path: /metrics
    basic_auth: { username: admin, password: 'changeme' }
    static_configs: [{ targets: ['alertmap.internal:3000'] }]
```

---

## 🌐 Embed widget

הטמעה באתר חיצוני בשורה אחת:

```html
<script src="https://your-alertmap.example.com/embed.js"
        data-lang="he"
        data-city="חיפה"
        data-theme="dark"
        data-width="450px"
        data-height="350px"></script>
```

הסקריפט מזריק `<iframe>` עם `?embed=1` — מצב מינימלי ללא header/sidebar/mobile nav, מפה מלאה. הקליינט מזהה את הדגל ב-URL ומחיל מחלקת `html.embed`.

---

## 🔗 Shareable URLs

המצב מסונכרן ל-URL בזמן אמת ב-`history.replaceState`. ניתן להעתיק את הקישור הנוכחי לשיתוף:

| פרמטר | דוגמה | פעולה |
|---|---|---|
| `?lang=` | `?lang=en` | שפה — אחת מ-14 (he/en/ar/ru/am/ti/th/tl/uk/fr/es/ro/hi/zh) |
| `?theme=` | `?theme=light` | ערכת נושא |
| `?city=` | `?city=שדרות` | flyTo לעיר בטעינה |
| `?embed=1` | `?embed=1` | מצב iframe מצומצם |

כפתור 🔗 בטאב "אודות" משתמש ב-`navigator.share` או clipboard.

---

## 💛 תמיכה בפרויקט / Support

הפרויקט חינמי וקוד פתוח. אם הוא עוזר לכם — אפשר לתמוך באחת מהדרכים הבאות כדי לכסות שרתים ופיתוח:

- **[☕ ko-fi.com/solvaris1](https://ko-fi.com/solvaris1)**
- **[🍵 buymeacoffee.com/solvaris](https://buymeacoffee.com/solvaris)**
- **[💛 patreon.com/c/Solvaris](https://www.patreon.com/c/Solvaris)**

כפתורי התרומה מופיעים גם בכל טאב באפליקציה (הכרטיס המלא, דו-לשוני, בטאב "אודות"). לשינוי הקישורים — ערכו את `DONATE_LINKS` ב-[index.html](index.html) (מערך ריק מסתיר את הכרטיס לגמרי).

---

## 🔒 אבטחה

ראו [SECURITY.md](.github/SECURITY.md) — נוהל דיווח פגיעויות, checklist hardening לפריסה ציבורית, והחלטות עיצוב מכוונות (CORS פתוח, CSP עם `unsafe-inline`).

---

## 🤝 תרומה לפרויקט

PRs מתקבלים בברכה! ראו [CONTRIBUTING.md](.github/CONTRIBUTING.md) — הגדרת סביבת פיתוח, הרצת בדיקות, מוסכמות סגנון, ותבניות ל-issues/PRs. היסטוריית שינויים ב-[CHANGELOG.md](CHANGELOG.md).

---

## 📜 רישיון

[MIT](LICENSE) — שימוש חופשי.

---

<div align="center">

**נתונים: [פיקוד העורף](https://www.oref.org.il/) | מפה: [Leaflet](https://leafletjs.com/) + [CARTO](https://carto.com/)**

⚠️ פעל תמיד לפי הנחיות גורמי הביטחון הרשמיים

</div>

נוצר על ידי Solvaris · [עוד משחקים, תוספים וכלים](https://solvaris-website.pages.dev/he/)
