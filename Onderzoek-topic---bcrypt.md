# Hashing Password
_Hash the passwords you store in the database_

## Wat is password hashing?
Password hashing is het encrypten van een wachtwoord in de database. Encryptie is het versleutelen van in dit geval dus een wachtwoord, met behulp van code. Het hashen van een password doe ik, zodat de admin van de website, niet zomaar de privé gegevens(het wachtwoord) van de gebruikers te zien krijgen in de database. Ook is het zo dat mocht de database gehackt worden, is de gevoelige informatie van de gebruikers veiliger. Wat er letterlijk gebeurd bij het encrypten van een wachtwoord is simpelweg de wachtwoord-string omzetten in een willekeurige string. Dit ziet er ongeveer zo uit:

**Wachtwoord die niet encrypt is**
![exmample encrypt](https://github.com/lauryngrootfaam/datingapp-feature/blob/master/afbeeldingen-project/Schermopname%20(147).png)
![encrypted example](https://github.com/lauryngrootfaam/datingapp-feature/blob/master/afbeeldingen-project/Schermopname%20(146).png)

**Wachtwoord die wel encrypt is**

![exmample encrypt](https://github.com/lauryngrootfaam/datingapp-feature/blob/master/afbeeldingen-project/Schermopname%20(147).png)
## Welke packages zijn er om wachtwoorden te hashen?

## Waarom bcrypt?

## Hoe heb ik het aangepakt?



## Bronnen
* [Video hashing-pwd](Hashing Password Using Bcrypt in NodeJS (part 1) | Bcrypt Password Hashing in NodeJS with MongoDB. (2019, 8 december). [Videobestand]. Geraadpleegd van https://www.youtube.com/watch?v=2G-RxZhOuOg)
* [video hashing pwd](Login system in MongoDB & Password Hashing. (2018, 8 maart). [Videobestand]. Geraadpleegd van https://www.youtube.com/watch?v=w1kcUNKVTCs&t=1481s)
* [npmjs](Npm: bcrypt. (2020, 8 juni). Geraadpleegd van https://www.npmjs.com/package/bcrypt)

