# Country Preferred – Browser Extension

**English** · [Deutsch](README.md)

![Country Preferred – your country, always on top](assets/readme-banner-en.png)

**Version 1.5.0**

Automatically moves your preferred country to the top of country dropdowns on every website.

---

## Features

- **249 countries** with ISO-2/ISO-3 codes and names in many languages
- **Multilingual interface** with automatic language detection
- Detects **native `<select>` elements** as well as **Select2** and **Choices.js**
- **Real reordering** for React-Select and other custom dropdowns too (not just highlighting)
- **Phone prefix dropdowns** (`Austria (+43)`) are recognized as well
- **Visual separator** between your preferred countries and the rest of the list
- **MutationObserver** for forms loaded later and single-page apps
- Up to **5 preferred countries** in your own priority order
- **Drag to reorder** on the settings page
- **Blacklist** for specific websites
- **Import / export** your settings as JSON
- **Dark mode** (follows your system setting)
- Accessible, high-contrast interface with visible focus states
- No cloud, no telemetry – everything stays local

---

## Changelog

**1.5.0**
- **Phone prefix dropdowns** are recognized and reordered: `Austria (+43)`, `🇦🇹 Austria +43`, `AT +43`, and plain prefix lists (`+43`) when the field is recognizable as a phone field
- Unique dial codes are used as a fallback; shared ones (+1, +44, +7 …) are never used for matching
- Works in custom dropdowns (React-Select etc.) too
- New file `data/dialcodes.js` (ISO-2 → dial code)

**1.4.0**
- **Firefox support** (Firefox 140+ / Firefox for Android 142+): manifest with `browser_specific_settings` and an event-page background script
- Fix: preferred countries appeared in reverse order in custom dropdowns (React-Select etc.)
- Fix: after changing your preferred countries, the previously preferred countries disappeared from native dropdowns; the original entries are now kept
- Fix: switching the extension off restores the dropdowns; switching it on works without reloading the page
- Stability: a single MutationObserver per `<select>` (no more observers triggering each other)
- Fix: blacklist patterns with special characters (e.g. `(`, `+`) no longer cause errors
- Fix: Select2/Choices fields are only reordered if they really are country lists
- Fix: placeholder detection (`-- Select --`) now only matches at the start of the text

**1.3.0**
- Multilingual interface (EN, DE, FR, ES, IT, PT, NL, PL) – the language is picked from the browser language, falling back to English
- Country names are shown in the browser language
- Country dropdowns are now recognized on websites in many more languages (names via `Intl.DisplayNames`)
- Adding a language: create a folder in `_locales/` and translate `messages.json`

**1.2.0**
- Custom dropdowns (React-Select etc.) are now reordered instead of just highlighted
- Visual separator (─────) after the preferred countries in every dropdown
- New, consistent icons
- Privacy policy added ([PRIVACY.md](./PRIVACY.md))

**1.1.1**
- Reworked, more accessible interface (system font, higher contrast, focus rings)

**1.1.0**
- Redesigned settings page and popup

**1.0.0**
- Initial release

---

## Installation (Chrome / Brave / Edge / Opera / Vivaldi)

### Developer mode (recommended for testing)

1. Unzip the extension folder
2. Open your browser → address bar: `chrome://extensions` (or `edge://extensions` etc.)
3. Turn on **Developer mode** at the top right
4. Click **Load unpacked**
5. Select the `country-preferred/` folder
6. The extension appears in the toolbar → **click the icon → open settings**

### Chrome Web Store (future distribution)

To publish the extension on the Chrome Web Store:
```
zip -r country-preferred.zip country-preferred/
```
→ Upload the ZIP file in the [Chrome Web Store Dashboard](https://chrome.google.com/webstore/devconsole).

---

## Installation (Firefox)

Temporarily, for testing: `about:debugging#/runtime/this-firefox` → **Load Temporary Add-on…** → select `manifest.json`.

To publish on [addons.mozilla.org](https://addons.mozilla.org/developers/): upload a ZIP of the folder contents (`manifest.json` directly at the ZIP root). The add-on ID in `manifest.json` (`browser_specific_settings.gecko.id`) is a placeholder and should be changed before the first upload.

---

## Installation (Safari – macOS/iOS)

Requirement: **Xcode** (free in the App Store)

```bash
# Convert with the Safari Web Extension Converter
xcrun safari-web-extension-converter /path/to/country-preferred/

# The Xcode project opens automatically
# → Product → Run (⌘R) → open Safari
# Safari → Settings → Extensions → enable "Country Preferred"
```

> **Note:** Distribution through the App Store requires an Apple Developer account ($99/year).

---

## Setup

1. Click the **extension icon** in the toolbar
2. Open **⚙ Settings**
3. Type a country into the search field (e.g. "Austria", "AT", "Österreich")
4. Pick the country from the suggestions
5. Click **Save settings**

From now on your preferred country is moved to the top on every website.

---

## Project structure

```
country-preferred/
├── manifest.json          Manifest V3
├── background.js          Service worker (initialization)
├── content.js             Core logic: detection + reordering
├── options.html / .js / .css   Settings page
├── popup.html / .js / .css     Toolbar popup
├── i18n.js                Interface translations
├── _locales/              Language files (8 languages)
├── data/
│   ├── countries.js       249 countries with ISO codes & names (DE/EN)
│   └── dialcodes.js       Phone dial codes per country
├── icons/
│   ├── icon16.png
│   ├── icon32.png
│   ├── icon48.png
│   └── icon128.png
├── README.md
└── PRIVACY.md
```

---

## Detection logic

The content script rates every `<select>` element with a **score system**:

| Signal | Points |
|---|---|
| `autocomplete="country"` or `"country-name"` | +90 |
| Name/ID contains `country`, `land`, `staat`, `pays`, … | +55 |
| 50–300 options (typical country range) | +20 |
| >65 % of the options have ISO-2/3 values | +40 |
| >50 % of the options are known country names | +35 |
| Mostly dial codes **and** country names (phone prefix list) | +40 |
| Mostly dial codes **and** a phone-like name (`phone`, `tel`, `prefix`, …) | +50 |

From a score of **45** the element is treated as a country dropdown.

---

## Privacy

- No data is sent or stored (except locally in `chrome.storage.sync`)
- No tracking, no telemetry, no external requests
- Source code fully open and readable
- Full privacy policy: [PRIVACY.md](./PRIVACY.md)

---

## Browser compatibility

| Browser | Supported |
|---|---|
| Google Chrome 88+ | ✅ |
| Microsoft Edge 88+ | ✅ |
| Brave | ✅ |
| Opera 74+ | ✅ |
| Vivaldi | ✅ |
| Firefox 140+ / Android 142+ | ✅ (see above) |
| Safari 14+ (macOS/iOS) | ✅ via Xcode conversion |

---

## License

MIT License – free to use, modify and share.
