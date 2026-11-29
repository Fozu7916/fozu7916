<div align="center">

# Aleksey Shikin
[fozu-dev.site](https://fozu-dev.site) · [GitHub](https://github.com/Fozu7916)

### Backend Developer · C# / .NET

Software Engineering student at Tomsk Polytechnic University.  
I build **APIs, real-time services and data-driven backend systems** with **C# and .NET 10**.  
Building an offline-first web messenger backend (idempotent delivery, ULID cursor sync, SignalR, PostgreSQL).

📧 **[Email](mailto:alekseylis211@mail.ru)** · 💬 **[Telegram](https://t.me/FozuZXC)** · 💻 **[LeetCode](https://leetcode.com/u/Fozuzzzxxxccc/)**

</div>

---

# 🏆 Highlights

- Finalist in 5 national math olympiads and 10+ computer science olympiads
- 2nd place at IT Cup ProTechno hackathon and job offer from Apogey 1C
- 30+ conference talks, including 2nd place at the "Leonardo" All-Russian conference
- English B2 (British Council)

---

# 🚀 Projects

### 💬 [Offline-First Web Messenger](https://github.com/Fozu7916/offline-first-messenger)

**Team-built .NET 10 backend powering an offline-first real-time web messenger (paired with a React + RxDB client).**

- Real-time messaging with SignalR over WebSockets
- Offline-First architecture with RxDB, IndexedDB and automatic synchronization
- Idempotent message delivery (`clientMessageId` unique index) — retries never create duplicates
- Server-side delta synchronization with ULID cursors — clients receive missed messages after reconnecting
- Private conversations and group chats with media, voice messages, reactions, replies and forwarding
- JWT authentication, refresh token rotation, email verification and password recovery
- S3-compatible media storage (Yandex Object Storage)
- Docker-based deployment with GitHub Actions CI/CD gating automated deploys to Render

**Live demo:** [messenger1-g19r.onrender.com](https://messenger1-g19r.onrender.com) *(free tier — cold start ~30–50s)*

`C#` `.NET 10` `ASP.NET Core` `SignalR` `PostgreSQL` `EF Core` `Dapper` `xUnit` `Docker` `GitHub Actions` `React` `TypeScript` `RxDB`

---

### 🛰️ [DroneLiDAR](https://github.com/Fozu7916/LidarMVP)

**Local .NET 10 pipeline for reproducible comparison of LAS/LAZ point-cloud epochs: cut/fill volumes, ICP registration, DEM, SHA-256 manifest.**

Processes 4M+ points in ~3 seconds with streaming LAS/LAZ ingestion, stable-zone ICP alignment, auditable HTML/CSV reports, and built-in `--selftest`.

`C#` `.NET 10` `LAS/LAZ` `ICP / Kabsch` `DEM` `WebGL`

---

### 🎯 [IT Career Test — Where to Go in IT?](https://github.com/Fozu7916/ItTest)

**Client-side career guidance SPA evaluating aptitude across 14 IT specializations through a weighted scoring system.**

- Quick test (15 questions) to identify top 3 matching areas and full test (50 questions) across skills, interests and soft skills
- Transparent score breakdown across 14 IT areas instead of a generic label

**Live demo:** [fozu7916.github.io/ItTest/](https://fozu7916.github.io/ItTest/)

`React` `TypeScript` `Vite` `GitHub Pages`

---

### ⚡ [HacatonProTechno](https://github.com/Fozu7916/HacatonProTechno)

**Async content collection, scoring, analytics and publishing pipeline (VK / Telegram).** Hackathon project that led to a job offer from Apogey 1C.

`Python` `Telegram API` `VK API`

---

### 💙 [AlekseyBook](https://github.com/Fozu7916/AlekseyBook) *(legacy MVP)*

**Social network: profiles, friends, posts, real-time chat.** Early project built with ASP.NET Core.

`ASP.NET Core` `EF Core` `MySQL` `SignalR` `React`

---

# 🛠️ Tech Stack

## 🔷 Primary: C# / .NET
<p><img src="https://skillicons.dev/icons?i=cs,dotnet&perline=2" height="50"/></p>

C# · .NET 10 · ASP.NET Core · Entity Framework Core · Dapper · SignalR · LINQ · xUnit

## 🗄️ Data & Infrastructure
<p><img src="https://skillicons.dev/icons?i=postgres,docker,linux,git,githubactions&perline=5" height="50"/></p>

PostgreSQL · MySQL · S3 (Object Storage) · Docker · Linux · Git · GitHub Actions

## 🎨 Frontend
<p><img src="https://skillicons.dev/icons?i=ts,react,vite&perline=3" height="50"/></p>

TypeScript · React · Vite
