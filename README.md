# Mahāyuga Planetary Ephemeris

A browser-based planetary ephemeris and natal chart explorer bringing Western astrology and Jyotiṣa (Vedic astrology) into a single interface.

## Live demo

**[Launch the Mahāyuga Planetary Ephemeris](https://aggredicus.github.io/Mahayuga-Planetary-Ephemeris/)**

No installation required. Open the link in a desktop or mobile browser.

## Getting started

1. Open the live demo.
2. Enter the date, time and location when requested by the chart interface.
3. Use the Western or Jyotiṣa view to explore planetary positions and chart settings.
4. Where available, customize the natal chart and use the export controls to save or print it.

## Local use

Clone this repository and open `index.html` in a browser, or serve the repository with a local static HTTP server:

```bash
git clone https://github.com/Aggredicus/Mahayuga-Planetary-Ephemeris.git
cd Mahayuga-Planetary-Ephemeris
python -m http.server 8000
```

Then visit [http://localhost:8000](http://localhost:8000).

## Deployment

The site is deployed through GitHub Pages using the [static deployment workflow](.github/workflows/static.yml). Pushes to `main` trigger deployment. Deployment status is available in the [Actions tab](https://github.com/Aggredicus/Mahayuga-Planetary-Ephemeris/actions).

## Accuracy and interpretation

Planetary and chart calculations depend on the implemented astronomical methods, time and location inputs, and selected zodiac conventions. Verify results against an independent reference ephemeris before relying on them for professional readings. Astrological interpretations are traditional and symbolic rather than scientifically established predictions.

## Feedback

Report bugs or suggest improvements through [GitHub Issues](https://github.com/Aggredicus/Mahayuga-Planetary-Ephemeris/issues).
