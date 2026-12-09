# Plan: Migrate `gepetto.club` DNS from No-IP to GoDaddy and Point to GitHub Pages

## 1. Current Verified State

### GitHub Pages (`lcvaldetaro/gepetto.club`)
- **Live URL:** `https://lcvaldetaro.github.io/gepetto.club/`
- **Source:** branch `main`, path `/` (`.nojekyll` present, `https_enforced: true`)
- **Custom domain:** `null` (no `CNAME` file in `/Users/luizvaldetaro/valdetaro/gepetto.club`)
- **HTML references:** `index.html` canonical and `hreflang` tags already point to `https://gepetto.club/`. No `lcvaldetaro.github.io` references exist in the site files.

### Current DNS (`gepetto.club` on No-IP)
Observed via `dig`:
- **NS:** `ns1.no-ip.com.` through `ns5.no-ip.com.`
- **A (`gepetto.club`):** `47.187.120.59`
- **AAAA (`gepetto.club`):** none
- **CNAME (`www.gepetto.club`):** none
- **MX (`gepetto.club`):** none
- **TXT (`gepetto.club`):**
  - `"2026021411192726ztmexgas1now02gew9ygrp5v2oegodmmugy7uoemwussu1hy"` (historical cert/domain validation token — not needed for GitHub Pages)
  - `"vz4eaxnufh"`
  - `"2025031212003822xgm537umb6jltuxfatn6q5bnnax88rc2zaczqbv4e40bi8i4"` (historical cert/domain validation token — not needed for GitHub Pages)

---

## 2. Pre-Cutover Checklist (Home Server)

Because `gepetto.club` will stop resolving to `47.187.120.59`:
1. Confirm no app, bookmark, or device still depends on `gepetto.club` reaching your home IP `47.187.120.59`.
   - If you still need dynamic DNS to reach your home network, create a separate free No-IP hostname (for example `yourname.ddns.net`) and point your home DDNS client to that hostname instead.
2. Disable or remove the `gepetto.club` entry from your home Dynamic DNS updater client so it stops trying to update `gepetto.club`.

---

## 3. Switch Nameservers in GoDaddy

1. Sign in to GoDaddy: `https://dcc.godaddy.com/control/gepetto.club/dns`
2. Open the **Nameservers** tab.
3. Click **Change Nameservers**.
4. Select **I'll use GoDaddy nameservers** (recommended/default) and save/confirm.
5. Note the two assigned GoDaddy nameservers shown on screen (they will look like `nsXX.domaincontrol.com` and `nsYY.domaincontrol.com` — save these two names for verification in Step 7).

> **Note:** Once you switch back to GoDaddy nameservers, the **DNS Records** tab in GoDaddy becomes active. If GoDaddy warns that DNS records are unavailable for a few minutes while the nameserver change applies, wait 2–5 minutes and refresh the page.

---

## 4. Verify Domain Ownership on GitHub (Do This Before Adding `A` Records)

Verifying domain ownership at the GitHub account level prevents anyone else on GitHub from claiming `gepetto.club` while DNS is propagating.

