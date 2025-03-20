# Code Conventies

## Asset Naamgeving

**Alle** assets moeten de naamgeving volgen om samenhang te behouden.
<details open>
<summary>Naamgeving Conventies</summary>

### Pascal Casing

Alle assets gebruiken `PascalCasing` in de naam dit betekent dat elke eerste letter van **Elk** woord een hoofdletter is. Voor spaties vermijden we `_` en worden woorden dus aan elkaar gezet.
Bijvoorbeeld: `PlayerMaterial`

### Nummering
Voor assets met meerdere varianten gebruiken we een `_01` waar het getal de index van de asset is. 
**Let op**: Assets die geen nummering nodig hebben, hebben ook geen getallen in de naam.

### Iteraties
Voor assets met verschillende iteraties (bijv high poly en low poly modellen) gebruiken we `_Low` waar "Low" het type van de iteratie is.
**Let op**: zorg ervoor dat modellen ook de juiste naam hebben in de 3D software.

### Textures
Verschillende soorten textures (BaseColor, Normal, ORM, Alpha, etc.) krijgen verschillende suffixes. Als ze [genummerd](https://github.com/Mitchel2004/Slagschip/wiki/Code-Conventies#nummering) zijn komt de suffix hierna.

|Suffix|Type|
|---|---|
|_BC|Base Color|
|_N|Normal|
|_ORM|Oclussion Rougness Metallic|
|_A|Alpha|
|_H|Height|

</details>

---

## Code Conventies

### Scopes
Scopes worden met de [Allman brace style](https://en.wikipedia.org/wiki/Indentation_style#Allman_style) gedefinieerd.
Bij if met 1 lijn hebben geen scope als er geen ander else of if else statements bij staan.
```cs
if (true)
   DoThis();
```
```cs
if (true)
{
   DoThis();
}
else 
{
   DoThat();
}
```

### Namespaces
Elk script heeft een namespace de namespace naam is de folder hiërarchie vanaf de `scripts` folder.
Bijvoorbeeld:
```cs
namespace Player.PlayerMovement
{

}
```

### Classes
Classes worden in losse bestanden aan
```cs

```

### Variabelen

#### Fields
Private inspector fields worden gedefinieerd met de `[SerializeField]` attribute. De naam is `camelCased`.
```cs
[SerializeField] private string name;
```
Public fields zijn `camelCased`.
```cs
public string name;
```
Private fields zijn `camelCased` met een `_` ervoor.
```cs
private string _name;
```
Protected fields zijn `camelCased` net als public fields.
```cs
protected string name;
```

#### Properties
Als je een public field aanmaakt die **niet** in door de inspector gezien te hoeven worden gebruiken **niet** de `[HideInInspector]` attribute. In plaats daarvan gebruiken we properties. Met properties kunnen we namelijk nog beter aangeven hoe het variabel geaccessed kan worden en meer functionaliteit toevoegen wanneer de property geset of geget wordt. Een property word zo gedefinieerd:
```cs
public int Number
{
   get;
   set;
}
```
Properties zijn alltijd `PascalCased`. 

### Methods