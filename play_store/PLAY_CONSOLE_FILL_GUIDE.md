# ATOX — Google Play Console Fill Guide

Package name: `com.atox.app`  
Privacy policy (use this): https://www.atoxinvestmentplatform.com/privacy  
Support WhatsApp: +2349072485676  
Support channel: https://whatsapp.com/channel/0029VbCNd1kK0IBnzHsutm1a  
Website: https://atox-earning.com (or your live site)

> Fill Play Console **exactly** as below so declarations match the real app. Incorrect answers can cause rejection.

---

## 1) Privacy policy

| Field | Answer |
|--------|--------|
| Privacy policy URL | `https://www.atoxinvestmentplatform.com/privacy` |
| Account deletion URL | `https://www.atoxinvestmentplatform.com/delete-account` |
| Status | Must open publicly (no login). Confirm page loads before save. |

---

## 2) App access / sign-in

App ke **almost saare features login ke baad** milte hain (dashboard, earn, withdraw, team, VTU).

| Question | Answer |
|----------|--------|
| Are all features available without special access? | **No** — account required |
| How can Google review the app? | **Provide login credentials** (recommended) **OR** say “Anyone can create an account via Register” |
| Instruction for reviewers | Create account with email/password, or use demo account below |

**Demo account (aap khud Firebase mein banao, phir yahan paste karo):**

```
Username / email: play.reviewer@atox.app
Password: AtoxReview2026!
Notes: Non-admin demo account. App needs internet. Ads are real AdMob ads. Free Watch & Earn works without VIP. Do not change password.
```

Optional features notes (agar pooche):
- VIP plan purchase needs bank transfer + screenshot approval (admin). Free “Watch & Earn” works without VIP.
- Withdrawals need minimum ₦2,000 and bank details.

---

## 3) Ads declaration

**Current Flutter code:** `AdIds.adsEnabled = false` — AdMob does **not** initialize / show ads right now.

| Question | Answer (match current build) |
|----------|--------|
| Does your app contain ads? | **No** (while `adsEnabled = false`) |
| When you re-enable ads later | Change to **Yes** — Google AdMob (banner, interstitial, rewarded, app open, native) |

> If Google’s policy scanner still detects the AdMob SDK in the AAB, either remove `google_mobile_ads` for this release **or** declare Ads = Yes + Device IDs.

---

## 4) Content rating (IARC questionnaire — typical answers)

Answer **truthfully**; approximate mapping:

| Topic | Suggested answer |
|-------|------------------|
| Violence | No |
| Sexual content | No |
| Language / profanity | No |
| Controlled substances (drugs/alcohol/tobacco) | No |
| Gambling / betting / wagering real money on chance games | **No** (app is watch-ads rewards + referrals, not casino) |
| User interaction / UGC / social | Users can share referral links; no in-app public chat feed |
| Personal info sharing | Yes — account data stored; ads may use advertising ID |
| Location sharing | No (app does not request location permission) |

Expected rating: usually **PEGI 3 / Everyone** or similar; if questionnaire asks about “monetary purchases / simulated gambling,” explain rewards wallet carefully. Prefer **18+ target** in Target audience even if IARC is Everyone.

---

## 5) Target audience

| Field | Answer |
|--------|--------|
| Target age groups | **18 and over only** (recommended for earning + withdrawals + financial features) |
| Appeal to children | **No** |
| Designed for families / children | **No** |
| Store presence | Not primarily for under-18 |

---

## 6) Data safety

### Overview
| Question | Answer |
|----------|--------|
| Does your app collect or share user data? | **Yes** |
| Is all data encrypted in transit? | **Yes** (HTTPS / Firebase) |
| Can users request data deletion? | **Yes** — via support/WhatsApp (document this in privacy policy) |
| Independent security review | No (unless you have one) |

### Step 4 — Data usage (Flutter code se exact answers)

Har **Start** pe yeh select karo. Source: `AuthService` register/login, `UserModel`, withdraw/recharge/payment modals, `adProgress`, `AdIds.adsEnabled=false`.

#### A) Name / Email / User IDs / Phone (register + Firebase Auth)
| Field | Answer |
|--------|--------|
| Collected | ✓ |
| Shared | ✗ |
| Ephemeral | **No** |
| Required | **Data collection is required** |
| Purposes | **App functionality** + **Account management** |

