# Architecture — InstaDM Agent

> ארכיטקטורת המערכת: **מה מפעיל את הסוכן (טריגר), מאיפה המידע מגיע, ולאן הפלט נשלח.**
> הפלטפורמה: **Claude Managed Agents** (Anthropic). ההחלטה מוסברת בסעיף 8.
> מסמך משלים ל-[SPEC.md](SPEC.md).

---

## 1. תמונת על: כל רכיבי המערכת

```mermaid
flowchart LR
    subgraph EXT["🌍 מקורות חיצוניים"]
        IG["📱 Instagram<br/>לקוח שולח DM"]
        OWNER["👩‍🍳 בעל העסק<br/>טלפון / דשבורד"]
    end

    subgraph BACKEND["🖥️ השרת שלנו (Backend API)"]
        WH["Webhook Receiver<br/>אימות חתימה של Meta"]
        Q["Queue + Dedupe<br/>לפי message_id<br/>rate limit לכל לקוח"]
        ORCH["Session Orchestrator<br/>יוצר session ב-API"]
        TOOLS["Custom Tools Server<br/>get_conversation · search_catalog<br/>check_stock · send_message<br/>send_product_card · create_lead<br/>create_order_draft · flag_for_owner"]
        EVT["Event Handler<br/>webhooks מ-Anthropic"]
    end

    subgraph ANTH["🤖 Claude Platform (Anthropic)"]
        AGENT["Agent: insta-dm-agent v1<br/>Sonnet 5.5"]
        LOOP["Session = הלולאה<br/>בתוך Environment<br/>insta-limited"]
        MEM[("🧠 Memory Stores<br/>business-facts (ro)<br/>dm-notes (rw)")]
        VAULT["🔐 Vault<br/>IG page token · Google OAuth<br/>backend key"]
        DEP["⏰ Deployment<br/>סיכום יומי 21:00"]
    end

    subgraph DATA["🗄️ נתונים (World)"]
        DB[("PostgreSQL<br/>clients · conversations<br/>leads · orders · sessions_log")]
        CAT[("Catalog + Stock<br/>Shopify / Sheet")]
        SHEET[("Google Sheets<br/>Leads sheet")]
    end

    subgraph OUT["📤 פלט"]
        DASH["📊 Dashboard<br/>לידים · שיחות · עלות"]
        PUSH["🔔 WhatsApp / Push<br/>התראות + אישורים"]
        MAIL["📧 Gmail<br/>דוח יומי"]
    end

    IG -->|"DM event"| WH --> Q --> ORCH
    ORCH -->|"create session"| LOOP
    AGENT -.->|"מוגדר ב"| LOOP
    MEM <-->|"read / write"| LOOP
    VAULT -.->|"מזריק מפתחות ביציאה"| LOOP
    LOOP <-->|"tool_use / tool_result"| TOOLS
    TOOLS <--> CAT
    TOOLS --> DB
    TOOLS -->|"send_message"| IG
    TOOLS --> SHEET
    TOOLS -->|"flag_for_owner"| PUSH
    LOOP -->|"idle / terminated"| EVT --> DB
    DB --> DASH
    DEP -->|"cron"| LOOP
    LOOP -->|"gmail MCP"| MAIL
    OWNER -->|"אישור הזמנה"| EVT
    PUSH --> OWNER
    DASH --> OWNER
```

---

## 2. הטריגרים: מה גורם לסוכן לרוץ

| # | טריגר | מאיפה | איך | מה הסוכן מקבל |
|---|---|---|---|---|
| 1 | **DM חדש** (הראשי) | Instagram → Meta Webhook | השרת קורא ל-`API: create session` | `"New DM from ig_xxx (message_id=…): '<text>'"` |
| 2 | **סיכום יומי** | Deployment, cron `0 21 * * *` Asia/Jerusalem | Anthropic מתזמנת | `"Summarize today's DMs…"` |
| 3 | **אישור / דחייה של בעל העסק** | כפתור בדשבורד או ב-WhatsApp | event נכנס ל-session שממתין (idle) | `tool approval: allow / deny` |
| 4 | **בדיקה ידנית** | Console → Sessions → New / Run now | ידני | שיחת בדיקה (Rehearsal) |

**הטריגר הוא אירוע, לא polling:** Meta דוחפת webhook, ואנחנו לא שואלים כל דקה "יש הודעה חדשה?".

---

## 3. זרימת המידע: DM אחד מקצה לקצה

