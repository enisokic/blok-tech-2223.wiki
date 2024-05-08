# 🛠️ Working on it

Ik ben begonnen met de web API omdat dit mij het makkelijkste leek gezien ik geen les meer over API’s kreeg en het zelf ging uitvogelen hoe het allemaal precies werkte. Dankzij youtube en google ben ik heel ver gekomen.

## Web API GeoLocation

Eerst heb ik de documentatie gelezen van GeoLocation zodat ik weet hoe de API werkt.
<img width="1440" alt="Scherm­afbeelding 2024-05-08 om 04 10 42" src="https://github.com/enisokic/blok-tech-2223/assets/74216949/bb683efb-416d-43ec-a998-a014cb6fa0e5">

<img width="1426" alt="Scherm­afbeelding 2024-05-08 om 04 12 01" src="https://github.com/enisokic/blok-tech-2223/assets/74216949/6fd867d1-b0ad-4a9a-9f55-38b11c5cf99f">

### Starten met de code

Eerst heb ik natuurlijk een nieuw EJS bestand aangemaakt waar het weer getoond moest worden. Hiervoor was er ook een routing nodig zie code.
```
app.get("/weer", (req, res) => {
	try {
		res.render("weer.ejs");
	} catch (error) {
		console.error(error);
	}
});
```



Hierna ben ik begonnen met de functie te schrijven voor GeoLocation. Om deze web API aan te roep, de gegevens op te halen.
```
			<!-- Geolocation API aanroepen -->
			function getLocation() {
				try {
					if (navigator.geolocation) {
						navigator.geolocation.getCurrentPosition(showPosition); // Gegevens verkrijgen
					}
				} catch (error) {
					console.error(error.message);
				}
			}
```


Vervolgens heb ik console.log gebruikt om te kunnen testen of dit werkt.
```
			function showPosition(position) {
				console.log("Latitude: " + position.coords.latitude +
					"Longitude: " + position.coords.longitude); // Verkregen gegevens
			}
```


Natuurlijk een button om de functie te activeren.
```
<button onclick="getLocation()">Krijg mijn locatie</button>
```

## OpenWeatherMap API
Vervolgens ging ik proberen om de GeoLocation API en de OpenWeatherMap API samen te voegen dit ging lastiger dan gedacht. Hier heb ik opnieuw eerst de documentatie bestudeerd.
<img width="902" alt="Scherm­afbeelding 2024-05-08 om 04 31 06" src="https://github.com/enisokic/blok-tech-2223/assets/74216949/ac8e8ed0-1911-4efb-922c-dda9d495ce3e">

<img width="1436" alt="Scherm­afbeelding 2024-05-08 om 04 30 45" src="https://github.com/enisokic/blok-tech-2223/assets/74216949/0371eec4-fd01-452e-8f8a-3796c2428029">




