_Hier komt al mijn onderzoek binnen project Tech en mijn onderbouwde keuzes._
# Inhoud
1. Text Editors
2. VS Code Extensies
3. Template Engines
4. Packages


# Text Editors
Een text editor is een computerprogramma die tekst bewerkt. Ik gebruik het voor HTML, CSS en JavaScript.

### Brackets
Ik gebruikte voorheen altijd Brackets, omdat dit een simpele interface had en heel gebruikers vriendelijk was. Ik kon hier altijd prima meewerken, maar voor dit project ben ik toch overgestapt naar Visual Studio Code. 

**Voordelen**
* Het is gratis
* Je kan gebruikmaken van handige extentions zoals Beautify
* Live preview
* Het is een “licht” programma, dus het neemt niet veel van je werkgeheugen in beslag

**Nadelen**
* Het is nog best wel beperkt op een aantal vlakken (plug-ins)

### Atom
Atom is een text editor waar ik veel over gehoord heb, omdat veel bedrijven met deze text editor werken. Het is een open source text editor die gebruikt kan worden op Mac, Windows en Linux. Het is een text editor die je helemaal kan customizen naar eigen smaak. Er zijn veel thema’s en plug-ins beschikbaar en je kunt zelfs je eigen plug-ins installeren.

**Voordelen**
* Git integration
* Plugin ecosystem

**Nadelen**
* Veel plugins hadden standaard geïmplementeerd kunnen worden in Atom
* Veel plugindevelopers hebben hun plugins naar VSCode verplaatst en hebben geen updates geleverd meer bij Atom. 

### Sublime
Sublime is een tekst editor die je gratis kan downloaden, maar niet gratis is als je het langer wilt gebruiken. Het is wel een “lichte” texteditor, net als Brackets, waardoor het snel werkt en minder werkgeheugen in beslag neemt.

**Voordelen**
* Het is een “licht” programma, dus het neemt niet veel van je werkgeheugen in beslag
* Kan gemakkelijk met meerdere projecten werken zonder verwarring.
* Betere zoek-vervang functie dan andere text editors

**Nadelen**
* Kost geld
* Minder en ingewikkelde plug-ins.
* Kan een bepaald deel van de tekst niet markeren.

### VSCode
Ik heb er uiteindelijk voor gekozen om met Visual Studio Code aan de slag te gaan, omdat dit voor mij idee de compleetste tekst editor is. VScode heeft veel weg van Atom, maar is sneller en heeft betere plugins en is uitgebreider. VS code heeft ook meer thema's. Daarnaast werken ook veel van mijn vrienden uit de klas met VScode, waardoor het voor mij een prettig idee is om hiermee te gaan werken.

**Voordelen**
* Ingebouwde Git-opdrachten
* Gratis
* Direct debuggen vanuit de editor
* Zen-modus
* Snel

**Nadelen**
* De autocomplete en code check is niet zo krachtig
* Langzame opstarttijd

# VS Code Extensies

### 1. GitLens

GitLens is een extensie die je veranderingen in je document laat zien. Zo kan je zien wat er veranderd is en door wie iets veranderd. Je kan dus bij elke line aan code de metadata zien en welke verschillende commits er gemaakt zijn. Daarnaast zie je een overzicht van iedereen die aan dit project mee werkt en wanneer hij voor het laatst is geüpdatet. Dit kan super handig zijn voor als je in een team aan één project werkt. Dit is dan ook de reden dat ik deze extensie zeker geïnstalleerd heb in mijn project.

### 2. Visual Studio Intellisense
Visual Studion Intellisense is een extencie die met behulp van AI (Artificial Intelligence) je helpt bij het schrijven van JavaScript (en Python, TypeScript en Java). Bij AI denkt de computer zelf na over wat voor code mogelijk zou kunnen zijn, zo wordt je geholpen bij het coderen. Ik vind het fijn om aan te hebben staan, om soms andere alternatieven te zien van hoe code geschreven kan worden.

### 3. Rainbow Brackets
De extencie Rainbow Brackets geeft de brackets allemaal verschillende kleuren. Dit zorgt er voor dat de code overzichtelijker wordt en minder foutgevoelig. Je vind zo sneller bijvoorbeeld als je ergens een bracket te veel hebt. 


# Linter
_Linter is a tool that analyzes source code to flag programming errors, bugs, stylistic errors, and suspicious constructs (Stephen C. Johnson in 1978)_.

### ESLint

