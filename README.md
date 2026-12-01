# Swiggy Clone – Food Delivery Landing Page

A responsive-front-end practice project inspired by Swiggy's food discovery and restaurant listing experience. Built with HTML, CSS, Bootstrap 4 and vanilla JavaScript.

> **Disclaimer:** This is an independent educational UI clone. It is not affiliated with, endorsed by, or connected to Swiggy. Restaurant names, ratings and displayed content are sample/demo content. This project does not provide real ordering, payments, authentication or delivery services.

## Features

- Food offer, food category and restaurant image sections
- Previous/next controls for the three horizontal sliders
- Restaurant listing cards and cuisine/location sections
- Footer with project author links
- Local image assets

## Tech stack

- HTML5
- CSS3
- JavaScript (vanilla)
- Bootstrap 4.3.1 (CDN)
- Font Awesome (CDN)

## Project structure

```text
swiggy-clone-page/
├── index.html
├── README.md
├── assets/
│   ├── css/
│   │   └── style.css
│   ├── js/
│   │   └── script.js
│   ├── ContactIcon/
│   ├── FirstSlider/
│   ├── FoodSection/
│   ├── Icons/
│   ├── SecondSlider/
│   ├── ThirdSlider/
│   └── SwiggyLogo.svg
└── login assets/
    ├── login.css
    └── image assets...
```

### Folder guide

| Path | Purpose |
|---|---|
| `index.html` | Main landing page markup |
| `assets/css/style.css` | Main page styles |
| `assets/js/script.js` | Slider interactions |
| `assets/FirstSlider/` | Offer banner images |
| `assets/SecondSlider/` | Food category images |
| `assets/ThirdSlider/` | Restaurant images |
| `assets/FoodSection/` | Food listing card images |
| `assets/ContactIcon/` | Social/contact icons |
| `login assets/` | Additional login-page design assets (not currently wired into the main page) |

## Run locally

No build step or package installation is required.

1. Clone the repository:

   ```bash
   git clone https://github.com/techpremkumar/swiggy-clone-page.git
   cd swiggy-clone-page
   ```

2. Open `index.html` in a browser.

   Recommended: use the VS Code **Live Server** extension and select **Open with Live Server**.

The page loads Bootstrap and Font Awesome from external CDNs, so an internet connection is needed for those external resources.

## Deployment

This is a static website and can be hosted using GitHub Pages:

1. Open the repository's **Settings → Pages**.
2. Under **Build and deployment**, choose **Deploy from a branch**.
3. Select the `main` branch and `/(root)` folder, then save.
4. Wait for the Pages deployment workflow to finish. GitHub will display the published URL in the Pages settings.

## Current limitations

- Search, navigation items, filter chips, app-store buttons and cart are presentation-only.
- Slider movement is implemented with fixed pixel offsets and should be improved for different viewport widths.
- The main page needs responsive breakpoints and accessibility refinements.
- Login assets are present but there is no integrated authentication flow.
- No backend, live restaurant data, order management or payment integration is included.

## Author

**Prem Kumar V**

- GitHub: [@techpremkumar](https://github.com/techpremkumar)
- LinkedIn: [Prem Kumar V](https://www.linkedin.com/in/premkumarv93/)

---

Made as a frontend learning project.
