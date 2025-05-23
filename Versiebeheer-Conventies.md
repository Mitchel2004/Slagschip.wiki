# Git: How To
Git kan via de console aangestuurd worden, of via wrapper applicaties zoals:
* [GitHub Desktop](https://github.com/Mitchel2004/Slagschip/wiki/GitHub-Desktop)
* [Sourcetree](https://github.com/Mitchel2004/Slagschip/wiki/Sourcetree)

# Branches

## Main
De `main` branch is de `root` van alle branches, alleen volledige versies worden hier op gezet. Deze versies moeten ook een full release in [releases](https://github.com/Mitchel2004/Slagschip/releases) hebben.

## Develop 
De `develop` branch is de branch waar alle complete features/veranderingen op worden gezet. Deze branch mag geen errors bevatten, en moet een kandidaat zijn voor een full release.

## Folders

### Feature
In de `feature` folder staan alle branches waarin gewerkt word aan een feature. Na het maken van een feature wordt er een [pull request](https://github.com/Mitchel2004/Slagschip/wiki/Versiebeheer-Conventies#pull-requests) naar `develop` aangemaakt.

Voorbeelden: `feature/PlayerMovement`, `feature/EnemyAI`

### Art
In de `art` folder staan alle branches waarin gewerkt word aan een art onderdeel (models, textures, etc). Na het maken van een feature wordt er een [pull request](https://github.com/Mitchel2004/Slagschip/wiki/Versiebeheer-Conventies#pull-requests) naar `develop` aangemaakt.

Voorbeelden: `art/Enemy`, `art/MainMenu`

### Demo
In de `demo` folder komen alle demo builds. Er word in deze branch **niet** gewerkt. Met een demo branch komt ook een beta release in [releases](https://github.com/Mitchel2004/Slagschip/releases).

# Commit Berichten
Elk commit bericht is in het Engels en moeten goed beschrijven wat er veranderd is. We gebruiken het format `<Type> [Scope]: Beschrijving`.

Het type beschrijft wat het punt van de commit is.

|Type|Betekenis|
|----|---------|
|Art|Veranderingen aan assets, textures, materials, etc.|
|Feature|Veranderingen aan een feature|
|Fix|Bug fixes en andere probleem oplossingen|
|Project|Veranderingen aan het project settings/plugins|
|Refactor|Optimalisatie en herstructureren|
|Rendering|Veranderingen die rendering, shaders, lighting aanpassen|
|Scene|Veranderingen aan scenes/levels|

De scope geeft aan wat er wordt veranderd door de commit.
Bijvoorbeeld: `<Art> [Player]` betekent dat de art van de speler is aangepast.

De beschrijving is een korte samenvatting van wat er veranderd is.
Bijvoorbeeld: `<Art> [Player Character]: Added eyes to character material` maakt duidelijk wat er in de commit is gebeurd.

# Pull Requests
Wanneer een taak af is kan er van de branch een [pull request](https://github.com/Mitchel2004/Slagschip/pulls) gemaakt worden. Dit doen we zodat andere teamleden de veranderingen kunnen testen en reviewen voordat het in een andere branch terecht komt.

![](https://private-user-images.githubusercontent.com/90894914/421280277-0c942f02-3196-4b53-b3e1-a3be50eabc75.png?jwt=eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpc3MiOiJnaXRodWIuY29tIiwiYXVkIjoicmF3LmdpdGh1YnVzZXJjb250ZW50LmNvbSIsImtleSI6ImtleTUiLCJleHAiOjE3NDIzODQ0NjYsIm5iZiI6MTc0MjM4NDE2NiwicGF0aCI6Ii85MDg5NDkxNC80MjEyODAyNzctMGM5NDJmMDItMzE5Ni00YjUzLWIzZTEtYTNiZTUwZWFiYzc1LnBuZz9YLUFtei1BbGdvcml0aG09QVdTNC1ITUFDLVNIQTI1NiZYLUFtei1DcmVkZW50aWFsPUFLSUFWQ09EWUxTQTUzUFFLNFpBJTJGMjAyNTAzMTklMkZ1cy1lYXN0LTElMkZzMyUyRmF3czRfcmVxdWVzdCZYLUFtei1EYXRlPTIwMjUwMzE5VDExMzYwNlomWC1BbXotRXhwaXJlcz0zMDAmWC1BbXotU2lnbmF0dXJlPTMyY2M3NWIxOTAwZTJjYjkyOTI0NjhjOWE4MmEyYTMwZmYxMjU1OTIxMDkxMzA2ZDA5MmY1MjRhMjRlNmVjYWQmWC1BbXotU2lnbmVkSGVhZGVycz1ob3N0In0.XBitHdC6YPdGoMomUDxu_aRbWIneSH3BemGppObYMqo)

**Let op**: Kijk goed of je de juiste branches geselecteerd hebt. Meestal is dit `develop` <- `"jouw/Branch"`.

De titel van de pull request is de naam van de branch bijvoorbeeld: `feature/PlayerMovement` (**Let op hoofdletters**).
De beschrijving moet **in het Nederlands** beschrijven wat er getest moet worden en wat er waar veranderd/toegevoegd is.
Map locaties worden aangegeven in de markdown als: `` `/Locatie/Naar/Map` ``. Dit gaat er dan zo uit zien: `/Locatie/Naar/Map`.
[Voorbeeld](https://github.com/Mitchel2004/Slagschip/pull/2).

Nadat er feedback is gegeven en alle feedback is geïmplementeerd mag de branch gemerged worden met de target branch.

## Feedback

### Art
* Assets volgen de [asset naamgeving](https://github.com/Mitchel2004/Slagschip/wiki/Code-Conventies#asset-naamgeving).

### Dev
* Code is non-repetetive en decoupled.
* Code volgt de [code conventies](https://github.com/Mitchel2004/Slagschip/wiki/Code-Conventies).
* Assets volgen de [asset naamgeving](https://github.com/Mitchel2004/Slagschip/wiki/Code-Conventies#asset-naamgeving).

### Reviews
Als er een pull request aangemaakt is gaat iemand die reviewen in review doe je door alle aangepaste bestanden te controleren in de engine. Dan kan je een review comment maken. 

![image](https://github.com/user-attachments/assets/2273a962-48ea-4c75-8ad6-ec41f0a92b71)
Onder `Files Changed` staat een knopje `Review changes`.

![image](https://github.com/user-attachments/assets/0b251f11-950b-4650-a5af-2e944064b936)
Hier kan je een comment schrijven voor de hele pull request en heb je een keuze uit 3 opties `Comment`, `Approved` en `Request changes`. De `Comment` gaan we het minst gebruiken en is alleen voor extra info meestal op een specifiek bestand. De `Approved` is voor wanneer alle aanpassingen goed zijn, hierna mag je gelijk mergen deze comment heeft geen beschrijving nodig. De `Request changes` is voor wanneer er verschillende dingen aangepast moeten worden zet alle comments onder het juiste bestand en dan een lege comment met de `Request changes` check.

![image](https://github.com/user-attachments/assets/f5020399-1aae-48a7-b09e-71e33d2ad8ef)
Rechst boven elk bestand staat een spraak bubbel icoontje hier kan je voor dit specifieke bestand een comment schrijven.

