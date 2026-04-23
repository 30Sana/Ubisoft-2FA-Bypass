<div align="center">

<img src="https://img.shields.io/badge/Security-Research-red?style=for-the-badge&logo=shield&logoColor=white" />
<img src="https://img.shields.io/badge/Platform-Ubisoft-0078D7?style=for-the-badge&logo=ubisoft&logoColor=white" />
<img src="https://img.shields.io/badge/Type-2FA%20Bypass-orange?style=for-the-badge&logo=authy&logoColor=white" />
<img src="https://img.shields.io/badge/Purpose-Educational-green?style=for-the-badge&logo=book&logoColor=white" />

<br />
<br />

# 🔐 Ubisoft 2FA Bypass

**A writeup on how 2FA enforcement is inconsistently applied across Ubisoft's own first-party clients — allowing full authentication without a second factor, even on accounts that have it enabled.**

</div>

---

## 📖 Table of Contents

- [Background](#-background)
- [Finding It](#-finding-it)
- [Why It Works](#-why-it-works)
- [The Bot Protection Problem](#-the-bot-protection-problem)
- [Full Flow](#-full-flow)
- [Impact](#-impact)
- [The Fix](#-the-fix)

---

## 🧩 Background

Ubisoft has a bunch of different clients that all talk to the same login endpoint — their launcher, website, support portal, mobile app, etc. Every client sends along an **Application ID** so the server knows who's asking.

What I found is that the server doesn't apply the same rules to all of them. Most clients will trigger the 2FA check if the account has it turned on. Some don't. And those that don't are Ubisoft's own first-party apps.

---

## 🔍 Finding It

Nothing fancy here — just opened up browser dev tools on a few of Ubisoft's web properties and looked at the JavaScript that gets loaded. The Application IDs are sitting right there in the bundles.

Once you have a list of them, you test each one against the login endpoint and see what comes back.

> Some return a 2FA challenge ticket like expected. Others hand back a full session token straight away — no second factor asked — even on accounts that have an authenticator app set up.

The credentials are still validated. Wrong password still gets rejected. The 2FA step just never happens.

---

## 🧠 Why It Works

My best guess is that 2FA was added to the platform after some of these web flows already existed. Instead of enforcing it everywhere at the account level, they only wired it up for specific clients.

Anything that predates that enforcement, or was intentionally left out of it, just skips the check entirely.

---

## 🤖 The Bot Protection Problem

The endpoints that allow this are protected by **DataDome** — a bot detection service that blocks automated requests. You can't just hit them with a script directly, you'll get blocked before you even reach the login logic.

To get past it you need:
- A **residential proxy** (datacenter IPs get flagged)
- A **DataDome solver** (e.g. CapMonster) to complete the challenge

Once the challenge is solved, the server treats your request like it came from a real browser. After the first successful login you get a long-lived session token back, so you only need to deal with bot protection **once per account**.

---

## 🔄 Full Flow

```
┌─────────────────────────────────────────────────────┐
│                   Start: Login Attempt               │
└────────────────────────┬────────────────────────────┘
                         │
              ┌──────────▼──────────┐
              │  Try standard login  │
              └──────────┬──────────┘
                         │
           ┌─────────────┴─────────────┐
           │                           │
     ✅ No 2FA                   ❌ 2FA required
    Token issued                       │
        Done                           ▼
                         ┌─────────────────────────┐
                         │  Switch Application ID   │
                         │  (web-portal client)     │
                         └─────────────┬───────────┘
                                       │
                         ┌─────────────▼───────────┐
                         │   DataDome blocks you    │
                         └─────────────┬───────────┘
                                       │
                         ┌─────────────▼───────────┐
                         │  Solve via proxy+solver  │
                         └─────────────┬───────────┘
                                       │
                         ┌─────────────▼───────────┐
                         │  Retry with solved cookie│
                         └─────────────┬───────────┘
                                       │
                         ┌─────────────▼───────────┐
                         │ ✅ Full token issued      │
                         │    No 2FA ever shown     │
                         └─────────────────────────┘
```

---

## ⚠️ Impact

If someone has your Ubisoft password, your authenticator app isn't protecting you as much as you think.

The 2FA setting on your account can be completely bypassed just by choosing the right Application ID to authenticate through. This affects **all accounts** on the platform regardless of what security settings are configured.

---

## 🛠️ The Fix

Straightforward — **2FA should be enforced at the account/identity layer, not the client layer**.

The check should happen based on whether the *account* has 2FA enabled, not which *application* is making the request. Right now any first-party client that was never wired up to respect 2FA can just skip it entirely.

---

<div align="center">

*This research was conducted on accounts I own, for educational purposes.*

</div>
