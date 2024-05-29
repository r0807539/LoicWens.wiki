# Wat is Docker en waarom wordt het gebruikt?

Docker is een open source platform dat het gemakkelijk maakt om applicaties te ontwikkelen, te distribueren en uit te voeren via containers. Een container is een geïsoleerde omgeving die alle componenten bevat die nodig zijn om uw toepassing uit te voeren, inclusief code, runtime, libraries en afhankelijkheden, zodat uw toepassing consistent wordt uitgevoerd in elke omgeving, inclusief ontwikkelingsmachines, testomgevingen en productieomgevingen.

## Voordelen van Docker:

* **Consistentie:** Containers zorgen ervoor dat uw software altijd op dezelfde manier werkt, ongeacht uw omgeving.
* **Efficiëntie:** Containers zijn lichter dan traditionele virtuele machines.
* **Schaalbaarheid:** Docker maakt het eenvoudig om uw applicatie uit te breiden en meerdere instanties uit te voeren.
* **Portabiliteit:** containertoepassingen kunnen gemakkelijk tussen verschillende omgevingen worden verplaatst.

## Belangrijkste concepten van Docker

1. Container
 
      Containers zijn de kern van Docker. Vervang uw applicatie en al zijn afhankelijkheden in één unit die overal consistent kan worden uitgevoerd.

1. Image

      Een Docker-image is een sjabloon die een reeks instructies bevat voor het maken van een container. De image bevat alles wat u nodig hebt om uw toepassing uit te voeren, inclusief code, runtime, bibliotheken en instellingen.

1. Dockerfile


      Een Dockerfile is een tekstbestand dat een set instructies bevat die een Docker-image definiëren. Dit zal in fasen uitleggen hoe het beeld zal worden opgebouwd. Een eenvoudig voorbeeld van een Dockerfile ziet er zo uit:


`Gebruik #Basimage`
`Van Ubuntu: Laatste`

`# Auteur informatie`
`Label Maintainer ="jouwnaam@voorbeeld.com "`

`# Stel de werkmap in`
`Werkmap / Apps`

`# Kopieer een bestand naar een container`
`Kopieer dat / App`

`# Installeer het vereiste pakket`
`Apt-get update & & apt-get install-y uitvoeren python3`

`# Definieer het commando dat moet worden uitgevoerd wanneer de container wordt gestart`
`Ik heb het volgende geschreven: app.py "].`

4. Docker Hub

Docker Hub is een cloudgebaseerde opslagplaats voor Docker-images. Hierdoor kunnen ontwikkelaars images delen, distribueren en beheren. U kunt uw eigen image uploaden naar Docker Hub of de image downloaden van andere gebruikers en gebruiken in uw eigen project. Dit is een soort GitHub voor Docker images.

Samengevat biedt Docker een gestroomlijnde en efficiënte manier om applicaties te bouwen, testen en implementeren in een consistente, geïsoleerde omgeving. Belangrijke concepten zoals containers, images, Dockerfiles en Docker Hub spelen allemaal een belangrijke rol in het Docker-ecosysteem, zodat u kunt profiteren van containerisatie.

# Installatie-instructies voor Docker

Hieronder vind je instructies voor het installeren van Docker op Windows, macOS en Linux.

## Docker installeren op Windows

Stappen:

