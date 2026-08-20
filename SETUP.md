# Publishing this page — the whole procedure, once

Written for someone doing this for the first and probably only time. It takes
about ten minutes, most of which is waiting for GitHub's first build.

At the end you will have a public HTTPS address that looks like this:

```
https://<your-github-username>.github.io/lampblack-privacy/
```

Read step 0 before you start. The repository name in that URL cannot be changed
later without breaking a shipped app.

---

## 0. Choose the repository name — this decision is permanent

**Recommended name: `lampblack-privacy`.**

The name is not cosmetic. On GitHub Pages a project repository is served at
`https://<username>.github.io/<repository-name>/`, so **the repository name is a
literal segment of the URL**. That URL then goes into three places
(§0 item 3 of `STORE_LISTING.md`):

1. `LegalLinks.PrivacyPolicyUrl` in `Assets/Scripts/UI/LegalLinks.cs` — which is
   **compiled into the app binary**. Every copy already installed on a player's
   phone contains that exact string, forever. You cannot edit it out of a build
   that has shipped.
2. App Store Connect → App Information → Privacy Policy URL.
3. Play Console → App content → Privacy policy.

So: renaming the repository, deleting it, making it private, or moving it to
another account **breaks the privacy policy link inside every installed copy of
the game**. GitHub does leave a redirect behind after a rename, but redirects
are a courtesy, not a contract — and a dead privacy policy link is a guaranteed
store rejection and a live compliance problem, not a broken bookmark.

Why `lampblack-privacy` specifically:

- **It names the product, not the tool.** `privacy-policy` alone is too generic
  for an account that may hold other projects; `lampblack.github.io` would be a
  *user* site, which claims the root of your whole GitHub presence for one game's
  policy.
- **It carries no version, date or store in it.** `lampblack-privacy-v2` or
  `lampblack-privacy-2026` would be wrong within a year, and you cannot fix it.
- **It reads correctly to a player** who glances at the address bar after tapping
  a link from inside a game: the domain is a personal one, so the path segment is
  the only thing telling them where they landed.
- **It stays right if the policy grows a second page** (a support page, say) —
  it is a site about Lampblack's privacy, not a single file's name.

If you want insurance against ever being locked to github.io, buy a domain and
point it at this repository (GitHub Pages → Custom domain) **before** you compile
the URL into the app. A custom domain can be re-pointed at new hosting later; a
`github.io` address cannot. That is the only durable escape hatch, and it has to
be taken up front.

---

## 1. Fill in the four blanks

Do this before anything else — it is the only content work left.

Open `index.html` and replace all nine flagged spans:

| What | How many | Where |
|---|---|---|
| Effective date, as `YYYY-MM-DD` | 1 | header |
| Developer or seller name | 3 | header, "Your rights", Contact |
| Contact email | 4 | header, "Your rights", "Children", Contact |
| Postal address | 1 | Contact |

Each looks like this in the source:

```html
<span class="owner">contact email</span>
```

Replace the whole element, tag and all, with the plain text — for example
`hello@example.com`. Do not leave the `<span class="owner">` wrapper on real
content; its whole purpose is to be alarming.

Notes on what to put:

- **Effective date** — the date you publish this page, not a date in the past.
  It appears in the store consoles too; keep them the same.
- **Developer or seller name** — exactly the string that will appear as the
  seller on the App Store and Google Play. Not a shortened version.
- **Contact email** — it will be public and it will receive mail. A store
  reviewer may test it. The same address goes in both consoles' support field.
- **Postal address** — required for the EU trader declaration under the DSA, and
  it must match the address you give in both consoles.

Then delete the whole "Not ready to publish" block — the
`<section class="todo" id="before-publishing"> … </section>` near the top of
`<body>`, including the HTML comment above it.

Check your work:

```sh
grep -n 'class="owner"\|class="todo"' index.html
```

No output means you are done. Any output means something is still unfilled.

Open `index.html` in a browser and read it once, top to bottom, before you push
it. This is the last cheap moment to catch a typo in your own email address.

---

## 2. Commit the filled-in version

The repository already has one commit. Add yours:

```sh
cd Tools/design/privacy-site
git add -A
git commit -m "Fill in owner details and effective date"
```

---

## 3. Create the repository on GitHub

In a browser:

1. Go to <https://github.com/new>.
2. **Repository name:** `lampblack-privacy` (see step 0).
3. **Description:** optional — "Privacy policy for the Lampblack mobile game".
4. **Public.** This is required: GitHub Pages on a private repository needs a
   paid plan, and a privacy policy is public by definition.
