# Welcome to the all-human-wcag-audit of NS public transportation 

![img](https://user-images.githubusercontent.com/94745953/197495392-f7a01695-9acd-4594-b9b3-53b6293a0d76.jpg)


# Lighthouse Audit van NS

score: 85 procent. 
<img width="605" alt="Screenshot 2022-10-24 at 11 25 00" src="https://user-images.githubusercontent.com/94745953/197494092-9ea23f3f-c84b-4aff-904b-d68cc3db18cb.png">

<img width="607" alt="Screenshot 2022-10-24 at 11 34 48" src="https://user-images.githubusercontent.com/94745953/197496533-4d9a2fca-1b9e-47a8-a87b-220c44971f0b.png">


##  1. Pagina heeft een logische tab volgorde?

De startpagina van NS heeft een logische volgorde, dit heb ik getest met de screenreader. De screenreader neemt alle kopjes door een geeft aan als er een link of een list aanwezig is. Om door een list te gaan krijg je de optie om met **control+option+spatie** of **Enter- Space** een list door te nemen en te selecteren.


##  2. Interactieve bedieningselementen zijn gericht op het toetsenbord?

Focus bepaalt waar toetsenbordgebeurtenissen op een bepaald moment op de pagina terechtkomen. Als je bijvoorbeeld een tekstinvoerveld focust en begint te typen, ontvangt het invoerveld de toetsenbordgebeurtenissen en worden de tekens weergegeven die je typt. Hoewel het focus heeft, ontvangt het ook geplakte invoer van het klembord.

Om te testen of het aangepaste besturingselement focusbaar is en een focusindicator weergeeft, ben ik door de NS website gaan bladeren. 
Met gebruik van  **TAB (of SHIFT + TAB) of (OPTION + TAB) MacBook** heb ik tussen bedieningselementen geschakeld en met de pijltoetsen en **ENTER en SPATIE** de waarden gemanipuleerd. 

oplossing om focus te gebruiken in je code:


<img width="617" alt="Screenshot 2022-10-25 at 10 02 36" src="https://user-images.githubusercontent.com/94745953/197717966-d4606216-3b92-4d35-a0ac-d291fd742bef.png">


en

Met de pseudo-klasse :focus kan je een uniforme stijl toepassen op een element. Die stijl wordt telkens toegepast wanneer het element wordt scherpgesteld, ongeacht het invoerapparaat of de methode die is gebruikt om het scherp te stellen.

## 3.Interactieve elementen geven hun doel en status aan?

Voor een button list en tickbox list is er een mogelijk om control+option+spatie te gebruiken hiermee kan je button list uitklappen en een selectie doen en bij een tickbox selecteren en de-selecteren. 

<img width="1422" alt="Screenshot 2022-10-24 at 12 41 29" src="https://user-images.githubusercontent.com/94745953/197508386-93d3b5aa-f242-48c9-aa02-c79edabb1905.png">

Bij gebruik van een input box om in iets in te typen, kan je gebruik maken control+option+spatie om door de lijst heen te gaan en te selecteren, je kan ook je eigen text typen om de lijst met keuzes te weergeven.

<img width="712" alt="Screenshot 2022-10-25 at 11 45 31" src="https://user-images.githubusercontent.com/94745953/197741861-49108ca3-8921-4344-ae0e-2b5c190a8134.png">



## 4. De gebruikersfocus is gericht op nieuwe inhoud die aan de pagina is toegevoegd?

NS geeft via een link een nieuw inhoud met een heading tabindex functie. 
Door de op de link te drukken met command+option+tab ga je naar een nieuwe inhoud van de NS pagina. 
screen reader geeft als volgt aan:


<img width="1341" alt="Screenshot 2022-10-25 at 13 10 42" src="https://user-images.githubusercontent.com/94745953/197758860-9ba486ee-f722-4921-b487-8f5f843ec240.png">


<img width="1304" alt="Screenshot 2022-10-25 at 13 12 02" src="https://user-images.githubusercontent.com/94745953/197758761-12a65d04-37ac-41e4-816d-d37ef2ae9403.png">


### Oplossing:
Als de focus van een gebruiker op nieuwe inhoud op een pagina wilt beheren, zoek je een goede heading in de nieuw geladen inhoud en richt daarop. De eenvoudigste manier om dit voor elkaar te krijgen, is door de heading een tabindex van -1 te geven (voorbeeld `<h2 tabindex="-1"> insert text</h2>`) en de methode focus() aan te roepen in <script>.



## 5.  Aangepast besturingselement hebben Aria-rollen?

In de code van NS wordt vooral Aria-label gebruikt en Aria- Controles bij de buttons. 

`<div class="usabilla_live_button_container" id="usabilla_live_button_container_573631356" role="button" tabindex="0" aria-label="Usabilla Feedback Button"> `

<img width="995" alt="Screenshot 2022-10-25 at 12 32 33" src="https://user-images.githubusercontent.com/94745953/197958945-e4facb67-27e3-498e-a2b6-25e7a48a31c4.png">


## 6.  Visuele volgorde op de pagina volgt DOM-volgorde?

Website van NS heeft een DOM volgorde. In de onderstaande afbeelding zie je DOM volgorde 
 `<head>` `<body>` `<header>``<main>``<footer>`


<img width="1319" alt="Screenshot 2022-10-26 at 09 22 50" src="https://user-images.githubusercontent.com/94745953/197961951-0253e3cd-8327-41b3-8571-067e58bef85e.png">


## 7. De oriëntatiepunten voor HTML5- landmark elementen worden gebruikt om de navigatie te verbeteren?

Homepage van NS maakt gebruik van HTML-5 elementen. 


`<head>` `<nav>` `<main>` `<ul>` `<footer>`

<img width="740" alt="Screenshot 2022-10-26 at 11 25 34" src="https://user-images.githubusercontent.com/94745953/197990130-430dc1e8-acf0-4d8b-9738-e834873a47e7.png">





