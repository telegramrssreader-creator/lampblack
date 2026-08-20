# Lampblack — privacy policy site

A one-page static site whose only job is to host the privacy policy for the
**Lampblack** mobile game at a stable HTTPS address, so that the address can be
compiled into the app and pasted into both store consoles.

There is one file that matters: [`index.html`](index.html). It has no build
step, no dependencies, no JavaScript, no external stylesheet, no web font, no
image and no analytics. It makes exactly one network request — the one that
fetched it. Open it in a browser and it works; that is the whole deployment
model.

For the one-time task of getting it onto the web, see **[SETUP.md](SETUP.md)**.

---

## The rule that matters

> **The policy is part of the code change, not a follow-up to it.**
>
> Any commit that changes *what the app records, stores, transmits or asks for*
> must update this page in the same change. Not the next day, not before
> submission, not "when we do the store pass".

This is not a style preference. A privacy policy that describes yesterday's
build is a false statement published under the developer's name, in the one
document a store reviewer and a regulator both read literally.

**It has already gone wrong once.** The source document
(`Tools/design/STORE_LISTING.md`) was written against commit `ab94e2c` and was
stale within hours: `60e4aa3` widened the in-game Data card, `745d7fc` made
"Delete what is stored" also delete the install identifier, `1a4357e` and
`edbe811` changed what a restore reports, and `92c312c`..`fc8aea6` changed the
hint mechanic. Each one changed what the app records or tells the player, and
for a while the document was narrower than the truth — which is the dangerous
direction. That is written up in §7 of that file. The fix was a re-derivation
against the working tree; the cure is to not let the gap open.

A concrete trigger list. If a change touches any of these, this page changes in
the same commit:

- `Assets/Scripts/Telemetry/Telemetry.cs` — the event set, the fields on any
  event, the identifier, rotation size or file count, the default-on behaviour,
  or (the big one) **anything that sends a byte off the device**. The file warns
  about this itself: a network sender is one method away.
- `Assets/Scripts/Packs/IAPManager.cs`, `LiveStoreBackend.cs`, `HintWallet.cs` —
  what purchase data is retained, how many transaction ids are kept, what a
  restore reports.
- `Assets/Scripts/UI/RestorePurchasesUI.cs`, `UIManager.ShowDataCard` — the
  wording the player reads in-game. The policy must never be narrower than the
  card.
- `ProjectSettings/UnityConnectSettings.asset` — if Unity Analytics, Ads or
  Cloud Diagnostics is ever switched on, the "shared with nobody" section
  becomes false.
- Any new SDK in `Packages/manifest.json`.
- Any new OS permission in `ProjectSettings/ProjectSettings.asset`.

When the text changes, the **effective date in the header changes too**, and the
change gets a line in the app's release notes. The policy's own "Changes to this
policy" section promises both.

## Where the text comes from

The canonical prose lives in **§1 of `Tools/design/STORE_LISTING.md`** in the
Lupki repository, which was written by reading the code rather than by adapting
a template. `index.html` is that text marked up — deliberately verbatim, so the
two can be diffed by eye.

That means **two copies**, which is a fork waiting to happen. The discipline:

1. Change §1 of `STORE_LISTING.md` first — that is where the reasoning, the
   source-file references and the §7 audit trail live.
2. Port the same words into `index.html` in the same sitting.
3. Never edit `index.html` alone. A wording improvement that exists only on the
   published page is a divergence that nobody will notice until the two
   contradict each other in front of a reviewer.

The store consoles get their copy from `STORE_LISTING.md`; the public gets
theirs from this page. They must say the same thing.

## Unfilled fields

The page ships with four owner-supplied fields still blank, each rendered as a
loud yellow **FILL IN** flag, and a "Not ready to publish" box at the top that
lists them. Those are:

| Field | Occurrences |
|---|---|
| Effective date (`YYYY-MM-DD`) | 1 |
| Developer or seller name | 3 |
| Contact email | 4 |
| Postal address (EU trader declaration) | 1 |

Nothing here invents a value for any of them. Fill them in, delete the
"Not ready to publish" `<section class="todo">` block, and commit. `SETUP.md`
covers this as step 1.

To find every remaining flag:

```sh
grep -n 'class="owner"' index.html
```

Zero matches means the page is fillable-complete.

## Design notes

- **Typeface.** The game's UI face is IBM Plex Sans (OFL), vendored in the game
  project at `Assets/Fonts/`. It is intentionally **not** embedded here. The
  page asks for `"IBM Plex Sans"` by name first — anyone who has it installed
  sees the exact game face — then falls back to the platform UI stack. Shipping
  a few hundred KB of font before the first word can render, on a page opened
  from inside a game on mobile data, would be a worse page for a cosmetic gain.
- **Colours** are the game's own UI constants from
  `Assets/Scripts/UI/UIManager.cs`: card `#10152B`, edge `#2A3552`, display
  silver `#D8DEF0`, ramp cyan `#4ADEDE`, seal gold `#E8C558`.
- **Both colour schemes** are implemented via `prefers-color-scheme`. A policy
  page that is unreadable in the reader's theme is a bad policy page.
- **`.nojekyll`** is an empty marker file that tells GitHub Pages to publish the
  repository verbatim instead of running Jekyll over it. Nothing here needs
  Jekyll, and without the marker a file whose name starts with an underscore
  would be silently dropped from the published site. Leave it in place.
- **No external requests, ever.** If you find yourself adding a `<link>`,
  `<script src>`, `@import`, an embedded font or a tracking pixel to this page,
  stop: the page's own footer claims it loads none of those.

## Previewing locally

```sh
python3 -m http.server 8000
# then open http://localhost:8000
```

Or just double-click `index.html` — it has no origin-sensitive behaviour.

## Licence

The policy text describes a specific application and is not intended for reuse.
