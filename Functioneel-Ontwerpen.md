# Functioneel Ontwerpen

## Multiplayer

### Inleiding
Omdat we 2 spelers tegen elkaar willen laten spelen, hebben we multiplayer functionaliteit nodig in Unity. We hebben plugins gevonden die dit makkelijker maken voor ons en daarmee willen we een soort lobby systeem mee maken.

### Menu
De speler zou moeten beginnen op het menuscherm van de game. Daar staan knoppen met de volgende opties:
* Start Sessie  
* Snel Spelen  
* Speel met Code  
* Credits  
* Afsluiten

Ook staat er een lijst met alle sessies zonder code. Daar kan de speler zelf kiezen in welke sessie ze willen spelen. Die lijst zou om de 10 seconden moeten verversen.

#### Start Sessie
Wanneer er op Start Sessie geklikt wordt, ga je naar de Sessie Instellingenpagina. Daar kunnen alle instellingen voor de sessie en gameplay aangepast worden. Waaronder ook of er een code nodig is om mee te doen.

#### Snel Spelen
Met de Snel Spelen knop kan een speler direct meedoen met de eerstvolgende vrije sessie.

#### Speel met Code
Hier kan de speler een code invoeren om met specifieke mensen te gaan spelen die de code delen. De code wordt automatisch gegenereerd op het apparaat van de speler die de sessie startte. Het bestaat uit hoofdletters en cijfers. 

De credits en afsluitknop hebben niks met multiplayer te maken, dus gaan we hier niet in deze documentatie op in.

### Sessie Instellingen
Nadat er op Start Sessie geklikt is, kan je op deze pagina de instellingen van de sessie en gameplay aanpassen. Daarna kan je op de knop Start klikken om de sessie te starten.

De volgende instellingen kunnen aangepast worden:
* Code nodig om te spelen (ja/nee)  
* Aantal zeemijnen (standaard 2)  
* Start hoeveelheid torpedo’s (standaard 0)  
* Hoeveelheid torpedo’s bij gezonken schip (standaard 1)

### Sessie Verlaten
Wanneer je een sessie gestart hebt, moet er gewacht worden op een andere speler. In die tijd kan je de sessie nog verlaten om terug naar het menu te gaan.

Ook tijdens het spelen kan je het spel pauzeren, waarna je de opties krijgt om het spel te hervatten of de sessie alsnog te verlaten. 

Wanneer het spel is afgelopen, krijg je in beeld of je hebt gewonnen of niet met een knop om terug naar het menu te gaan. Wanneer de uitslag bekend is, wordt de sessie automatisch afgesloten zodat er niet onnodig een netwerk blijft bestaan.