#### B) User payment info (withdraw bank name/account/name)
| Field | Answer |
|--------|--------|
| Collected | ✓ |
| Shared | ✗ |
| Ephemeral | **No** |
| Required | **Users can choose** (sirf withdraw pe) |
| Purposes | **App functionality** + **Fraud prevention, security, and compliance** |

#### C) Purchase history (VIP plan payments)
| Field | Answer |
|--------|--------|
| Collected | ✓ |
| Shared | ✗ |
| Ephemeral | **No** |
| Required | **Users can choose** |
| Purposes | **App functionality** |

#### D) Other financial info (task/referral balances, totalEarned)
| Field | Answer |
|--------|--------|
| Collected | ✓ |
| Shared | ✗ |
| Ephemeral | **No** |
| Required | **Data collection is required** (wallet core feature) |
| Purposes | **App functionality** |

#### E) Photos (payment/recharge screenshot → Cloudinary)
| Field | Answer |
|--------|--------|
| Collected | ✓ |
| Shared | ✗ (Cloudinary = your processor, not “sharing”) |
| Ephemeral | **No** |
| Required | **Users can choose** |
| Purposes | **App functionality** + **Fraud prevention, security, and compliance** |

#### F) App interactions (Watch & Earn / adProgress)
| Field | Answer |
|--------|--------|
| Collected | ✓ |
| Shared | ✗ |
| Ephemeral | **No** |
| Required | **Data collection is required** for earn feature |
| Purposes | **App functionality** |

#### G) Device or other IDs
**Abhi ads off hain** (`adsEnabled = false`) → Step 3 se **uncheck** karo agar selected hai.  
Jab ads on karo: Collected ✓, Shared ✓ (AdMob), Purpose **Advertising or marketing**.

### Data collected (app code based)

| Data type | Collected? | Shared? | Purpose | Required / Optional |
|-----------|------------|---------|---------|---------------------|
| Email address | Yes | No (to third-party for ads: No as account data) | Account / Auth | Required |
| Name | Yes (full name) | No | Account profile | Required |
| Phone number | Yes | No | Account / support | Required |
| User IDs (Firebase UID, invite codes) | Yes | No | Account, referrals | Required |
| Photos (payment / recharge screenshots from gallery) | Yes | Uploaded to Cloudinary for admin verification | Financial verification | Optional (only when user pays/recharges) |
| Financial info (wallet balances, withdrawal bank name/account/name, payment proofs) | Yes | No (admin/backend only) | App functionality, withdrawals | Required for those features |
| App activity (ads watched / earn progress) | Yes | AdMob may receive ad interaction | App functionality + Advertising | Required for earn feature |
| Device / advertising IDs | **No while ads disabled** (`adsEnabled = false`) | — | — | If you turn ads back on: Yes + shared with AdMob |
| Crash logs / diagnostics | Only if you enabled Crashlytics (currently primarily Firebase Auth/Firestore; declare if you add Crashlytics) | — | — | — |

### Important Data safety toggles
- **Data used for advertising:** Yes (AdMob)
- **Data used for app functionality:** Yes
- **Data used for account management:** Yes
- **Data sold:** **No**
- **Sensitive permissions:** Internet + network state only in manifest; gallery access via system picker for payment proof

Third parties to mention where asked: **Google Firebase**, **Google AdMob**, **Cloudinary** (image upload for payment proofs).

---

## 7) Government apps

| Question | Answer |
|----------|--------|
| Is this a government app? | **No** |

---

## 8) Financial features

| Question | Answer |
|----------|--------|
| Does the app provide financial features? | **Yes** |

### What to select (match closest Play Console options)
Select only what is true for your build:

| Feature type | Select? | Why |
|--------------|---------|-----|
| Banking | Usually **No** (you are not a bank) | — |
| Loan / credit / BNPL | **No** | — |
| Payment (P2P / bill pay as primary product) | Optional / usually **No** as primary | User pays you via bank transfer outside Play Billing |
| Cryptocurrency | **No** | Not in app |
| Remittance / money transfer as a service | Usually **No** | Users withdraw *their rewards* to own bank |
| Digital wallet / stored value / rewards balance | **Yes** if listed | In-app Task + Referral balances |
| Investment / trading / portfolio products | **Yes if asked** — app sells VIP “investment” plans with advertised daily income | Be honest; high risk of policy scrutiny |