1. Download Docker Desktop voor Windows van de officiële [Docker-website](https://www.docker.com/).
1. Voer het gedownloade installatieprogramma uit.
1. Volg de instructies van de installatie-assistent. Zorg ervoor dat je de optie om Hyper-V en Containers te installeren aanvinkt.
1. Na de installatie moet je mogelijk je computer opnieuw opstarten.
1. Start Docker Desktop en volg de configuratie-instructies.

   
### Controleer installatie:

Open PowerShell en voer het volgende commando uit:

        `docker --version`

        
Je zou de versie van Docker moeten zien die is geïnstalleerd.

## Docker installeren op macOS

### Stappen:
1. Download Docker Desktop voor Mac van de officiële [Docker-website](https://www.docker.com/).
1. Open het gedownloade .dmg-bestand en sleep het Docker-pictogram naar de Applications-map.
1. Start Docker Desktop vanuit de Applications-map.

### Controleer installatie:

Open Terminal en voer het volgende commando uit:


        `docker --version`

Je zou de versie van Docker moeten zien die is geïnstalleerd.

## Docker installeren op Linux (Ubuntu als voorbeeld)

### Stappen:
        
1. Update je pakketindex:



`sudo apt-get update`

Installeer benodigde pakketten voor apt over HTTPS:


`sudo apt-get install apt-transport-https ca-certificates curl software-properties-common`

Voeg de officiële Docker GPG-sleutel toe:

`curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo gpg --dearmor -o /usr/share/keyrings/docker-archive-keyring.gpg`

Voeg de Docker APT-repository toe:

`echo "deb [arch=amd64 signed-by=/usr/share/keyrings/docker-archive-keyring.gpg] https://download.docker.com/linux/ubuntu $(lsb_release -cs) stable" | sudo tee /etc/apt/sources.list.d/docker.list > /dev/null`

Update de pakketindex opnieuw:

`sudo apt-get update`

Installeer Docker Engine:

`sudo apt-get install docker-ce docker-ce-cli containerd.io`

Voeg je gebruiker toe aan de docker groep om Docker te kunnen gebruiken zonder sudo:

`    sudo usermod -aG docker $USER`

### Controleer installatie:

Log opnieuw in of herstart je systeem om de groepwijzigingen toe te passen.
Open Terminal en voer het volgende commando uit:

        `docker --version`

Je zou de versie van Docker moeten zien die is geïnstalleerd.

## Hulpbronnen voor problemen

Als je problemen ondervindt bij het installatieproces, zijn er verschillende bronnen waar je hulp kunt vinden:

* [Docker Desktop voor Windows](https://docs.docker.com/desktop/install/windows-install/)
* [Docker Desktop voor Mac](https://docs.docker.com/desktop/install/mac-install/)
* [Docker Engine voor Linux](https://docs.docker.com/engine/install/ubuntu/)


# Basiscommando's

`docker run`

Dit commando wordt gebruikt om een nieuwe container te starten. Het zoekt naar de opgegeven image lokaal, en als deze niet gevonden wordt, downloadt het de image van Docker Hub. Je kunt verschillende opties toevoegen om de container te configureren, zoals poortbindingen, volumes, en omgevingsvariabelen.

`docker build`

Dit commando bouwt een Docker-image op basis van de instructies in een Dockerfile. Het bouwproces leest de Dockerfile en voert de daarin beschreven stappen uit om een image te maken. De -t optie kan gebruikt worden om de image een naam en tag te geven.

`docker ps`

Dit commando geeft een overzicht van alle actieve containers, inclusief hun ID, image, status, en andere details. Het is nuttig om te zien welke containers er draaien en om basisinformatie over hen te krijgen. Met docker ps -a kun je ook gestopte containers zien.

`docker images`

Dit commando geeft een lijst van alle lokaal opgeslagen Docker-images. Het toont de repository-naam, tag, image ID, en de tijd sinds het image is gemaakt. Dit is handig om te zien welke images beschikbaar zijn om containers van te maken of om te beheren (bijvoorbeeld te verwijderen met docker rmi).

Met deze basiscommando's kun je de belangrijkste taken uitvoeren in Docker, zoals het starten van containers, het bouwen van images, en het beheren van containers en images.

## Docker Compose?

Docker Compose is een tool waarmee je multi-container Docker-applicaties kunt definiëren en beheren met behulp van een YAML-bestand. Dit bestand beschrijft de configuratie van alle services die deel uitmaken van je applicatie, zoals webservers, databases, en applicatieservers.

### Voordelen van Docker Compose

* Eenvoudige configuratie: Alle services worden in één bestand gedefinieerd.
* Efficiënt beheer: Start, stop en beheer meerdere containers met één commando.
* Herhaalbare omgevingen: Gemakkelijk te repliceren op verschillende machines.
* Schaalbaarheid: Services kunnen eenvoudig worden opgeschaald of afgeschaald.

Met Docker Compose kun je eenvoudig complexe applicaties beheren en uitvoeren, waardoor het ideaal is voor ontwikkeling en productieomgevingen. 