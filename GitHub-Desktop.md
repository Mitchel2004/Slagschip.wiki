# GitHub Desktop

## Clonen
Om te beginnen met werken aan een GitHub project, moet je het clonen. Ga naar het project op de GitHub website, en vind de groene Code knop op de hoofdpagina. Hier kan je de URL van de repository kopiëren.

![Copy](https://github.com/user-attachments/assets/87428400-5bf1-4267-8252-3d6abc1639fa)

Dan open je GitHub Desktop en ga je naar jouw repositories.

![image](https://github.com/user-attachments/assets/e41bd891-789b-48e7-929f-9febd290f807)

Druk op `Add` en `Clone repository`.

![image](https://github.com/user-attachments/assets/cc446ad9-82f4-4749-a9c4-3b444686e998)

Dan onder URL plak de URL en kies een **lege** map waar je jouw project wilt. Druk dan op `Clone`.

![image](https://github.com/user-attachments/assets/0870bc38-a981-42ec-aa78-68f0e9d09edf)

## Fetchen

Het eerste wat je moet doen als je GitHub Desktop opent is fetchen, fetchen in GitHub Desktop vraagt Git for updates die jij nog niet lokaal binnen hebt. Als je nog niet up-to-date bent zal er [`Pull`](https://github.com/Mitchel2004/Slagschip/wiki/GitHub-Desktop#pullen) op de knop staan.
**Let op:** Fetch altijd for het committen of wanneer je een nieuwe branch op gaat.

![image](https://github.com/user-attachments/assets/cc996a84-d757-491d-918d-ccc110734826)

![image](https://github.com/user-attachments/assets/b68aafae-5294-41d1-bc20-593d32471af0)

## Branches

Wanneer je op jouw huidige branch drukt, zal er een dropdown tevoorschijn komen met alle branches. Alle branches die beginnen met `origin/` zijn remote branches. Als je op een branch drukt switch je naar die branch, als de branch remote is wordt het een lokale branch.

![image](https://github.com/user-attachments/assets/fbb73984-97ed-4dd2-9f6e-8de965b03652)

### Aanmaken

Wanneer je begint met werken aan een nieuwe user story, moet je een nieuwe branch aanmaken. Alle nieuwe branches moeten afstammen van de `develop` branch. Dus let goed op dat je op deze branch zit wanneer je een nieuwe branch aanmaakt.
<br>

Om een nieuwe branch aan te maken druk op `new branch` in de branches dropdown.

![image](https://github.com/user-attachments/assets/972c38db-8d14-4b10-ad54-8382e1249a2f)

Let goed op dat je `develop` en niet `main` geselecteerd hebt (`develop` moet blauw zijn). Let ook op dat de branch de goede [naamgeving](https://github.com/Mitchel2004/Slagschip/wiki/Versiebeheer-Conventies#branches) volgen.

![image](https://github.com/user-attachments/assets/a71c0fa2-84f4-4074-8f35-9ab84de4bf36)

## Pullen

Als er een update is op de branch waar je op werkt moet je de nieuwe veranderingen pullen naar jouw lokale branch van de remote branch. Dit doe je door gewoon pull in te drukken.
**Let op:** Pull altijd voor committen als het er staat na het fetchen.

![image](https://github.com/user-attachments/assets/b68aafae-5294-41d1-bc20-593d32471af0)

## Stashen

Wanneer je switched van branches maar je nog veranderingen hebt op de originele branch kan je of de veranderingen stashen of ze overzetten naar de branch waar je naartoe switched.

![image](https://github.com/user-attachments/assets/f6dc38d6-e158-4d86-807e-e66877151e19)

Stashing means that the changes will be kept on the original branch but not locally or remotely, but in the `stash`. If you want see what's in the stash you have to press `view stash`.
Stashen betekent dat de veranderingen op de originele branch blijven maar niet remote of lokaal, maar in de `stash`. Als je wilt zien wat er in de stash staat druk je op `view stash`.

![image](https://github.com/user-attachments/assets/925153f6-0cf8-4524-870c-f0309bc49a6a)

Het zou er ongeveer zo uit moeten zien:

![image](https://github.com/user-attachments/assets/db454b75-c2f4-4a64-9534-8b81a9c930e3)

Here you can either `restore` or `discard`. By restoring you get everything from the stash back on your local branch. By discarding everything in the stash will be reverted back to the latest remote commit.
Hier kan je kiezen voor een `restore` of `discard`. Door op `restore` te drukken breng je alle veranderingen uit de stash terug naar de lokale branch. Door op `discard` te drukken wordt alles in de stash terug gezet naar de laatste remote commit.

## Commiten

Wanneer je klaar bent met een een taak of als het het einde van de dag is, moet je al jouw nodige veranderingen committen. Door te committen maak je de veranderingen die je hebt gemaakt gereed voor de remote branch. In GitHub Desktop kan je een samenvatting en beschrijving schrijven. Wij schrijven alleen een samenvatting die de [commit conventies](https://github.com/Mitchel2004/Slagschip/wiki/Versiebeheer-Conventies#commit-berichten) volgen. Daarna druk je op `commit to [branch name]`.

![image](https://github.com/user-attachments/assets/c263a301-201d-4174-9ca2-03ac2cdafd32)

## Pushen

When you have commited your changes, at the top of the screen the `fetch` button will become a `push` button. By clicking `push` all changes are pushed to the remote branch.
Als je jouw verandering hebt gecommit wordt de `fetch` knop boven in het scherm een `push` knop. door op `push` te drukken worden alle gecommitte veranderingen naar de remote branch over gebracht.

![afbeelding](https://github.com/user-attachments/assets/57c53f04-4aac-4bc4-8ae5-d7fb29713d34)

## Mergen

Onderaan de branch lijst druk je op `choose a branch to merge into BRANCH NAME`. 

![afbeelding](https://github.com/user-attachments/assets/2e9e3dbc-8691-41c5-be5d-f97314db8de7)

Kies de branch die je in je lokale branch wilt mergen (waarschijnlijk `develop`).

![afbeelding](https://github.com/user-attachments/assets/eec331e6-c4bd-4753-9c98-98c6020d647c)

Dan [`push`](https://github.com/Mitchel2004/Slagschip/wiki/GitHub-Desktop#pushen) je de nieuwe merge als er geen [merge conflicten](https://github.com/Mitchel2004/Slagschip/wiki/GitHub-Desktop#merge-conflicten) zijn.

![afbeelding](https://github.com/user-attachments/assets/5fd80b46-2a31-4c25-a044-35d0988472f0)

### Merge Conflicts

Als er een merge conflict is geeft GitHub deze melding.

![image](https://github.com/user-attachments/assets/9182994e-51bb-4bfe-ad1d-e3f8af1829ac)

Je kan een merge conflict oplossen door te kiezen of je het `modified` bestand van de lokale branch of de remote branch wilt gebruiken.

![image](https://github.com/user-attachments/assets/6fce4826-d306-4d70-ba01-32fac8faa240)

**Let op:** Je moet waarschijnlijk een paar dingen opnieuw aanpassen in de bestanden die merge conflicten hadden.

## Pull Requests

Als je klaar bent met de user story moet je een `pull request` aanmaken door `preview pull request` in te drukken.

![image](https://github.com/user-attachments/assets/a85abd12-b1dc-4509-90c5-31027aaec5b1)

Het zal een scherm als dit openen:

![image](https://github.com/user-attachments/assets/ab54f08a-8d3c-4ab5-9607-7459b1a89cdd)

Kies de branch waar je jouw branch in wilt mergen (waarschijnlijk `develop`) en druk `create pull request`, Als het goed is word je naar de GitHub website gestuurd, hier volg je de [pull request conventies](https://github.com/Mitchel2004/Slagschip/wiki/Versiebeheer-Conventies#pull-requests).

![image](https://github.com/user-attachments/assets/b256f381-103c-4002-8a75-41683fef3649)


