<h1 align="center">🇯🇵 NeruGo</h1>

<p align="center">
  <strong>A gamified Japanese learning platform for Spanish-speaking learners.</strong><br/>
  From your first hiragana to passing the JLPT N5, with lessons, mini-games, mock exams and natural-sounding Japanese voice audio.
</p>

<p align="center">
  <img src="https://img.shields.io/badge/status-in%20development-orange?style=flat" />
  <img src="https://img.shields.io/badge/live%20demo-coming%20soon-lightgrey?style=flat" />
  <img src="https://img.shields.io/badge/source-private-blue?style=flat" />
</p>

> **Note:** This is a showcase repository. NeruGo's source code lives in a private repository; this page describes the product and what I built.
>
> **Live demo:** not yet publicly deployed. A public link will be added here at launch.

---

## 📸 Gallery

<p align="center">
  <img src="screenshots/hero-kana.gif" alt="NeruGo home page with falling kana" width="100%" />
  <br/><sub><b>Home page</b>: animated hero with falling kana</sub>
</p>

| | |
|---|---|
| ![Word tooltips](screenshots/word-tooltips.gif) | ![NPC chat mini-game](screenshots/npc-chat.gif) |
| **Every Japanese word shows its reading and meaning on hover, and plays audio on click** | **Per-lesson mini-game: NPC chat with instant feedback** |
| ![Kana Rain](screenshots/kana-rain.gif) | ![Stroke order](screenshots/stroke-order.gif) |
| **Kana Rain: type the romaji before the kana hit the ground** | **Animated stroke order for every kana** |
| ![Course map](screenshots/lessons.jpg) | ![Lesson](screenshots/lesson.jpg) |
| **N5 course: 53 lessons in 6 blocks** | **Lesson view: explanation, examples, etymology and tabs for vocabulary, grammar, mini-game, exam and forum** |
| ![JLPT mock exam](screenshots/jlpt-mock.jpg) | ![Weekly league](screenshots/league.jpg) |
| **Full JLPT-style mock exams, timed by section** | **Weekly league** (*demo data*) |
| ![Kanji guide](screenshots/kanji.jpg) | ![Vocabulary](screenshots/vocabulary.jpg) |
| **Kanji guide: 287 kanji in 13 categories** | **Vocabulary: 900+ entries in 24 categories** |
| ![Listening](screenshots/listening.jpg) | ![Mini-mangas](screenshots/mini-mangas.jpg) |
| **Listening practice with Review and Test modes** | **Illustrated mini-mangas for real reading practice** |
| ![Flashcards](screenshots/flashcards-srs.gif) | ![Profile](screenshots/profile.jpg) |
| **Spaced-repetition flashcards (SM-2) built from your lessons** | **Profile with EXP, streaks, weekly goal and badges** |
| ![Features](screenshots/features.jpg) | ![Tools](screenshots/tools.jpg) |
| **Landing page: the method** | **Tools: romaji ↔ kana, conjugator, stroke practice** |

<sub>The weekly league screenshot uses made-up demo users. Everything else is the real app, captured from a local test environment.</sub>

---

## 💡 What is NeruGo?

NeruGo teaches **functional Japanese**: the goal isn't only to pass an exam, but to actually understand and use the language. Passing the **JLPT N5** is the minimum bar, and the whole course is built around it.

Each lesson explains not just *what* to say but *why*: the origin of expressions, cultural notes and curiosities. Small, high-value **N4 extras** are included and clearly labelled so learners can go a step further without losing focus.

The platform is **freemium**: a large part of the course is free, and a subscription unlocks the full content (premium lessons, readings, extra listening and mock exams).

The interface is currently in **Spanish**, the target audience. English support is planned.

---

## ✨ Features

### 📚 Learning content
- **Full JLPT N5 course: 53 lessons** organised in thematic blocks, each with explanations, examples, a grammar tab and an exam.
- **Block exams** and **2 full JLPT-style mock exams** that mirror the real test format.
- **900+ N5 vocabulary entries** in 24 categories, with N4 vocabulary as an extra.
- **Kanji guide with 287 kanji** (all of N5 plus the most common N4) in 13 categories, with readings, examples and radicals.
- **Listening practice** (22 N5 monologues and conversations) with a *Review* mode (line-by-line text and translation) and a *Test* mode (limited replays, just like the real exam).
- **15 illustrated mini-mangas** (easy, medium and hard) with panel-by-panel translation, vocabulary and grammar in context.
- **Learning tools**: romaji ↔ kana converter, verb conjugator, and animated stroke order for kana and kanji.

### 🔊 Audio and reading aids
- **~4,350 pre-generated audio clips** with a natural Japanese voice (VOICEVOX), with browser text-to-speech as a fallback.
- **Interactive words**: hover or tap any Japanese word in a lesson to see its reading and meaning; click it to hear it. Every example sentence has a ▶ play button.
- Readings are shown on demand instead of furigana everywhere, so learners actually train their kanji recognition.

