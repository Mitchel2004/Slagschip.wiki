# Technisch Ontwerpen

## Multiplayer

### Inleiding
Onze opdrachtgever wilde graag een Zeeslag game hebben dat je met andere mensen kan spelen op een apart apparaat. Daarvoor hebben we multiplayer functionaliteit nodig in Unity. Gelukkig zijn er veel plugins om uit te kiezen, maar we moesten wel uitzoeken welke we het beste konden gebruiken en hoe we dat moesten doen.

### Onderzoek
We hebben eerst opgezocht welke plugins Unity ondersteund. Ook hebben we gefilterd op onze specifieke benodigdheden, zoals een server-client systeem i.p.v. distributed authority, cheating prevention functies en optimalisatie voor hoeveelheid clients.

#### Mirror Networking
In eerste instantie kwamen we uit op [Mirror Networking](https://mirror-networking.gitbook.io/docs). Deze plugin was namelijk al bekend bij ons, dus we gingen meteen kijken of deze ook bij ons project past. Helaas was het maken van een lobby systeem zoals we in gedachten hadden niet mogelijk en zou het joinen van specifieke mensen niet makkelijk worden.

#### Fish-Net
Daarna vonden we [Fish-Net](https://fish-networking.gitbook.io/docs). Deze plugin heeft veel goede reviews en zag er op het eerste gezicht veel belovend uit. Echter kwamen we er snel achter dat de manier die ze gebruiken best ingewikkeld is en de documentatie niet heel duidelijk was voor ons.

#### Netcode for GameObjects
Uiteindelijk zijn we gekomen op [Netcode for GameObjects](https://docs-multiplayer.unity3d.com/netcode/current/about/). Dit is de standaard aangeraden multiplayer plugin in de Unity Multiplayer Center. Dit betekend dat er veel meer duidelijke documentatie te vinden was en het simpeler gebruikt kan worden. Dit is de plugin waar de rest van de multiplayer documentatie op gebaseerd is.

### NetworkObjects