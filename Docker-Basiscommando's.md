# Docker Basiscommando's

Docker is een revolutionair platform dat de manier waarop we software ontwikkelen, implementeren en beheren heeft getransformeerd. Met Docker kunnen ontwikkelaars applicaties in lichte, draagbare containers verpakken, waardoor deze overal kunnen worden uitgevoerd, of het nu op een lokale ontwikkelingsmachine, in de cloud of op een productieserver is. Deze containers bevatten alles wat nodig is om een applicatie uit te voeren, inclusief code, runtime, systeemgereedschappen en afhankelijkheden, waardoor ze een consistente en geïsoleerde omgeving bieden voor het uitvoeren van softwaretoepassingen.

## Basiscommando's voor Docker:

### Docker run:

Functie: Hiermee wordt een nieuwe container gestart op basis van een specifiek Docker-image.
Gebruik: docker run [OPTIONS] IMAGE [COMMAND] [ARG...]
Voorbeeld: docker run -it ubuntu bash start een interactieve shell in een nieuwe container gebaseerd op het Ubuntu-image.

### Docker build:
Functie: Hiermee wordt een Docker-image gebouwd op basis van de instructies in een Dockerfile.
Gebruik: docker build [OPTIONS] PATH | URL | -
Voorbeeld: docker build -t myimage . bouwt een Docker-image met de tag "myimage" vanuit de huidige directory.


### Docker ps:
Functie: Geeft een lijst weer van actieve containers.
Gebruik: docker ps [OPTIONS]
Voorbeeld: docker ps toont een lijst van alle draaiende containers op het systeem.

### Docker images:
Functie: Toont een lijst van Docker-images op het systeem.
Gebruik: docker images [OPTIONS] [REPOSITORY[:TAG]]
Voorbeeld: docker images laat een lijst van alle beschikbare Docker-images zien op het systeem.

***

Met deze basiscommando's kunnen ontwikkelaars moeiteloos containers maken, beheren en implementeren, waardoor ze de flexibiliteit en schaalbaarheid krijgen die nodig is voor moderne softwareontwikkeling.