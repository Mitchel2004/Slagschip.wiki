# Versiebeheer Conventies

## Git: How To
Git kan via de console aangestuurd worden, of via wrapper applicaties zoals:
* [GitHub Desktop]()
* [Sourcetree]()

## Branches

### Main
De `main` branch is de `root` van alle branches, alleen volledige versies worden hier op gezet. Deze versies moeten ook een full release in [releases](https://github.com/Mitchel2004/Slagschip/releases) hebben.

### Develop 
De `develop` branch is de branch waar alle complete features/veranderingen op worden gezet. Deze branch mag geen errors bevatten, en moet een kandidaat zijn voor een full release.

### Folders

#### Feature
In de `feature` folder staan alle branches waarin gewerkt word aan een feature. Na het maken van een feature wordt er een [pull request]() naar `develop` aangemaakt.

Voorbeelden: `feature/PlayerMovement`, `feature/EnemyAI`

#### Art
In de `art` folder staan alle branches waarin gewerkt word aan een art onderdeel (models, textures, etc). Na het maken van een feature wordt er een [pull request]() naar `develop` aangemaakt.

Voorbeelden: `art/Enemy`, `Art/MainMenu`

#### Demo
In de `demo` folder komen alle demo builds. Er word in deze branch **niet** gewerkt. Met een demo branch komt ook een beta release in [releases](https://github.com/Mitchel2004/Slagschip/releases).