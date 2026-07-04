# Deploying & moving off Wix

This is the full playbook: push to GitHub, host free on GitHub Pages, and point
`scopepha.org` at it — with as little downtime as possible.

---

## 1. Where to host

**Recommendation: GitHub Pages.** The site is fully static (no server, no
database), so Pages is the ideal fit:

- **Free**, with free HTTPS and a global CDN.
- Custom domains supported (`scopepha.org`).
- Edits are just commits — the club can update it from the GitHub web editor
  without touching a terminal.

Equally good free alternatives if you ever outgrow Pages (both also free, both
support custom domains, both give you drag-and-drop deploys and form handling):

| Host          | Best for                                             |
|---------------|------------------------------------------------------|
| GitHub Pages  | Simplest, lives with your code. **Start here.**      |
| Cloudflare Pages | Fastest CDN; nice if you also move DNS to Cloudflare |
| Netlify       | Free contact-form handling + deploy previews         |

You don't need paid hosting for this site.

---

## 2. Push to GitHub

A git repo is already initialized in this folder. Create the remote and push:

```bash
cd scopepha-website
git add .
git commit -m "Initial static site"

# Create the repo on GitHub (needs the GitHub CLI `gh`, or make it in the web UI)
gh repo create scopepha-website --public --source=. --remote=origin --push
```

If you don't have `gh`: create an empty repo at github.com, then:
```bash
git remote add origin https://github.com/<your-org-or-user>/scopepha-website.git
git branch -M main
git push -u origin main
```

> Tip: create a **GitHub organization** for the club (e.g. `scopepha`) and put
> the repo there, so it isn't tied to one person's personal account. Officers
> can then be added/removed as the club turns over each year.

---

## 3. Turn on GitHub Pages

In the repo on github.com:

1. **Settings → Pages**
2. **Source**: "Deploy from a branch"
3. **Branch**: `main`, folder `/ (root)` → **Save**
4. Wait ~1 minute. Your site is live at
   `https://<user>.github.io/scopepha-website/`.

Confirm that URL works before touching the domain.

---

## 4. Point `scopepha.org` at it (the domain part)

You currently own the domain — the question is **where the domain is registered**
and **where its DNS is managed**. With Wix, one of two things is true:

- **(A)** You bought the domain *through Wix*, or
- **(B)** You bought it elsewhere (GoDaddy, Namecheap, Google/Squarespace
  Domains, etc.) and just *connected* it to Wix.

You don't have to move the registrar to change hosting — you only need to change
the **DNS records** that say "where does scopepha.org point." But moving the
registrar off Wix is cleaner long-term (see §6).

### The DNS records GitHub Pages needs

In your DNS provider's dashboard, set:

**Apex domain (`scopepha.org`)** — four `A` records pointing at GitHub:
```
A   @   185.199.108.153
A   @   185.199.109.153
A   @   185.199.110.153
A   @   185.199.111.153
```
(Optionally add the matching AAAA/IPv6 records — GitHub publishes them, but the
four A records above are enough.)

**`www` subdomain** — one `CNAME`:
```
CNAME   www   <user>.github.io
```

Then, back in **GitHub → Settings → Pages → Custom domain**, enter
`scopepha.org`, save, and tick **Enforce HTTPS** once the cert is issued
(can take up to an hour). The `CNAME` file in this repo already contains
`scopepha.org` so Pages remembers it across deploys.

> **First remove the domain from Wix.** In the Wix dashboard, disconnect
> `scopepha.org` from the Wix site *before or right as* you change DNS, so the two
> aren't fighting over the same records.

---

## 5. Recommended cut-over order (minimize downtime)

1. Push site to GitHub, enable Pages, confirm the `github.io` URL works.
2. Lower your domain's DNS **TTL** to 300s a day ahead (so changes propagate fast).
3. In Wix, **disconnect** the custom domain from the Wix site.
4. In your DNS provider, replace the Wix records with the GitHub records in §4.
5. Set the custom domain in GitHub Pages settings; wait for HTTPS; enable Enforce
   HTTPS.
6. Test `scopepha.org` and `www.scopepha.org` in a fresh browser. DNS can take a
   few minutes to ~24h to fully propagate.
7. Once verified for a few days, **cancel the Wix subscription** so you stop
   paying. (Cancel *after* the new site is confirmed live, not before.)

---

## 6. Should you move the registrar off Wix too?

Not required, but recommended. If the domain is *registered* at Wix you can:

- **Transfer it** to a cheaper, neutral registrar (Cloudflare Registrar sells at
  cost with no markup; Namecheap/Porkbun are also good). This needs an
  authorization/EPP code from Wix and typically takes a few days.
- Keeping the domain somewhere the whole club can access (an org account, not a
  graduating senior's personal login) avoids losing the domain later.

You can do the DNS change in §4 *first* to get the site live, and handle the
registrar transfer later — they're independent.

---

## 7. What you lose leaving Wix (and how this site covers it)

| Wix feature            | Replacement here                                            |
|------------------------|------------------------------------------------------------|
| Visual drag-drop editor| Edit HTML/CSS (simpler than it sounds) or use GitHub's web editor |
| Contact form           | Add a free [Formspree](https://formspree.io) or Netlify form (a few lines of HTML) |
| Blog / "Updates"       | The Updates section — duplicate a card per post. For heavy blogging, move to GitHub Pages + Jekyll later |
| Hosting + SSL          | GitHub Pages (free, auto HTTPS)                             |
| Analytics              | Add free [Plausible] or Google Analytics with one script tag |

If you later want a contact form, say the word and I'll wire up Formspree — it's
about 6 lines and stays free.

---

## Quick checklist

- [ ] Push repo to GitHub (ideally under a club org account)
- [ ] Enable Pages, confirm `*.github.io` URL renders
- [ ] Replace club photos in `assets/` and real team descriptions in `index.html`
- [ ] Disconnect domain from Wix
- [ ] Add GitHub's A + CNAME records at your DNS provider
- [ ] Set custom domain in Pages + Enforce HTTPS
- [ ] Verify `scopepha.org` live, then cancel Wix
- [ ] (Optional) Transfer registrar to a neutral, club-owned account
