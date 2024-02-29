# 14 februari - polaroid cards statisch + ## filteren/sorteren in de server

## polaroid cards statisch
Ik ben begonnen met de polaroid kaartjes bouwen. Dit heb ik gedaan met behulp van een tutorial van w3schools. Het polaroid kaartje bestaat uit een ```div``` met 2 children, namelijk de ```.polaroid-front``` en ```.polaroid-back```. de polaroid div (het hele kaartje) zit ook nog eens in een ```container```, hiermee kan ik namelijk zorgen voor het 3d/flip effect. Vervolgens heb ik het kaartje styling gegeven met css.

## filteren/sorteren in de server
De squadpage is gefilterd op squad D only en gesorteerd op alfabetische volgorde van naam, dit heb ik gedaan in de server: ```fetchJson(apiUrl + '/person/?filter={"squad_id":3}&sort=name').then((persons) => {```.   


# 15 februari - flipcard on hover + data uit API

## flipcard on hover
Nu heb ik 2 losse kaartjes naast elkaar, die ik op elkaar moet krijgen. Dit heb ik gedaan door de "parent card" een position: relative te geven en de "children cards" een position: absolute. Verder geef ik de "children" ook een zichtbaarheid: hidden, zodat de achterkant van de kaartjes verborgen zijn. Het flippen heb ik gemaakt door het kaartje te roteren op zijn Y-as wanneer er met de muis wordt gehoverd op het kaartje. 

```
.polaroid {
    width: 100%;
    height: 100%;
    position: relative;
    transition: transform 2.5s;
    transform-style: preserve-3d;
    border-radius: 0.1rem 0.1rem 0.3rem 0.3rem;
    box-shadow: 0.2rem 0.2rem 0.2rem grey;
}
.polaroid-front, .polaroid-back {
    width: 100%;
    height: 100%;
    background-color: var(--frame-color);
    position: absolute;
    backface-visibility: hidden;
}

.person-container:hover .polaroid {
    transform: rotateY(180deg);
}

.polaroid-back {
    border-radius: 0.1rem 0.1rem 0.3rem 0.3rem;
    border: 0.01rem solid var(--text-color);
    color: var(--body-color);
    transform: rotateY(180deg);
}
```
## data uit API linken
Nadat het de layout van het kaartje min of meer was ben ik gaan kijken hoe ik elke persoon uit mijn squad kon linken aan een polaroid kaartje. Ik heb dat gedaan met de volgende code: ``` <% persons.forEach(person => { %> ... <% }) %>```. Dit gelinkt in de server en worden opgehaald uit de database (WHOIS API). Met ```<a href="/person/<%= person.id %>" </a>``` haal ik de ```id``` van elke persoon van squad D op. En met ```<%= person.name %> <%= person.prefix %> <%= person.surname %>``` haal ik specifiek de naam van mijn klasgenoten op.

```<% persons.forEach(person => { %>
  <ul class="person-container">
    <div class="polaroid">
      <div class="polaroid-front">
        <div class="polaroid-photo">
          <img src="<%= person.avatar %>" alt="profiel">
        </div>
        <a href="/person/<%= person.id %>"><%= person.name %> <%= person.prefix %> <%= person.surname %></a>
      </div>
```

# 26 februari -  detailpagina, responsive layout met grid, fonts

Ik heb een detailpagina gemaakt voor elke persoon uit squad D. Hiervoor heb ik mijn code gekopieerd uit ```index.ejs``` naar ```person.ejs```. Vervolgens heb ik ``` <% persons.forEach(person => { %> ... <% }) %>``` eruit gehaald zodat niet weer elke persoon wordt opgehaald uit de database. 

Voor mobiel heb ik een one column layout. Ik heb de website responsive gemaakt door een grid toe te voegen aan bepaalde breakpoints. 

