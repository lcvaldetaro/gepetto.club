# Plan: Move `gepetto.club` to GitHub Pages, Then Move DNS from No-IP to GoDaddy

## 0. Why This Order

This migration has two separate changes:

| Change | What changes | How fast it spreads | Rollback |
|---|---|---|---|
| **Phase 1 – Move the site** | `A` / `AAAA` / `www` records point to GitHub instead of the home server | About 1 minute (record TTL is 60 s) | Put the old IP back: about 1 minute |
| **Phase 2 – Move the DNS provider** | Nameservers change from No-IP to GoDaddy | Up to 6 hours (No-IP `NS` TTL is 21600 s) | Switch nameservers back: up to 6 hours |

Do them one at a time. Then each step has one variable, and each step has its own rollback.

The previous version of this plan switched nameservers first and then added records at GoDaddy. That caused three outage windows:
1. GoDaddy's default "Parked" page was served until the GitHub records were added (made longer by waiting for domain verification in the middle).
2. GitHub served a 404 page between "DNS points to GitHub" and "custom domain set in GitHub".
3. HTTPS certificate errors until GitHub issued the certificate.

This plan removes windows 1 and 2. Window 3 (HTTPS) cannot be avoided: GitHub can only issue the certificate after DNS points to GitHub. Expect a few minutes up to about 1 hour.

---

## 1. Current Verified State (checked 2026-12-12)

### Registrar
- `gepetto.club` is registered at GoDaddy. Its DNS is hosted at No-IP.

### GitHub Pages (`lcvaldetaro/gepetto.club`)
- **Live URL:** `https://lcvaldetaro.github.io/gepetto.club/`
- **Source:** branch `main`, path `/` (`.nojekyll` present, `https_enforced: true`)
- **Custom domain:** `null` (no `CNAME` file in `~/valdetaro/gepetto.club`), `protected_domain_state: null`
- **HTML references:** `index.html` canonical and `hreflang` tags already point to `https://gepetto.club/`. No `lcvaldetaro.github.io` references exist in the site files.

### DNS at No-IP
Observed via `dig`:

| Name | Type | Value | TTL |
|---|---|---|---|
| `gepetto.club` (at No-IP) | `NS` | `ns1.no-ip.com.` … `ns5.no-ip.com.` | 21600 |
| `gepetto.club` (at `.club` registry) | `NS` | `ns1.no-ip.com.` … `ns5.no-ip.com.` | 3600 |
| `gepetto.club` | `A` | `47.187.120.59` | 60 |
| `www.gepetto.club` | `A` | `47.187.120.59` (can come from the wildcard below) | 60 |
| `*.gepetto.club` (wildcard) | `A` | `47.187.120.59` | 60 |
| `*.gepetto.club` (wildcard) | `TXT` | `"vz4eaxnufh"` | 300 |
| `gepetto.club` | `TXT` | `"vz4eaxnufh"` | 60 |
| `gepetto.club` | `TXT` | `"2025031212003822xgm537umb6jltuxfatn6q5bnnax88rc2zaczqbv4e40bi8i4"` (No-IP TLS certificate validation token) | 60 |
| `gepetto.club` | `TXT` | `"2026021411192726ztmexgas1now02gew9ygrp5v2oegodmmugy7uoemwussu1hy"` (No-IP TLS certificate validation token) | 60 |
| `gepetto.club` | `SOA` | `ns2.no-ip.com. hostmaster.no-ip.com.` | 1800 |

- No `AAAA`, `MX` or `CAA` records.
- **Wildcard:** every name under `gepetto.club` that has no record of its own gets the wildcard answers. Because of this, `_github-pages-challenge-lcvaldetaro.gepetto.club` already returns `"vz4eaxnufh"`. That value is the wildcard, **not** a GitHub challenge token. The GitHub challenge record does not exist yet.

### Home server (`47.187.120.59`)
- `http://gepetto.club/` → `200 OK`, `Server: Tiny Web Server 604`, `Last-Modified: Wed, 12 Aug 2026` (older than the repo content).
- `https://gepetto.club/` → No-IP TLS certificate (`Vitalwerks … No-IP TLS ICA`, `CN=gepetto.club`, expires 2027-02-13). `curl` on macOS (LibreSSL) failed the TLS handshake.

