# NPM Modules
## Wat is een NPM Module?
NPM Modules zijn essentiële JavaScript-ontwikkelingshulpmiddelen die je helpen sneller op de markt te komen en krachtige applicaties te bouwen met behulp van moderne open-source code. NPM wordt gebruik door over 11 miljoen JavaScript developers, overal ter wereld (bron: [npmjs.com](https://www.npmjs.com/)). 

## Installeren en toepassen van een module
Je installeert een module heel simpel door in je terminal `$ npm install [module-naam]` in te voeren (terwijl je in het folder zit waar je het wil hebben). We kunnen modules in 2 groepen categoriseren, __dependencies__ & __devDependencies__. Een module valt vaak onder het categorie dependencie als je applicatie afhankelijk is van de module, dat wil zeggen dat als de module niet geïnstalleerd staat, je applicatie (of een deel ervan) niet zal werken. Een module valt onder devDependencie als je volledige applicatie nog steeds zal werken, al is de module niet geïnstalleerd. Je kunt deze 2 categorie-namen ook wel vergelijken met syntax- en style-error. 

## Mijn NPM Modules 
Zelf heb ik ook een aantal modules geïnstalleerd staan in mijn applicatie. Hier een lijst met de modules die ik tot nu toe heb met daarbij een kleine beschrijving erop. 
 
___Dependencies___
1. __`body-parser`__
extraheert het gehele `body` gedeelte van een inkomende verzoek en stelt deze bloot aan `req.body`.  
2. __`dotenv`__ is een module die omgevingsvariabelen van een `.env` bestand in `process.env` laadt. Deze bestanden wil je meestal niet pushen naar je repository en daarom is het aangeraden om het toe te voegen in je `.gitignore`  
3. __`ejs`__ is een eenvoudige templating taal waarmee je HTML-markeringen kan genereren met plain JavaScript.
4. __`express`__ is een web applicatie framework die helpt met het organiseren van je web applicatie naar een MVC (Model-View-Controller) aan de server kant. Je hebt een variatie van keuzes die je kan gebruiken als je templating taal bij Express (zoals EJS, Jade, PUG, Dust.js, etc.).
5. __`mongodb`__ is een documenten-database die data die je zelf erin wil, voor je opslaat. MongoDB slaat gegevens op in JSON-achtige documenten, wat wil zeggen dat velden kunnen verschillen van document tot document en de datastructuur in de loop van tijd gewijzigd kan worden.
6. __`multer`__ is een node.js middleware voor het verwerken van multipart / form-data, die voornamelijk wordt gebruikt voor het uploaden van bestanden.
7. __`slugify`__ zorgt ervoor dat een string aanvaardbaar is, dat wil zeggen dat er geen speciale tekens in zitten (zoals unicode). Het maakt een string veilig voor de URL. 

___DevDependencies___
1. __`eslint`__ is een hulpmiddel voor het identificeren en rapporteren van patronen in ECMAScript / JavaScript-code. Een volledige beschrijving over ESLint kan je vinden in mijn 📖Wiki, onder [3.3 Linter](https://github.com/cenikk/datingapp/wiki/3.3-Linter).
2. __`nodemon`__ is een hulpprogramma dat helpt bij het ontwikkelen van nodeJS gebaseerde applicaties door de applicatie automatisch opnieuw te starten als een verandering in een bestand is gedetecteerd (en deze is opgeslagen).
