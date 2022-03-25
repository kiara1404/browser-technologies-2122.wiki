Je moet een website kiezen om te onderzoeken in jouw eigen groepje. De website die wij gekozen hebben is de website van [airbnb](https://www.airbnb.nl/)


## Muis/Trackpad/Touch
#### Navigeer de website met alleen het toetsenbord. 
Hoe navigeer je eigenlijk zonder muis of touch? [WebAIM](https://webaim.org/techniques/keyboard/) heeft een handige tabel onderaan hun website, hieronder een kort overzicht: 

| **Knop**   | **Interactie** | **Notes** |
| ----------- | ----------- | ------------
| `TAB`     | Navigeren door elementen       |Belangrijk hierbij is dat de focus state duidelijk aangegeven wordt |
| `TAB` + `SHIFT`   | Terug navigeren        | |
| `ENTER`/`SPATIE` | Items selecteren of klikken| |
| `ENTER`/ `SPATIE`| Button| |
|`control` + `TAB`|navigeer tussen tabbladen (Mac/Chrome)|
|`fn` + `TAB`|Jump to content|
| `SPATIE`| Checkbox| |
| `↑`/`↓` of  `→`/`←` Om door de verschillende opties te navigeren.| Radiobuttons| |
| `↑`/`↓` om door verschillende items te navigeren. `SPATIE` voor alle opties zichtbaar| Select menu| Je kan ook een letter typen, dan krijg je de items met die letters eerst  |
| `↑`/`↓` of `SPATIE`| Scroll| |
|`ESC` |Sluit venster|

Er zijn ook nog een paar punten waar web developers op moeten letten willen zij dat hun website accessible is;
* Navigatie volgorde.
*  Jump to content.
 Tegenwoordig hebben websites een 'Jump to content' knop wanneer de website genavigeerd wordt met het toetsenbord.
*  Descriptive links. Het is belangrijk voor gebruikers die gebruik maken van screen readers om de knoppen van jouw website een duidelijke benaming te geven zodat zij weten wat er geactiveerd wordt wanneer zij op een knop klikken. `Klik hier` geeft helemaal geen informatie aan de gebruiker. 

### Hoe zit dit bij Airbnb?
Waar moet je op letten als je gaat testen op keyboard accessibility van een website? 
* Kan je door de website navigeren in de juiste volgorde met de `TAB` toets?
* Kan je op een logische wijze terug navigeren met `SHIFT`+`TAB`
* Is er een duidelijke focus state?
* Kan je alle interactie elementen makkelijk bereiken?
* Kan je interactieve elementen gebruiken met `ENTER` of `SPATIE`
* Kan je makkelijk door een formulier navigeren en deze ook versturen?

Het navigeren door de website gaat erg makkelijk met de `TAB` en `SHIFT` + `TAB` toets. Er is zelfs een `Jump to content` knop. De focus state is naar mijn mening niet duidelijk genoeg. Er verschijnt alleen een zwarte border om het element heen. Inloggen en navigeren door filters ging ook erg makkelijk met het toetsenbord.
Overall, de website van Airbnb is goed te navigeren met het toetsenbord.

<img src="https://github.com/kiara1404/browser-technologies-2122/blob/main/wiki%20img/Screenshot%202022-03-24%20at%2011.58.35.png?raw=true" width="800px">
<img src="https://github.com/kiara1404/browser-technologies-2122/blob/main/wiki%20img/Screenshot%202022-03-24%20at%2012.02.32.png?raw=true" width="400px">
<img src="https://github.com/kiara1404/browser-technologies-2122/blob/main/wiki%20img/Screenshot%202022-03-24%20at%2012.03.20.png?raw=true" width="400px">





## LocalStorage
### Wat is local storage
Local storage is een deel van de Web Storage API. het slaat data lokaal op de gebruikers computer op. (duh, logisch! 🤓) Deze data wordt voor onbeperkte tijd opgeslagen en verdwijnt ook niet wanneer je de browser afsluit. Zodra je de website dan weer bezoekt, wordt data uit de local storage gehaald en getoond( o.i.d.).
In principe is local storage één groot JavaScript object waarin je data kan toevoegen, uitlezen of verwijderen.

### Wat zijn de voor -en nadelen van local storage?
Voordelen:
* Local storage is pure JavaScript. Het is dus niet afhankelijk van een gecompliceerde web server.
* Het heeft een opslag limiet zoals cookies. Cookies kunnen maar ongeveer 4kb aan data opslaan terwijl local storage limiet ongeveer is 5mb per domein.

Nadelen
* Het kan alleen string format data opslaan.
* Het werkt synchronisch. Dit betekent dat elke operatie één voor één wordt uitgevoerd. Als je een grote applicatie hebt, wordt deze erg traag als je local storage veel gebruikt.
* Er is geen data protection. Alle code op je browser heeft toegang tot je local storage. 
### Wat gebeurd er als local storage vol is?

Antwoord van [stackOverflow](https://stackoverflow.com/questions/13567509/what-happens-when-localstorage-is-full)
When you try to store data in localStorage, the browser checks whether there's enough remaining space for the current domain. If yes:

The data is stored, overwriting values if an identical key already exists.
If no:

The data is not stored and no existing data is overwritten.
`A QUOTA_EXCEEDED_ERR exception` is thrown.

Ik heb mijn cookies uitgeschakeld en dan kunnen websites dus niet bij de local storage. Dus dan is de local storage leeg. Toen ik deze weer inschakelde, verscheen er direct na een reload data in de local storage. 
<img src="https://github.com/kiara1404/browser-technologies-2122/blob/main/wiki%20img/Screenshot%202022-03-24%20at%2013.23.21.png?raw=true" width="800">



#### Bronnen
* https://www.w3.org/TR/UNDERSTANDING-WCAG20/keyboard-operation-keyboard-operable.html
* https://aally.app/en/blog/test-the-accessibility-of-your-website-keyboard-navigation/
* https://www.rdegges.com/2018/please-stop-using-local-storage/
* https://stackoverflow.com/questions/13567509/what-happens-when-localstorage-is-full