ESlint zorgt er voor dat bepaalde regels worden gehanteerd, waardoor de kwaliteit van je JavaScript code verbeterd wordt (doordat je consistent omgaat met je code). Ik heb ESLint zo ingesteld dat het ook mijn bugs en errors verbeterd. Ik weet dat ik hiermee moet uitkijken, maar ik vind het gewoon fijn werken. Ik heb ervoor gekozen om een populaire style guide aan te houden, namelijk de "standard style guide" (Standard: https://github.com/standard/standard), omdat ik er nog niet mee gewerkt heb leek dit mij het beste.

ESlint is in teamverband erg handig, omdat je dan allemaal aan dezelfde regels kan houden. Echter werkt het ook alleen ook goed.


# Template engines
Om dynamische stukjes code in je statische websites te gebruiken, kan je gebruik maken van template engines met express. Je kan zo JavaScript code gebruiken in je HTML files.

### Handlebars
![logo handlebars](https://www.logolynx.com/images/logolynx/0b/0b30a079b5175873a7af113e4e1573d4.jpeg)

**Voordelen**
- Je kan met partials werken
- Kan zelfs samenwerken met Mustache templates
- Goede PATH- support

**Nadelen**
- Ik vind de implementatie niet zo prettig lezen, wordt onoverzichtelijk
- Ik vind de manier van partials bij Handlebarsjs nogal onduidelijk.

Voorbeeld van hoe Handlebars code eruit zou gaan zien:
`<p>{{username}} {{firstname}}</p>
`

### EJS
![](https://www.oscarlijo.com/blog/wp-content/uploads/2017/10/ejs.png)
**Voordelen**
- Makkelijk gebruik maken van partials
- Alleen JavaScript
- Makkelijk te debuggen
- Clean Syntax (ik vind het prettig lezen)
- Partials lijken makkelijk te includen in pagina's

**Nadelen**
- Ik heb niet echt nadelen kunnen vinden.

Dit is een voorbeeld van hoe ejs gebruikt wordt:
`<h1>Welkom, <%= data[0].firstname %> !</h1>`

Ik heb uiteindelijk gekozen om met EJS te werken, omdat deze template engine specifiek gericht is op JavaScript. Daarnaast werd EJS als voorbeeld gegeven in de backend les. En vind ik de manier van JavaScript code implementeren fijner lezen dan de andere twee template engines.

# De gebruikte (NPM) Packages
Ik heb de volgende packages gebruikt die je nodig zult hebben als je mijn project locally goed wilt kunnen draaien (**dependencies**):

- body-parser : extract the entire body portion of an incoming request stream and exposes it on req.body
- ejs: Ultimately, EJS is a tool to generate HTML markup with plain Javascript.
- express: Express.js, or simply Express, is a web application framework for Node.js. It o.a. has helped me to setup a simple server.
- mongodb: database connection


De volgende packages zullen gebruik makelijker/beter maken, maar zijn niet per se nodig (**dev. dependencies**)

- nodemon : Nodemon is a utility that will monitor for any changes in your source and automatically restart your server.
- ESlint : ESLint is an open source JavaScript linting utility originally created by Nicholas C. Zakas in June 2013. Code linting is a type of static analysis that is frequently used to find problematic patterns or code that doesn't adhere to certain style guidelines.


# Bronnen
* Wikipedia contributors. (2020, 15 mei). Text editor - Wikipedia. Geraadpleegd op 20 mei 2020, van https://en.wikipedia.org/wiki/Text_editor
* A Collection of the Best Text Editors in 2018. (z.d.). Geraadpleegd op 15 mei 2020, van https://www.keycdn.com/blog/best-text-editors
* Brackets Review. (z.d.). Geraadpleegd op 15 mei 2020, van https://www.slant.co/options/52/~brackets-review
* Sublime Text Reviews & Ratings 2020. (z.d.). Geraadpleegd op 23 juni 2020, van https://www.trustradius.com/products/sublime-text/reviews
* Visual Studio Code Review. (z.d.). Geraadpleegd op 4 mei 2020, van https://www.slant.co/options/5982/~visual-studio-code-review
* Biswas, S. (2019, 23 oktober). Top 10 VS Code Extensions for Software Developers. Geraadpleegd op 2 mei 2020, van https://levelup.gitconnected.com/top-10-vs-code-extensions-for-software-developers-9c3a807c6656
* Manorisms. (2018). VSCode Extensions - Git Lens [Videobestand]. YouTube. Geraadpleegd van https://www.youtube.com/watch?v=RU-_0cgyGyI
* What is a linter and why your team should use it? (2020, 6 april). Geraadpleegd op 22 mei 2020, van https://sourcelevel.io/blog/what-is-a-linter-and-why-your-team-should-use-it
* Staff, C. B. (2013, 12 september). The top 5 JavaScript templating engines. Geraadpleegd van https://www.creativebloq.com/web-design/templating-engines-9134396
* Using template engines with Express. (z.d.). Geraadpleegd op 1 juni 2020, van https://expressjs.com/en/guide/using-template-engines.html
* Handlebars Review. (z.d.). Geraadpleegd op 1 mei 2020, van https://www.slant.co/options/181/~handlebars-js-review
* Handlebars logo. (z.d.). [Logo]. Geraadpleegd van https://www.logolynx.com/images/logolynx/0b/0b30a079b5175873a7af113e4e1573d4.jpeg
* handlebars. (z.d.). Handlebars. Geraadpleegd op 4 juni 2020, van https://handlebarsjs.com/
* (Z.d.). [EJS logo]. Geraadpleegd van https://www.oscarlijo.com/blog/wp-content/uploads/2017/10/ejs.png
* EJS Review. (z.d.). Geraadpleegd op 17 mei 2020, van https://www.slant.co/options/184/~ejs-review\EJS website. (z.d.). 
* Geraadpleegd van https://ejs.co
* What does body-parser do with express? (2016, 11 juli). Geraadpleegd van https://stackoverflow.com/questions/38306569/what-does-body-parser-do-with-express#:%7E:text=body%2Dparser%20extract%20the%20entire,submitted%20using%20HTTP%20POST%20request.
* What is EJS and why do I need it? (2017, 12 oktober). Geraadpleegd van https://blog.karmacomputing.co.uk/what-is-ejs-and-why-do-i-need-it/
* Wikipedia contributors. (2020b, 23 mei). Express.js - Wikipedia. Geraadpleegd van https://en.wikipedia.org/wiki/Express.js#:%7E:text=Express.,standard%20server%20framework%20for%20Node.
* Nodemon. (z.d.). Geraadpleegd van https://nodemon.io/
* About. (z.d.). Geraadpleegd van https://eslint.org/docs/about/#:%7E:text=ESLint%20is%20an%20open%20source,adhere%20to%20certain%20style%20guidelines.


