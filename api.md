# API
Een API, of Application Programming Interface, is een constructie die is beschikbaar is om complexe systemen makkelijker te maken. In mijn feature haal ik de informatie van alle game characters uit een API in plaats van een database, het voordeel hier van is dat deze data voor iedereen beschikbaar is en door de eigenaar geupdate kan worden als er een nieuw item in moet. Echter kon ik nergens een API vinden met alle informatie, dus de eigenaar van de data is in dit geval mijzelf. De API is beschikbaar op GitHub via de link `https://jefftc72.github.io/Data/games.json`.

## Data van een API gebruiken
De data van de API moet net als data van een database opgehaald worden zodra er een pagina wordt aangevraagd. De code hiervoor is iets complexer dan wanneer de code uit een database komt. Hiervoor is is de package node-fetch nodig, installeer deze met `npm install node-fetch`.

```
app.get('/page', async(req, res) => {

    const api_url = `https://jefftc72.github.io/Data/games.json`;
    const response = await fetch(api_url);
    const data = await response.json();

    res.status(200).render('add-games', {
        data: data,
    });
});
```

De data uit de API wordt met een fetch opgehaald, vervolgens wordt de string met text omgezet in data waarnaar deze in handlebars kan worden aangeroepen net zoals data uit een database.

## .populate()?
Sinds alle characters uit de API komen en niet uit de database wat het niet meer mogelijk om in het model voor de games om je profiel de character op te slaan met een object id. Dit werd zo opgeslagen omdat op de profile page een afbeelding moet worden geladen. Om dit op te lossen heb ik deze code toegevoegd bij de post requests. Voor elke character naam die wordt door gestuurd wordt de bijbehoorende afbeelding opgevraagd, de afbeelding wordt vervolgens appart opgeslagen.

```
    const input = req.body;
    let char1img;
    let char2img;
    let char3img;

    chars.forEach(element => {
        if(element.character == input.char1){
            char1img = element.img
        }
        if(element.character == input.char2){
            char2img = element.img
        }
        if(element.character == input.char3){
            char3img = element.img
        }
    });
    
    const form = {
        game: input.game,
        character1: input.char1,
        character2: input.char2,
        character3: input.char3,
        character1img: char1img,
        character2img: char2img,
        character3img: char3img,
    };
```