
# Taken 👪
Hier hebben we de scrum taken nog uitgeschreven voor de duidelijkheid

![image](https://github.com/TimOosterveer/back-to-static-plantswap/assets/112857270/17248931-2aae-4450-91a4-f60d23139575)


## Op welke manier kan je renderen

In deze pagina leg ik uit wat de verschillende techniek inhouden om webpagina te genereren, op basis van de kennis die ik hiermee opdoe bepaal ik wat de beste optie is om de webpagina's voor `Plantswap` te genereren. Ik heb het hier over:

- Client-side rendering (CSR) 
- Server-side rendering (SSR)
- Static Site Generation (SSG)

![image](https://github.com/TimOosterveer/back-to-static-creative-plantswap/assets/62908209/89e76109-82a7-4bba-ab50-eff02be3d1fd)


***

## Client-side rendering (CSR) 

* Bij CSR wordt de initiële HTML-pagina snel geladen, maar veel van de benodigde content wordt dynamisch gegenereerd door JavaScript nadat de pagina is geladen.

* De browser haalt een basis-HTML-pagina op en vervolgens wordt de structuur en inhoud van de pagina gegenereerd met javascript.

* Voordelen: Snelle initiële laadtijden, soepele overgangen tussen pagina's na de initiële lading, goede prestaties voor interactieve en dynamische content.

* Nadelen: Zoekmachines hebben mogelijk moeite met het indexeren van content, langere laadtijden voor de gebruiker als gevolg van het wachten op JavaScript-uitvoering, en mogelijke toegankelijkheidsproblemen bij slechte implementatie.

<img width="50%" src="https://github.com/TimOosterveer/back-to-static-creative-plantswap/assets/62908209/f8cddc75-7673-4618-aab4-4c6278145780">

***

## Server-side rendering (SSR)

* Bij SSR wordt de HTML-inhoud op de server gegenereerd voordat deze naar de browser wordt gestuurd.

* De server genereert de volledige HTML-inhoud van een pagina met behulp van server-side technologieën zoals Node.js en Php, voordat deze naar de client wordt verzonden.

* Voordelen: Snellere laadtijden voor de gebruiker, betere SEO omdat zoekmachines de volledige content kunnen crawlen, betere initiële laadtijd vergeleken met CSR voor apparaten met trage processors of slechte internetverbindingen.

* Nadelen: Duurdere serverkosten en hogere serverbelasting omdat de server elke keer de HTML moet genereren wanneer een pagina wordt aangevraagd.

<img width="50%" src="https://github.com/TimOosterveer/back-to-static-creative-plantswap/assets/62908209/b578c10d-d825-4913-8faf-f3dc3f29a18c">


***

## Static Site Generation (SSG)

* Bij SSG worden de webpagina's vooraf gegenereerd tijdens de buildtijd voordat ze naar de server worden geüpload.

* Alle pagina's worden van tevoren gegenereerd als statische HTML-bestanden tijdens de ontwikkelingsfase of tijdens het buildproces. Dit betekent dat de server geen pagina's dynamisch hoeft te genereren bij elke aanvraag.

* Voordelen: Snel laden, goede SEO, goed voor websites met statische content of content die niet vaak verandert, lage serverkosten omdat er geen dynamische pagina-generatie nodig is.

* Nadelen: Minder geschikt voor dynamische content die frequente updates vereist, zoals gebruikersspecifieke inhoud of realtime gegevens.

<img width="50%" src="https://github.com/TimOosterveer/back-to-static-creative-plantswap/assets/62908209/1cc8d906-f148-4c73-ace6-9499e2cc3372">


***

## Conclusie

De webpagina van Plantswap zal door diverse mensen worden bezocht, dit betekent dat de website snel moet zijn voor elke gebruiker. De doelgroep verschilt tussen jong en oud. 

Er zullen ook veel verschillende devices worden gebruikt waarvan de performance erg kan verschillen, omdat de website vaak geupdate moet worden kan het een goede optie zijn om ssr uit te voeren voor deze website, daarbij is het geen zware website voor het netwerk om te laden.

Het is dus perfect om ssr te gebruiken voor plantswap, het is snel en goed voor seo. 

## Argumentatie schema:
Voor onze beargumentering hebben wij ook een argumentatie schema gemaak. Een argumentatie schema word gebruikt voor het uitwerken of schrijven van je gekozen argument:<br>

![argumentatie-schema](https://github.com/TimOosterveer/back-to-static-plantswap/assets/96306220/2516d234-0eb3-45d9-a6cf-0b7e71919781)


