# Changelog

Versions use `YYYY.MM.DD.NN` (date plus the number of the release that day).

## 2026.12.13.01 — Updated libraries

- `pyicloud` 2026.12.0 (hardened sign-in; an Apple outage no longer triggers a burst of re-logins), plus newer `fastapi`, `uvicorn`, `pyotp`
  and `pillow-heif`.
- Panel on phones: the settings tables no longer squeeze the values into a one-letter column.
- Find My no longer runs a background refresh: the device list is requested when you open it, never asking the devices for their location.

## 2026.11.12.01 — English panel fixes, screenshots, issue templates

- English panel: composed lines are now translated part by part. Before, a line such as "last run 14 min ago · next run in 31 min" could come out
  half Spanish ("próxima en 31 min ago"), and activity lines, byte totals ("48 MB downloaded, 3 MB uploaded"), the storage total and the current
  action in Photos stayed in Spanish. Found by rendering the panel with sample data; the screenshot generator now fails if Spanish text is left.
- Screenshots in both READMEs, an image for sharing the project (`docs/social-preview.png`) and issue templates that warn not to paste credentials.

## 2026.11.09.01 — English interface, optional login, tests in the build

- **`NAMES_LANG`** (`es` | `en`) chooses the names of the folders and suffixes the app creates on disk (`Albums`/`Álbumes`, `Hidden`/`Oculto`, `Upload`/`Subir`,
  `(edited)`/`(editada)`, `(NAS conflict …)`/`(conflicto NAS …)`). Default `es` (what existing installs use); the docker-compose template sets `en`.
- **English interface.** The panel, the login pages and the e-mails are available in English and Spanish (`ES · EN` selector, browser language by
  default, `NOTIFY_LANG` for e-mails). The Spanish text of the code is the key and `static/i18n-en.json` the catalog, so a new language is one file.
  Logs are now in English.
- The tests are now part of the build: `docker build --target test .` runs pyflakes and pytest inside the production Python image, and
  publishing an image requires them (plus a smoke test of the built image, and an arm64 native-library check) to pass first.
- New option `AUTH_DISABLED` to run the panel without the login (for setups already protected by a VPN or an authenticating proxy). Off by
  default; private networks only unless configured, anti-CSRF and Host checks stay on. `/health` reports `auth_disabled`.

## 2026.11.07.01 — first public release

First public version, extracted from the author's private repository.

- iCloud Drive ⇄ folder two-way sync, with conflict copies, trash and confirmation of large deletions.
- iCloud Photos ⇄ folder: originals, edited versions, Live Photos, albums, hidden photos, uploads from `Subir/`.
- Per-run limits, back-off and a watchdog to be gentle with the Apple account and to survive stuck runs.
- Web panel with password + TOTP login (Spanish only for now).
- Optional HEIC → JPG copies.
