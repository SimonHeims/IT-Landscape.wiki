# Wat is een Dockerfile?

Een Dockerfile is een tekstbestand waarin de configuratie-instructies worden opgeslagen die Docker vertellen hoe het een Docker-image moet bouwen. Met andere woorden, het is een blauwdruk voor het maken van een containerimage. Een Dockerfile bevat een reeks stappen die Docker moet volgen om een image te bouwen, inclusief het opgeven van de basisimage, het kopiëren van bestanden, het installeren van software, het instellen van omgevingsvariabelen en het definiëren van opstartopdrachten.

## Hier is een beknopt overzicht van hoe een Dockerfile wordt gebruikt om Docker-images aan te maken:

* Definieer de basisimage: De Dockerfile begint meestal met het specificeren van de basisimage die wordt gebruikt als uitgangspunt voor het bouwen van het nieuwe image. Dit wordt gedaan met de instructie FROM. Bijvoorbeeld: FROM ubuntu:latest.

* Voeg bestanden toe: Als je bestanden van je lokale systeem in de container wilt opnemen, gebruik je de instructie COPY of ADD. Hiermee kun je bestanden van de host naar de container kopiëren. Bijvoorbeeld: COPY app.py /app/.

* Voer commando's uit: Gebruik de instructie RUN om commando's uit te voeren binnen de container tijdens het buildproces. Dit kunnen bijvoorbeeld installatiecommando's zijn voor softwarepakketten die nodig zijn voor je applicatie. Bijvoorbeeld: RUN apt-get update && apt-get install -y python3.

* Stel omgevingsvariabelen in: Met de instructie ENV kun je omgevingsvariabelen instellen die beschikbaar zijn binnen de container tijdens runtime. Bijvoorbeeld: ENV PORT 8080.

* Exposeer poorten: Als je applicatie een bepaalde poort moet openen om toegankelijk te zijn van buitenaf, gebruik je de instructie EXPOSE. Bijvoorbeeld: EXPOSE 80.

* Definieer opstartopdrachten: Gebruik de instructie CMD of ENTRYPOINT om de opdrachten te definiëren die moeten worden uitgevoerd wanneer de container wordt gestart. Bijvoorbeeld: CMD ["python3", "app.py"].

Door een Dockerfile te schrijven en te gebruiken, kunnen ontwikkelaars een gestandaardiseerde en reproduceerbare manier creëren om Docker-images te bouwen voor hun applicaties. Dit verbetert de draagbaarheid, schaalbaarheid en betrouwbaarheid van de softwareontwikkeling en -implementatie.

## Voorbeeld Dockerfile:

Hieronder vind je een voorbeeld van een eenvoudige Dockerfile waarmee een Docker-image wordt gebouwd met een eenvoudige webserver.

1. Gebruik de officiële nginx image als basis
FROM nginx:alpine

2. Kopieer de lokale index.html naar de nginx html directory
COPY index.html /usr/share/nginx/html

3. Exposeer poort 80 om de webserver toegankelijk te maken
EXPOSE 80

4. CMD-instructie om de nginx-service te starten bij het starten van de container
CMD ["nginx", "-g", "daemon off;"]

### Uitleg:
1. FROM nginx:alpine: Dit geeft aan dat we de officiële nginx image willen gebruiken als basis voor ons Docker-image. We kiezen hier specifiek voor de 'alpine' variant, die een kleinere footprint heeft.
2. COPY index.html /usr/share/nginx/html: Hiermee kopiëren we het lokale bestand 'index.html' naar de html-directory van nginx binnen de container.
3. EXPOSE 80: Deze instructie geeft aan dat poort 80 moet worden blootgesteld, zodat de webserver toegankelijk is vanaf de buitenwereld.
4. CMD ["nginx", "-g", "daemon off;"]: Dit is de opstartopdracht voor de container. Hiermee wordt de nginx-service gestart en wordt aangegeven dat deze als daemon moet blijven draaien.

***

Met deze Dockerfile kunnen we een Docker-image bouwen dat een eenvoudige webserver host met behulp van nginx. Door deze Dockerfile te gebruiken en een Docker-image te bouwen, kunnen we gemakkelijk een container starten met onze webserver-applicatie.
