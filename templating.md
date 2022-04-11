# Templating
De templating engine die ik heb gebruikt is Handlebars. Dat betekend dat ik niet heb gekozen voor andere opties zoals EJS en PUG. De syntax van pug vind ik erg verwarrend omdat het niet meer op HTML lijkt, het gebruikt geen `< tag >` meer maar kijkt naar de spaties en tabs om te bepalen wat waar in hoort. EJS lijkt net als handlebars wel veel op HTML, het veschil tussen ejs en handlebars zit in manier hoe je dynamisch data neerzet. Voor het maken van een forEach loop gebruik je in EJS `<% group.forEach(function(group) { %> items <% }); %>`, en in handlebars: `{{#each group}} {{this.item}} {{/each}}`. Daarom heb ik voor handlebars gekozen.

## Handlebars
1. Installeer handlebars met `npm install handlebars`; gebruikt `npm install express-handlebars` als je werkt met express.
2. Stel handlebars in als view engine.

```
app.engine('hbs', engine({
    extname: 'hbs',
    defaultLayout: 'main',
    layoutsDir: `${__dirname}/views/layouts`,
}));
app.set('view engine', 'hbs');
app.set("views", "./views");
```

3. Maak een views folder aan met daarin een .hbs bestand.
4. Maak een route en zet bij res.render de naam van het hbs bestand.

```
app.get('/', (req, res) => {
    res.status(200).render('index');
});
```

5. Je kan nu in het hbs bestand standaard html schrijven en dubbele brackets `{{}}` gebruiken om data in te laden.