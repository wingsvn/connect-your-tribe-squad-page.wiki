# 14 februari - polaroid cards statisch

Ik ben begonnen met de polaroid kaartjes bouwen. Dit heb ik gedaan met behulp van een tutorial van w3schools. Het polaroid kaartje bestaat uit een ```div``` met 2 children, namelijk de ```.polaroid-front``` en ```.polaroid-back```. de polaroid div (het hele kaartje) zit ook nog eens in een ```container```, hiermee kan ik namelijk zorgen voor het 3d/flip effect. Vervolgens heb ik het kaartje styling gegeven met css.

De squadrate is gefilterd op squad D only en gesorteerd op alfabetische volgorde van naam, dit heb ik gedaan in de server: ```fetchJson(apiUrl + '/person/?filter={"squad_id":3}&sort=name').then((persons) => {```.   


# 15 februari - flipcard on hover + data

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

# 26 februari -  detailpagina
Ik heb een detailpagina gemaakt voor elke persoon uit squad D. Hiervoor heb ik mijn code gekopieerd uit ```index.ejs``` naar ```person.ejs```. Vervolgens heb ik ``` <% persons.forEach(person => { %> ... <% }) %>``` eruit gehaald zodat niet weer elke persoon wordt opgehaald uit de database.

avatar, fonts, grid

# 27 februari - data message added,  


