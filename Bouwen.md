## Atomic design
Atomic design is een methode om de onderdelen van pagina’s onder te verdelen in elementen en groepen zodat je een solide basis hebt om een website mee te ontwerpen en te bouwen. De term Atomic design is bedacht door [Brad Frost](https://bradfrost.com/blog/post/atomic-web-design/). Brad gebruikt het periodieke stelsel als metafoor voor een pagina binnen een website. De elementen die in zijn methode voorkomen zijn:

1. Atomen
2. Moleculen
3. Organismen
4. Templates

## Atomen:
Het basiselement van een Atomic design is een atoom. Atomen zijn de kleinst mogelijke elementen op een pagina, zoals een formulierveld, een veld label of een button.

## Moleculen:
Moleculen zijn groepen van atomen die samen een functie kunnen vervullen. Zo kunnen de drie atomen die we als als vorig voorbeeld gebruikte gecombineerd worden tot een zoekveld. De context van het molecuul bepaalt hoe de atomen gaan functioneren.

## Organismen
Organismen zijn groepen van moleculen die samen een onderdeel van een pagina vormen. Ons zoekveld van het vorige voorbeeld kan samen met andere moleculen een onderdeel worden van een header organisme. Andere moleculen binnen dit organisme zijn bijvoorbeeld een navigatiebalk. Onder een organisme kan ook een atoom vallen, als deze op zichzelf functioneert.

## Templates
Templates zijn groepen organismen die samen een blauwdruk voor een pagina vormen. Door organismen anders in te zetten kunnen templates verschillende functies vervullen.

## Hoe hebben wij als team gebruik gemaakt van het atomic design
Wij hebben van de elementen: atomen, moleculen en organisms gebruik gemaakt. Hoe ons project is gebouwd is als volgt:<br>

<img width="163" alt="image" src="https://github.com/TimOosterveer/buurtcampus_oost_components/assets/62908209/215c13f3-1b11-4a6b-accc-6b35b498364b"><br>

Onze indeling van het atomic design is als volgt opgebouwd:<br>
<img width="405" alt="image" src="https://github.com/TimOosterveer/buurtcampus_oost_components/assets/96306220/00017ba6-fe04-42fb-b05e-954283e5646b">

***

## Data in components

Op deze manier kun je zien dat wij data meesturen naar de componenten die in de lib folder staan, erg krachtig om zo te werken. Je behoudt het overzicht en kun je op verschillende plekken data aanroepen zonder een extra server bestand te maken. 

```js
  export let data;

  import Header from '$lib/molecules/HeaderImage.svelte'
  import Info from '$lib/organisms/InfoWorkshop.svelte'
  import Card from '$lib/organisms/OverviewWorkshops.svelte'
  import Footer from '../../lib/organisms/Footer.svelte';
  import NavDark from '../../lib/organisms/NavDark.svelte';
  import MobileMenu from '../../lib/organisms/MobileMenu.svelte';

<NavDark />
<MobileMenu />

<Header data={data}/>
<Info/>
<Card data={data}/>

<Footer />

```

***

## Imports Components 

Om overzichtelijk te houden welke imports je doet op je pagina hebben wij in de index.js de componenten staan die we exporten, deze kunnen we vervolgens aanroepen tot verschillende pagina's waar je je imports kunt doen van de componenten. Dit ziet er zo uit:

```js
export { default as Header } from '$lib/molecules/HeaderImage.svelte'
export { default as Info } from '$lib/organisms/InfoWorkshop.svelte'
export { default as Card } from '$lib/organisms/OverviewWorkshops.svelte'
export { default as Footer } from '$lib/organisms/Footer.svelte'
export { default as NavDark } from '$lib/organisms/NavDark.svelte'
export { default as MobileMenu } from '$lib/organisms/MobileMenu.svelte'
```

```js
export let data;
import {Header, Info, Card, Footer, NavDark, MobileMenu} from "$lib/index.js"
```



