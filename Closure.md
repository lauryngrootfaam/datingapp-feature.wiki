# Closure
_Een closure is een feature in JavaScript waarbij een inner function toegang heeft tot de variabelen van de outer(omsluitende) functie._

## Deskresearch
Een closure is dus een een feature JavaScript waarbij een functie toegang heeft tot de variabelen van een functie die omsluitend is aan die functie. Closure heeft 3 scopes chains (Ram, 2019):

1. It has access to its own scope — variables defined between its curly brackets
2. It has access to the outer function’s variables
3. It has access to the global variables


**Voorbeeld code van**
```
function buildName(name) { 
    var greeting = "Hello, " + name + "!"; 
    var sayName = function() {
        var welcome = greeting + " Welcome!";
        console.log(greeting); 
    };
    return sayName; 
}

var sayMyName = buildName("John");
sayMyName();  // Hello, John. Welcome!
sayMyName();  // Hello, John. Welcome!
sayMyName();  // Hello, John. Welcome!

```
Je ziet dat de functie sayName wordt aangeroepen in de functie buildName en dat de variabele welkom buiten de functie sayName wordt gebruikt.

## Bronnen
* Chowdhury, T. A. (2019, 5 april). JavaScript Closure Quickly Explained - Frontend Weekly. Geraadpleegd op 19 juni 2020, van https://medium.com/front-end-weekly/javascript-closure-quickly-explained-345db340243c
* Closures in Javascript for beginners. (z.d.). Geraadpleegd op 19 juni 2020, van https://www.codingame.com/playgrounds/6516/closures-in-javascript-for-beginners
* Ram, P. (2019, 29 augustus). A simple guide to help you understand closures in JavaScript. Geraadpleegd op 19 juni 2020, van https://medium.com/@prashantramnyc/javascript-closures-simplified-d0d23fa06ba4#:%7E:text=What%20is%20a%20closure%3F,function’s%20variables%20%E2%80%94%20a%20scope%20chain.&text=it%20has%20access%20to%20its,access%20to%20the%20global%20variables
