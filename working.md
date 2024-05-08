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

Eerste heb van de API key een const gemaakt en deze beveiligd in een .env bestand
```
const apiKey = process.env.OPENWEATHERMAP_API_KEY;
```

Om deze vervolgens veilig te kunnen gebruiken in het aanroepen van de API
```
// Route voor het ophalen van het weer
app.post("/weer", async (req, res) => {
    try {
        const { latitude, longitude, city } = req.body;
        let apiUrl;

        // Bepaalt de url van api
        if (latitude && longitude) {
            apiUrl = `https://api.openweathermap.org/data/2.5/weather?lat=${latitude}&lon=${longitude}&lang=nl&appid=${apiKey}`;
        } else if (city) {
            apiUrl = `https://api.openweathermap.org/data/2.5/weather?q=${city}&lang=nl&appid=${apiKey}`;
        } else {
            return res.status(400).json({ error: "Geen locatiegegevens verstrekt" });
        }

		// Verzoek sturen om weerdata op te halen
        const response = await fetch(apiUrl);
        const data = await response.json();
        res.json(data);
    } catch (error) {
        console.error(error);
        res.status(500).json({ error: "Er is een fout opgetreden bij het ophalen van het weer" });
    }
});
```

Dit was een app.post omdat deze code gegevens naar de pagina stuurt (de API url) zoals te zien is. De app.get dus om de pagina te weergeven is blijven staan zoals die was. 

In de EJS bestand zijn er aantal nieuw functies aangemaakt om alles werkend te krijgen.

Functie die de huidige locatie van de gebruiker achterhaalt
```
			async function gebruikHuidigeLocatie() {
				try {
					if (navigator.geolocation) {
						// Haal de huidige positie van de gebruiker op
						navigator.geolocation.getCurrentPosition(async position => {
							const { latitude, longitude } = position.coords; 
							// Haal het weer op basis van de locatiegegevens
							await locatieWeerData({ latitude, longitude });
						});
					}
				} catch (error) {
					console.error(error);
				}
			}
```

deze button voert hierboven genoemde functie de gebruiker moet namelijk wel toestemming geven:
```
<button onclick="gebruikHuidigeLocatie()" class="algemene-primaire-knop">Gebruik mijn huidige locatie</button>
```

Een functie die de ingevoerde stad opneemt:
```
			// Functie het weer tonen op basis van ingevoerde stad
			async function stadsWeer() {
				// Haal de stad op uit het invoerveld
				const city = document.getElementById("stadInvoeren").value;
				// controle of de stad is ingevoerd
				if (city.trim() !== "") {
					await locatieWeerData({ city });
				} else {
					console.error("Voer een stad in.");
				}
			}
```
```
			<div id="stad">
				<input type="text" id="stadInvoeren" placeholder="Voer een stad in">
				<button onclick="stadsWeer()" class="algemene-primaire-knop">Toon</button>
			</div>
```

Een functie die gegevens van het weer ophaalt op basis van de locatie:
```
			// Functie om het weer op te halen op basis van locatiegegevens
			async function locatieWeerData(locationData) {
				try {
					// Stuur een verzoek naar de server.js om het weer op te halen
					const response = await fetch("/weer", {
						method: "POST",
						headers: {
							"Content-Type": "application/json"
						},
						body: JSON.stringify(locationData)
					});
	
					// Controle of verzoek succesvol was
					if (response.ok) {
						const weatherData = await response.json();
						displayWeather(weatherData);
					} else {
						console.error("Er is een probleem opgetreden bij het ophalen van het weer.");
					}
				} catch (error) {
					console.error(error);
				}
			}
```

De functie die data toont van de OpenWeathermap API:

```
			// Functie om het weer weer te geven op de pagina
			function displayWeather(weatherData) {
				// Het element waar het weergeven moet worden
				const weatherInfo = document.getElementById("weer-info");
				// De weergegevens die getoond moeten worden
				weatherInfo.innerHTML = `
					<h3>${weatherData.name}</h3>
					<p>${Math.round(weatherData.main.temp - 273.15)}°C</p>
					<p>${weatherData.weather[0].description}</p>
					<!-- <p id="weer-icon">${weatherData.weather[0].icon}</p> -->
				`;
			}
```

met deze code wordt de data van het weer ook daadwerkelijk op de pagina zichtbaar getoond voor de gebruiker:
```
<div id="weer-info"></div>
```