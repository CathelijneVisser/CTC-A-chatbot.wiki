# Taal in code
* We gebruiken overal Engels

# Afbeeldingen 
* Afbeeldingen hebben een alt text (`alt=""`)
* Afbeeldingen hebben een WebP als optie met een fallback naar jpg of png
* Afbeeldingen hebben een width en height in de html code
* Afbeeldingen hebben `loading="lazy"`

_Voorbeeld:_
``` html
<picture>
    <source srcset="assets/img/voorbeeld.webp" type="image/webp">
    <img src="assets/img/voorbeeld.png" alt="Alternatieve tekst" width="80px" height="40px">
</picture>
```

# Kleuren
* Kleuren worden gedefinieerd in variabelen in de :root in css
* De huisstijlkleuren die worden gebruikt zijn:
    * #524dd0
    * #00ffec
    * Gradiënt van #524dd0 naar #84389e

_Voorbeeld:_
``` css
:root {
    --purple-color: #524dd0;
    --green-color: #00ffec;
    --gradient-color: linear-gradient(90deg, #524dd0 0%, #84389e 100%);
    --black-color: #000;
    --white-color: #fff;
}
```

# Css opbouw
* De opbouw in het document is als volgt:
    1. Fonts inladen
    2. De :root met variabelen
    3. `*`
    4. De 'basics' met styling op html elementen
    5. Evt de lay-out voor `grid`
    6. De volgorde waarin onderdelen in de html code staan aanhouden
    7. De keyframes voor animaties
* Boven elk 'groot' onderdeel staat een comment met een rij van sterretjes hierboven en -onder
* Boven elk 'klein' onderdeel staan een comment
* Variabelen worden in het Engels geschreven met kebab-case

_Voorbeeld:_
``` css
/***********************************************************************************************************************/
/* Book */
/***********************************************************************************************************************/

.book {
    ...
}

h1 {
    ...
}

/* Form */

fieldset {
    ...
}

legend {
    ...
}

label {
    ...
}

/* Input types */

select {
    ...
}

input[type=date], [type=time] {
    ...
}

input[type=text], [type=email] {
    ...
}

enzovoort
```

# JS client opbouw 
* De code is opgebouwd per onderdeel
* In comments staat geschreven voor welk onderdeel deze code is bedoeld
* Variabelen die voor meerdere onderdelen worden gebruikt, staan bovenaan het document
* Variabelen worden in het Engels geschreven en met lowerCamelCase

# EJS opbouw
* De pagina's worden opgevuld door middel van partials

_Voorbeeld:_
``` ejs
<%- include('./partials/head') %>

<%- include('./partials/zones') %>
    
<%- include('./partials/map') %>

<%- include('./partials/nav') %>

<%- include('./partials/foot') %>
```

# Node opbouw
* Er staat boven code waar het stuk code voor is
* De structuur van de code is als volgt: 
    1. alle dingen die we nodig hebben aanroepen/instaleren 
    2. routes instellen 
    3. port regelen 
    4. hulpmiddelen routes
* De routes staan bij elkaar en op volgorde van de pagina's en er staat boven in comments naar welke pagina en welke methode
* Het poortnummer heeft er een link bij naar de localhost
* Variabelen worden in het Engels geschreven en met lowerCamelCase

_Voorbeeld:_
``` js
//book - get

server.get("/book", (request, response) => {
  let urlSmartzones = `${process.env.API_URL}/smartzones`
  fetchJson(urlSmartzones).then((smartzones) => {
    let id = request.query.id
    let url = `${process.env.API_URL}/reservations?id=${id}`
    let time = request.query.time
    fetchJson(url).then((reservations) => {
      let data = {smartzones: smartzones, reservations: reservations}
      response.render("book", {smartzones: data.smartzones.smartzones, selectedSmartzoneId: id, time: time})
    })
  })
})
```