# 💻 API research

## Soort API
In eerste instantie overwoog ik verschillende API's voor mijn applicatie. Ik twijfelde tussen een API met kattenfeitjes en -weetjes, en een weer-API. Uiteindelijk heb ik besloten om te kiezen voor een weer-API. Dit besluit kwam voort uit het idee dat het handig zou zijn voor katteneigenaren om bijvoorbeeld buiten af te spreken met anderen om hun katten te laten spelen.

## Onderzochte API's
Om de beste API voor mijn applicatie te kiezen, heb ik verschillende eisen opgesteld en onderzocht welke API's hier het beste aan voldoen. Ik heb onder andere gekeken naar weather-API, tomorrow weather-API, de Dark Sky API (van Apple) en de OpenWeatherMap API.

Weather API:
<img width="1440" alt="Scherm­afbeelding 2024-05-08 om 03 32 49" src="https://github.com/enisokic/blok-tech-2223/assets/74216949/ae09f4de-0f7c-448a-8977-59ffc6c0c79b">

Tomorrow weather API:
<img width="1439" alt="Scherm­afbeelding 2024-05-08 om 03 33 16" src="https://github.com/enisokic/blok-tech-2223/assets/74216949/7457ad59-378f-4206-b417-d0a0b662d4fb">


De Dark Sky API:
<img width="1437" alt="Scherm­afbeelding 2024-05-08 om 03 34 06" src="https://github.com/enisokic/blok-tech-2223/assets/74216949/42e34c34-cae0-417d-b591-75a27a115cf7">

OpenWeatherMap API:
<img width="1434" alt="Scherm­afbeelding 2024-05-08 om 04 05 32" src="https://github.com/enisokic/blok-tech-2223/assets/74216949/af8ea62c-8a95-4801-a8f5-b69e317fdd86">

## Eisen
* Dieren adoptie app voor gebruikers die een dier willen adopteren.

* Dieren adoptie app voor gebruikers die een dier willen adopteren.

* Dieren adoptie app voor gebruikers die een dier willen adopteren.

* De mogelijkheid om het weer van meerdere dagen te tonen.

* Beschrijvingen van het weer (bijvoorbeeld regenachtig, bewolkt, zonnig, enzovoort).

* Temperatuur weergave.

* De mogelijkheid om het weer op basis van tijd te bekijken (want, misschien gaat het regenen over een uur).

* Beschikbaarheid van weerinformatie voor zoveel mogelijk locaties.

* Voor zoveel mogelijk browsers beschikbaar.

* Natuurlijk moest de API volledig of deels gratis zijn.

## Uiteindelijke keuze
Na al het onderzoek is mijn keuze gevallen op de OpenWeatherMap API. Dit omdat deze API uitgebreide weergegevens heeft zoals: Huidige weersomstandigheden, voorspellingen voor uren en dagen, luchtkwaliteit etc. Ook is de API wereldwijd beschikbaar en heeft API dus weergegevens van allerlei steden in het buitenland. De API is overigens ook deels gratis en de documentatie is uitgebreid. Dit is zeker fijn voor als ik aan de slag ga met de API. 

## Web API
Voor de front-end opdracht moest ik ook een web API hebben. Nadat ik even rond heb gekeken op MDN ben ik op de web API GeoLocation gekomen. Deze web API haalt met toestemming de huidige locatie van de gebruiker op. Dus het lijkt mij leuk als ik deze API kan combineren met de weer API. Om de weer te laten op basis van de huidige locatie van de gebruiker.