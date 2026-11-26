<p align="center">
  <img src="https://capsule-render.vercel.app/api?type=waving&color=0:0F2027,50:203A43,100:2C5364&height=180&section=header&text=Life%20in%20Tasca&fontSize=40&fontColor=ffffff&fontAlignY=36&desc=Your%20assets%2C%20documents%20and%20deadlines%20in%20one%20pocket&descSize=18&descAlignY=58" alt="Life in Tasca" width="100%" />
</p>

<p align="center"><b>🇬🇧 English</b> · <a href="README.it.md">🇮🇹 Italiano</a></p>

<p align="center">
  <img src="https://img.shields.io/badge/source-private-555555?style=for-the-badge&logo=github" alt="Source private" />
  <img src="https://img.shields.io/badge/project-showcase-36BCF7?style=for-the-badge" alt="Project showcase" />
</p>

> [!NOTE]
> This repository is a **project showcase**: the source code is private. A demo is available on request.

## 🧭 Overview

A **personal registry for everything you own and everything that expires**. Car, home, electronics: each asset has its own card with the contracts, subscriptions, warranties and documents linked to it, plus deadlines, appointments and a full history.

It answers everyday questions like "when does the car insurance renew?", "is the laptop still under warranty?" or "where is the deed of the apartment?", and reminds you before it is too late.

It runs on the **web** and as an **installable Android app**, works **offline-first** and can sync across devices with a personal account.

## ✨ Key features

- 🗂️ **Asset registry** grouped by area (car, home, electronics, custom groups), with contracts, subscriptions, warranties and documents linked to each asset
- ⏰ **Deadlines and appointments** with date, time, place and linked asset; appointments can be moved, marked as done or cancelled
- 🔔 **Native Android reminders** 30 minutes before each appointment, through exact alarms and a dedicated notification channel
- 📎 **Attachments** (PDF, JPG, PNG) on every card, with past contracts and warranties still available in the asset history
- 📴 **Local-first mode**: data and files stay in the browser, with a one-click JSON backup that includes attachments
- ☁️ **Optional cloud sync**: email account with code confirmation, data protected by Row Level Security, private file storage
- 🔄 **Conflict detection**: if two devices edit the same version, the second one is warned and can refresh before retrying

## 🏗️ How it works

```mermaid
flowchart LR
    UI[Web app / Android app] --> S{Store}
    S -->|local mode| L[(Browser storage<br/>+ JSON backup)]
    S -->|cloud mode| C[(Supabase<br/>RLS + private bucket)]
    C -.->|check every 30 s| UI
    UI --> N[Android reminders<br/>30 min before]
```

## 🧰 Tech stack

![Next.js](https://img.shields.io/badge/Next.js-000000?style=flat&logo=nextdotjs&logoColor=white)
![React](https://img.shields.io/badge/React-61DAFB?style=flat&logo=react&logoColor=black)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat&logo=javascript&logoColor=black)
![Supabase](https://img.shields.io/badge/Supabase-3FCF8E?style=flat&logo=supabase&logoColor=white)
![Android](https://img.shields.io/badge/Android-34A853?style=flat&logo=android&logoColor=white)
![Java](https://img.shields.io/badge/Java-ED8B00?style=flat&logo=openjdk&logoColor=white)

## 📬 Contact

Built by **Salvatore Cutaia**, Computer Engineer specialized in AI agents & automations.

[![GitHub](https://img.shields.io/badge/GitHub-Salvo1583-181717?style=flat&logo=github)](https://github.com/Salvo1583)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-Salvatore_Cutaia-0A66C2?style=flat&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/salvatore-cutaia-6047b0155/)
[![Website](https://img.shields.io/badge/Website-neuralform.it-111111?style=flat&logo=googlechrome&logoColor=white)](https://neuralform.it/)
