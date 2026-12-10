---
title: Privacy Policy
permalink: /privacy/
---
# Offpose — Privacy Policy

**Effective Date:** November 29, 2026  
**Last Updated:** December 10, 2026  
**Operator / Data Controller:** Ramazan Tutar (individual developer, Türkiye)  
**Contact:** `hi@offpose.app`  
**Website:** `https://offpose.app/`

> **Plain-language summary:** Offpose is a quiet macOS app for sharing one candid front-camera photo a day with close friends. We collect only what is strictly needed to run your account, send your daily alert, and show photos to your accepted friends for 24 hours. We show **no ads**, do **no cross-app tracking**, and **never sell your data**. Photos vanish after 24 hours, and you can permanently delete your entire account inside the app at any time.

---

## 1. Who We Are

Offpose is operated by **Ramazan Tutar**, an individual software developer based in Türkiye ("we", "us", or "our"). For data protection laws including the EU General Data Protection Regulation (**GDPR**) and the Turkish Law on the Protection of Personal Data (**KVKK**, Law No. 6698), Ramazan Tutar is the Data Controller.

---

## 2. What Data We Collect and Why

We collect only the minimum data needed to run Offpose:

| Data | Why we need it | How long we keep it |
|---|---|---|
| **E-mail address** (and sign-in provider ID) | Create and authenticate your account (via e-mail + password with a 6-digit verification code, Google Sign-In, or Apple Sign-In), send password-reset codes, and link the same verified e-mail across sign-in methods. | Until you delete your account. |
| **Username & display name** | Identify your account so friends can find you by username and recognize your photos. Visible to other signed-in Offpose users. | Until you change them or delete your account. |
| **Optional profile avatar** | Display your profile picture next to your name and posts. Readable by signed-in users via short-lived signed links. | Until you replace it or delete your account. |
| **IANA time zone** (e.g. `Europe/Istanbul`) | Read from macOS settings at launch and when your system time zone changes so we can fire your single daily Offpose alert between **09:00 and 21:00 local time** (one chance per local day, even when travelling). **We never ask for or collect GPS/location data.** | Updated automatically while your account is active; deleted when you delete your account. |
| **Friend list & friend requests** | Manage who can send requests to you and which accepted friends can see your daily photos. | Until you remove a friend, cancel/decline a request, or delete your account. |
| **Daily prompt attempts** | Server-side record of whether today's prompt was sent, opened within 60 seconds, posted within the 30-second upload window, or missed — used to enforce the one-chance-per-day and post-to-peek rules fairly. | While your account is active; deleted when you delete your account. |
| **APNs device token** | Deliver today's time-sensitive Offpose push notification to your Mac via Apple Push Notification service. | Unregistered when you sign out; deleted when you delete your account or if Apple reports the token invalid. |
| **One front-camera photo per day** | Captured automatically after the 3·2·1 countdown when you open today's alert within 60 seconds. Resized on your Mac (≤ 1600 px) with **EXIF and GPS metadata stripped before upload**. | **Visible for 24 hours after posting**, then blocked immediately on our servers and **physically deleted from storage by an automated hourly cleanup job within the next hour**. |
| **Optional photo caption** (up to 100 characters) | Shown with your photo to the same friends who can see it. You can add, change, or remove it while the photo is live. | Deleted together with the photo. |
| **Reports and blocks** | If you report a user or photo, we store the reason, your optional note, and who/what was reported, and e-mail the report (including the reported photo's caption, if any) to `hi@offpose.app` so we can review it. Blocks stop a user from finding you or sending you requests. | Until the report has been reviewed, or until either account is deleted; blocks until you unblock or delete your account. |
| **Crash and error reports** | If Offpose crashes, freezes, or hits an unexpected error, a technical report (app version, macOS version, Mac model, stack trace, and a short trail of recent app events) is sent to Sentry so we can fix it. Reports carry **no e-mail, username, photos, captions, or IP address**; we scrub e-mail addresses and tokens before sending, and IP storage is turned off. | Up to 90 days, then deleted by Sentry. |
| **Aggregate usage counts** | Daily totals per time zone (for example: new sign-ups, how many people posted, how many alerts were missed) so we can see how the service is doing and plan capacity. Counts only — they contain no names, e-mail addresses, or photos and cannot identify you. | Kept as anonymous statistics. |

### Local Storage on Your Mac

- Your authentication session is stored securely in your **macOS Keychain**.
- Basic interface preferences (such as whether you completed onboarding, camera options like mirroring and screen light, and whether Offpose opens at login) are stored locally on your Mac and never sent to us.
- Friends' post photos are fetched on demand with `Cache-Control: no-store, private`, held only in memory while visible on screen, and cleared when your feed locks or you sign out.

### What We Do NOT Collect

- **No ads and no ad networks.**
- **No third-party behavioral analytics or cross-app tracking.** We only keep the anonymous daily counts described above, computed on our own servers.
- **No GPS or location permission.** We only read your Mac's system time zone name.
- **No background camera or microphone access.** Your front camera activates only when you actively open today's Offpose alert or open the camera check yourself; the camera check preview is never saved or uploaded. Offpose never uses your microphone.
- **No selling, renting, or brokering of personal data — ever.**

Offpose checks for updates with Sparkle by downloading a signed update feed from `offpose.app` (hosted on GitHub Pages). The request carries only standard HTTP headers (app name and version, macOS version); Sparkle's optional system-profile reporting is **disabled**.

---

## 3. Who Can See Your Photos

- **Accepted friends who also posted:** Your daily photo is accessible only to you and your accepted friends — and only while they have posted for their most recent Offpose moment ("post to peek").
- **Locked feed privacy:** If a friend missed their latest Offpose, our servers block access to your photo completely. They see only a numeric count (for example, "3 friends posted") — never your photo, username, or identity.
- **Delete it yourself:** You can delete your live photo at any time from its menu. It disappears for your friends immediately and the stored file is removed by the next cleanup run; you can't take another photo that day.
- **24-hour disappearance:** Exactly 24 hours after a photo is posted, server-side rules deny all access to it, and our cleanup job removes the stored file within the next hour.
- **Public profile directory:** Your username, display name, and optional avatar are visible to signed-in users so friends can search for you and send friend requests. Your e-mail address, time zone, device token, and missed/posted history are never public.

---

## 4. Service Providers (Data Processors)

We rely on a small set of infrastructure providers solely to operate Offpose. They process data on our behalf and are not allowed to sell it or use it for advertising:

| Provider | Role | Region / Location | Privacy Policy |
|---|---|---|---|
| **Supabase** | Database, authentication, private file storage, edge functions, scheduled cleanup & prompt jobs | EU (Frankfurt, Germany) | [supabase.com/privacy](https://supabase.com/privacy) |
| **Brevo** | Transactional e-mail delivery (verification and password-reset codes and account security notices only; no marketing e-mails) | EU (France) | [brevo.com/legal/privacypolicy](https://www.brevo.com/legal/privacypolicy/) |
| **Resend** | Internal e-mail alerts to us when a post is reported (no e-mails are sent to you through Resend) | EU (Ireland) | [resend.com/legal/privacy-policy](https://resend.com/legal/privacy-policy) |
| **Sentry** (Functional Software, Inc.) | Crash and error reports (no e-mail, username, photos, or IP address) | EU (Frankfurt, Germany) | [sentry.io/privacy](https://sentry.io/privacy/) |
| **Apple (APNs & Sign in with Apple)** | Delivering daily push notifications to macOS; optional Sign in with Apple authentication | Global (Apple infrastructure) | [apple.com/privacy](https://www.apple.com/privacy/) |
| **Google (Google Sign-In)** | Optional Google Sign-In authentication (used only if you choose "Continue with Google") | Global (Google infrastructure) | [policies.google.com/privacy](https://policies.google.com/privacy) |

We may also disclose information if strictly required by applicable law, valid legal process, or to protect the safety and rights of users or the operator.

---

## 5. Data Security

We apply practical technical safeguards to protect your account and photos:

- All network traffic uses HTTPS/TLS encryption in transit.
- Database tables enforce strict Row-Level Security (RLS) so clients can only read authorized records.
- Post photos live in a private storage bucket with no direct client read access; every photo request re-checks friendship, 24-hour expiry, and feed-unlock status on the server.
- EXIF/GPS metadata is stripped from captured photos on your Mac before upload.
- Session credentials are stored in the macOS Keychain.

No internet service can guarantee 100% security, so please keep your Mac and account credentials secure and contact us promptly at `hi@offpose.app` if you suspect unauthorized access.

---

## 6. Deleting Your Account and Data

You can delete your account yourself at any time inside Offpose:

1. Open **Offpose → Settings**.
2. Click **Delete account** and confirm.

When you delete your account:
- Your account is immediately fenced so no further actions, uploads, or push notifications can occur.
- Your APNs device tokens are removed.
- All of your stored photos and avatar files are permanently deleted from storage.
- Your authentication record, profile, friendships, prompt attempts, and posts are permanently deleted.

You may also request account deletion or a copy of your data by e-mailing `hi@offpose.app`.

---

## 7. Children's Privacy & Minimum Age

Offpose is not directed to children. You must be at least **16 years old** to use Offpose, wherever you live.

We do not knowingly collect personal data from anyone below the applicable minimum age. If you believe a child has created an account, please contact `hi@offpose.app` and we will promptly delete the account and its data.

---

## 8. Your Privacy Rights

### For Users in Türkiye (KVKK — Law No. 6698)

Under Article 11 of Law No. 6698 (**KVKK**), you have the right to:
- Learn whether your personal data is being processed and request information about that processing;
- Learn the purpose of processing and whether data is used in accordance with that purpose;
- Know the third parties inside or outside Türkiye to whom your personal data is transferred;
- Request correction of incomplete or inaccurate data, and notification of that correction to third parties;
- Request deletion or destruction of your personal data under Article 7 of KVKK;
- Object to an adverse result arising from analysis exclusively through automated systems;
- Claim compensation if you suffer damage due to unlawful processing.

We process your personal data based on Article 5(2)(c) (performance of our service agreement with you), Article 5(2)(f) (legitimate interests such as account security and preventing abuse), and Article 5(1) (explicit consent where required). To exercise your KVKK rights, e-mail `hi@offpose.app`. We will respond as soon as possible and within **30 days**.

**Transfers abroad (KVKK Art. 9):** Our service providers process data outside Türkiye (Supabase, Brevo and Resend in the EU; Apple and Google globally). These transfers rely on standard contracts with the providers under Article 9(4) of Law No. 6698, which we notify to the Personal Data Protection Authority as required.

### For Users in the EU / EEA & UK (GDPR)

If you are located in the European Economic Area or the UK, under the **GDPR** (and UK GDPR):

- **Data Controller:** Ramazan Tutar, Türkiye (`hi@offpose.app`).
- **Lawful bases:**
  - **Contract (Art. 6(1)(b)):** Creating your account, delivering daily alerts, storing and sharing your 24-hour photos with accepted friends, and managing your friend list.
  - **Legitimate interests (Art. 6(1)(f)):** Preventing abuse, enforcing the 60-second and 24-hour rules, keeping the service secure and reliable.
  - **Consent (Art. 6(1)(a)):** Optional device permissions (front camera, notifications) and optional profile avatar, which you can withdraw at any time in macOS System Settings or in-app.
- **Your rights:** Access, rectification, erasure ("right to be forgotten"), restriction of processing, data portability, objection to processing based on legitimate interests, withdrawal of consent, and the right to lodge a complaint with your local supervisory authority.
- **International data transfers:** Core backend and e-mail infrastructure run in the EU (Germany and Ireland). Push notifications (Apple APNs) and optional Google/Apple sign-in may involve transfers outside the EEA, governed by Standard Contractual Clauses or applicable adequacy frameworks.

**EU representative (GDPR Art. 27):** We process EU users' data only occasionally, without large-scale processing of special categories of data and in a way unlikely to result in a risk to your rights; under Art. 27(2)(a) we have therefore not designated an EU representative. You can contact us directly at `hi@offpose.app`.

---

## 9. Changes to This Policy

If we update this Privacy Policy, we will change the "Last Updated" date above. For material changes affecting how your data is handled, we will notify you in the app or by e-mail before the changes take effect.

---

## 10. Contact

Questions, data requests, or privacy concerns? Reach out directly:

- **Operator:** Ramazan Tutar (individual developer, Türkiye)
- **E-mail:** `hi@offpose.app`