### Extra honesty notes (for free-text / related questions)
- Users earn rewards by watching ads; optional VIP plans increase advertised daily income.
- Withdrawals: min ₦2,000, 10% fee, once per day, manual admin payout to user bank details.
- Plan/recharge payments: bank transfer (Opay) + screenshot — **not** Google Play Billing.
- App is **not** a licensed bank / broker / crypto exchange.

> Warning: Google often rejects or restricts apps that promise guaranteed investment returns. Listing text must **not** guarantee profits. Prefer “rewards / watch & earn / VIP membership” wording over “guaranteed investment returns.”

---

## 9) Health declaration

| Question | Answer |
|----------|--------|
| Health / medical features | **No** |

---

## 10) App category & contact details

| Field | Suggested value |
|--------|-----------------|
| App category | **Finance** (honest) **or** **Lifestyle** if Finance triggers too-strict review — Finance matches wallet/withdraw/plans |
| Tags | earn money, rewards, watch ads, referrals, wallet |
| Email (required) | Your developer/support email (e.g. support@…) |
| Phone | +2349072485676 |
| Website | https://www.atoxinvestmentplatform.com or https://atox-earning.com |
| Privacy policy | https://www.atoxinvestmentplatform.com/privacy |

---

## 11) Store listing (copy you can paste)

### App name (≤30 chars)
```
ATOX Earning
```

### Short description (≤80 chars)
```
Watch ads, earn rewards, invite friends, and withdraw to your bank.
```

### Full description
```
ATOX Earning helps you earn rewards on your phone.

WATCH & EARN
• Watch short rewarded ads and earn into your task wallet
• Free mode available without a VIP plan

REFERRALS
• Share your invite code
• Earn referral rewards when friends join (terms apply)

VIP PLANS
• Optional membership plans with higher daily task targets
• Plan purchase is completed via bank transfer and admin confirmation

WALLET & WITHDRAWALS
• Track task balance and referral balance
• Request withdrawals to your Nigerian bank account
• Minimum withdrawal and fees apply (see in-app details)

VTU
• Buy airtime/data where available in the app

Support: WhatsApp +2349072485676
Privacy: https://www.atoxinvestmentplatform.com/privacy

Important: Earnings depend on activity and approvals. This is a rewards app, not a bank. Read terms before purchasing any plan.
```

### Graphics (ready in this folder)
| Asset | File | Size |
|-------|------|------|
| App icon | `assets/app_icon_512.png` | 512×512 |
| Feature graphic | `assets/feature_graphic_1024x500.png` | 1024×500 |
| Screenshot 1 | `assets/screenshot_01_login.png` | 1080×1920 |
| Screenshot 2 | `assets/screenshot_02_dashboard.png` | 1080×1920 |

> Screenshots are UI mockups matching ATOX style. For safest review, replace with **real device screenshots** from `flutter run` after login (Home + Watch & Earn).

---

## 12) Signed .aab (release)

Project currently uses **debug signing** in `android/app/build.gradle.kts`. Play Store needs a **release keystore**.

### One-time keystore create
```bash
keytool -genkey -v -keystore ~/atox-upload-keystore.jks -keyalg RSA -keysize 2048 -validity 10000 -alias atox
```

### Create `android/key.properties` (do NOT commit passwords to git)
```
storePassword=YOUR_STORE_PASSWORD
keyPassword=YOUR_KEY_PASSWORD
keyAlias=atox
storeFile=/Users/YOU/atox-upload-keystore.jks
```

Then wire signing in Gradle and run:
```bash
flutter build appbundle --release
```
Output: `build/app/outputs/bundle/release/app-release.aab`

---

## Quick checklist before you click Save

- [ ] Privacy URL opens in private/incognito browser
- [ ] Ads = Yes
- [ ] Target audience = 18+
- [ ] Government = No
- [ ] Health = No
- [ ] Financial features = Yes (wallet / rewards withdraw; investment plans if listed)
- [ ] Data safety lists email, name, phone, financial info, photos (payment proofs), advertising ID
- [ ] Demo reviewer login ready
- [ ] Package name on listing = `com.atox.app`
- [ ] Listing text does **not** promise guaranteed profits
