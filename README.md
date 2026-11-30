# Blow-Out Haarsalon

Een responsieve, mobiel-vriendelijke statische website voor een haarsalon.

## 📋 Projectstructuur

```
blowout/
├── index.html          # Hoofdpagina
├── styles.css          # Responsive styling
├── images/             # Plaats hier je foto's
└── README.md          # Dit bestand
```

## 🎨 Functies

✅ **Volledig Responsief** - Werkt perfect op desktop, tablet en mobiel
✅ **HTML5 Semantisch** - Schone, toegankelijke markup
✅ **Snel Laden** - Geen zware frameworks, puur HTML/CSS
✅ **Professioneel Design** - Modern en elegant ontwerp
✅ **SEO Klaar** - Juiste meta tags en structuur
✅ **Gemakkelijk aan te passen** - Goed gedocumenteerde code

## 📸 Foto's

1. Je hebt al `blowout-kerst.jpeg` toegevoegd - perfect! 
2. Je kunt meer foto's toevoegen in de `images/` folder
3. Aanbevolen afmetingen: 800x600px of groter (2x voor retina displays)
4. Bestandsformaten: JPG, PNG, of WebP

## 🔗 Reserveringslink Instellen

1. Open `index.html`
2. Zoek deze regel: `<a href="https://your-reservation-app-url.com"`
3. Vervang `https://your-reservation-app-url.com` met je echte reserveringssysteem
4. Sla op en vernieuw

Voorbeelden:
- Calendly: `https://calendly.com/je-gebruikersnaam`
- Acuity Scheduling: `https://je-business.acuityscheduling.com`
- Eigen app: `https://je-reserveringsapp.com`

## 🎯 Aanpassingsgids

### Kleuren
Bewerk de kleurvariabelen in `styles.css`:
```css
:root {
    --primary-color: #d4a574;      /* Goud/accentkleur */
    --dark-color: #2c2c2c;         /* Donker/tekstkleur */
    --light-color: #f9f9f9;        /* Achtergrondkleur */
}
```

### Tekstinhoud
Bewerk `index.html` om aan te passen:
- Zakaknaam (regel 15: "Haarsalon Blow-Out")
- Tagline (regel 16)
- Hoofd-title (regel 20)
- Beschrijving (regel 21)
- Functies (regels 22-26)
- CTA sectie heading en tekst (regels 32-34)
- Footer tekst (regel 55)

### Lettertype
Om het lettertype te wijzigen, bewerk deze regel in `styles.css`:
```css
font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
```

Voor aangepaste lettertypen: Google Fonts https://fonts.google.com

## 🚀 Implementatieopties

### Optie 1: Lokaal testen
Open `index.html` in een webbrowser

### Optie 2: GitHub Pages (Gratis)
1. Maak een GitHub repository
2. Push je bestanden
3. Activeer GitHub Pages in repository instellingen
4. Bezoek `https://je-gebruikersnaam.github.io/blowout`

### Optie 3: Azure Static Web Apps
1. Gebruik de azure-static-web-app skill
2. Direct deployen met minimale configuratie
3. Gratis tier beschikbaar

### Optie 4: Traditioneel hosten
Upload naar een webhostingprovider (GoDaddy, Bluehost, etc.)

## 📱 Browsercompatibiliteit

✅ Chrome/Chromium (Nieuwste)
✅ Firefox (Nieuwste)
✅ Safari (Nieuwste)
✅ Edge (Nieuwste)
✅ Mobiele browsers (iOS Safari, Chrome Mobile)

## ♿ Toegankelijkheid

- Semantische HTML5 structuur
- Juiste heading hiërarchie
- Alt-tekst voor afbeeldingen
- Kleurcontrast voldoet aan WCAG-normen
- Mobiel-vriendelijke aanraakdoelen

## 📊 Prestaties

- Geen externe afhankelijkheden of CDN's nodig
- Enkel CSS-bestand
- Snelle afbeeldingsweergave met responsieve maten
- Geoptimaliseerd voor Core Web Vitals

## 🛠️ Volgende stappen

1. **Update je reserveringslink**: Vervang de placeholder URL met je boekingssysteem
2. **Pas kleuren/tekst aan**: Volg de aanpassingsgids hierboven
3. **Test op mobiel**: Bekijk in browser mobiele weergave of echt apparaat
4. **Deploy**: Kies hostingoptie en ga live!

## ❓ Veelgestelde vragen

**V: Hoe test ik op mobiel?**
A: Open DevTools (F12) → Toggle Device Toolbar (Ctrl+Shift+M) → Selecteer mobiel apparaat

**V: Kan ik meer secties toevoegen?**
A: Ja! Kopieer de sectiestructuur en voeg meer inhoud toe. De CSS grid verwerkt responsiviteit automatisch.

**V: Hoe voeg ik social media links toe?**
A: Voeg links toe in de footer sectie in `index.html`

**V: Kan ik een contactformulier toevoegen?**
A: Ja, maar je hebt dan een backend-service nodig. Overweeg Formspree of Netlify Forms voor statische sites.

## 📝 Licentie

Voel je vrij om deze template voor je bedrijf te gebruiken en aan te passen.

---

**Klaar om live te gaan? Laat het me weten als je hulp nodig hebt met:**
- Afbeeldingsoptimalisatie
- Implementatie setup
- Aanvullende aanpassingen
- Mobiel testen

