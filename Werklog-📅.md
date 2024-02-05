Bij deze werklog heb ik een dagelijkse bericht vermeld op welke dag wat ik heb ik heb gemaakt.

### Quick navigate
- [Dag 1 | Sprint 7 | Datum 05-02-24](https://github.com/driezie/connect-your-tribe-profile-card/wiki/Werklog-%F0%9F%93%85#dag-1--sprint-7--datum-05-02-24)

# Logs

## Dag 1 | Sprint 7 | Datum 05-02-24
Vandaag hebben wij een workshop en uitleg gekregen over een server opzetten en werken met node.js. Hierbij hebben we ook informatie gekregen hoe je data van de api af kan halen door middel van een kleine demo. Onze opdracht is om de infomatie van onze profile-card van de eerste sprint ([bekijk hier]()) om deze te herbouwen via een API verbinding.

### wat heb je allemaal gedaan vandaag?
- [x] Instructies gelezen vanuit [docs/instructions.md](https://github.com/driezie/connect-your-tribe-profile-card/blob/main/docs/INSTRUCTIONS.md)
- [x] Instructies die hier zijn beschreven getest op de demo die hva al voor ons had klaargezet zodat we beter begrijpen hoe we een API verbinding kunnen maken ([bekijk hier de orginele code van fdnd voor profile-card](https://github.com/fdnd-task/connect-your-tribe-profile-card))
- [x] Workshop van Justus gevolgd [bekijk presentatie](https://github.com/driezie/connect-your-tribe-profile-card/docs/S07W1-01-Sprintplanning-Connect-Your-tribe.pdf)
- [x] Design en code gekopieerd van de [oude profile-card](https://github.com/driezie/your-tribe-profile-card) naar de [nieuwe profile-card](https://github.com/driezie/connect-your-tribe-profile-card)
- [x] API verbinding gemaakt zodat de informatie komt vanuit [fdnd.directus.app -> persons](https://fdnd.directus.app/items/person/)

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





