# Scope
_Scope is een belangrijk concept dat de toegankelijkheid van variabelen, functies en objecten bepaalt. (Senaratne, 2020)_
##  Desk research
Er zijn twee verschillende soorten scopes, namelijk de **local scope** en de **global scope**.

### Local scope
Variabelen die alleen op een specifieke plek gebruikt kunnen worden in de code behoren bij de local scope. Deze variabelen worden lokale variabelen genoemd. In JavaScript zijn er twee verschillende local scopes, namelijk de **block** scope en de **function** scope

#### Block Scope
Block scopes zijn (dus locale scopes) code blokken met conditions, loops of eigenlijk alle code blokken waar je curly barckets ziet {}. In block scopes kan je `let` en `const` gebruiken.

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

### Global scope
## Bronnen
* Senaratne, R. (2020, 18 mei). Everything You Need to Know About JavaScript Scope - Frontend Weekly. Geraadpleegd van https://medium.com/front-end-weekly/get-familiar-with-javascript-scope-c62f76348b82