### Apps that read from `gepetto.club`
The desktop auto-updaters read these URLs over HTTPS:
- `https://gepetto.club/lapcounter/version.json` (Lap Counter)
- `https://gepetto.club/racedirector/version.json` (Race Director)
- `https://gepetto.club/database/version.json` (Toy Collection)

During the HTTPS gap in Phase 1, these update checks fail. After GitHub issues the certificate, they work again. No app change is needed.

---

## 2. Pre-Checks (Do Before Phase 1)

1. Confirm no app, bookmark or device needs `gepetto.club` (or any other name under it, because of the wildcard) to reach the home IP `47.187.120.59`.
   - If you still need dynamic DNS to reach your home network, create a separate free No-IP hostname (for example `yourname.ddns.net`) and point your home DDNS client to that hostname.
2. In No-IP, check what the DNS editor lets you create for `gepetto.club`:
   - A `TXT` record on the name `_github-pages-challenge-lcvaldetaro` (needed in Step 1).
   - More than one `A` record on the apex (if not, one GitHub IP is enough until Phase 2).
   - `AAAA` records on the apex (if not, skip them until Phase 2).
   - A `CNAME` record on `www` (if not, use `A` records with the GitHub IPs).
3. In GoDaddy, check if the **DNS Records** tab lets you add records while the domain still uses No-IP nameservers. The answer decides how Step 6 works.

---

## Phase 1 – Move the Site to GitHub Pages (DNS Stays at No-IP)

### Step 1. Verify Domain Ownership on GitHub (any time, can be days before Step 2)

This step has no effect on the live site. Verification at the account level stops other GitHub users from claiming `gepetto.club` or its subdomains.

1. Open `https://github.com/settings/pages` (GitHub **Account Settings → Pages → Verified domains**).
2. Click **Add a domain**, enter `gepetto.club`, and click **Add domain**.
3. GitHub shows a `TXT` challenge:
   - **Name:** `_github-pages-challenge-lcvaldetaro.gepetto.club`
   - **Value:** `<the exact string shown by GitHub>`
4. In No-IP, add a `TXT` record:
   - **Host:** `_github-pages-challenge-lcvaldetaro` (under `gepetto.club`)
   - **Value:** `<paste the exact token from GitHub>`
   - **TTL:** lowest available
5. Test that No-IP serves the new record (and not the wildcard value `vz4eaxnufh`):
   ```zsh
   dig @ns1.no-ip.com +short TXT _github-pages-challenge-lcvaldetaro.gepetto.club
   dig +short TXT _github-pages-challenge-lcvaldetaro.gepetto.club
   ```
   Both must return the GitHub token. The public answer can show `vz4eaxnufh` for up to 5 minutes (the wildcard TTL is 300 s).
6. Click **Verify** on `https://github.com/settings/pages`.
7. **Keep this `TXT` record.** GitHub checks it again from time to time. Step 6 copies it to GoDaddy.

### Step 2. Prepare for the Cutover (just before Step 3)

1. Pick a quiet time. Expect HTTPS errors for a few minutes up to about 1 hour after Step 4.
2. Disable or remove the `gepetto.club` entry in your home Dynamic DNS updater client. If you do not, it writes the home IP back into the `A` record.
3. Confirm the `A` record TTL is still 60:
   ```zsh
   dig +noall +answer A gepetto.club
   ```

### Step 3. Set the Custom Domain in GitHub (immediately before Step 4)

GitHub's documentation sets the custom domain before the DNS change. Then GitHub is ready to serve `gepetto.club` as soon as DNS points to it, and no 404 window occurs.

1. Open `https://github.com/lcvaldetaro/gepetto.club/settings/pages`.
2. Under **Custom domain**, enter `gepetto.club` and click **Save**.
   - GitHub commits a file named `CNAME` (containing `gepetto.club`) to branch `main`.
   - The DNS check shows as failed or pending. This is expected until Step 4 is done.
   - From now on, `https://lcvaldetaro.github.io/gepetto.club/` redirects to `gepetto.club`, which is still the home server. Do Step 4 right away.
