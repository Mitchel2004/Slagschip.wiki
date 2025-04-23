# Clonen

Om te beginnen met werken aan een GitHub project, moet je het clonen. Ga naar het project op de GitHub website, en vind de groene "Code" knop op de hoofdpagina. Hier kan je de URL van de repository kopiëren.

![Copy](https://github.com/user-attachments/assets/87428400-5bf1-4267-8252-3d6abc1639fa)

Dan kan je Sourcetree openen en ga je naar de "Clone"-pagina.

![Clone](https://github.com/user-attachments/assets/62b444e6-eeb9-471a-9396-7aa9835052f4)

Daar kan je de URL plakken in de eerste tekstinvoer (Source Path) en kies je een locatie in de tweede tekstinvoer (Destination Path). De locatie zou een lege map moeten zijn op jouw apparaat. Daarna kan je op "Clone" drukken.

![Paste](https://github.com/user-attachments/assets/38f9b4df-33d5-43a0-98fa-390a7ebac57b)

# Fetchen

Het eerste wat je moet doen wanneer je iets wilt doen op Sourcetree, is fetchen. Fetchen checkt voor updates van bestanden in Git, zodat je niet per ongeluk iets binnenhaalt wat je niet wilt en het bestaan ervan niet van wist. Doe dit door op "Fetch" te drukken en dan op "OK".

![Fetching](https://github.com/user-attachments/assets/b94e8dac-9af9-4337-91cc-8b0e5c79dd49)

# Branches

Aan de linkerkant kan je alle branches vinden van het project. Onder "Branches" staan al jouw lokale branches (de gene op jouw apparaat). Onder "Remotes" staan alle online branches (de gene op GitHub). Alle remote branches beginnen met `origin/`, maar dat hoef je nooit in te typen.

Om van branch te wisselen, dubbelklik op de branchnaam. Wanneer je dubbelklikt op een remote branch, wordt ie automatisch gekopieerd naar je lokale branches.

![Branches](https://github.com/user-attachments/assets/9ce74ce0-9a84-41aa-a470-158a55e49e5f)

**Wanneer je van branch wisselt, zorg ervoor dat Unity volledig is afgesloten! (Uitgezonderd Unity Hub)**
<br/>
Als je nog niet-gecommitted veranderingen hebt, zal het wisselen falen. In dat geval, als je echt moet wisselen zonder te committen, kan je je veranderingen [Stashen](https://github.com/Mitchel2004/Slagschip/wiki/Sourcetree#stashen).

# Aanmaken

Wanneer je begint met werken aan een nieuwe user story, moet je een nieuwe branch aanmaken. Alle nieuwe branches moeten afstammen van de `develop` branch. Dus let goed op dat je op deze branch zit wanneer je een nieuwe branch aanmaakt.

Dus wanneer je op `develop` zit, druk op "Branch" in het menu.

![Branch](https://github.com/user-attachments/assets/27f2926f-f331-4f92-995b-f62294cfeb69)

Daarna kan je een naam geven voor de branch. Zorg ervoor dat het aan de [naamgeving](https://github.com/Mitchel2004/Slagschip/wiki/Versiebeheer-Conventies#branches) voldoet.

![Create](https://github.com/user-attachments/assets/85ff27f6-9ce1-46b5-8e90-912463817435)

# Pullen

Wanneer er een nieuwe versie van jouw branch beschikbaar is, wat betekent dat er nieuwe/veranderde bestanden staan op GitHub, dan kan je die veranderingen binnenhalen naar je lokale branch. Nadat je gefetched hebt, kan je zien of er iets te pullen is door te kijken of er een nummer staat op de "Pull" knop. Druk op "Pull" en dan "OK" om de veranderingen binnen te halen.

![Pull](https://github.com/user-attachments/assets/7b2ed3df-a6c0-4cf5-9acd-8254558d1e18)

# Stashen

Stashen is niet aangeraden, maar kan nuttig zijn wanneer het echt nodig is. Stashen is wanneer je je bestanden waar je aan werkt aan de kant zet en bewaard voor later, in plaats van ze te committen.

Wanneer je "Stash" indrukt kan je een naam voor je stash geven. Dit kan een korte naam zijn over waar je mee bezig was.

![Stash](https://github.com/user-attachments/assets/ef99bac2-9d56-4c68-afa5-52a6a905cf99)

![Stash Name](https://github.com/user-attachments/assets/53e8c71f-557b-402b-b705-5b75fc94cb8c)

Je opgeslagen stashes komen onder "Stashes" te staan aan de linkerkant. Druk op rechtermuisknop op de stashnaam om de bestanden toe te voegen aan je huidige branch of verwijder de stash en alle veranderingen die erin staan.

![Stash Example](https://github.com/user-attachments/assets/467c2e1e-8e77-412c-9df9-483c85fda2d6)

![Apply Stash](https://github.com/user-attachments/assets/bc356831-aa88-4f25-8bf6-6e251222d0c5)

# Committen

Wanneer je klaar bent met iets of je wilt je huidige werk op de remote branch zetten, dan moet je je werk committen. Aan de linkerkant onder "Workspace" kan je naar "File Status" gaan. Daar kan je je veranderde bestanden zien en ze stagen/committen.

![Workspace](https://github.com/user-attachments/assets/2c136662-a325-4b46-b6ce-8d2cc9a42731)

Stagen betekent het selecteren van bestanden die je wilt committen en pushen. Meestal wil je dat voor alle bestanden, en dan kan je op "Stage All" drukken. Je kan ook bestanden in het onderste vlak selecteren en op "Stage Selected" drukken om alleen die bestanden te stagen. De bestanden die zijn gestaged (dus die je gaat committen) komen in het bovenste vlak te staan.

![Stage](https://github.com/user-attachments/assets/ae5897a3-32ed-4cf5-a480-a2b9d764d951)

Daarna kan je een commit bericht volgens de [commit conventies](https://github.com/Mitchel2004/Slagschip/wiki/Versiebeheer-Conventies#commit-berichten) in de tekstinvoer onderaan invoeren. Je kan ook de checkbox aanvinken om automatisch te pushen.

![Commit Message](https://github.com/user-attachments/assets/a8c578b2-fc15-47c4-874e-b0db994add01)

# Pushen

Nadat je je bestanden hebt gecommitted, kan je ze pushen naar de remote branch. Dit zal de bestanden online op GitHub veranderen naar die van jou.

![Push](https://github.com/user-attachments/assets/2955b612-e752-4055-a24d-e0121d5e7320)

# Mergen

Wanneer je bestanden van een andere branch nodig hebt of je moet de laatste versie van `develop` pullen naar jouw huidige branch, dan kan je branches mergen. Om een branch naar jouw huidige branch te mergen, druk op "Merge" in het menu.

![Merge](https://github.com/user-attachments/assets/43dbd73a-974e-48e4-81f6-744a46d3e8f5)

Daarna krijg je een scherm waar je de branch/commit kan selecteren die je wilt mergen naar jouw branch. De nieuwste versie van `develop` is altijd `origin/develop`. Als je een branch hebt geselecteerd, druk dan op "OK".

![Merge Branch](https://github.com/user-attachments/assets/f75839ea-6075-4b34-9bd5-829020f8d06d)

## Merge Conflicts

Bij een merge conflict zijn er problemen met het samenvoegen van twee verschillende versies van hetzelfde bestand. Dit kan gebeuren en is niet erg. Nadat je geprobeerd hebt om iets te mergen, krijg je dan deze error in beeld.

![Merge Error](https://github.com/user-attachments/assets/b9ef05ec-23ff-482b-a170-886ed17126d8)

Druk op "Sluiten" en ga weer naar "File Status". Daar in het onderste vlak staan nu de bestanden die een conflict hebben.

![Conflicted Files](https://github.com/user-attachments/assets/1eb53b1f-7066-496b-ab86-11837a164c75)

Om een conflict op te lossen, druk met de rechtermuisknop op een bestand en ga naar "Resolve Conflicts". Daar kan je kiezen tussen "Resolve Using 'Mine'" en "Resolve Using 'Theirs'". Dat betekent dat je het bestand kan overschrijven met jouw versie (Mine) of die van de branch die je aan het mergen bent (Theirs).

![Resolve Conflicts](https://github.com/user-attachments/assets/34a4dc9a-c943-4865-be46-f2b8a573f816)

Wanneer alles is opgelost kan je het meteen committen, het standaard commit bericht kan je zo laten staan.