```
main {
    display: flex;
    flex-direction: column;
    justify-content: center;
    align-items: center;
    margin: 2rem;
}
```
```
@media screen and (min-width: 30rem) {
    main {
        display: grid;
        grid-template-columns: 1fr 1fr; 
        margin: 3rem;
        gap: 4rem;
    }
}

@media screen and (min-width: 45rem) {
    main {
        display: grid;
        grid-template-columns: 1fr 1fr 1fr; 
    }
}
```

Vanuit Google fonts heb ik een aantal fonts uitgekozen die ik wilde gebruiken, de link hiervan heb ik gekopieerd en in de ```<head>``` gezet.

```
<link rel="preconnect" href="https://fonts.googleapis.com">
    <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
    <link href="https://fonts.googleapis.com/css2?family=Protest+Revolution&family=Rubik+Glitch+Pop&display=swap" rel="stylesheet">
```


# 27 februari - POST-data met array, javascript flip card on click, random color generator

## POST-data met array
Ik heb een POST-data form geprobeerd te maken mbv de gegeven slides uit de les. 
* ```app.use(express.urlencoded({extended: true}))``` toevoegen in server.js
* een array aangemaakt voor messages in de server (om de berichten tijdelijk te bewaren, bij het herstarten van de server, zullen de geposte comments verdwijnen)
``` 
const messages = [] 
```
* een form gecodeerd 
``` 
<form method="POST" action="/person/<%- person.id %>">
    <label>
        Comments:
        <textarea required name="bericht"></textarea>
    </label>
    <button type="submit">Comment</button>
</form>
```
Een lijst gecodeerd voor de berichten die zijn verstuurd. 

```
<ul>
    <% messages.forEach(message => { %>
        <li> <%= message %> </li>
    <% }) %>
</ul>
```
Ik heb in de GET route van mijn detailpagina de variabele messages aangemaakt voor het ophalen van de berichten.
```
response.render('index', {
      persons:persons.data,
      squads:squadData.data
      messages:messages
})
```

Daarna heb ik een POST route aangemaakt: wanneer er een bericht wordt verstuurd met de form, wordt het bericht gepushed.

```
app.post('/', function (request, response) {
  //voeg een nieuw bericht toe aan de messages array
  messages.push(request.body.bericht)
```

## javascript flip card on click
Ik had de polaroidcard flipfunctie in eerste instantie gecodeerd met css op hover state: ```.person-container:hover .polaroid {
    transform: rotateY(180deg);
} ```. Deze heb ik vervolgens weggehaald en hiervoor in plaats heb ik de kaart 180deg laten roteren met javascript.
```
// hier selecteer ik de elementen waar de interactie op moet plaatsvinden
const cards = document.querySelectorAll('.polaroid');
// console.log('kaartje')

// bij een klik actie zal het element .polaroid 180deg om zijn Y-as draaien
// hiermee zorg ik ervoor dat elke polaroid kaart wordt geselecteerd voor deze functie
cards.forEach(function(card){
    card.addEventListener('click', function(){
        card.classList.toggle('flip'); 
    });
});
```

## random color generator
Een random color generator had ik nog niet eerder gemaakt. Ik heb eerst een aantal tutorials gekeken die hierover gaan. Uiteindelijk heb ik de code van Tom overgenomen. De code heb ik daarna ontleed, zodat ik zelf ook begrijp wat er staat en zodat ik het in de toekomst ook zelf kan toepassen.

