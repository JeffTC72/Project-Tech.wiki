# Coding Standards
Coding standards is een set regels die ik voor mijzelf opstel om er voor te zorgen dat mijn code leesbaar en begrijpbaar is. Dit is handig om aan te houden zodat je later, als je je project weer opent, je code nog snapt.

## Mijn set regels
Hier onder volgen de regels die ik voor mijzelf heb opgezet:

### Variables
* Alle variables worden zo vroeg mogelijk in de code aangemaakt, ze staan altijd boven in de pagina of functie.
* Alle Variables hebben een beschrijvende naam en hebben een vaste layout.
* Variables staan in lowercase; variables die uit meerdere woorden bestaan beginnen die extra woorden met een uppercase.

```
const variable = 1;
const coolVariable = 2;
const veryCoolVariable = 3;
```

### Comments
In mijn index.js laat ik comments achter boven elk stuk code dat bij elkaar hoort.
```
// Homepage //
app.get('/homepage' {
    homepage
})

// Form //
app.get('/form' {
    form
})
app.post('/form' {
    form.save
})
```