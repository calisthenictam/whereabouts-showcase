# 📍 Whereabouts | Outlook Add-in for Hybrid Teams

![Whereabouts preview](screenshots/00-hero.png)

**Whereabouts** is an Outlook add-in that answers one everyday question in a hybrid workplace: **"Who's in the office today?"**
Colleagues share which days and hours they work, and whether they are **on-site**, **remote**, **away** for a while, or **not working**. Everyone sees the whole team at a glance, in a side panel right inside Outlook, with no new app, no new password and no extra email.

> ▶️ **[Try the live demo](https://calisthenictam.github.io/whereabouts/)** (no sign-in, fictional colleagues) · 💻 **Source code:** [calisthenictam/whereabouts](https://github.com/calisthenictam/whereabouts) (MIT License)
>
> This page shows what the project does, how it is built, and the problems I solved along the way.

## 🎬 Feature Tour (1 min, with voice-over)

[![Whereabouts feature tour](video/whereabouts-preview.gif)](https://youtu.be/ZdXLUL23Qao)

▶️ **[Watch the full video with sound on YouTube](https://youtu.be/ZdXLUL23Qao)** (64 s): opening it in Outlook, the Team view, split days, several days at once, a colleague's calendar and Notify team.

<sub>Voice-over generated with ElevenLabs. All colleagues in the video are fictional demo data.</sub>

---

## 🎯 Problem I Solved

At my workplace, people announced where they would be working **by email**: *"Working from home tomorrow"*, *"In the office Mon–Wed"*, *"Doctor's appointment 12–2, back after."* With a growing hybrid team this caused real friction:

- 📨 **Inbox noise.** Dozens of short status emails a week, mixed in with real work.
- 🔍 **No overview.** To know who would be in the office on a given day, you had to search old emails and piece it together.
- ⏰ **Out of date fast.** Plans change, but the email from Monday doesn't.
- 🧩 **Partial days get lost.** "Office in the morning, appointment at noon, home in the afternoon" is hard to express in a subject line and harder to find later.

I wanted the information to live in **one shared place, inside the tool everyone already has open all day: Outlook**.

**Whereabouts turns status emails into a live team view:**

| Before | After |
|---|---|
| Status emails scattered across inboxes | One shared **Team** view per day, inside Outlook |
| Searching old mail to see who's in | Colour-coded list: **Working now · Away until 13:00 · Starts 12:30 · Finished · Not working** |
| "Home in the morning, office after lunch" in a subject line | **Time blocks** per day: On-site / Remote / Away, with hours added up automatically |
| A separate email for every vacation day | Pick **several days at once** (e.g. 10 days of vacation) in a calendar |
| No way to look ahead | Tap a colleague → their **month calendar** and upcoming time off |
| Email is still sometimes wanted | **Notify team** opens a ready-made Outlook draft (editable subject, message, picture) that you send yourself |

---

## 🧭 Where It Lives in Outlook

Whereabouts sits **inside Outlook as a side panel**, right next to your email. There's nothing to install on your computer and no new app to open.

![Whereabouts inside Outlook](screenshots/08-in-outlook.png)

1. Open any email and click **Apps** in the toolbar. A small list of your add-ins opens: choose **Whereabouts**.
2. Whereabouts opens as a **side panel** on the right (*Apps › Whereabouts*): the team for today, with live statuses.
3. **Pin** it to keep it open while you move between emails.

<sub>Illustration with fictional colleagues and emails.</sub>

---

## ✨ Key Features

### 👥 See the team
- **Today by default**, any day up to 90 days ahead (day strip, arrows, calendar, *Back to today*).
- **Live status that follows the clock**: green *Working now (on-site)*, purple *Working now (remote)*, amber *Away until… / Back at… / Starts…*, grey *Finished*, red *Not working*.
- **You're always at the top** of the list, with a ✏️ to edit your day.
- **Filters**: All / On-site / Remote / Off, with live counts.
- **Timeline bar** for split days; tap a card for the details and hours per block.

| Team view | Dark mode |
|---|---|
| <img src="screenshots/02-team-today.png" width="300"> | <img src="screenshots/07-team-dark.png" width="300"> |

### 🗓️ Set my schedule
- **Working / Not working** per day.
- **Time blocks**: split a day into On-site, Remote and Away (break, appointment…), each with an optional note.
- **Clock-style time fields** (hour and minute separately, 24 h) plus a 15-minute slider.
- **Hours add up automatically**: *"Working 8 h 30 min · On-site 4 h · Remote 4 h 30 min · Away 1 h"*.
- **Several days at once**: *From – to* (weekends skipped) or *Pick days*, e.g. two weeks of vacation in one save.
- Edit, delete (with **Undo**), and a list of your upcoming days.

| Split day with time blocks | Several days at once |
|---|---|
| <img src="screenshots/03-split-day.png" width="300"> | <img src="screenshots/06-several-days.png" width="300"> |

### 📅 Colleague calendar
Tap anyone's picture to see their **month at a glance** (on-site / remote / hybrid / off), day details, their email, and **upcoming time off** grouped across weekends.

### 📣 Notify team (optional)
Saving **never** sends email. If you want to announce something, **Notify team about my availability** opens a normal Outlook draft:
- **To:** everyone who uses Whereabouts
- **Subject:** pre-filled (*"Alex is working remote tomorrow, 08:00–17:00"*) and editable
- **Message** and an optional **picture**, attached into the email
- You review it and press **Send** yourself

| Colleague calendar | Notify team |
|---|---|
| <img src="screenshots/05-person-calendar.png" width="300"> | <img src="screenshots/04-notify.png" width="300"> |

---

## 🛠️ Technical Stack

| Layer | Technology |
|---|---|
| **Client** | Outlook add-in (task pane), **Office.js**, vanilla **JavaScript (ES modules)**, HTML, CSS (light/dark, narrow-pane layout) |
| **Sign-in** | **Microsoft Entra ID** (personal + work accounts) via **Supabase Auth**, run in an **Office dialog** (OAuth 2.0 + PKCE) |
| **Data** | **Supabase** (PostgreSQL) with **Row Level Security**, **Realtime** for live updates, **Storage** for email pictures |
| **Build** | **esbuild** (bundled, minified, code-split), environment-based config, no secrets in the repo |
| **Hosting & CI/CD** | **Cloudflare Pages**, automatic deploy on every push to `main` |
| **Quality** | Manifest validated with Microsoft's **office-addin-manifest** tool; automated UI checks in a headless browser |

### Architecture

```mermaid
flowchart LR
    subgraph Outlook["Outlook (web / new Outlook for Windows)"]
        TP["Whereabouts task pane<br/>(HTML · CSS · JS)"]
        DLG["Sign-in dialog<br/>(Office Dialog API)"]
    end
    CF["Cloudflare Pages<br/>static hosting · auto-deploy"]
    SB[("Supabase<br/>Postgres + RLS · Realtime · Storage")]
    MS["Microsoft Entra ID<br/>sign-in"]

    CF -- serves add-in --> TP
    TP -- opens --> DLG
    DLG -- OAuth + PKCE --> SB
    SB -- delegates login --> MS
    DLG -- session --> TP
    TP -- read / write own rows --> SB
    SB -- live changes --> TP
    TP -- "displayNewMessageForm()" --> Outlook
```

---

## 💻 How I Built It

The project ran as a series of small, testable steps, each tested in a browser preview and then in Outlook before moving on.

1. **Prototype in demo mode.** The whole UI first ran on local sample data, so the design could be tested quickly without any backend.
2. **Iterating on real feedback.** Each round of testing produced concrete improvements (see below), from split days to English-only dates.
3. **Security by design.**
   - People sign in with their **existing Microsoft account**; there's no new password.
   - The database decides who may change what: **Row Level Security** allows reading for signed-in users only, and **changes only to your own rows**, matched on the verified email in the login token.
   - Email/password and anonymous sign-ups are switched off, and anonymous visitors get no table rights at all.
   - Only the **publishable** key reaches the browser. The build **refuses** to run if a secret key is configured by mistake.
   - **Minimal Outlook permission** (`ReadItem`); the add-in never reads or sends mail on its own.
4. **Production setup.** GitHub repository → Cloudflare Pages (auto-deploy) → Supabase → Microsoft Entra app registration → manifest validated → tested in Outlook.
5. **Quality passes.** Two independent code reviews plus my own testing found and fixed issues such as session expiry, sign-out scope, time-zone/midnight handling, keyboard focus and accessibility.

### 🧠 Challenges I Ran Into (and how I solved them)

| Challenge | Solution |
|---|---|
| Outlook add-ins **block `alert()`/`confirm()`**, so *Delete* silently did nothing | Built an in-app dialog with **Undo** |
| The task pane **can't navigate to Microsoft's login page** | Sign-in runs in an **Office dialog**; the session is handed back to the pane with `messageParent` |
| Outlook can only attach files to a draft **from a URL** | Pictures are shrunk in the browser, uploaded to Supabase Storage, and attached by link |
| A personal Microsoft account **can't register apps without a directory** | Set up a free Azure directory, then registered the Entra app with minimal permissions |
| Dates followed the **computer's language** (German) | All dates fixed to English in one place |
| *"Home 8–12, doctor 12–13, office after"* didn't fit one time range | Redesigned days as **time blocks**, with totals and a timeline |
| Several days of vacation = many separate saves | Added a **range / multi-select calendar** that saves all days at once |
| Status should **change during the day** | Status and colours follow the clock and refresh on the minute |
| Session expiry left the UI frozen | Detect sign-out, show a clear message, return to the sign-in screen |

---

## 📈 Outcome

- **One shared, always-current view** of who is on-site, remote, away or off, inside Outlook.
- **Fewer status emails.** Notifying is optional and only one click away when it's still wanted.
- **Ready for a company rollout.** The same build switches to the company's Microsoft directory, limits sign-in to company accounts, and can be deployed centrally by IT.

| Area | What it delivers |
|---|---|
| **Team overview** | Live daily list with clock-based status and filters |
| **Planning** | Split days, several-day ranges, notes, 90-day horizon |
| **Look-ahead** | Colleague month calendar and upcoming time off |
| **Communication** | Optional Outlook draft with editable subject, message and picture |
| **Security** | Microsoft sign-in, database-enforced access rules, no secrets in code |

---

## 🔗 Repository Contents

- `README.md`: this overview
- `screenshots/`: app screenshots, taken in **demo mode** with fictional colleagues
- `video/`: feature tour video (MP4), preview GIF and the voice-over script
- `LICENSE`: MIT License

*Source code: [calisthenictam/whereabouts](https://github.com/calisthenictam/whereabouts).*

## Skills Demonstrated

JavaScript (ES modules) · Office.js / Outlook Add-ins · OAuth 2.0 & PKCE · Microsoft Entra ID · Supabase (PostgreSQL, Row Level Security, Realtime, Storage) · SQL · Cloudflare Pages · CI/CD · esbuild · UI/UX Design · Accessibility · Security by Design · Requirements Gathering & Iteration