3. Pull the `CNAME` commit into the local workspace:
   ```zsh
   git -C ~/valdetaro/gepetto.club pull
   ```
   Confirm `~/valdetaro/gepetto.club/CNAME` exists and contains `gepetto.club`.

### Step 4. Change the Records at No-IP (the cutover)

In No-IP, for `gepetto.club`:

| Type | Name | Value | Note |
|---|---|---|---|
| `A` | apex (`gepetto.club`) | `185.199.108.153` | Replaces `47.187.120.59` |
| `A` | apex | `185.199.109.153` | Skip if No-IP allows only one `A` record |
| `A` | apex | `185.199.110.153` | Skip if No-IP allows only one `A` record |
| `A` | apex | `185.199.111.153` | Skip if No-IP allows only one `A` record |
| `AAAA` | apex | `2606:50c0:8000::153` … `2606:50c0:8003::153` | Skip if No-IP does not allow `AAAA` |
| `CNAME` | `www` | `lcvaldetaro.github.io` | If `CNAME` is not allowed, use `A` records with the IPs above |
| `TXT` | `_github-pages-challenge-lcvaldetaro` | GitHub token | Keep from Step 1 |

**Wildcard (`*`):** never point it at GitHub IPs. GitHub warns that a wildcard record pointing at Pages lets other people take over your subdomains. Delete the wildcard `A` and `TXT` records (recommended, if Pre-Check 1 found nothing that needs them), or leave them on the home IP until Phase 2.

Check that No-IP serves the new answers, then check public DNS:
```zsh
dig @ns1.no-ip.com +short A gepetto.club
dig @ns1.no-ip.com +short www.gepetto.club
dig +short A gepetto.club
```
Public DNS shows the GitHub IPs after about 1 minute.

### Step 5. Finish HTTPS

1. Open `https://github.com/lcvaldetaro/gepetto.club/settings/pages` and wait for **DNS check successful**.
   - If the check or the certificate is still pending after about 30 minutes, click **Check again**. If that does not help, remove the custom domain, save, then add `gepetto.club` again.
2. When the certificate is issued, make sure **Enforce HTTPS** is **checked**.
3. Run the checks in Section 3 (Phase 1 expectations).

### Phase 1 Rollback

1. At No-IP, set the apex `A` record back to `47.187.120.59`, delete the `AAAA` records, and set `www` back to `A 47.187.120.59`. This takes effect in about 1 minute.
2. Optional: remove the custom domain in GitHub Pages settings so `https://lcvaldetaro.github.io/gepetto.club/` stops redirecting.
3. Enable the home Dynamic DNS updater again.

Keep the home server running for a few days after Phase 1, so this rollback stays possible.

---

## Phase 2 – Move DNS from No-IP to GoDaddy (Site Stays the Same)

Start Phase 2 only after Phase 1 has been stable for a few days.

### Step 6. Put the Same Records in GoDaddy

In GoDaddy **DNS Records** (`https://dcc.godaddy.com/control/gepetto.club/dns`):

1. Remove GoDaddy default records that conflict:
   - A default `A` record for `@` pointing to `Parked` or `WebsiteBuilder` (or any IP not in the table below): **delete it**.
   - A `CNAME` record for `www` pointing to `@` (or anything other than `lcvaldetaro.github.io`): **delete or edit it**.
   - Leave `NS` and `SOA` records unchanged.
2. Add these records:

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
| `TXT` | `_github-pages-challenge-lcvaldetaro` | `<same GitHub token as Step 1>` | `600` (or `1/2 Hour`) |

> In GoDaddy, **Name** `@` means the apex (`gepetto.club`). Add each `A` and `AAAA` record as its own row. In the **Name** field of the `TXT` record, enter only `_github-pages-challenge-lcvaldetaro`; GoDaddy adds `.gepetto.club`.

Do **not** add:
- A wildcard (`*`) record.
- The old No-IP `TXT` records (`vz4eaxnufh` and the two No-IP TLS validation tokens). They are not needed for GitHub Pages.

If Pre-Check 3 showed that GoDaddy does not let you edit records while No-IP nameservers are active, keep this table ready and add the records immediately after Step 7. Some visitors can see GoDaddy's parked page for those few minutes.

### Step 7. Switch Nameservers in GoDaddy

