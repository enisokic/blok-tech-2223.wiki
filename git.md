# 🗂️ Version Control

## Branches

### Wat zijn branches?
In een branche kun je code afzonderlijk bewerken zonder de hoofdcode te beïnvloeden. Hierdoor is het mogelijk om nieuwe functies te ontwikkelen en te experimenteren zonder dat er wat gebeurt met hoofdcode. Hierdoor kun je de in de branche geschreven code ook eerst testen voordat je deze samengevoegd (merged) met de hoofdcode. Hiermee kun je voorkomen dat je de hoofdcode kapot maakt en de stabiliteit van de hoofdcode schaadt. Werken met branches is efficiënter en veiliger.

### Heb ik branches gebruikt?
Tijdens het individuele gedeelte van dit project werden geen branches gebruikt. Als ik hierop terugkijk zou ik zeker met branches hebben gewerkt. Omdat ik toch merkte dat mijn hoofdcode hiervan meer onstabiel werd. Dit hou ik dus zeker vast voor komende projecten van school en buiten school om. Bij de groepsopdracht merkte ik pas echt wat ik miste toen ik daarbij voor het eerst heb gewerkt in branches. Ook heb ik toen de voordelen hiervan ervaren.

<img src="images/branches.png" alt="Voorbeeld van branches">

## Commits
Tijdens mijn individuele gedeelte heb ik geen gebruik gemaakt van commits. Dit omdat ik dom was en niet echt wist wat commits waren daarom staat er ook bijna overal “init project”. Nu ik weet wat commits zijn zou ik de commit op de volgende manieren schrijven om het duidelijk voor mezelf een andere te houden.

Ik zou proberen de commits zo kort mogelijk te houden zodat het niet een lap tekst wordt. De commits zijn Nederlandstalig dit omdat mijn Engels slecht is.. In de commits wordt alleen benoemd welke veranderingen er zijn gedaan zie voorbeelden van de commits:

* Functie liked toegevoegd \*werkend\*

* Functie liked toegevoegd \*username pushen werkt niet\*

* Functie matchen toegevoegd \*werkend met console log\*

Met de eerste commit wordt duidelijk gemaakt dat de functie compleet werkt. De tweede commit dat er is gewerkt aan de functie maar het pushen van de username nog niet helemaal werkt. De derde commit die functie werkt maar op basis van console.log "gematched" bijv. Dus nog niet op wat die daadwerkelijk moet doen, redirecten naar een andere pagina.

De commits worden altijd doorgevoerd tijdens het afsluiten en als er iets nieuws is toegevoegd aan de code bijv. een werkende functie. Dit voor het geval dat er iets gebeurd met mijn laptop niet al mijn code verloren gaat. P.S. of github en mijn computer moeten tegelijk compleet gaan crashen en alles gedelete hebben.

<img src="images/commits.png" alt="Voorbeeld van commits">

## Github
Voor het project heb ik gebruik gemaakt van Github in de terminal en niet van Github desktop. Dit omdat ik van beide geen verstand had en tijdens de les de stappen heb gevolgd van Github terminal. In eerste instantie vond ik dit niet fijn werken omdat ik hiervoor überhaupt niet echt met github heb gewerkt. Nu ik dit wel heb gedaan vind ik github terminal wel fijn en makkelijk.

De commando’s die ik hiervoor heb gebruikt zijn voornamelijk:

* **Git status**, hiermee worden alle bestanden getoond in de werkmap die zijn veranderd of toegevoegd sinds de laatste commit. Dit geeft ook aan of deze bestanden klaar zijn om gecommit te worden.

* **Git add**, hiermee voegt git de bestanden toe aan een soort wachtruimte (staging area) voordat deze gecommit kunnen worden.

* **Git commit -m**, Dit wordt gebruikt om wijzigingen aan de soort wachtruimte te bevestigen. De “-m” wordt gebruikt om hier een bericht aan te kunnen toevoegen, zo weet je wat je hebt veranderd aan de code. Dit is belangrijk voor de versie controle omdat het mogelijk is om eerdere versies van de code te herstellen.

* **Git push**, Dit wordt gebruikt om een kopie van de lokale commits naar de externe repository (github) te sturen.

* **Git pull**, Mocht de code lokaal achterlopen op de code die in github staat kan je deze pullen. Hiermee krijg je de code van Github lokaal.