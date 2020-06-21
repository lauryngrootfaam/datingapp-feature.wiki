# Context
_Context is altijd de waarde van het sleutelwoord_ `this` _, wat verwijst naar het object dat de "eigenaar" is van de momenteel uitgevoerde code of de functie waarnaar wordt gekeken. (Gupta, 2019)_

## Desk Research
### Globale space
Als je het sleutelwoord `this` aanroept in een globale situatie zou je het gehele window object terug krijgen. 

![context](https://github.com/lauryngrootfaam/datingapp-feature/blob/master/afbeeldingen-project/context1.png)
_vbcode_

### Context in new object
Als `this` in de context van een nieuw object wordt aangeroepen, dan gaat het over dat betreffende object en wordt dit dus ook gereturned. 


![context (THIS)](https://github.com/lauryngrootfaam/datingapp-feature/blob/master/afbeeldingen-project/context2.png)

In het voorbeeld hierboven zie je dat er een object is aangemaakt met de naam `newContextObj`. Wanneer de methode `invokeThisInNewContext()` wordt aangeroepen returned hij het **hele** object `newContextObj`.

_vbcode_

### Classes
In JavaScript wordt er gebruik gemaakt van classes om meerdere exemplaren van objecten te maken die eigenschappen delen, ook al kunnen deze eigenschappen in waarde verschillen. (Engel, 2019)

![vb code](https://github.com/lauryngrootfaam/datingapp-feature/blob/master/afbeeldingen-project/context3.png)

Op bovenstaand voorbeeld zie je dat de methode `whereIsThis()` aangeroepen wordt, bij de variabele `ContextObj`. Het sleutelwoord `this` wordt verwijst in dit voorbeeld specifiek naar `ContextObj`.

## Bronnen
* Gupta, D. (2019, 6 januari). Understanding Javascript ‘this’ keyword (Context). Geraadpleegd op 18 juni 2020, van https://towardsdatascience.com/javascript-context-this-keyword-9a78a19d5786
* Engel, D. (2019, 11 juni). Scope vs. Context in JavaScript - Better Programming. Geraadpleegd op 19 juni 2020, van https://medium.com/better-programming/scope-vs-context-in-javascript-b31818f58558
