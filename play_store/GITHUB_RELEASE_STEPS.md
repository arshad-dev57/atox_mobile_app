# GitHub pe Keystore + AAB (bina local Java)

Repo: https://github.com/arshad-dev57/atox_mobile_app

## Part A — Keystore (sirf EK baar)

1. GitHub pe repo kholo → **Actions**
2. Left se **`1) Generate Play Keystore`** select karo
3. **Run workflow** → branch `main` → **Run workflow**
4. Green tick aaye → us run pe click → **Artifacts** → **`atox-keystore-ONCE`** download
5. Zip kholo. Andar 3 files:
   - `atox-upload-keystore.jks` → apne Mac pe safe folder mein backup (kabhi lose mat karna)
   - `keystore-credentials.txt` → passwords + alias
   - `keystore.base64.txt` → GitHub Secret ke liye

### Secrets add karo
Repo → **Settings** → **Secrets and variables** → **Actions** → **New repository secret**

| Secret name | Value kahan se |
|-------------|----------------|
| `KEYSTORE_BASE64` | poori `keystore.base64.txt` (ek line) |
| `KEYSTORE_PASSWORD` | `keystore-credentials.txt` se `storePassword=` |
| `KEY_PASSWORD` | same file se `keyPassword=` |
| `KEY_ALIAS` | `atox` |

Download ke baad GitHub pe artifact expire ho jayega (7 din) — local backup zaroori hai.

---

## Part B — Signed AAB build

1. **Actions** → **`2) Build Release AAB`**
2. **Run workflow**
   - `build_name`: `1.0.0`
   - `build_number`: `1` (har nayi Play upload pe +1, e.g. 2, 3…)
3. Complete hone pe artifact **`atox-release-aab`** download
4. File: `app-release.aab` → Play Console → Internal testing → Create release → upload

---

## Screenshot / share checklist (mujhe dikhana)

- [ ] Actions list mein dono workflows dikhein
- [ ] Keystore run green + artifact name
- [ ] Secrets page pe 4 names (values mat bhejna)
- [ ] AAB run green + `app-release.aab` size
