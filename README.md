# Tomorrow People

A simple marketing / landing site for **[Tomorrow People](https://medium.com/tomorrow-people)** — Sergey Piterman’s Medium publication and initiative.

Tagline: **Be The Exception To The Rule.**

The site introduces the initiative’s mission, the mindset of a Tomorrow Person, two core themes from the Initiative essays (**Technologically Empowered**, **Universally Aware**), and a **Projects** section featuring open work such as **[PhoneVault](https://github.com/spiterman/PhoneVault)** (download + install links from its README / Netlify site), with a clear CTA back to the Medium publication.

## Stack

Static HTML / CSS / JS. No build step. Designed for **GitHub Pages** from the repository root on `main`.

## Local preview

```bash
# from this repo root
python3 -m http.server 8000 --bind 127.0.0.1
```

Open `http://127.0.0.1:8000`.

## Enable GitHub Pages

1. Open the repo on GitHub: `https://github.com/spiterman/tomorrow-people`
2. Go to **Settings → Pages**
3. Under **Build and deployment**:
   - **Source:** Deploy from a branch
   - **Branch:** `main`
   - **Folder:** `/ (root)`
4. Click **Save**
5. Wait a minute or two for the first deploy

**Expected URL:** [https://spiterman.github.io/tomorrow-people/](https://spiterman.github.io/tomorrow-people/)

Optional CLI (if you have `gh` authenticated with repo admin rights):

```bash
gh api -X POST repos/spiterman/tomorrow-people/pages \
  -f build_type=legacy \
  -f source[branch]=main \
  -f source[path]=/
```

## Content notes

Copy is grounded in the Medium publication and the Tomorrow People Initiative series (mission statement, “exception to the rule” framing, technology-as-extension / intentional empowerment, universal awareness / curiosity / empathy). Primary reading home remains Medium.
