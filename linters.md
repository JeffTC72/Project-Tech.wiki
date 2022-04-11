# Linters
Een linter is een tool die code annalyseert en zoekt voor bugs en style errors. De tool help met het schrijven van consistente code en is dus erg handig bij het maken van een open source project.

De linter die ik gebruik is eslint; deze linter wordt het meeste aangeraden.

Om eslint te installeren gebruik je `npm installl eslint --save-dev`, eslint is een dev dependency en is niet nodig het runnen van de app. Daarna maak je een configuratie bestand, deze kan je zelf maken, maar ook laten maken met `npm init @eslint/config`. Om eslint te runnen gebruik je `.node_modules/.bin/eslint <bestand naam>`.

# Formatter
Een formatter is een tool die help met het aanhouden van een format in je code. De formatter maakt de code beter leesbaar voor jou als programmeur. De formatter die ik heb gebruikt is prettier; een van de bekendere formatters. Ik heb voor deze gekozen omdat ik het al eerder heb gebruikt.

Om prettier te installeren download je de Prettier extensie uit de VSCode marketplace.