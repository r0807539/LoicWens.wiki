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

