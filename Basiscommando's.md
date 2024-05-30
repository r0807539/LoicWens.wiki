Enkele basiscommando's voor Docker zijn:

`docker run`

Dit commando wordt gebruikt om een nieuwe container te starten. Het zoekt naar de opgegeven image lokaal, en als deze niet gevonden wordt, downloadt het de image van Docker Hub. Je kunt verschillende opties toevoegen om de container te configureren, zoals poortbindingen, volumes, en omgevingsvariabelen.

`docker build`

Dit commando bouwt een Docker-image op basis van de instructies in een Dockerfile. Het bouwproces leest de Dockerfile en voert de daarin beschreven stappen uit om een image te maken. De -t optie kan gebruikt worden om de image een naam en tag te geven.

`docker ps`

Dit commando geeft een overzicht van alle actieve containers, inclusief hun ID, image, status, en andere details. Het is nuttig om te zien welke containers er draaien en om basisinformatie over hen te krijgen. Met docker ps -a kun je ook gestopte containers zien.

`docker images`

Dit commando geeft een lijst van alle lokaal opgeslagen Docker-images. Het toont de repository-naam, tag, image ID, en de tijd sinds het image is gemaakt. Dit is handig om te zien welke images beschikbaar zijn om containers van te maken of om te beheren (bijvoorbeeld te verwijderen met docker rmi).

Met deze basiscommando's kun je de belangrijkste taken uitvoeren in Docker, zoals het starten van containers, het bouwen van images, en het beheren van containers en images.
