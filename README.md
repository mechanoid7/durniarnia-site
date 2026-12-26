# Durniarnia — Official Website & Legal Pages

Landing page, Privacy Policy, Terms of Service, the page behind the links to a table and AdMob `app-ads.txt` for the Android game **Durniarnia** (`com.nvos.durniarnia`). Plain static HTML, no build step. The landing page is in English and Ukrainian, the legal pages are English only.

> **Status:** the game is not released, and the legal texts are drafts that must be checked before release (see [Open TODOs](#open-todos)).

- **Website:** https://durniarnia.nvos.com.ua/
- **Privacy Policy:** https://durniarnia.nvos.com.ua/privacy-policy.html
- **Deleting an account:** https://durniarnia.nvos.com.ua/privacy-policy.html#delete-account
- **Terms of Service:** https://durniarnia.nvos.com.ua/terms.html
- **Google Play:** not published yet

---

## Links to a table

A link `https://durniarnia.nvos.com.ua/t/?123456` opens the installed game at this table. The game needs two things from this website, so do not rename or remove them:

- `.well-known/assetlinks.json` tells Android that the domain belongs to the game. It holds the SHA-256 fingerprints of the keys that sign the game: three of Google Play (two for Android 17 and later, one for older versions; Play Console ➔ App signing) and, as the last one, the debug key of the owner's computer for test builds. **Remove the debug key before the release.** `.nojekyll` is needed too, because without it GitHub Pages leaves out folders that start with a dot.
- `t/index.html` with `t/texts.json` shows the code on a phone without the game.

Check on a phone: `adb shell pm get-app-links com.nvos.durniarnia` has to say `verified`.

---

## Google Play Console & AdMob Configuration

- **Website URL** *(Store presence ➔ Store settings ➔ Store listing contact details ➔ Website)*: `https://durniarnia.nvos.com.ua/`
- **Privacy Policy URL** *(Policy and programs ➔ App content ➔ Privacy policy)*: `https://durniarnia.nvos.com.ua/privacy-policy.html`
- **Delete account URL** *(App content ➔ Data safety)*: `https://durniarnia.nvos.com.ua/privacy-policy.html#delete-account`
- **AdMob app-ads.txt:** https://durniarnia.nvos.com.ua/app-ads.txt (AdMob finds it through the website in the store listing)

The Data safety form in Play Console must say the same as the Privacy Policy.

---

## Deployment

GitHub Pages publishes the root of the `main` branch of `mechanoid7/durniarnia-site` *(Settings ➔ Pages ➔ Deploy from a branch ➔ `main` / `(root)`)*. To publish updates:

```bash
git add .
git commit -m "update site content"
git push origin main
```

When a page changes, update its `lastmod` in `sitemap.xml`.

---

## Translation of the landing page

`index.html` is translated in the browser (`assets/i18n.js`, the same way as on the Fuel Counter website). The English text in the HTML is looked up **by its exact text** in `assets/i18n/uk.js`; a string without a translation stays English. After a change of an English text update the same key there, open the page with `?lang=uk` and check that `drnI18n.missing` in the console is empty.

---

## Open TODOs

### Website

| ID | What | Where |
|---|---|---|
| S1 | Replace "Coming soon on Google Play" with the store link | `index.html` |

### Legal (blocks release)

Every item is highlighted on the page. The minimum age is 16, decided by the owner on 26 December 2026; the target audience in Play Console must match. Two answers follow the Fuel Counter website and still need a confirmation of the owner: laws of Ukraine, support emails kept for up to 12 months. The whole text also needs a check by a person with legal knowledge, who should also say whether a Ukrainian version is required. After that, remove the draft notice from both pages.

| ID | What | Where |
|---|---|---|
| L1 | Effective date | both pages |
| L2 | Postal address and registration details of the operator | both pages |
| L5 | When accounts that nobody uses are deleted; the game server does not delete them now | privacy |

Update the legal pages when the game starts to collect, show or sell something new, or when the game server moves to another country.

---

## Images

All from the game repository: the icons are made from `assets/branding/icon.svg`, `assets/art/` holds hats and avatars, and the screenshots are taken from the real game at 720×1280.
