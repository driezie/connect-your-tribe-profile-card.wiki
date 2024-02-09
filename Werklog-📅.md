Bij deze werklog heb ik een dagelijkse bericht vermeld op welke dag wat ik heb ik heb gemaakt.

### Quick navigate

- [Dag 1 | Sprint 7 | Datum 05-02-24](https://github.com/driezie/connect-your-tribe-profile-card/wiki/Werklog-%F0%9F%93%85#dag-1--sprint-7--datum-05-02-24)
- [Dag 2 | Sprint 7 | Datum 06-02-24](https://github.com/driezie/connect-your-tribe-profile-card/wiki/Werklog-%F0%9F%93%85#dag-2--sprint-7--datum-06-02-24)
- [Dag 3 | Sprint 7 | Datum 07-02-24](https://github.com/driezie/connect-your-tribe-profile-card/wiki/Werklog-%F0%9F%93%85#dag-3--sprint-7--datum-07-02-24)
- [Dag 4 | Sprint 7 | Datum 08-02-24](https://github.com/driezie/connect-your-tribe-profile-card/wiki/Werklog-%F0%9F%93%85#dag-4--sprint-7--datum-08-02-24)
- [Dag 5 | Sprint 7 | Datum 09-02-24 (Oplevering)](https://github.com/driezie/connect-your-tribe-profile-card/wiki/Werklog-%F0%9F%93%85#dag-5--sprint-7--datum-09-02-24-oplevering)

# Logs

## Dag 1 | Sprint 7 | Datum 05-02-24
[Bekijk commit b15a925 op 05-02-24](https://github.com/driezie/connect-your-tribe-profile-card/commit/b15a925952423caa38a3d14293092fdd442a868c)

Vandaag hebben wij een workshop en uitleg gekregen over een server opzetten en werken met node.js. Hierbij hebben we ook informatie gekregen hoe je data van de api af kan halen door middel van een kleine demo. Onze opdracht is om de infomatie van onze profile-card van de eerste sprint ([bekijk hier]()) om deze te herbouwen via een API verbinding.

### wat heb je allemaal gedaan vandaag?
- [x] **[DOC]** Instructies gelezen vanuit [docs/instructions.md](https://github.com/driezie/connect-your-tribe-profile-card/blob/main/docs/INSTRUCTIONS.md)
- [x] **[DOC]** Instructies die hier zijn beschreven getest op de demo die hva al voor ons had klaargezet zodat we beter begrijpen hoe we een API verbinding kunnen maken ([bekijk hier de orginele code van fdnd voor profile-card](https://github.com/fdnd-task/connect-your-tribe-profile-card))
- [x] **[PRE]** Workshop van Justus gevolgd [bekijk presentatie](https://github.com/driezie/connect-your-tribe-profile-card/docs/S07W1-01-Sprintplanning-Connect-Your-tribe.pdf)
- [x] **[GH]** Design en code gekopieerd van de [oude profile-card](https://github.com/driezie/your-tribe-profile-card) naar de [nieuwe profile-card](https://github.com/driezie/connect-your-tribe-profile-card)
- [x] **[GH + API]** API verbinding gemaakt zodat de informatie komt vanuit [fdnd.directus.app -> persons](https://fdnd.directus.app/items/person/)

Ik heb een aantal keer hulp gevraagd om een goeie methode te gebruiken om custom json bestanden in de custom section toe te voegen. Dit heb ik gedaan door middel van:
```js
// Maak een GET route voor de index
app.get('/', function (request, response) {
  // Haalt de custom data op die ik heb aangemaakt in de FDND API
  const custom = JSON.parse(data.data.custom)
  // Render index.ejs uit de views map en geef uit FDND API opgehaalde data mee
  response.render('index', {data: data.data, custom})
})
```

Voor het laten zien van de content op mijn webpagina staat er op mijn index.ejs:
> In mijn header tag:
```html
<header>
   <h1><%= data.name %></h1>
   <p><%= data.bio %></p>
</header>
```

> In mijn list class socials tag:
```html
<ul class="socials">
<!-- 
   Loop through the custom data and check if the title is 'Socials'
   If it is, loop through the content and display the link and icon
-->
   <% custom.forEach(item => { %>
      <% if (item.title == 'Socials') { %>
         <% item.content.forEach(social => { %>
            <li>
               <a href="<%= social.link %>" target="_blank"><i class="<%= social.icon %>"></i></a>
            </li>
         <% }) %>
      <% } %>
   <% }) %>
</ul>
```

> In mijn list class content/description tag:
```html
<section class="back">
<!-- 
   Loop through the custom data and check if the title is 'Content'
   If it is, loop through the content and display the title and description
-->
   <% custom.forEach(item => { %>
      <% if (item.title == 'Content') { %>
         <% item.content.forEach(content => { %>
            <article>
               <h2><%= content.title %></h2>
               <p><%= content.description %></p>
            </article>
         <% }) %>
      <% } %>
   <% }) %>
   <button onclick="turn()">
      <i class="fa-solid fa-angles-left"></i> go back
   </button>
</section>
```

## Dag 2 | Sprint 7 | Datum 06-02-24 
[Bekijk commit 947ce47 op 06-02-24](https://github.com/driezie/connect-your-tribe-profile-card/commit/947ce47254b5aaaf42e06f1cda920d0366d0332b)

Vandaag wou ik naar school toe gaan voor eventuele hulp maar dat lukte niet vanwege een dier op het spoor die heel lang voor vertraging duurde. Ik had nog eens opnieuw door mijn code gekeken en ik zag dat ik heel veel gekopieerde css stylings had en dat alles heel erg door elkaar zat. Ik heb hierbij de hele css verschoont. Comments geplaatst, betere font toegevoegd, de nieuwe [text-wrap: balance;](https://web.dev/blog/interop-2024) toegevoegd en nog veel andere dingen.

### wat heb je allemaal gedaan vandaag?
- [x] **[CSS]** stylesheet aangepast naar 1 stylesheet
- [x] **[CSS + NEW-TECH]** [text-wrap: balance;](https://web.dev/blog/interop-2024) toegevoegd
- [x] **[CSS]** nieuwe font toegepast ([Figtree](https://fonts.google.com/specimen/Figtree))
- [x] **[CSS]** Nieuwe :root layout gemaakt zodat je nu makkelijk dingen aan kan passen
- [x] **[CSS]** Gekopieerde code herbouwd zodat het een betere structuur heeft
- [x] **[HTML]** html verbouwd in een nieuwe layout om accesibility te verbeteren
```css
:root {
    /* Default settings */
    --bg-color: #f5f5f5f5;
    --default-animation: 0.3s ease-in-out;
    --default-font: 'Figtree', sans-serif, verdana;

    /* Card settings */
    --card-border-radius: 10px;
    --card-gradient-color: #DCB16A;
    --card-image: url('./images/card-cover.jpg');
    --card-box-shadow: 0 0 20px 20px rgba(0, 0, 0, .1);
    --card-color: #1A1C1D;
    --card-default-text-color: white;

    /* Card sizes */
    --card-width: 400px;
    --card-height: 600px;

     /* Card back settings */
    --card-back-title-color: #DCB16A;
    --card-back-title-size: 1.5rem;
    --card-back-padding: 0 3rem;
    --card-buttons-transition: 0.25s;

    /* Social media settings */
    --card-socials-size: 1.75rem;
    --card-socials-color: white;
}
```
## Dag 3 | Sprint 7 | Datum 07-02-24
[Bekijk commit 4c8b1b7 op 06-02-24](https://github.com/driezie/connect-your-tribe-profile-card/commit/4c8b1b7ccc04d333f4e5a7309a41216e217beea5)

Vandaag had ik de `inert` feature toegevoegd die ik als eerste van Sanne kreeg maar ook uiteindelijk van krijn. Deze feature heb ik toegepast op de html en heb ik een toggle gegeven in de javascript:
```js
function turn() {
    document.getElementById("card").classList.toggle("turned");    
    // This toggles the inert attribute on the back and front of the card to be active for a focus
    document.querySelector(".back").toggleAttribute("inert");
    document.querySelector(".front").toggleAttribute("inert");
}
```

### Wat heb je allemaal gedaan vandaag?
- [x] **[JS + ACCESSIBILITY]** Variable `inert` toegevoegd zodat je niet aan de achterkant kan selecteren als je dat niet ziet en ook andersom
- [x] **[CSS]** `pointer-events` verwijderd omdat dit iets was wat ik niet nodig had, maar die `inert`
- [x] **[CSS]** Animaties toegevoegd op hele kaart
- [x] **[CSS]** Achtergrond grid toegevoegd op de achtergrond die aanpast als de kaart omdraaid
- [x] **[SEO]** `<%= social.name %>` toegevoegd aan de array in de API en toegevoegd aan de website bij de links van social media
- [x] **[SEO]** Compressed en veranderd de foto van .jpg naar .webp
- [x] **[META]** Meta tags toegevoegd om de vindbaarheid te verbeteren


## Dag 4 | Sprint 7 | Datum 08-02-24
Vandaag heb ik een aantal testen gedaan. Deze heb ik nog niet in mijn wiki volledig gezet maar wil hier morgen meer doorgaan. Ik heb een acccesibility test gedaan, validator testen gedaan en lighthousetesten gedaan voor mobiel maar ook voor desktop. Deze resultaten waren er gelukkig niet veel maar komen te staat in mijn testen wiki. Het testen door studenten wil ik morgen doen omdat ik vandaag via huis werk.


### Wat heb je allemaal gedaan vandaag?
- [x] **[ACC]** Testen gedaan door middel van een [w3c validator](https://validator.w3.org/).
- [x] **[ACC]** Voer een lighthouse accessibility test uit, vergeet niet de handmatige tests!
- [x] **[ACC]** Accessibility testen gedaan, (Dit is via voice-reader en door de pagina gegaan met mijn ogen dicht)
- [x] **[ACC]** [A11Y test](https://www.a11yproject.com/) gedaan

## Dag 5 | Sprint 7 | Datum 09-02-24 (Oplevering)
Vandaag heb ik getest met 3 klasgenoten. Deze hebben issues gepost op mijn repository. Deze heb ik in mijn projecten trello gezet als deze belangrijk genoeg waren om nog gefixed te worden op het laatste dag. Ik heb ook nog even snel de handmatige testen gedaan omdat ik vergeten was om dit nog te doen
 

### Laatste check DOD
Ik heb op de laatste dag ook nog even dubbel gecheckt of ik alle DOD had gedaan. Deze heb ik allemaal afgevinkt en/of verbeterd. 

Ik heb ook even met de docenten overlegt over het aantal programeren over deze sprint, want ik vind in mijn mening dat we in 1 week erg veel documentatie moeten maken, complete herontwerp moeten maken en een nieuwe visitekaartje moeten maken. Maar hij zei dat je hier meer van leert om op te letten met hoeveel werk je eventueel kunt krijgen, de herontwerp hoefde niet alleen als je genoeg tijd ervoor had. Voor de rest zei hij dat ik eventueel ook nog de verschillende pagina's in mijn wiki ook in 1 wiki page kon zetten zodat alles op 1 plek staat en niet 5 verschillende paginas.

Ook heb ik mijn portflow gemaakt:
- [Portflow | 2.4.3 Connect Your Tribe - Profile Card](https://dlo.mijnhva.nl/d2l/common/dialogs/quickLink/quickLink.d2l?ou=6606&type=lti&rcode=5A5AD6A8-DE14-49BB-9121-D347F48A3226-1581090&srcou=6606&launchFramed=1&framedName=Portflow)
- [Portflow | 2.5.3 Connect Your Tribe - Profile Card](https://dlo.mijnhva.nl/d2l/common/dialogs/quickLink/quickLink.d2l?ou=6606&type=lti&rcode=5A5AD6A8-DE14-49BB-9121-D347F48A3226-1581090&srcou=6606&launchFramed=1&framedName=Portflow)

Ik heb issues geschoten op:
- [Issue | Default styling voor a knoppen of buttons #2 -> WhackyTomD](https://github.com/TomDeeterink1/connect-your-tribe-profile-card/issues/2)
- [Issue | Javascript in index.ejs #1 -> WhackyTomD](https://github.com/TomDeeterink1/connect-your-tribe-profile-card/issues/1)
- [Issue | Responsiveheid van je kaartje #2 -> Daan645](https://github.com/Daan645/connect-your-tribe-profile-card/issues/2)
- [Issue | Responsive kaartje #6 -> J3SS3HVA](https://github.com/J3SS3HVA/connect-your-tribe-profile-card/issues/6)

Issues gekregen:
- [Issue | Tops over je profile card #5 -> J3SS3HVA](https://github.com/driezie/connect-your-tribe-profile-card/issues/5)
- [Issue | Code -Check #2 ->iBadr49](https://github.com/driezie/connect-your-tribe-profile-card/issues/2)
- [Issue | [ISSUE] Root op volgorde maken #3 -> TomDeeterink1](https://github.com/driezie/connect-your-tribe-profile-card/issues/3)
- [Issue | [ISSUE] Script valt buiten de body #4 -> J3SS3HVA](https://github.com/driezie/connect-your-tribe-profile-card/issues/4)

Hier zie je de lijst van de criteria die ik moet voldoen:

 - [x] Je hebt je visitekaartje gemaakt met node
 - [x] Je kaartje gebruikt gegevens uit de rest api op whois.fdnd.nl
 - [x] Je kaartje is gepubliceerd via cyclic.sh
 - [x] Het eindresultaat en iteratieve werkwijze is gedocumenteerd in de wiki






