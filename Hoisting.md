# Hoisting
_Basically, when JavaScript compiles all of your code, all variable declarations using var are lifted to the top of their functional/local scope (if declared inside a function) or to the top of their global scope (if declared outside of a function) regardless of where the actual declaration has been made. This is what we mean by “hoisting”_

## Desk Research
Hoisting in mijn eigen woorden is dus het figuurlijk omgaan van variabele en functie declaraties in JavaScript code. Het ligt eraan of een variabele local of global gedeclareerd is. Als een variabele local gedeclareerd is zal het bovenaan de desbetreeffende functie komen te staan waar de variabele in zit. Bij een globale variabele wordt (figuurlijk) de variabele helemaal boven ann de code gezet. Functions declaraties worden boven de variabele gehoist en komen (figuurlijk) dus helemaal boven aan te staan. 

**Mijn eigen gemaakte voorbeeldcode - lokale hoisting**
```

function printMyName (){
console.log('helloworld')  
var myName;
}

```
Wat er (figuurlijk) gebeurt met de variabele `myName` is dat hij naar boven gehoist wordt binnen de functie (hier onder staat een voorbeeld)

```
//dit gebeurd er in JavaScript (figuurlijk)
function printMyName (){
var myName;
console.log('helloworld')  
}

```

### Hoisting variabelen met values
Variabelen worden dus naar boven "gehoist". Waar je alleen wel voor moet uitkijken is dat de waarde niet mee "gehoist" wordt. 

**Mijn eigen gemaakte voorbeeldcode - Hoisting variabele met values**

```
//global scope
console.log(myName) //geeft undefined terug.
var myName = "Lauryn" //alleen var myName wordt gaat naar boven

```

Dit is wat er gebeurd waardoor het undefined teruggeeft:

```

//global scope 
//wat er gebeurd
var myName;
console.log(myName)
myName = "lauryn"

```
Je ziet dus dat hij de variabele `myName` naar boven hoist, maar de value `'Lauryn'` alsnog pas later wordt assignd.


##Bronnenhet 
* Sandhu, S. (2020, 5 juni). What is Hoisting in JavaScript? - JavaScript In Plain English. Geraadpleegd van https://medium.com/javascript-in-plain-english/https-medium-com-javascript-in-plain-english-what-is-hoisting-in-javascript-a63c1b2267a1