```mermaid
sequenceDiagram
    autonumber
    actor C as 📱 לקוח
    participant META as Meta / Instagram
    participant BE as Backend (שלנו)
    participant DB as PostgreSQL
    participant CL as Claude Session
    participant MEM as Memory Stores
    participant T as Custom Tools
    actor O as 👩‍🍳 בעל העסק

    C->>META: "יש עוגת שוקולד ללא גלוטן לשישי?"
    META->>BE: POST /webhook (X-Hub-Signature)
    BE->>BE: אימות חתימה + dedupe(message_id)
    BE->>DB: INSERT conversations (inbound)
    BE->>CL: create session (agent v1, env, stores, vault, $0.10)

    loop הלולאה של Anthropic (עד 15 סבבים)
        CL->>MEM: read brand.md, faq.md, policies.md, customers/<handle>.md
        CL->>T: tool_use get_conversation
        T-->>CL: tool_result (20 הודעות)
        CL->>T: tool_use search_catalog / check_stock
        T-->>CL: cake_almond_choc · ₪180 · זמין
        CL->>T: tool_use send_product_card + send_message
        T->>META: Send API
        META->>C: כרטיס מוצר + תשובה
        CL->>T: tool_use create_lead(hot)
        T->>DB: INSERT leads
        CL->>MEM: edit customers/<handle>.md
    end

    CL-->>BE: webhook: session terminated + summary + usage
    BE->>DB: INSERT sessions_log (intent, action, cost)
    DB-->>O: הדשבורד מתעדכן (ליד חדש 🔥)
```

### כשנדרש אישור (create_order_draft = always ask)

```mermaid
sequenceDiagram
    autonumber
    actor C as 📱 לקוח
    participant CL as Claude Session
    participant BE as Backend
    actor O as 👩‍🍳 בעל העסק

    C->>CL: "כן, תכינו לי"
    CL->>CL: tool_use create_order_draft
    CL-->>BE: webhook: session idle (requires_action)
    BE->>O: WhatsApp: "הזמנה ₪180 לשישי — לאשר?" [✅] [❌]
    O->>BE: ✅
    BE->>CL: event: tool approval = allow
    CL->>BE: tool_result: order 1042 נוצרה
    CL->>C: "ההזמנה נקלטה! נתראה בשישי 🎂"
```

---

## 4. הפלט: מה עושים עם מה שהסוכן מוציא

| פלט | נוצר ע"י | נשלח ל | מה עושים איתו |
|---|---|---|---|
| **תשובה ללקוח** | `send_message` / `send_product_card` | Instagram DM | הלקוח מקבל מענה תוך שניות |
| **ליד** | `create_lead` | PostgreSQL + Google Sheets | בעל העסק רואה בדשבורד ועושה follow-up |
| **טיוטת הזמנה** | `create_order_draft` | Shopify (אחרי אישור) | הופכת להזמנה אמיתית |
| **התראה** | `flag_for_owner` | WhatsApp / Push | תלונה, needs_owner, מקרה לא ברור |
| **שורת סיכום** `intent \| action \| needs_owner` | הודעת הסיום של הסוכן | `sessions_log` | סטטיסטיקה בדשבורד |
| **עלות + tokens** | Anthropic usage records | `sessions_log` | חיוב חודשי לכל לקוח |
| **עדכון זיכרון** | `write` / `edit` | Memory Store (dm-notes) | ה-session הבא חכם יותר |
| **דוח יומי** | Deployment → gmail MCP | Email לבעל העסק | סיכום יום: לידים, שאלות נפוצות, מה דורש טיפול |

**הפלט לא נשאר בצ'אט:** כל פלט נוחת במקום שבו מישהו או משהו משתמש בו, בין אם הלקוח, הדשבורד, החיוב או ה-session הבא.

---

## 5. בסיס הנתונים: מה נשמר ואיפה

לפי הכלל משיעור 6: **context להרצה הזו, notebook להרצה הבאה, database לכולם.**

```mermaid
erDiagram
    CLIENTS ||--o{ CONVERSATIONS : has
    CLIENTS ||--o{ LEADS : has
    CLIENTS ||--o{ ORDERS : has
    CLIENTS ||--o{ SESSIONS_LOG : has
    CONVERSATIONS ||--o| SESSIONS_LOG : "handled by"

    CLIENTS {
        uuid id PK
        string business_name
        string ig_page_id
        string vault_id "רק id — המפתח ב-Vault"
        string memstore_knowledge_id
        string memstore_notes_id
        string agent_version "pinned: 1"
        decimal monthly_budget
    }
    CONVERSATIONS {
        uuid id PK
        uuid client_id FK
        string ig_customer_id
        string message_id UK "dedupe"
        string direction "in / out"
        text body
        timestamp created_at
    }
    LEADS {
        uuid id PK
        uuid client_id FK
        string ig_customer_id
        string stage "cold / warm / hot"
        json product_ids
        text note
        timestamp created_at
    }
    ORDERS {
        uuid id PK
        uuid client_id FK
        string status "draft / approved / denied"
        decimal total
        string shopify_order_id
        string approved_by
    }
    SESSIONS_LOG {
        string session_id PK "sesn_..."
        uuid client_id FK
        uuid conversation_id FK
        string intent
        string action
        bool needs_owner
        string stop_reason
        int tokens
        decimal cost_usd
        string viewer_link "לינק לאירוע ב-Console"
    }
```

