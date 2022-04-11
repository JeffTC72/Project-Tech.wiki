# Progressive Enhancement
Progressive Enhancement betekend dat clientside javascript wordt gebruikt om de gebruikers ervaring te verbeteren, dit moet dan wel zo gemaakt zijn dat de app nogsteeds werkt zonder die javascript.

Progressive Enhancement komt in mijn feature voor bij het formulier om games toe te voegen. De gebruiker wordt gevraagd om 3 characters te selecteren voor de game die hij wilt toevoegen. Omdat de app nu 3 games heeft zijn er 70 characters beschikbaar, maar daarvan zijn de meeste niet relevant voor de game die je wil toevoegen. Zodra de gebruiker een game selecteert worden alle characters die niet bij die games passen als optie verwijderd met een `classList.add("hidden")`.

```
const overwatch = document.querySelector("#overwatch");

const overwatchOpt = document.querySelectorAll(".Overwatch");
const valorantOpt = document.querySelectorAll(".Valorant");
const apexOpt = document.querySelectorAll(".Apex");

overwatch.addEventListener('click', () => {
    if (overwatch.checked == true){
        overwatchOpt.forEach(element => {
            element.classList.remove("hidden")
        })
        apexOpt.forEach(element => {
            element.classList.add("hidden")
        })
        valorantOpt.forEach(element => {
            element.classList.add("hidden")
        })
    }
});
```

Wat gebeurt er als je javascript uitzet?

Dan blijven alle characters een optie in het formulier. Zonder javascript kan de "hidden" class niet worden gegeven aan de characters die niet voorkomen in de geselecteerde game.