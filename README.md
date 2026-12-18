# ColdGuard ❄️

**Winter, with a little more confidence.**  
ColdGuard is a student hackathon prototype that helps people going through cancer treatment and their supporters prepare for winter outings with practical, weather-aware reminders.

## What it does
- Looks up a city and current weather using the free Open-Meteo geocoding and forecast APIs.
- Builds a simple winter checklist from current conditions and optional user-selected considerations.
- Includes reminders for cold sensitivity, numbness, balance concerns, injury precautions, infection-prevention habits, and discomfort in cold air.
- Helps prepare for a clinic visit or essential outing.
- Creates a short check-in message that can be copied.
- Works as a static website; no backend, account, or database is required.

## Run locally
1. Download or clone this repository.
2. Open `index.html` in a modern browser.
3. Enter a city and select **Get weather**.
4. Select relevant reminders and choose **Create my winter plan**.

Weather lookup requires an internet connection. The rest of the interface can be explored without weather data.

## Deploy on GitHub Pages
1. Create a new public GitHub repository named `coldguard`.
2. Upload `index.html`, `README.md`, and `LICENSE`.
3. Open **Settings → Pages**.
4. Under **Build and deployment**, choose **Deploy from a branch**.
5. Select `main` and `/ (root)`, then save.
6. Wait for GitHub Pages to publish the site.

## Privacy
ColdGuard does not request names, diagnoses, medication lists, medical records, or dates of birth. The selected checklist options are processed in the browser and are not saved or sent to a server. Weather lookup sends the entered city name to Open-Meteo.

## Important safety note
ColdGuard is an educational prototype, **not a medical device and not medical advice**. It does not diagnose, calculate a clinical risk score, predict complications, recommend treatment changes, or decide whether someone should travel. Users should follow their own oncology care team's instructions. If someone feels unwell or is unsure what is safe, they should contact their care team; urgent symptoms require local emergency services.

## Sources and acknowledgements
The educational framing was informed by:
- [National Cancer Institute — Peripheral neuropathy](https://www.cancer.gov/about-cancer/treatment/side-effects/neuropathy)
- [National Cancer Institute — Infection and neutropenia](https://www.cancer.gov/about-cancer/treatment/side-effects/infection)
- [American Cancer Society — Low blood counts](https://www.cancer.org/cancer/managing-cancer/side-effects/low-blood-counts.html)
- [Open-Meteo](https://open-meteo.com/) for weather and geocoding data.

These sources do not validate ColdGuard as a clinical tool.

## Project structure
```text
coldguard/
├── index.html
├── README.md
└── LICENSE
```

## Hackathon submission note
Before submitting, review the event's official rules and confirm the required submission format, eligibility, and certificate policy. In your Devpost description, clearly identify this as a prototype and describe your own contribution accurately.
