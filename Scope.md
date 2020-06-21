# Scope
_Scope is een belangrijk concept dat de toegankelijkheid van variabelen, functies en objecten bepaalt. (Senaratne, 2020)_
##  Desk research
Er zijn twee verschillende soorten scopes, namelijk de **local scope** en de **global scope**.

### Local scope
Variabelen die alleen op een specifieke plek gebruikt kunnen worden in de code behoren bij de local scope. Deze variabelen worden lokale variabelen genoemd. In JavaScript zijn er twee verschillende local scopes, namelijk de **block** scope en de **function** scope

#### Block Scope
Block scopes zijn (dus locale scopes) code blokken met conditions, loops of code blokken waar je curly barckets ziet {}. In block scopes kan je `let` en `const` gebruiken.

**voorbeeld block scope**

```
if (eenConditie) { 
   const bericht= 'Hallo Lauryn'; 
   console.log (bericht); // 'Hallo Lauryn' 
} 
console.log (bericht); // ReferenceError
```

**zelf gemaakt voorbeeld block scope**
```
//zelfgemaakte code
if (!req.session || err){
    const myMessage= "hi"
    console.log(myMessage) //deze maggese wordt wel geprint
}
console.log(myMessage) //deze message wordt niet geprint

```

Bij de eerste console.log wordt het bericht "Hallo Lauryn" wel geprint, omdat het local staat (binnen de functie)
De tweede console.log wordt niet geprint, omdat de console.log buiten de if-statement staat en dus niet meer local gedefinieerd staat.

#### Function Scope
Bij functies scopes gaat het om variabelen die gedeclareerd worden.

**voorbeeld function scope** 
```
function call() {
   var bericht= 'Make a call';
   console.log(bericht);
}
call(); // 'Make a call'
console.log(bericht); // Error: bericht is not defined

```

``` 
**eigen gemaakt voorbeeld function scope**
//zelfgemaakte code
function printName (){
    var name = "Lauryn"
    console.log(name)
    }
    printName(); //geeft "Lauryn terug"
    console.log(name) //geeft undefined terug, want de variabele name bestaat niet buiten de functie printName
```

Als je de functie call() aanroept krijg je de console.log(bericht) terug met value "Make a call". Bij de tweede console.log(bericht) krijgen we geen value terug. Dit komt door dat de variabele _bericht_ die hij probeert op te halen niet bestaat buiten de functie call. De variabele bericht bestaat niet buiten de functie, omdat de variabele binnen de functie (lokaal) wordt gedeclareerd.

### Global scope
Bij globale scopes worden variabelen globaal geconstateerd. Door dat ze globaal geconstateerd zijn, zijn ze toegankelijk voor alle lokale scope.

**voorbeeld global scope**
```
var bericht = 'Hello Lauryn';`
`function readBericht() {`
   `console.log(bericht);`
`}`
`readBericht(); // 'Hello Lauryn'

```

**eigen gemaakte voorbeeld global scope**
```
   //eigen gemaakte code
    
    var age = 20;
    var name = 'Lauryn'
    function users {
        console.log("Ik ben" + name + " en ik ben " + age + " jaar oud.")
   }

   users(); //je krijgt de output: Ik ben Lauryn en ik ben 20 jaar oud.

```

Door dat de variabele _bericht_ wordt buiten een functie (en buiten de functie readBericht) gedeclareerd. Daarom kan je deze variabele lokaal in een functie gebruiken. Dit is ook waarom de functie readBericht de value van de variabele bericht terug geeft. Variabelen die binnen het globale scope worden gedeclareerd, worden Global Variables genoemd, deze variabelen zijn toegankelijk vanuit elk bereik.

#### Lexical Scope
Bij een lexical scope gaat het om functie in functies. Bij dit geldt dat als de variabele wordt gedeclareerd in de buitenste functie (globaal), dan mag dezelfde variabele gebruikt worden in de inner functie (de functie binnen de buitenste functie). Andersom kunnen variabelen die gedeclareerd worden in de inner functie niet in de buitenste functie gebruikt aangeroepen worden (lokaal).

**voorbeeld lexical scope**
 ```
function outerFunc() {`
   `var bericht = 'Hello lau';`
   
   `function innerFunc() {`
      `console.log(bericht);`
   `}`
   
   `innerFunc();`
`}`
`outerFunc(); // 'Hello lau'
```
**eigen gemaakte voorbeeld lexical scope**
```
 //eigen gemaakte code
      function buitensteFunctie() {
	  
      var name = "Lauryn"
	  console.log(age) //krijgt undefined bij aan aanroepen functie

	  function innerfunction() {
		var age = 20
        console.log(name) //krijgt output: Lauryn bij aanroepen functie
	}
}  

```

![tabel](https://github.com/lauryngrootfaam/datingapp-feature/blob/master/afbeeldingen-project/tabel.png)

### Uitzonderingen scopes
1. Declareren van variabelen met ' var'binnen een for-loop
2. Function parameters scope
3. Declaring function inside code blocks
4.  Variable scope in a try-catch block

## Bronnen
* Senaratne, R. (2020, 18 mei). Everything You Need to Know About JavaScript Scope - Frontend Weekly. Geraadpleegd van https://medium.com/front-end-weekly/get-familiar-with-javascript-scope-c62f76348b82
* [tabel](Tabel-scopes. (z.d.). [tabel]. Geraadpleegd van https://www.reddit.com/r/learnjavascript/comments/gd8x2z/var_vs_let_vs_const/)