```
// 1. een array aanmaken en hierin de gekozen willekeurige kleuren definieren (hexdecimale kleurcodes)
const colors = ["B5B5DB", "F19EAC", "74CBC1", "F7F9EC"]
// console.log('kleuren')

// 2. een nieuwe functie aanmaken om de willekeurige kleuren ophalen uit de array en toewijzen aan de polaroids
// dit genereert een willekleurige geheel getal dat binnen bereik is van de eerder gedfinieerde kleuren in de array dat vervolgens wordt toegewezen aan de variabele 'randomIndex'.
function generateNewColor() {
    const randomIndex = Math.floor(Math.random() * colors.length);
    // het willekeurig retourneren van de kleur aan de gekozen index
    return'#' + colors[randomIndex];
}
// console.log('random')

// 3. een nieuwe functie aanmaken om de kleur van de polaroid kaartjes te wijzigen wanneer deze wordt aangeroepen
function cardcolor() {
    // hiermee selecteer ik de elementen die aangeroepen moeten worden, in dit geval ALLE elementen met de class 'polaroid-front', deze worden vervolgens opgeslagen in de variabele 'cardElements'.
    const cardElements = document.querySelectorAll(".polaroid-front");
    // hiermee zorg ik ervoor dat ELKE polaroid kaart wordt geselecteerd
    cardElements.forEach(function(card){
        // voor elk element (polaroid) wordt een nieuwe kleur toegewezen die is gegenereert in stap 2.
        card.style.background = generateNewColor();
    });
}
// 4. het ophalen van de nieuwe toegewezen kleur
cardcolor();
```


# 28 februari - fallback images, POST-data met API

## fallback images
ik heb een fallback toegevoegd voor het geval dat de images uit de database niet geladen worden, bijv door afwezigheid van een avatar. Ik heb het eerst geprobeerd met ```if ... else```. Dit werkte na meerder pogingen niet, ik heb het toen met de ```onerror``` attribute geprobeerd, dit lukte wel.

```
<!--hieronder haal ik de foto op van elk persoon, indien er geen foto is (error) gebruik dan de volgende foto in plaats van-->
          <img src="<%= person.avatar %>" alt="profiel" onerror="this.onerror=null; this.src='../images/avatar_fallback.jpeg'" alt="placeholder avatar">
```

## POST-data met API
Ik wilde nog een keer kijken naar de POST-data met API m.b.v. van het voorbeeld van Krijn.

```
// Hier wordt gekeken of person.custom.messages een lengte heeft dat groter is dan nul, oftewel er wordt gecontroleerd of er een bericht is ja of nee. 
// Als de waarde groter is dan nul, betekent het dat er berichten zijn. Deze worden dan weergegeven.
// Indien de waarder kleiner is dan nul, dan komt de tekst " er zijn geen berichten te voorschijn".
<% if (person.custom.messages && person.custom.messages.length) { %>
  <ul>
      <% person.custom.messages.forEach(message => { %>
          <li> <%= message %> </li>
      <% }) %>
  </ul>
  <% } else { %>
    <p>Er zijn nog geen berichten.</p>
  <% } %>
```

```
// gegevens ophalen van specifieke persoon uit de WHOIS API op basis van de id.

fetchJson('https://fdnd.directus.app/items/person/' + request.params.id).then((apiResponse) => {

    //JSON gegevens worden opgehaald, wanneer er geen berichten gevonden worden dan krijg je een leeg object.
    try {
      apiResponse.data.custom = JSON.parse(apiResponse.data.custom)
    } catch (error) {
      apiResponse.data.custom = {}
    }
```
```
// controleren of de actie 'verstuur' in de body zit
if (request.body.actie == 'verstuur') {

      // controleren of er berichten zijn opgeslagen in het custom veld van de API, wanneer er geen berichten zijn dan wordt een lege array toegewezen.
      if (!apiResponse.data.custom.messages) {
        apiResponse.data.custom.messages = []
      }

      // een bericht toevoegen aan de array in het custom veld in de API  wanneer een bericht wordt toegevoegd.
      apiResponse.data.custom.messages.push(request.body.message)
    }
```

```
// HTTP verzoek naar de WHOIS API voor het ophalen van gegevens op basis van de id.
// HTTP PATCH verzoek wordt uitgevoerd, de opgevraagde gegevens worden verstuurd als JSON
fetch('https://fdnd.directus.app/items/person/' + request.params.id, {
      method: 'PATCH',
      body: JSON.stringify({
        custom: apiResponse.data.custom
      }),
      headers: {
        'Content-type': 'application/json; charset=UTF-8'
      }
    }).then((patchResponse) => {
      // Redirect naar de persoon pagina
      response.redirect(303, '/person/' + request.params.id)
    })
  })
})
```






