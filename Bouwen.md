# Huidig Performance

> <img width="50%" alt="image" src="https://github.com/TimOosterveer/back-to-static-plantswap/assets/62908209/17e86e5a-6c26-4551-b273-f338f66a4cbb">

# Npm run build 🎣

npm run build 🛠️ compileert en bundelt de broncode van een project, waardoor het klaar is voor implementatie op een server of platform. Het optimaliseert en creëert productieklare bestanden 🏗️ die de efficiëntie en prestaties van de applicatie verbeteren voordat deze wordt gelanceerd.

We hebben onderzocht wat er gebeurt met ons project wanneer we npm run build starten... 🧐 🔍

**✓ built in 7.28s**


***

> <img width="100%" alt="Scherm­afbeelding 2023-12-11 om 23 18 22" src="https://github.com/TimOosterveer/back-to-static-plantswap/assets/112857932/d19599ae-e2e4-4350-ae60-f2e6253e3a6c">


Npm run build toont enkele waarschuwingen en informatie tijdens het bouwproces, zie hieronder:

- CSS-selectors: Waarschuwingen voor ongebruikte CSS-selectors (``` a ``` in Footer.svelte, ``` p ``` in MobileMenu.svelte). Mogelijk heb je CSS-regels die niet op enig element worden toegepast.

- Toegankelijkheid (A11y): In Carousel.svelte is er een waarschuwing over een niet-interactief element (waarschijnlijk een div) met ``` tabindex="0" ```, wat problemen kan veroorzaken voor gebruikers met toegankelijkheidsbehoeften.

- Export Waarschuwing: Carousel.svelte heeft een waarschuwing over een ongebruikte export 'data'. deze moeten we verwijderen als het niet extern wordt gebruikt.

- Prettier Import Waarschuwing: Er is een waarschuwing over een ongebruikte import van "format" uit "prettier" in src/lib/index.js.

- Productie Build Statistieken: De uitvoer bevat informatie over bestandsgroottes, handig om te controleren of deze niet onnodig groot is.

- Adapter en Productie Omgeving: we gebruiken @sveltejs/adapter-auto en er is een waarschuwing dat het de ondersteunde productieomgeving niet kan detecteren. we kunnen dit configureren volgens de documentatie van SvelteKit adapters.