1. Open `https://dcc.godaddy.com/control/gepetto.club/dns`, **Nameservers** tab.
2. Click **Change Nameservers**, select **I'll use GoDaddy nameservers**, and save.
3. Write down the two assigned nameservers (`nsXX.domaincontrol.com` and `nsYY.domaincontrol.com`).
4. Check that GoDaddy gives the same answers as No-IP (replace `nsXX` with your assigned nameserver):
   ```zsh
   dig @nsXX.domaincontrol.com +short A gepetto.club
   dig @nsXX.domaincontrol.com +short AAAA gepetto.club
   dig @nsXX.domaincontrol.com +short www.gepetto.club
   dig @nsXX.domaincontrol.com +short TXT _github-pages-challenge-lcvaldetaro.gepetto.club
   ```
5. The change takes up to 6 hours to reach all DNS resolvers. Because both providers give the same answers, visitors see no difference during this time.

### Step 8. Remove `gepetto.club` from No-IP (24–48 hours after Step 7)

Do **not** do this as soon as your own `dig` shows GoDaddy. Other resolvers can keep using the No-IP nameservers for up to 6 hours, and the No-IP zone is also the Phase 2 rollback.

1. Confirm `dig +short NS gepetto.club` returns the two `*.domaincontrol.com` nameservers.
2. Log in to `https://my.noip.com`.
3. Remove `gepetto.club` from **DNS Records** / **Managed DNS**.
4. The No-IP TLS certificate for the home server (expires 2027-02-13) is no longer needed. The home server can stop serving the website.

### Phase 2 Rollback

Before Step 8: in GoDaddy, set the nameservers back to custom `ns1.no-ip.com` … `ns5.no-ip.com`. The No-IP zone still has the Phase 1 records, so the site keeps working while the change spreads.

---

## 3. Verification Checklist

### 3.1 DNS
```zsh
dig +short NS gepetto.club
dig +short A gepetto.club
dig +short AAAA gepetto.club
dig +short CNAME www.gepetto.club
dig +short TXT _github-pages-challenge-lcvaldetaro.gepetto.club
```
Expected:
- `NS`: after Phase 1, `ns1.no-ip.com.` … `ns5.no-ip.com.`; after Phase 2, two `*.domaincontrol.com.` servers
- `A`: `185.199.108.153`, `185.199.109.153`, `185.199.110.153`, `185.199.111.153` (only one of them if No-IP allowed only one in Phase 1)
- `AAAA`: `2606:50c0:8000::153` through `2606:50c0:8003::153` (can be empty after Phase 1 if No-IP does not allow `AAAA`)
- `CNAME`: `lcvaldetaro.github.io.`
- `TXT`: the GitHub token (not `vz4eaxnufh`)

### 3.2 GitHub Pages API
```zsh
gh api repos/lcvaldetaro/gepetto.club/pages
```
Expected fields:
- `"status": "built"`
- `"cname": "gepetto.club"`
- `"https_enforced": true`
- `"html_url": "https://gepetto.club/"`
- `"protected_domain_state": "verified"`

### 3.3 HTTP / HTTPS and endpoints
```zsh
curl -I https://gepetto.club/
curl -I https://www.gepetto.club/
curl -I http://gepetto.club/
```
Expected:
- `https://gepetto.club/` → `HTTP/2 200`, served by GitHub (not `Tiny Web Server`)
- `https://www.gepetto.club/` → `301` redirect to `https://gepetto.club/`
- `http://gepetto.club/` → `301` redirect to `https://gepetto.club/`

Also open in a browser and confirm 200 OK:
- `https://gepetto.club/` (redirects to `gepetto_en.html` / `gepetto_pt.html` / etc.)
- `https://gepetto.club/database/toycollectionlanding.html` and `https://gepetto.club/database/version.json`
- `https://gepetto.club/games/funhouse.html` and `https://gepetto.club/games/versions.json`
- `https://gepetto.club/lapcounter/lapcounterlanding.html` and `https://gepetto.club/lapcounter/version.json`
- `https://gepetto.club/racedirector/gepettoracedirector.html` and `https://gepetto.club/racedirector/version.json`
- `https://gepetto.club/googlef0f7482ffa3e9807.html`

Then start a desktop app (for example Lap Counter) and confirm its update check works.
