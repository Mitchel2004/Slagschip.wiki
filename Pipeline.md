# Pipeline

## Algemeen

### Software

Engine:
* Unity 6000.0.42f1
   * Android Build Support
   * iOS Build Support
   * Windows Build Support

IDE:
* Visual Studio Community 2022

Versiebeheer:
* GitHub Desktop
* Sourcetree

3D:
* Blender

2D:
* Adobe Substance Painter
* Adobe Photoshop

Audio:
* ???

Scrum:
* [Trello](https://trello.com/b/JuEv1hpb/slagschip)
* [Miro](https://miro.com/app/board/uXjVIPck4JA=/?share_link_id=501939666959)
* Microsoft Word
* Google Docs

### Scrum

#### Stand-Ups
Wij maken gebruik van een gecombineerde SCRUM methode. Aan het begin van de dag vertellen we omstebeurt wat we de vorige dag/keer hebben gedaan (i.p.v. stand-down) en daarna meteen wat de vandaag gaan doen. In onze ervaring van onze stageperiodes bleek dit veel efficiënter te zijn, aangezien iedereen aan het einde van de dag een beetje op is.

#### Sprints
We werken in sprints van 3 weken, aan het eind van een sprint hebben we een sprint review met een presentatie. Na de presentatie houden we een retrospective waarin we reflecteren op de sprint/het project en maken we afspraken. Na de retrospective doen we een [sprint refinement](https://github.com/Mitchel2004/Slagschip/wiki/Scrum-Conventies#sprint-refinement).

#### Planning
Voor het plannen volgen we de [Trello scrum conventies](https://github.com/Mitchel2004/Slagschip/wiki/Scrum-Conventies).

### Taal
Alles op de wiki, trello en in issues en pull requests word geschreven in het Nederlands.
Alle Git commits zijn geschreven in het Engels.

### Mappenstructuur
In Unity splitsen we alle bestanden op in mappen. Dit behoudt de overzichtelijkheid en maakt het zoeken van bestanden makkelijker.

<details>
<summary>Legenda</summary>

```mermaid
---
title: Legenda Mappenstructuur
---
flowchart TB
    basis{{Basis Map}}
    map[Map]
    mappen@{shape: procs, label: "Meerdere Mappen"}
    Bestanden@{shape: docs}
```
</details>

<details open>
<summary>Mappenstructuur</summary>

```mermaid
---
title: Mappenstructuur in Unity
---
flowchart TB
    assets{{Assets}}-->art[Art]
    art-->audio[Audio]
    audio-->audioonderdeel@{shape: procs, label: "Onderdeel Namen"}
    audioonderdeel-->audiofiles@{shape: docs, label: "Audio Files"}
    art-->shaders[Shaders]
    shaders-->shaderonderdeel@{shape: procs, label: "Onderdeel Namen"}
    shaderonderdeel-->Shaders@{shape: docs}
    art-->ui[UI]
    ui-->uionderdeel@{shape: procs, label: "Onderdeel Namen"}
    uionderdeel-->Sprites@{shape: docs}
    uionderdeel-->uitextures@{shape: docs, label: "Textures"}
    art-->artonderdeel@{shape: procs, label: "Onderdeel Namen"}
    artonderdeel-->subartonderdeel@{shape: procs, label: "Subonderdeel Namen"}
    subartonderdeel-->animations[Animations]
    animations-->Animations@{shape: docs}
    subartonderdeel-->materials[Materials]
    materials-->Materials@{shape: docs}
    subartonderdeel-->models[Models]
    models-->Models@{shape: docs}
    subartonderdeel-->textures[Textures]
    textures-->Textures@{shape: docs}
    assets{{Assets}}-->plugins[Plugins]
    plugins-->Plugins@{shape: procs}
    assets{{Assets}}-->prefabs[Prefabs]
    prefabs-->prefabsonderdeel@{shape: procs, label: "Onderdeel Namen"}
    prefabsonderdeel-->Prefabs@{shape: docs}
    assets{{Assets}}-->scenes[Scenes]
    scenes-->testing[Testing]
    testing-->testscenes@{shape: docs, label: "Test Scenes"}
    scenes-->Main@{shape: doc}
    assets{{Assets}}-->scripts[Scripts]
    scripts-->scriptsui[UI]
    scriptsui-->stylesheet[StyleSheets]
    stylesheet-->StyleSheets@{shape: docs}
    scriptsui-->uxml@{shape: docs, label: "UXML Files"}
    scripts-->scriptsonderdeel@{shape: procs, label: "Onderdeel Namen"}
    scriptsonderdeel-->data[Data]
    data-->ScriptableObjectScripts@{shape: docs}
    scriptsonderdeel-->MonoBehaviours@{shape: docs}
    assets{{Assets}}-->scriptableobjects[ScriptableObjects]
    scriptableobjects-->scriptableobjectsonderdelen@{shape: procs, label: "Onderdeel Namen"}
    scriptableobjectsonderdelen-->ScriptableObjects@{shape: docs}
```
</details>

---

## Development

### Functioneel Ontwerpen
Voordat we beginnen met het maken van een feature maken we een [functioneel ontwerp](). Hierin leggen we uit wat onze feature doet vanaf het perspectief van de speler. Dit doen we voor **elke** feature.

### Technisch Ontwerpen
Na het maken van een [functioneel ontwerp]() maken we een [technisch ontwerp](). Hierin laten we zien hoe onze feature gaat werken vanaf een developers perspectief. Dit doen we alleen voor features die veel functionaliteit toevoegen.

### Code Conventies
Tijdens het programmeren volgen we de [code conventies](). Als we ergens tegenaan lopen tijdens het programmeren wat niet goed uitgelegd is. Bedenken we samen een goede conventie en voegen we het toe aan de [code conventies]().

### Documentatie
Als de feature af is documenteren we hoe deze feature werkt. Per systeem documenteren we elke class, waarvan we elke field, property en method met een omschrijving neerzetten. Daarna geven we voorbeelden van hoe je de methods kan gebruiken.

```cs
 private static type naam
```
_Omschrijving_

---

## Art