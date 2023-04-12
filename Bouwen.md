## Opzet project

Ik heb het grootste deel van de opzet gekopieëerd van de bestaande profile-card repo. Dit kon alleen voor de algemeene mappen en bestanden structuur omdat dit project inhoudelijk meer nodig heeft. Ik begon met het opzetten van de HTML gebaseerd op mijn schetsen van de masonry layout oftewel aparte "kaarten" in de vorm van verschillende `<article>` elementen. Om uit te vogelen wat voor informatie ik ging weergeven, ben ik gaan kijken naar de data in de whois API. Uit de beschikbare data koos ik ervoor om de avatar, name, prefix, surname, role, nickname, website en bio te weergeven. Deze hadden allemaal uiteraard een eigen element nodig om in weergeven te worden en gebaseerd hierop heb ik de volgende structuur gemaakt voor de kaarten:
  

```
  <article class="card-container">
    <img src=" " alt="De avatar van" />
    <h2></h2>
    <p class="role-tag"></p>
    <p> Also known as: <p class="nick-tag"></p></p>  
    <p></p>
      
    <a href="<%= member.website %>">Website</a>
  </article>
```  

## Opzet API en JS

Om de data ook echt op te halen moest ik gebruik maken van een get en fetchJson functie om de api data te laden en de pagina daarmee te renderen. De get functie heeft alleen een route nodig voor de pagina en de fetchJson functie heeft alleen een url nodig. De url is de locatie van je data uit de api in mijn geval was dat /v1/squads. Met deze data en maar 1 pagina bestond de opzet dus uit:

```
app.get('/', (req, res) => {

  let squadUrl = "https://whois.fdnd.nl/api/v1/squad/";

  fetchJson(squadUrl).then((data) => {
    res.render('index', data)
  })
})

async function fetchJson(url) {
  return await fetch(url)
    .then((response) => response.json())
    .catch((error) => error)
}
```

Hiermee kon ik de data uit de API gebruiken door deze met EJS aan te spreken. Nadat ik de workshop had bijgewoont met het voorbeeld van een squad pagina, heb ik die implementatie van een forEach loop gebruikt om mijn elementen te loopen. Ik kon nu dus alle data invullen maar ik liep meteen tegen het probleem van lege avatars aan. Om dit op te lossen maak ik gebruik van een simpele if else statement die check of er een avatar is ingevuld. Als dit niet zo is dan wordt er een placholder in de plaats van de avatar gezet. 

Het volgende probleem waar ik tegen aan liep was het feit dat members meerdere role tags konden hebben. Om deze allemaal te weergeven heb ik gebruik gemaakt van een for loop om alle roles te weergeven waar dit nodig is. Ten slotte bleef ik errors krijgen als ik de bio toevoegde omdat sommige niet ingevuld waren of incorrecte data hadden. Om dit op te lossen heb ik gebruik gemaakt van de Object.entries methode om een kopie te maken van alle beschikbare bio's waarna ik deze allemaal weergeef in een `<p>` element. De uiteindelijke opzet van de kaart bestond dus uit:

```
<section class="card-area">
  <!-- Hier komen de members -->
  <% squad.members.forEach(member => { %>
  <article class="card-container">
    <div class="card-sizer"></div>
    <% if (member.avatar) { %>
    <img src="<%= member.avatar %>" alt="De avatar van <%= member.name %>" />
    <% }else{ %>
    <img src="https://via.placeholder.com/300" alt="Placeholder avatar" />
    <% } %>
    <h2><%= member.name %> <%= member.prefix %> <%= member.surname %></h2>
    <% for(let i = 0; i < member.role.length; i++){ %>
    <p class="role-tag"> <%= member.role[i] %></p>
    <% } %>
    <p> Also known as: <p class="nick-tag"><%= member.nickname %></p></p>  

    <% for (const [key, value] of Object.entries(member.bio || {})) {   %>
    <p> <%- value %> </p>
      <% } %>
      
    <a href="<%= member.website %>">Website</a>
  </article>
  <% }) %>
</section>
```
  
