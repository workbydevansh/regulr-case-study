# Regulr: Multi-tenant Gym Management SaaS

> One platform that runs an entire gym: check-ins, memberships, renewals, payments and member follow-ups.

[![Live](https://img.shields.io/badge/Live-regulr.live-22c55e?style=for-the-badge)](https://regulr.live)
![Gyms](https://img.shields.io/badge/Live%20at-10%2B%20gyms%20in%20India-0ea5e9?style=for-the-badge)
![Next.js](https://img.shields.io/badge/Next.js-000000?style=for-the-badge&logo=nextdotjs&logoColor=white)
![Supabase](https://img.shields.io/badge/Supabase-3ECF8E?style=for-the-badge&logo=supabase&logoColor=white)
![Raspberry Pi](https://img.shields.io/badge/Raspberry%20Pi-A22846?style=for-the-badge&logo=raspberrypi&logoColor=white)

> **Note:** Regulr is a commercial product, so its source code is private. This repository documents what it does, how it works and the engineering decisions behind it.

---

## 📸 Screenshots

<!-- Add 3–4 screenshots or a short GIF here: owner dashboard, member check-in, renewal alert, member app -->
| Owner dashboard | Member check-in | Renewal alerts |
|---|---|---|
| <img width="1536" height="1024" alt="image" src="https://github.com/user-attachments/assets/01230f46-3c3d-4973-85d5-e9b4ac48237b" />
 | <img width="1536" height="1024" alt="image" src="https://github.com/user-attachments/assets/dbc8e598-5b01-466f-a92b-118854ce2c86" />
 | <img width="1536" height="1024" alt="image" src="https://github.com/user-attachments/assets/2a2bc870-28aa-4d03-b70e-a7dbcf043eb1" />
 |

## ❗ The Problem

Most gyms in India still run on paper registers and memory:
- Owners track attendance and expiring memberships by hand.
- Members who stop showing up go unnoticed until they've already left.
- Renewals depend on the front desk remembering to follow up.

## ✅ What Regulr Does

- **Phone-tap check-in (NFC/QR)** replaces the paper register.
- **Automatic alerts** flag plans expiring within **7 days** and members who've been away for **7+ days**.
- **One-tap WhatsApp win-backs** let owners bring those members back without tracking anyone by hand.
- **Memberships, renewals and payments** are managed in one place, with Razorpay for payments.
- **AI diet plans** for members, each one **reviewed by a trainer** before the member sees it.
- **Multi-tenant**: many gyms run on one platform, each with its own workspace.

## ⚙️ How It Works

### Renewal automation

```mermaid
flowchart LR
    A["Plan expiring within 7 days"] --> B["WhatsApp reminder"]
    B --> C["Hinglish AI voice call"]
    C --> D["Razorpay payment link"]
    D --> E["Membership renewed, no front-desk follow-up"]
```

### Phone-only gate entry (Iron-Core Fit)

```mermaid
flowchart LR
    M["Member taps phone (NFC)"] --> V["Live membership check"]
    V -->|Active| P["Raspberry Pi"]
    P --> T["Hikvision turnstile opens"]
```

## 🔒 Privacy & Safety by Design

- **OTP sign-in**: members don't need passwords.
- **Consent first**: health data is stored only after the member explicitly agrees.
- **Self-serve export and delete**: members control their own data.
- **Human in the loop**: every AI-generated diet plan is reviewed by a trainer before it reaches a member.

## 🏋️ Client Spotlight: Iron-Core Fit, Lucknow

- The gym's own **branded app, built on Regulr**, live on the **Google Play Store and Apple App Store** (Android, iOS and Web).
- **12 years of member records** migrated onto the platform.
- **Phone-only gate entry**: an NFC tap checks membership live, and a Raspberry Pi opens the Hikvision turnstile.

## 🧱 Tech Stack

| Layer | Tech |
|---|---|
| Web app | Next.js |
| Database & auth | Supabase (PostgreSQL), Firebase |
| Payments | Razorpay |
| Messaging | WhatsApp |
| AI | LLM APIs (Hinglish voice calls, diet plans) |
| Hardware | NFC, Raspberry Pi, Hikvision turnstile |

## 👤 Built By

**[Devansh Verma](https://github.com/workbydevansh)** at [OffScript](https://offscriptdevs.vercel.app) · [Portfolio](https://devansh-portfolio-hub.vercel.app/) · [LinkedIn](https://www.linkedin.com/in/devansh-verma-1957272b1)

Interested in Regulr for your gym? Visit **[regulr.live](https://regulr.live)**.
