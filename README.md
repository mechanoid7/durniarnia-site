# Durniarnia — Official Website & Legal Pages

Landing page, Privacy Policy, Terms of Service, the page behind the links to a table and AdMob `app-ads.txt` for the Android game **Durniarnia** (`com.nvos.durniarnia`). Plain static HTML, no build step. The landing page is in English and Ukrainian, the legal pages are English only.

> **Status:** the game is on Google Play since 29 December 2026, without ads and the shop. What is still open is in [Open TODOs](#open-todos).

- **Website:** https://durniarnia.nvos.com.ua/
- **Privacy Policy:** https://durniarnia.nvos.com.ua/privacy-policy.html
- **Deleting an account:** https://durniarnia.nvos.com.ua/privacy-policy.html#delete-account
- **Terms of Service:** https://durniarnia.nvos.com.ua/terms.html
- **Google Play:** https://play.google.com/store/apps/details?id=com.nvos.durniarnia

---

## Links to a table

A link `https://durniarnia.nvos.com.ua/t/?123456` opens the installed game at this table. The game needs two things from this website, so do not rename or remove them:

- `.well-known/assetlinks.json` tells Android that the domain belongs to the game. It holds the SHA-256 fingerprints of the keys that sign the game: three of Google Play (two for Android 17 and later, one for older versions; Play Console ➔ App signing). A test build with the debug key is not in it, so on such a phone the links open this website. `.nojekyll` is needed too, because without it GitHub Pages leaves out folders that start with a dot.
- `t/index.html` with `t/texts.json` shows the code on a phone without the game.

Check on a phone: `adb shell pm get-app-links com.nvos.durniarnia` has to say `verified` for a build from Google Play.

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
| S2 | When the shop opens: remove "Coming later" from its two cards and "No ads and no shop yet" | `index.html`, `assets/i18n/uk.js` |
| S3 | When version 8 is public: say that name, looks and settings come back too, and that the search for Wi-Fi tables hides the name of the host | `index.html`, `assets/i18n/uk.js`, privacy |

### Legal

The dates, the description of the operator (without a postal address), the laws of Ukraine and the 12 months for support emails follow the published Fuel Counter website. The minimum age is 16, decided by the owner on 26 December 2026; the target audience in Play Console must match.

| ID | What | Where |
|---|---|---|
| L5 | Accounts with games stay until the player deletes them. The GDPR asks for a limit, so decide after how long unused ones are deleted; the game server deletes only empty ones, after 14 days | privacy |
| L6 | A check by a person with legal knowledge, who also says whether a postal address and a Ukrainian version are required | both pages |

Update the legal pages, their dates and `sitemap.xml` when the game starts to collect, show or sell something new, or when the game server moves to another country.

---

## Images

All from the game repository: the icons are made from `assets/branding/icon.svg`, `assets/art/` holds hats and avatars, and the screenshots are taken from the real game at 720×1280.
