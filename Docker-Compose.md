# Wat is Docker Compose?

Docker Compose is een tool waarmee ontwikkelaars meerdere Docker-containers kunnen beheren als een enkele applicatie. Het stelt gebruikers in staat om de configuratie van meerdere containers te definiëren in een enkel YAML-configuratiebestand, genaamd docker-compose.yml. Met Docker Compose kunnen ontwikkelaars complexe applicaties gemakkelijk definiëren, bouwen, delen en draaien, met behoud van een consistente omgeving in verschillende ontwikkelings-, test- en productieomgevingen.

## Hoe Docker Compose wordt gebruikt om meerdere Docker-containers te beheren:

* Definieer services: In een docker-compose.yml-bestand definieer je de verschillende services die je applicatie nodig heeft. Elke service staat voor een afzonderlijke container. Je specificeert de Docker-image, poorten, volumes, omgevingsvariabelen en andere configuratieopties voor elke service.

* Bouw en start containers: Nadat je de services hebt gedefinieerd in het docker-compose.yml-bestand, gebruik je het docker-compose-commando om de containers te bouwen en te starten. Het commando docker-compose up bouwt en start alle containers die zijn gedefinieerd in het configuratiebestand.

* Beheer containers: Met Docker Compose kun je containers gemakkelijk beheren. Je kunt containers starten, stoppen, opnieuw bouwen, logs bekijken en meer. Gebruik hiervoor de verschillende subcommando's van docker-compose, zoals up, down, stop, start, logs, enzovoort.

* Schalen: Als je meerdere instanties van een service wilt uitvoeren, kun je de schaal van die service eenvoudig wijzigen met het docker-compose scale-commando. Hiermee kun je de horizontale schaalbaarheid van je applicatie beheren.

* Testen en implementeren: Met Docker Compose kun je gemakkelijk test- en productieomgevingen voor je applicatie opzetten door dezelfde configuratie te gebruiken die je in de ontwikkelomgeving hebt gedefinieerd. Dit zorgt voor consistentie en vermijdt problemen die kunnen ontstaan door verschillende configuraties tussen omgevingen.

## docker-compose.yml-bestand opzetten
![image](https://github.com/SimonHeims/IT-Landscape/assets/126163055/e290b415-64ed-4173-8932-87db854b68d1)
### Uitleg:

* version: '3.8': Geeft de versie van de Docker Compose-syntax aan die wordt gebruikt in dit bestand.

* services: Dit is het gedeelte waarin de services worden gedefinieerd die je wilt draaien.

* webserver: Definieert de service voor de webserver. We gebruiken hier de officiële Nginx-image. We mappen poort 80 van de host naar poort 80 van de container, zodat de webserver bereikbaar is vanaf de buitenwereld. De volumes-optie wordt gebruikt om een lokale directory ./html te koppelen aan de html-directory binnen de container, zodat we bestanden kunnen delen tussen de host en de container. De depends_on-optie geeft aan dat deze service afhankelijk is van de service "database".

* database: Definieert de service voor de database. We gebruiken hier de officiële MySQL 5.7-image. Met de environment-optie stellen we de omgevingsvariabelen in die nodig zijn voor de MySQL-configuratie, zoals het wachtwoord voor de root-gebruiker, de naam van de database, de gebruikersnaam en het wachtwoord voor de databasegebruiker.

***

Dit is een eenvoudig voorbeeld om je op weg te helpen met het gebruik van Docker Compose. Je kunt dit bestand gebruiken door het op te slaan als docker-compose.yml in een projectdirectory en vervolgens het commando docker-compose up uit te voeren om de services te bouwen en te starten. Door Docker Compose te gebruiken, kunnen ontwikkelaars complexe applicaties gemakkelijk definiëren, implementeren en schalen, waardoor de productiviteit en betrouwbaarheid van het ontwikkelproces worden verbeterd.