5. **Do not** tick "Add a README file", "Add .gitignore" or "Choose a license".
   This repository already has its own; letting GitHub create files here means
   the first push is rejected for unrelated histories and you have to untangle
   it.
6. Click **Create repository**.

GitHub then shows a page headed "…or push an existing repository from the
command line". That is exactly your case; the next step is those commands.

---

## 4. Push

Back in the terminal, in `Tools/design/privacy-site`:

```sh
git remote add origin https://github.com/<your-github-username>/lampblack-privacy.git
git branch -M main
git push -u origin main
```

Substitute your own username. If you use SSH rather than HTTPS, use
`git@github.com:<your-github-username>/lampblack-privacy.git` instead.

If it asks for a password: GitHub no longer accepts your account password over
HTTPS. Either install the GitHub CLI (`gh auth login`) once and let it handle
credentials, or create a personal access token and use that as the password.

Reload the repository page in the browser; `index.html`, `README.md` and
`SETUP.md` should be listed.

---

## 5. Turn on GitHub Pages

Still on the repository page:

1. **Settings** (the tab along the top of the repository, not your account
   settings).
2. **Pages**, in the left sidebar under "Code and automation".
3. Under **Build and deployment → Source**, choose **Deploy from a branch**.
4. Under **Branch**, choose **`main`** and folder **`/ (root)`**. Click **Save**.

That is all the configuration there is. There is no build step to configure,
because there is no build.

---

## 6. Find the URL and check it actually works

After saving, the Pages settings screen shows a box near the top reading
**"Your site is live at https://…"** once the first deployment finishes. The
first build takes **one to two minutes**; refresh the Settings → Pages screen if
the box is not there yet. You can also watch it under the **Actions** tab —
a workflow named "pages build and deployment" runs on every push.

The URL will be:

```
https://<your-github-username>.github.io/lampblack-privacy/
```

Now **open it on a phone**, not only on the desktop, because that is where the
in-game link opens it. Confirm:

- it loads over `https://` with no certificate warning;
- the effective date, name, email and address are your real ones;
- there is no yellow "Not ready to publish" box and no yellow FILL IN flags;
- it is readable — the page follows your phone's light/dark setting, so check it
  in whichever one you use.

**Use the trailing slash.** `https://…/lampblack-privacy/` is the canonical form.
The version without the slash redirects, and the version ending in `/index.html`
works, but pick the slash form and use that one string everywhere.

---

## 7. Put the URL in the three places it has to match

All three must be **character-for-character identical**. A mismatch between the
store metadata and the in-app link is its own review question.

1. **In the app.** `Assets/Scripts/UI/LegalLinks.cs`, line 88 — replace the
   placeholder:

   ```csharp
   public const string PrivacyPolicyUrl = "TODO-REPLACE-WITH-REAL-PRIVACY-POLICY-URL";
   ```

   with your URL. `LegalLinks` only shows the in-game link when this is a real
   `https` URL, so until you do this the game hides it. **This must be in the
   build you submit** — Apple's Guideline 5.1.1(i) requires the policy to be
   reachable both from the store listing and from inside the app.
2. **App Store Connect** → App Information → Privacy Policy URL.
3. **Play Console** → App content → Privacy policy.

---

## 8. Afterwards: changing the policy

Edit `index.html`, commit, push. GitHub Pages redeploys within a minute or two;
there is nothing to press.

But read the rule in [README.md](README.md) first: the policy changes **in the
same commit as** the code that changed what the app records. Change the effective
date in the header when the text changes, and note material changes in the app's
release notes — the policy's own final section promises exactly that.

---

## If something goes wrong

**Pages shows a 404.** The first deployment has not finished, or the branch and
folder in Settings → Pages are not `main` / `/ (root)`. Check the Actions tab for
a failed run.

**The page loads but is unstyled.** The CSS is inside `index.html`; if it is
missing, something truncated the file. Compare against the committed version.

**You pushed the version with the FILL IN flags.** Fix them, commit, push — the
live page follows within a minute or two. Do this before the URL goes into a
store submission, not after.

**You already renamed the repository.** If the old URL is only in the store
consoles and in an unshipped build, update all three places to the new URL and
move on. If a build carrying the old URL has been released to players, restore
the old repository name — that redirect is now load-bearing.
