# Hashing Password
_Hash the passwords you store in the database_

## Wat is password hashing?

_A hash is just a way to represent any data as a unique string of characters (Becker, 2014)_

In mijn eigen woorden is password hashing het encrypten van een wachtwoord (in de database). Encryptie is het versleutelen van, in dit geval een wachtwoord, met behulp van code. Het hashen van een wachtwoord doe ik zodat de admin van de website, niet zomaar de privé gegevens(het wachtwoord) van de gebruikers te zien krijgt in de database. Ook is het zo dat mocht de database gehackt worden, is de gevoelige informatie van de gebruikers een stuk veiliger. Dit komt omdat je niet gelijk het wachtwoord te zien krijgt. Wat er gebeurd bij het encrypten van een wachtwoord is simpelweg dat het wachtwoord wordt omgezet in een willekeurige string. 

## Welke packages zijn er om wachtwoorden te hashen?
Ik heb de volgende packages bekeken:

* Bcrypt
* password-hash
* mongoose-bcrypt
* happn-password-hash-and-salt
* scrypt
* nodejs-password
(en nog meer)

## Waarom bcrypt?
![bcrypt NPM](https://github.com/lauryngrootfaam/datingapp-feature/blob/master/afbeeldingen-project/Schermopname%20(150).png)
Ik heb er uiteindelijk voor gekozen om bcrypt te gebruiken, omdat bycrypt van de onderzochte packages de meest gebruikte package was. Daarnaast is de kwaliteit van bcrypt ook hoog, volgens de NPM-website. Ook snapte ik de voorbeeld code op de NPM website en heb ik meerdere video's gekekenen waar bcrypt gebruikt is.

**Voordelen**
* Hoge kwaliteit
* Een van de populairste packages
* Goede bronnen
* Goede maintenance

## salt
Voor dat ik bcrypt kon gebruiken moest ik het begrip salt begrijpen. 
_In cryptography, a salt is random data that is used as an additional input to a one-way function that hashes data, a password or passphrase. Salts are used to safeguard passwords in storage. _

In mijn eigen woorden is salt het omzetten van plain text naar een willekeurige key. Voordat een wachtwoord gehasht wordt, wordt het wachtwoord omgezet in een salt value. Ik gebruik zelf in mijn code de variabele `var saltRounds = 10;`. saltRounds staat voor hoeveel werk het kost om een password te hashen. De default waarde is tien. Hoe hoger de value van saltRounds is, hoe langzamer hij het wachtwoord hasht.

## Hoe heb ik het aangepakt?
1. Ik heb eerst heel veel research gedaan (door artikelen en de NPM-website te lezen en video's gekeken)
2. Vervolgens heb ik gekeken naar waar het in de code toegepast zou kunnen worden
3. Toen heb ik naar de NPM instructies gekeken
4. Ik heb toen bcrypt geïnstaleerd met `npm install bcrypt` en in mijn document gerequired
5. De code van NPM herschreven en toegepast op mijn project.

## Eindresultaat
**Wachtwoord dat niet encrypt is**
![not encrypted example](https://github.com/lauryngrootfaam/datingapp-feature/blob/master/afbeeldingen-project/Schermopname%20(148).png)

Je ziet in het bovenstaande voorbeeld dat je het wachtwoord van de gebruiker gewoon kan zien in de database.

**Wachtwoord dat wel encrypt is**
![exmample encrypt](https://github.com/lauryngrootfaam/datingapp-feature/blob/master/afbeeldingen-project/Schermopname%20(147).png)

Nu de code encrypted is zie je een willekeurige string. Dit is dus een stuk veiliger



## Bronnen
* [Video hashing-pwd](Hashing Password Using Bcrypt in NodeJS (part 1) | Bcrypt Password Hashing in NodeJS with MongoDB. (2019, 8 december). [Videobestand]. Geraadpleegd van https://www.youtube.com/watch?v=2G-RxZhOuOg)
* [video hashing pwd](Login system in MongoDB & Password Hashing. (2018, 8 maart). [Videobestand]. Geraadpleegd van https://www.youtube.com/watch?v=w1kcUNKVTCs&t=1481s)
* [npmjs](Npm: bcrypt. (2020, 8 juni). Geraadpleegd van https://www.npmjs.com/package/bcrypt)
* [hash](What is Password Hashing (and How Does It Work)? (z.d.). Geraadpleegd op 23 juni 2020, van https://www.maketecheasier.com/what-is-password-hashing/)

