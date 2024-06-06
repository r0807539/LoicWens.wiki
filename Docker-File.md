# Wat is een Dockerfile?

 Een Dockerfile is een tekstbestand dat een reeks instructies bevat voor het bouwen van een Docker-image.
 Deze instructies specificeren de stappen die nodig zijn om de software en de  afhankelijkheden ervan binnen een container te installeren, configureren en uitvoeren.

 Een Docker-image is een vooraf gebouwd pakket dat alles bevat wat nodig is om  software uit te voeren, inclusief  code, runtimes, bibliotheken, omgevingsvariabelen en configuratiebestanden.

 Voorbeeld Dockerfile

Hier is een voorbeeld van een Dockerfile die een eenvoudige webserver met Nginx installeert en draait:

 **Stap 1: Gebruik een basisimage van Nginx**
`FROM nginx:alpine`

 **Stap 2: Kopieer de inhoud van de huidige directory naar de standaard Nginx-webserver directory**
`COPY . /usr/share/nginx/html`

 **Stap 3: Exposeer poort 80 om toegang tot de webserver mogelijk te maken**
`EXPOSE 80`

 **Stap 4: Start de Nginx-webserver**
`CMD ["nginx", "-g", "daemon off;"]`

## Uitleg van de instructies

    FROM nginx

        Dit specificeert dat de basisimage die wordt gebruikt, Nginx is op een Alpine Linux distributie. Basisimages zijn voorgedefinieerde images die je als uitgangspunt kunt gebruiken.

    COPY . /usr/share/nginx/html

        Deze instructie kopieert de inhoud van de huidige directory (waar de Dockerfile zich bevindt) naar de directory /usr/share/nginx/html in de container. Dit is de standaard directory waar Nginx zijn webpagina's serveert.

    EXPOSE 80

        Dit geeft aan dat de container poort 80 zal gebruiken voor netwerkverbindingen. Dit is de standaard poort waarop Nginx luistert.

    CMD ["nginx", "-g", "daemon off;"]

        Deze instructie geeft het commando aan dat moet worden uitgevoerd wanneer de container start. Hier start het de Nginx-webserver met de -g "daemon off;" optie om ervoor te zorgen dat Nginx niet als een achtergrondproces draait maar in de voorgrond blijft (nodig om de container actief te houden).

# Bouwen en uitvoeren van de Docker-image

Stap 1: Bouw de Docker-image door de volgende opdracht uit te voeren in de directory waar de Dockerfile zich bevindt:

`docker build -t my-nginx-image .`

Dit commando bouwt een nieuwe Docker-image genaamd my-nginx-image gebaseerd op de instructies in de Dockerfile.

Stap 2: Start een container met de nieuw gebouwde image:

`docker run -d -p 8080:80 my-nginx-image`

Dit commando start een container in gedetacheerde modus (-d), en map de host machine poort 8080 naar de container poort 80 (-p 8080:80). Je kunt dan je webserver bezoeken via http://localhost:8080.

Met deze basisinstructies kun je beginnen met het bouwen en draaien van Docker-containers voor verschillende toepassingen.
