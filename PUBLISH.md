# Publishing NorthStar's website

Target address (the empty `website` repository already exists):

**https://kiokomutembei364-tech.github.io/website/**

The site is plain HTML/CSS/JS, so there is nothing to build. Upload the files as
they are.

> Want the shorter address `https://kiokomutembei364-tech.github.io/`? Rename the
> repository to `kiokomutembei364-tech.github.io` under **Settings → General →
> Repository name**. GitHub Pages will then serve it at the root.

---

## Option A — GitHub Pages (permanent, free)

You need the GitHub account `kiokomutembei364-tech` and the repo `website`.

1. **Open the upload page**

   Go to <https://github.com/kiokomutembei364-tech/website/upload/main>
   (or the repo → **Add file → Upload files**).

2. **Upload the site**

   In File Explorer, open this project folder, select *everything inside it* —
   all `.html` files, `robots.txt`, `README.md`, `.nojekyll` and the whole
   `assets` folder — and drag it into the upload box. Wait for every file to
   appear, then press **Commit changes**.

   > GitHub's uploader does not unpack `.zip` files, so upload the files and the
   > `assets` folder itself, not `northstar-website.zip`.

3. **Turn on Pages**

   Open **Settings → Pages**. Under **Build and deployment**:

   - **Source:** Deploy from a branch
   - **Branch:** `main`
   - **Folder:** `/ (root)`
   - Press **Save**.

4. **Wait, then open the site**

   The first build takes 1–3 minutes. Visit
   <https://kiokomutembei364-tech.github.io/website/>. If you see a 404, wait
   another minute and refresh; deployment status is under **Actions**.

5. **After launch**

   - Replace the remaining placeholders (phone, address, statistics, quote) as
     listed in `README.md`.
   - Update a page by uploading the changed file again: **Add file → Upload
     files**, drop it in, commit. Pages redeploys automatically.

---

## Option B — Netlify Drop (fastest, no Git)

1. Go to <https://app.netlify.com/drop>.
2. Drag either this whole folder or `northstar-website.zip` onto the page.
3. You get a live URL immediately. A free Netlify account is needed to keep the
   site and rename it (for example `northstar-procurement.netlify.app`).

---

## Option C — Temporary preview link

A local server is running at <http://localhost:8080> while the machine is on.
A temporary public `trycloudflare.com` link is currently active; each tunnel
restart produces a new address. Start a new one with:

```powershell
cloudflared tunnel --url http://localhost:8080
```

That address stops working when the computer sleeps, the process closes, or the
tunnel is restarted. Use it for reviews only, not as the public website.

---

## Files included

```
index.html          services.html       about.html
contact.html        privacy.html        terms.html
robots.txt          README.md           .nojekyll
assets/css/styles.css
assets/js/main.js
```