### 🎮 Gamification
- **A custom mini-game for every lesson** (30+ games): telling the time, ordering at a restaurant, giving directions, conjugating verbs, choosing particles, shopping, the weather and more.
- **Kana Rain**: an arcade game to drill hiragana and katakana.
- **Conversational NPC chat** scenarios to practise real dialogues.
- **Daily quiz**, **EXP**, **streaks**, **badges** and a **weekly league** with automatic weekly reset.
- **Spaced-repetition flashcards** (SM-2 algorithm) with decks built from the lessons you've studied.

### 👥 Accounts, community and admin
- Sign up with **email/password or Google**.
- **Public profiles** with avatar, stats and badges, plus in-app notifications.
- **Per-lesson forum** with threads, replies and voting.
- **Freemium model**: the server enforces free vs premium content, and the Stripe subscription backend (webhooks) is in place. Checkout will be switched on at launch.
- **Admin panel**: platform stats, user management (grant/revoke subscriptions, ban, rename), inline lesson and exam editing, and forum moderation.

---

## 🛠️ Tech stack

| Layer | Technology |
|---|---|
| **Frontend** | React 19, Vite, React Router, Tailwind CSS, Framer Motion, i18next |
| **Backend** | Node.js, Express 5, Zod (validation) |
| **Database** | PostgreSQL, using raw SQL (no ORM) |
| **Auth** | Custom JWT authentication (bcrypt) + Google OAuth 2.0 |
| **Payments** | Stripe (subscriptions + webhooks) |
| **Security** | Helmet, rate limiting, CORS, input sanitisation (DOMPurify) |
| **Audio** | VOICEVOX (pre-generated clips) + Web Speech API fallback |
| **Tooling** | Python scripts for audio generation and content pipelines |

---

## 🏗️ Architecture

```mermaid
flowchart LR
    U["👤 Learner<br/>(browser)"] --> C

    subgraph Client["Frontend · React 19 + Vite"]
        C["SPA<br/>Lessons · Games · Exams<br/>Flashcards · Profile · Admin"]
        A["Static audio<br/>~4,350 VOICEVOX clips"]
    end

    C -- "REST API (JSON)" --> S
    C -. "plays" .-> A

    subgraph Server["Backend · Node.js + Express 5"]
        S["API<br/>auth · lessons · exams<br/>progress · league · forum · admin"]
        G["Gamification<br/>EXP · streaks · badges"]
        R["SRS engine<br/>(SM-2)"]
        W["Weekly league<br/>reset job"]
    end

    S --> G
    S --> R
    W --> DB
    S -- "raw SQL" --> DB[("PostgreSQL")]
    S <-- "OAuth 2.0" --> GO["Google"]
    S <-- "checkout · webhooks" --> ST["Stripe"]
```

**Key design decisions**
- **No ORM:** queries are written directly in SQL against PostgreSQL, for full control over performance and schema.
- **Custom auth:** JWT-based sessions built from scratch, with Google OAuth implemented manually (no auth library).
- **Content in the database:** lessons, exams and mock tests are stored as structured data, so they can be edited from the admin panel without redeploying.
- **Free vs premium on the server:** premium lessons and readings are only served to authenticated subscribers; the client never receives locked content.
- **Pre-generated audio:** all audio is generated ahead of time with a script, so the app needs no TTS server at runtime and loads instantly.

---

## 👨‍💻 What I built

NeruGo is a **solo project**: I designed and built the whole product end to end.

- **Product and curriculum design:** structured the N5 syllabus into 53 lessons, wrote the teaching approach (functional Japanese + JLPT N5 as the bar) and designed the exams and mock tests.
- **Frontend:** the full React application, including 30+ interactive mini-games, the lesson viewer with interactive word tooltips, the exam and mock-exam flows, flashcards, listening practice and the admin panel.
- **Backend:** the REST API, database schema, authentication (JWT + Google OAuth), gamification engine, spaced-repetition logic, weekly league reset and Stripe subscription handling.
- **Content pipeline:** scripts to generate thousands of audio clips with VOICEVOX, import vocabulary and seed lessons into the database.
- **Security and operations:** rate limiting, security headers, input validation and sanitisation, admin tooling and deployment preparation.

---

## 🚀 Status

NeruGo is **feature-complete for the N5 level** and in pre-launch: content is being reviewed and refined, and public deployment is the next step. N4 and higher levels are planned.

---

## 📫 Contact

Interested in the project or want a walkthrough of the code? Reach me on [LinkedIn](https://www.linkedin.com/in/nestormaneiroperez/).

<sub>Audio voice: VOICEVOX:冥鳴ひまり</sub>