| מידע | איפה | למה |
|---|---|---|
| הודעות, לידים, הזמנות, עלויות | **PostgreSQL** | עובדות משותפות לדשבורד ולחיוב |
| קטלוג ומלאי | **Shopify / Sheet של העסק** | מקור האמת של העסק, נקרא רק דרך כלים |
| מותג, FAQ, לקחים, העדפות לקוח | **Memory Store** | המחברת של הסוכן בין sessions |
| טוקנים ומפתחות | **Vault** | הסוכן אף פעם לא רואה אותם |
| השיחה הנוכחית | **Context** | נמחקת בסוף ה-session |

---

## 6. הדשבורד: מה בעל העסק רואה

```text
┌──────────────────────────────────────────────────────────────┐
│  Dana Bakery · היום                          💰 $1.84 / $30 │
├───────────────┬───────────────┬──────────────┬───────────────┤
│ 💬 46 שיחות   │ 🔥 9 לידים    │ ⚠️ 2 לטיפולך │ ⏱️ 8 שנ' ממוצע│
├───────────────┴───────────────┴──────────────┴───────────────┤
│ ⚠️ ממתין לאישור                                             │
│   הזמנה ₪180 · עוגת שקדים · שישי        [✅ אשר] [❌ דחה]   │
│   תלונה: "העוגה הגיעה מעוכה"             [פתח שיחה]          │
├──────────────────────────────────────────────────────────────┤
│ 🔥 לידים חמים                                                │
│   ig_1784 · עוגת יום הולדת · שישי · hot      [פתח ב-IG]     │
│   ig_1790 · משלוח לחיפה · warm               [פתח ב-IG]     │
├──────────────────────────────────────────────────────────────┤
│ 📈 שאלות נפוצות היום: ללא גלוטן (12) · משלוחים (8) · שעות (5)│
└──────────────────────────────────────────────────────────────┘
```

| נתון בדשבורד | מקור |
|---|---|
| שיחות, לידים, ממתינים | PostgreSQL |
| אישור/דחייה | כפתור → Backend → `tool approval` event ל-session |
| עלות היום מול התקציב | `sessions_log.cost_usd` (מ-usage records) |
| "למה הסוכן ענה ככה?" | `viewer_link` → Session viewer ב-Console |

---

## 7. ניטור: שלושה ערוצים (שקף 27)

```mermaid
flowchart LR
    S["Claude Session"] -->|"Stream: events חיים"| LIVE["דשבורד חי<br/>+ אישורים בזמן אמת"]
    S -->|"Webhook: idle / failed"| BE["Backend"] --> ALERT["התראה לבעל העסק<br/>או לנו (run failed)"]
    S -->|"Records: usage / runs"| BILL["חיוב חודשי<br/>+ 'האם הסיכום רץ?'"]
    S -->|"Session viewer"| DEV["אנחנו: debug<br/>Tools tab · transcript"]
```

| ערוץ | מתי | שאלה שהוא עונה עליה |
|---|---|---|
| **Stream** | מישהו צופה | "מה הסוכן עושה עכשיו?" |
| **Webhook** | אף אחד לא צופה | "משהו צריך אותי?" |
| **Records** | בדיעבד | "כמה זה עלה? האם זה רץ אתמול?" |

---

## 8. למה Anthropic ולא Make

| קריטריון | Make | **Claude Managed Agent** ✅ |
|---|---|---|
| צורת המשימה | צעדים קבועים | **שיחה שמסתעפת**, נדרש שיקול דעת |
| זיכרון בין הרצות | Data store ידני | **Memory Store** עם גרסאות |
| מפתחות | בתוך ה-scenario | **Vault**, הסוכן לא רואה אותם |
| ריבוי לקוחות | scenario לכל לקוח | **agent אחד + vault + store לכל לקוח** |
| ניטור | היסטוריית runs | **Session viewer**, Tools tab, webhooks |

**Make כן נכנס לתמונה** כ-glue אופציונלי ללקוח שרוצה לחבר CRM משלו. Webhook מהשרת שלנו (`lead.created`) → תרחיש Make → HubSpot / Monday. זה צעדים קבועים, ולכן מתאים ל-Make (שקף 30).

---

## 9. אבטחה לאורך הזרימה

| נקודה | הגנה |
|---|---|
| Webhook נכנס מ-Meta | אימות `X-Hub-Signature-256` |
| כפילויות | `message_id` UNIQUE + `idempotency_key` |
| ספאם / עומס | rate limit לכל לקוח + budget ‏$0.10 ל-session |
| Prompt injection ב-DM | אין bash/web, מפתחות ב-Vault, כלל בפרומפט |
| רשת | Environment `insta-limited`: רק Instagram, Google (Sheets, Gmail) ו-API העסק |
| פעולות כותבות | `create_order_draft` = always ask |
| Webhook מ-Anthropic | אימות חתימה, ואז fetch של ה-session לפני פעולה |
