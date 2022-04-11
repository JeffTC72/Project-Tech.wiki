# Version Control en Git
## Version control
Ik schrijf bij elke commit een korte beschrijving kan wat het is. Soms is dat iets groots zoals 'add styling' maar soms ook iets heel kleins zoals 'hotfix' waar ik 3 seconde na dat ik gecommit heb mij herinner dat er nog een goot stuk code in een comment staat.

## .gitignore
In de .gitignore zet je bestanden waarvan je niet wilt dat deze op github komen. Als je bestanden toevoegt om naar GitHub te pushen wordt het .gitignore bestand gelezen en worden alles bestanden en mappen die er in genoemd worden. Bestanden die je in .gitignore zet zijn:
* .env, met alles persoonlijke gegevens zoals databse watchwoorden
* node_modules, want deze nemen veel opslag in kan de gebruiker makkelijk zelf installeren

Mijn .gitignore:
```
.env
node_modules
Project-Tech.wiki
```