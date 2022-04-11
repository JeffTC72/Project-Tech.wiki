# Deployment
Een deployment service kan jouw app online hosten en beschikbaar maken in de cloud. Voorheen om toegang te krijgen to de app moest ik deze lokaal hosten, maar dan kan alleen ik er bij. Deployments services worden op veel verschillende plekken aangeboden, maar de service Heroku bleek voor mij het beste te zijn. Er is heel veel informatie te vinden over Heroku en het wordt ook vaak genoemd in informatie over andere dingen. Andere opties voor deloyment services zijn:

* https://azure.microsoft.com/en-us/
* https://geekflare.com/nodejs-hosting-platform/
* https://vercel.com/dashboard

Werken met heroku is vrij simpel en het bied een uitgebreid dashboard die makkelijk is om te begrijpen. Je kan direct je GitHub repository aan heroku verbinden. Heroku kan ook automatisch nieuwe versies van de app uit de GitHub repo halen en deze meteen deployen.

Mijn app is beschikbaar met: https://project-tech-jesseh.herokuapp.com/. De app is gemaakt voor een mobile device, om de app correct te bekijken gebruikt rechter muis knop, dan inspecteren en zet dan de viewport op iPhone12 Pro.

## De app deployen
* Log in of maak een nieuw account op Heroku.
* Maak een nieuwe app aan zet de language op node.js.
* Verbind de GitHub repository aan de Heroku app via het dashboard of Heroku's cli.
* Maak een Procfile bestand met daarin de run command.
* Verbind de database met de connection string en geef Heroku toegang.
* Klik `Deploy branch`.