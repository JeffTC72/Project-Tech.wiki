# MongoDB
Ik heb MongoDB Atlas gebruikt om data van de server op te slaan. MongoDB Atlas is een gratis cloud based database service. Om in de app data op te halen en te versturen heb ik Mongoose geinstaleerd, een MongoDB object modeling tool.
## Database verbinden met applicatie
1. Installeer mongoose met `npm install mongoose`. 
2. Installeer dotenv met `npm install dotenv`, maak in je root een .env bestand.
3. Maak een gratis MongoDB Atlas database aan en vraag je connection string op bij Connect your application.
4. Zet die connection string in het .env bestand:

```
CONNECTION_STRING=mongodb+srv://<yourname>:<yourpassword>@<yourdatabase>.efk7l.mongodb.net/<yourdatabase>?retryWrites=true&w=majority
```

5. Maak een bestand aan met het script om verbinding te maken:

```
const mongoose = require('mongoose');

const connectDB = () => {
    try{
        mongoose.connect(process.env.CONNECTION_STRING,{
            useNewUrlParser: true,
            useUnifiedTopology:true
        });
        console.log('DB - connected')
    }catch(err){
        console.log('error', err)
        throw err;
    }
}

module.exports = connectDB;
```

6. Roep de database nu aan in index.js:

```
const db = require('./config/db');
db();
```

7. Nu kan je models maken voor de data die je wil opslaan:

```
const mongoose = require('mongoose');
const Schema = mongoose.Schema;

const gameSchema = new Schema({
    name: String,
});

const Game = mongoose.model('Game', gameSchema, 'games');

module.exports = Game;
```