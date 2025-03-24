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

When you start working on a new userstory you have to create a new branch. All new branches should start from `develop` so be sure you are on this branch when creating a new one.
<br>

To create a new branch press `new branch` in the branches dropdown.

![image](https://github.com/user-attachments/assets/972c38db-8d14-4b10-ad54-8382e1249a2f)

Make sure you have selected `develop` not `main` (`develop` should be blue), and make sure the branch follows the [naming convention](https://github.com/Mitchel2004/ProefProeve/wiki/Version-Control-Conventions#folders).

![image](https://github.com/user-attachments/assets/a71c0fa2-84f4-4074-8f35-9ab84de4bf36)

## Pulling

If there is an update on the branch you are working on you should pull the new changes to your local branch from the remote branch. This is done by just pressing pull. **Note:** Always pull before commiting if it says so after fetching.

![image](https://github.com/user-attachments/assets/b68aafae-5294-41d1-bc20-593d32471af0)

## Stashing

When you switch branches but you have changes on the branch you swicth from you can either stash these changes or move them to the branch you are switching to. 

![image](https://github.com/user-attachments/assets/f6dc38d6-e158-4d86-807e-e66877151e19)

Stashing means that the changes will be kept on the original branch but not locally or remotely, but in the `stash`. If you want see what's in the stash you have to press `view stash`.

![image](https://github.com/user-attachments/assets/925153f6-0cf8-4524-870c-f0309bc49a6a)

It should look something like this:

![image](https://github.com/user-attachments/assets/db454b75-c2f4-4a64-9534-8b81a9c930e3)

Here you can either `restore` or `discard`. By restoring you get everything from the stash back on your local branch. By discarding everything in the stash will be reverted back to the latest remote commit.

## Commiting

When you are done with a task or it is the end of the day, you should commit all your changes. By commiting you make the changes you made ready to be updated on the remote branch. In GitHub pages you can write a required summary and a discription, we only write a summary following the [commit conventions](https://github.com/Mitchel2004/ProefProeve/wiki/Version-Control-Conventions#commit-messages). Then press commit to `branch name`.

![image](https://github.com/user-attachments/assets/c263a301-201d-4174-9ca2-03ac2cdafd32)

## Pushing

When you have commited your changes, at the top of the screen the `fetch` button will become a `push` button. By clicking `push` all changes are pushed to the remote branch.

![afbeelding](https://github.com/user-attachments/assets/57c53f04-4aac-4bc4-8ae5-d7fb29713d34)

## Merging

At the bottom of the branch list press the button `choose a branch to merge into BRANCH NAME`. 

![afbeelding](https://github.com/user-attachments/assets/2e9e3dbc-8691-41c5-be5d-f97314db8de7)

Choose the branch you want to merge into your local branch (most likely `develop`). 

![afbeelding](https://github.com/user-attachments/assets/eec331e6-c4bd-4753-9c98-98c6020d647c)

Then push the new merge if there aren't any [merge conflicts](https://github.com/Mitchel2004/ProefProeve/wiki/GitHub-Desktop#merge-conflicts).

![afbeelding](https://github.com/user-attachments/assets/5fd80b46-2a31-4c25-a044-35d0988472f0)

### Merge Conflicts

If there is a merge conflict It will give this message. 

![image](https://github.com/user-attachments/assets/9182994e-51bb-4bfe-ad1d-e3f8af1829ac)

You can resolve a merge conflict by either choosing the modified file from the local branch or the remote branch you are merging from.

![image](https://github.com/user-attachments/assets/6fce4826-d306-4d70-ba01-32fac8faa240)

**Note: ** You might have to redo some things in the files that had merge conflicts.

## Pull Requests

When you are done with the userstory you can create a pull request by pressing preview pull request.

![image](https://github.com/user-attachments/assets/a85abd12-b1dc-4509-90c5-31027aaec5b1)

It will open a window like this.

![image](https://github.com/user-attachments/assets/ab54f08a-8d3c-4ab5-9607-7459b1a89cdd)

For the branch to merge into select develop. and press create pull request, you should be send to the GitHub website. Here you follow the [pull request conventions](https://github.com/Mitchel2004/ProefProeve/wiki/Version-Control-Conventions#pull-requests).

![image](https://github.com/user-attachments/assets/b256f381-103c-4002-8a75-41683fef3649)


