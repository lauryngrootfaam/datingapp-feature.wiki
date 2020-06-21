# Scope
![tabel](https://github.com/lauryngrootfaam/datingapp-feature/blob/master/afbeeldingen-project/tabel.png)
_Scope is een belangrijk concept dat de toegankelijkheid van variabelen, functies en objecten bepaalt. (Senaratne, 2020)_
##  Desk research
Er zijn twee verschillende soorten scopes, namelijk de **local scope** en de **global scope**.

### Local scope
Variabelen die alleen op een specifieke plek gebruikt kunnen worden in de code behoren bij de local scope. Deze variabelen worden lokale variabelen genoemd. In JavaScript zijn er twee verschillende local scopes, namelijk de **block** scope en de **function** scope

#### Block Scope
Block scopes zijn (dus locale scopes) code blokken met conditions, loops of code blokken waar je curly barckets ziet {}. In block scopes kan je `let` en `const` gebruiken.

**voorbeeld block scope**

`
if (eenConditie) { 
   const bericht= 'Hallo Lauryn'; 
   console.log (bericht); // 'Hallo Lauryn' 
} 
console.log (bericht); // ReferenceError
`

Bij de eerste console.log wordt het bericht "Hallo Lauryn" wel geprint, omdat het local staat (binnen de functie)
De tweede console.log wordt niet geprint, omdat de console.log buiten de if-statement staat en dus niet meer local gedefinieerd staat.

#### Function Scope
Bij functies scopes gaat het om variabelen die gedeclareerd worden. 
`
function call() {
   var bericht= 'Make a call';
   console.log(bericht);
}
call(); // 'Make a call'
console.log(bericht); // Error: bericht is not defined

`
Als je de functie call() aanroept krijg je de console.log(bericht) terug met value "Make a call". Bij de tweede console.log(bericht) krijgen we geen value terug. Dit komt door dat de variabele _bericht_ die hij probeert op te halen niet bestaat buiten de functie call. De variabele bericht bestaat niet buiten de functie, omdat de variabele binnen de functie (lokaal) wordt gedeclareerd.


### Global scope

## Bronnen
* Senaratne, R. (2020, 18 mei). Everything You Need to Know About JavaScript Scope - Frontend Weekly. Geraadpleegd van https://medium.com/front-end-weekly/get-familiar-with-javascript-scope-c62f76348b82
* [tabel](Tabel-scopes. (z.d.). [tabel]. Geraadpleegd van https://www.reddit.com/r/learnjavascript/comments/gd8x2z/var_vs_let_vs_const/)
