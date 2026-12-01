# Changelog

## 1.0.1

- Composer requirements now use version ranges for the Magento packages instead of `*`.
- README: added the tested Magento version.

## 1.0.0

First release.

- Adds the Cookie-Script.com banner script to the storefront, in the header or the body, first or last.
- Google Consent Mode v2: default state for the 7 consent types and "wait for update", with regional settings.
- Settings per website and store view (Stores > Configuration > CookieScript > Cookie Banner).
- Adds the Cookie-Script.com hosts to Magento's Content Security Policy whitelist.
- Saving the settings empties the Full Page Cache, so the change shows on the next visit.