## Sorteer implementatie

Om mijn weergeven data te kunnen sorteren op squad en andere waardes heb ik gebruik gemaakt van een dynamische link die wordt opgebouwed met queries. Het moment dat er dus een waarde werd verstuurd door een form met de correcte naam van de query, werd deze toegevoegd aan de dynamische link. Om deze queries te versturen moest ik dus een form maken met verschillende inputs, namen en waardes. Ik koos ervoor om radio knoppen te gebruiken om de squads en roles te selecteren, de sorteeropties worden door een `<select>` element behandeld. De opzet in html zag er als volgt uit:
  
```
  <form>
    <label class="filter-tag">Squad:</label>
    <input type="radio" id="squadA" name="squad" value="squad-a-2022">
    <label for="squadA"> Squad A</label>
    <input type="radio" id="squadB" name="squad" value="squad-b-2022">
    <label for="squadB"> Squad B</label>
    <input type="radio" id="squadC" name="squad" value="squat-c-2022">
    <label for="squadC"> Squad C</label>
    <input type="radio" id="founders" name="squad" value="founders-2021">
    <label for="founders"> Founders </label>
    <input type="radio" id="minorweb" name="squad" value="minor-web-2023">
    <label for="minorweb"> Minor Web </label>

    <label class="filter-tag">Role:</label>
    <input type="radio" id="student" name="role" value="student">
    <label for="student"> Student</label>
    <input type="radio" id="lecturer" name="role" value="lecturer">
    <label for="lecturer"> Lecturer</label>
    <input type="radio" id="co-teacher" name="role" value="co-teacher">
    <label for="co-teacher"> Co-teacher</label>

    <label for="sort-select" class="filter-tag">Sort by:</label>

    <select name="orderBy" id="sort-select">
      <option value="name-AZ">Name A-Z</option>
      <option value="name-ZA">Name Z-A</option>
      <option value="surname-AZ">Surname A-Z</option>
      <option value="surname-ZA">Surname Z-A</option>
      <option value="nickname-AZ">Nickname A-Z</option>
      <option value="nickname-ZA">Nickname Z-A</option>


    </select>

    <input type="submit" value="submit">
  </form>
```

Hiermee kon ik  data zoals de gewenste squad, role en sorteeroptie makkelijk opvangen door gebruik te maken van `req.query.value` om de opgestuurde data te gebruiken. Ik heb voor alle queries individuele variabele gemaakt met een fall back waarde in het geval er niets ingevuld wordt. Om de sorteer opties efficient door te sturen heb ik gebruik gemaakt van een switch die ik bij mijn medestudent Tristan heb gezien. Deze switch heeft meerdere opties voor de verschillende queries en hun eigen direction en orderBy. De uiteindelijke opzet van mijn js bestond dus uit:
  
```
app.get('/', (req, res) => {
  console.log(req.query.squad)

  let slug = req.query.squad || 'squat-c-2022'
  let orderBy = req.query.orderBy || 'name'
  let direction

  
  let role = req.query.role
  
  switch (orderBy) {
    case "name-AZ":
        orderBy = "name"
        direction = "ASC"
        break;
    case "name-ZA":
        orderBy = "name"
        direction = "DESC"
        break;
    case "surname-AZ":
        orderBy = "surname"
        direction = "ASC"
        break;
    case "surname-ZA":
        orderBy = "surname"
        direction = "DESC"
        break;
    case "nickname-AZ":
        orderBy = "nickname"
        direction = "ASC"
        break;
    case "nickname-ZA":
        orderBy = "nickname"
        direction = "DESC"
        break;                                
    
}

  let squadUrl = url + slug + '?orderBy=' + orderBy + '&direction=' + direction + "&role=" + role

  console.log(squadUrl)


  fetchJson(squadUrl).then((data) => {
    res.render('index', data)
  })
})
```