1. Open `https://github.com/settings/pages` (GitHub **Account Settings → Pages**, under **Verified domains**).
2. Click **Add a domain**.
3. Enter `gepetto.club` and click **Add domain**.
4. GitHub displays a `TXT` challenge with:
   - **Host / Name:** `_github-pages-challenge-lcvaldetaro.gepetto.club` (in GoDaddy's **Name** field, enter only `_github-pages-challenge-lcvaldetaro` — GoDaddy appends `.gepetto.club` automatically).
   - **Value:** `<the exact alphanumeric string shown by GitHub>`
5. In GoDaddy **DNS Records** (`https://dcc.godaddy.com/control/gepetto.club/dns`), click **Add New Record**:
   - **Type:** `TXT`
   - **Name:** `_github-pages-challenge-lcvaldetaro`
   - **Value:** `<paste exact token from GitHub>`
   - **TTL:** `600 seconds` (or `1/2 Hour` / lowest available)
6. Test that GoDaddy's nameserver serves the `TXT` record (replace `nsXX.domaincontrol.com` with your assigned GoDaddy nameserver):
   ```zsh
   dig @nsXX.domaincontrol.com +short TXT _github-pages-challenge-lcvaldetaro.gepetto.club
   ```
7. Once it returns the token (and public DNS propagates, usually 5–15 minutes), click **Verify** on `https://github.com/settings/pages`.
   - **Keep this `TXT` record** in GoDaddy permanently so your domain stays verified.

---

## 5. Configure GitHub Pages DNS Records in GoDaddy

In GoDaddy **DNS Records** (`https://dcc.godaddy.com/control/gepetto.club/dns`):

### 5.1 Remove conflicting default records
- If GoDaddy created a default `A` record for `@` pointing to `Parked` or `WebsiteBuilder` (or any IP other than the four below), **delete it**.
- If GoDaddy created a `CNAME` record for `www` pointing to `@` (or anything other than `lcvaldetaro.github.io`), **delete or edit it**.
- Leave `NS` and `SOA` records untouched.

### 5.2 Add these exact records

| Type | Name | Value | TTL |
|---|---|---|---|
| `A` | `@` | `185.199.108.153` | `600` (or `1/2 Hour`) |
| `A` | `@` | `185.199.109.153` | `600` (or `1/2 Hour`) |
| `A` | `@` | `185.199.110.153` | `600` (or `1/2 Hour`) |
| `A` | `@` | `185.199.111.153` | `600` (or `1/2 Hour`) |
| `AAAA` | `@` | `2606:50c0:8000::153` | `600` (or `1/2 Hour`) |
| `AAAA` | `@` | `2606:50c0:8001::153` | `600` (or `1/2 Hour`) |
| `AAAA` | `@` | `2606:50c0:8002::153` | `600` (or `1/2 Hour`) |
| `AAAA` | `@` | `2606:50c0:8003::153` | `600` (or `1/2 Hour`) |
| `CNAME` | `www` | `lcvaldetaro.github.io` | `600` (or `1/2 Hour`) |

> **Important:** In GoDaddy, **Name** `@` means the apex domain (`gepetto.club`). Add all 4 `A` records (separate rows, each with Name `@`).

---

## 6. Enable Custom Domain in GitHub Pages & Sync Local Repo

1. Wait until public DNS returns the new `A` records:
   ```zsh
   dig +short A gepetto.club
   ```
   Expected output (order may vary):
   ```
   185.199.108.153
   185.199.109.153
   185.199.110.153
   185.199.111.153
   ```
2. Open `https://github.com/lcvaldetaro/gepetto.club/settings/pages`.
3. Under **Custom domain**, enter:
   ```
   gepetto.club
   ```
   and click **Save**.
   - GitHub automatically commits a file named `CNAME` (containing `gepetto.club`) to `lcvaldetaro/gepetto.club` on branch `main`.
   - GitHub runs its DNS check and begins provisioning a Let's Encrypt TLS certificate for `gepetto.club` and `www.gepetto.club`.
4. Once the certificate check finishes (typically 2–15 minutes), confirm the **Enforce HTTPS** checkbox is **checked**.
5. Pull the `CNAME` commit into your local workspace:
   ```zsh
   git -C ~/valdetaro/gepetto.club pull
   ```
   Confirm `/Users/luizvaldetaro/valdetaro/gepetto.club/CNAME` now exists and contains `gepetto.club`.

---

## 7. Remove `gepetto.club` from No-IP

Once `dig +short NS gepetto.club` returns GoDaddy's `*.domaincontrol.com` nameservers:
1. Log in to `https://my.noip.com`.
2. Remove `gepetto.club` from **DNS Records** / **Managed DNS** (so you aren't billed for or maintaining stale records at No-IP).

---

## 8. Final Verification Checklist

Run these commands after cutover:

### 8.1 DNS verification
```zsh
dig +short NS gepetto.club
dig +short A gepetto.club
dig +short AAAA gepetto.club
dig +short CNAME www.gepetto.club
```
Expected:
- `NS`: two `*.domaincontrol.com.` servers
- `A`: `185.199.108.153`, `185.199.109.153`, `185.199.110.153`, `185.199.111.153`
- `AAAA`: `2606:50c0:8000::153` through `2606:50c0:8003::153`
- `CNAME`: `lcvaldetaro.github.io.`

### 8.2 GitHub Pages API verification
```zsh
gh api repos/lcvaldetaro/gepetto.club/pages
```
Expected fields:
- `"status": "built"`
- `"cname": "gepetto.club"`
- `"https_enforced": true`
- `"html_url": "https://gepetto.club/"`

### 8.3 HTTP / HTTPS & endpoint verification
```zsh
curl -I https://gepetto.club/
curl -I https://www.gepetto.club/
curl -I http://gepetto.club/
```
Expected:
- `https://gepetto.club/` → `HTTP/2 200`
- `https://www.gepetto.club/` → `301` redirect to `https://gepetto.club/`
- `http://gepetto.club/` → `301` redirect to `https://gepetto.club/`

Also open in a browser and confirm 200 OK:
- `https://gepetto.club/` (auto-redirects to `gepetto_en.html` / `gepetto_pt.html` / etc.)
- `https://gepetto.club/database/toycollectionlanding.html` and `https://gepetto.club/database/version.json`
- `https://gepetto.club/games/funhouse.html` and `https://gepetto.club/games/versions.json`
- `https://gepetto.club/lapcounter/lapcounterlanding.html` and `https://gepetto.club/lapcounter/version.json`
- `https://gepetto.club/racedirector/gepettoracedirector.html` and `https://gepetto.club/racedirector/version.json`
- `https://gepetto.club/googlef0f7482ffa3e9807.html`
