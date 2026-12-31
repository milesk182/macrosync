# MacroSync - Macro & Calorie Tracker PWA

A fast, private, mobile-first Progressive Web App (PWA) for tracking daily calories, macros, weight progression, custom recipes, and meals — built as a single zero-build `index.html` hosted on GitHub Pages.

**Live App:** https://milesk182.github.io/macrosync/

## Features

- **Clean-Slate Onboarding:** Each user sets up their own profile (Name, Age, Sex, Height, Weight, Activity Level, Goal & Pace) using the Mifflin-St Jeor equation to calculate daily calorie and Protein/Carbs/Fat targets.
- **Today Dashboard:** Interactive calorie ring, Protein/Carbs/Fat progress bars, date switcher, meal sections (`Breakfast`, `Lunch`, `Dinner`, `Snacks`), and a fixed bottom bar with **`Scan Meal`** and **`+ Log Food`**.
- **Built With Science+-Inspired Food Logging:**
  - Search saved foods/recipes, filter by **`★ Favorites`**, meal, or **`Recipes`**.
  - **Quick Manual Entry** right inside `Log Food` with an inline **"Save to Library & Recipes too?"** (`Yes` / `No`) prompt.
  - Flexible measurements (`servings`, `g`, `mL`, `oz`, `fl oz`, `tsp`, `Tbsp`, `1/4 cup`, `1/3 cup`, `1/2 cup`, `1 cup`, `piece`, `slice`, `scoop`) and reverse **`Target kcal → portion`** calculator.
- **AI Meal Photo Scanner (`Scan Meal`):**
  - Live rear-camera preview + shutter button (with file/camera upload fallback for iOS/local use).
  - Supports **Google Gemini** (`gemini-3.5-flash-lite`, free tier available), **OpenAI (ChatGPT)**, and **Anthropic (Claude)** using your own API key (stored locally in `localStorage`, excluded from JSON backups).
  - Includes an in-app **How to Get Your Free AI API Key** guide and a **`Test Key`** button.
- **Barcode & QR Scanner:** Uses `html5-qrcode` + Open Food Facts API lookup (plus manual entry fallback), accessible inside both `Log Food` and `Scan Meal`.
- **Library & Recipe Builder:** Meal-grouped library with **`★ Favorites`**, quick `+ Add to [Meal]` buttons, and a multi-ingredient Recipe Builder that automatically calculates per-serving macros.
- **Progress Tab:** Weekly `#/7 Days` check-in cards (`Meals`, `Weight`, and Norma's `Daily Habits`), circular Weight Progress ring with inline target weight editor, and a 7-day check-in strip.
- **Weight Progress Tracker (`Goals`):** Log weigh-ins anytime with a live dark-mode SVG progression graph, start/current/change stats, and editable history.
- **Privacy & Backup:** All data stays locally in your browser (`localStorage`). Use **Export JSON** / **Import JSON** in `Goals` to back up or transfer data between devices.
- **Mobile PWA Install:** Tap the **House + Plus** icon in the header for one-tap install on Android Chrome (`beforeinstallprompt`) or guided steps for iPhone/iPad Safari.

## Files

- `index.html` — Complete single-file application (HTML, Tailwind CSS, JavaScript)
- `manifest.json` — PWA web app manifest for Add to Home Screen installability

## Local Development

Open `index.html` directly in a browser, or run a local server (required for live camera scanning):

```bash
python -m http.server 8000
```

Then visit `http://localhost:8000`.

## Notes

- **API Keys:** Bring-your-own API key stored only in the browser's `localStorage`. Keys are never uploaded to GitHub or included in exported JSON backups.
- **Camera Permissions:** Live camera preview requires HTTPS (GitHub Pages) or `http://localhost`.
