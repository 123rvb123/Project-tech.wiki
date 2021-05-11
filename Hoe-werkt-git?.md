### Git
Git is een open-source distributed version control systeem gemaakt om kleine tot erg grote projecten te beheren. 

___

### Git termen
***Namespace***
Is een username of en groepnaam.

> ***Fork***

Wanneer je iemands repository wilt kopiëren, ***fork*** je het project. Met forken maak je een kopie in je eigen ***namespace*** om lees- en schrijfrechten te hebben om de projectbestanden en instellingen te wijzigen.

> ***Downloaden*** vs ***clonen*** 

Met downloaden maak je een kopie van een repository. Clonen is hetzelfde als downloaden, alleen houdt het connectie met git. Hierdoor kan je de bestanden lokaal veranderen en upladen naar github.

> ***pull*** en ***push***

Als je een lokale kopie van een repository hebt, en je hebt veranderingen gemaakt kan je de veranderingen uploaden naar github. Dit heet ook wel ***pushing*** naar github, die doe je met de command `git push`.

Je kan de nieuwe veranderingen doorsturen met `git pull`. (Dit is handig om altijd te doen wanneer je begint met een project, om alle veranderingen te krijgen van gebruikers, sinds de laatste keer dat je gecloned hebt.

___

### Git commands
Een repository clonen kan zo: `git clone https://gitlab.com/gitlab-tests/sample-project.git`

Wanneer je bestanden in een lokale folder hebt, en je naar het een repository wilt veranderen, moet je de folder initializeren door de `git init` command. Dit verteld Git om te beginnen met tracken als repository. Deze command maakt een .git folder in je directory dat git records en configuratie bestanden aanmaakt. 

> git status

Zo kun je kijken of bestanden nog verwerkt moeten worden en de status van de veranderingen.

> git add <file-name OR folder-name>

Alle bestanden naar de staging state omzetten. 

> git commit -m "opmerking waar je uitlegt waar de commit voor is"

De staged file committen naar github.

___

### Remote repositories

> git remote -v

Om lokale repositories te vinden

___

### Branching
Als je code aan een project wilt toevoegen, maar je niet zeker weet of het werkt, is het een goed idee om te 
> branchen

Hiermee maak je een kopie van alle files op het moment dat je branched. Je kan doen met de code wat je wilt in de branch, zonder de main branch aan te passen. Wanneer je klaar bent om de veranderingen door te pushen, kan je je branch samenvoegen met de default branch. (master)

> git checkout master

Zo kun je naar een andere branch gaan, verander "master" met de branch naam waar je naartoe wilt. 

> git diff

Zo kan je de verschillen zien tussen je lokale repository versie en de repository die je gecloned of gepulled hebt.



### Bron
G. (z.d.). Start using git on the command line. Gitlab. Geraadpleegd op 2 mei 2021, van https://docs.gitlab.com/ee/gitlab-basics/start-using-git.html