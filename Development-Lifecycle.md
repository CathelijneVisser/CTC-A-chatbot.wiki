_Als er geen naam bij een onderdeel staat, hebben wij hier samen aan gewerkt. Onderdelen waar wel een naam bij staat zijn individueel uitgevoerd (met onderling overleg)._

# Analyseren
We hebben de analyse fase op verschillende vlakken doorlopen.

## Samenwerken
We zijn begonnen met ons teamcanvas van de vorige sprint te bekijken. We hebben een paar aanpassingen gedaan. Hier ons nieuwe teamcanvas:

![teamcanvas](https://github.com/CathelijneVisser/CTC-A-chatbot/assets/112859814/d0074a8a-f3da-4499-bedc-fa0b53367150)

Vervolgens hebben we onze afspraken van de vorige sprint bekeken. We vonden het goed werken, dus we hebben dezelfde afspraken gehouden:
* Afmelden bij afwezigheid
* Per onderdeel committen
* Aangeven wanneer je pusht als we tegelijk werken
* Werken met partials
* Begin ma, wo, vr to-do bespreken
* Als je iets nieuws probeert, maak je een branch

## Brainstorm
We zijn begonnen met het nadenken over welke realtime functie bij ons project past. We zijn uitgekomen op een chatbot om vragen aan te stellen. Hier was nog geen userstory voor, dus die hebben we zelf bedacht.

<img src="https://github.com/CathelijneVisser/connecting-people-realtime-web-app/assets/112859814/b8c639ad-3948-4d44-a023-c757393606cb" alt="" width="400px">

## Planning
We hebben het [projectboard](https://github.com/users/CathelijneVisser/projects/2/views/1) van sprint 10 weer gekoppeld aan deze repository. Vervolgens hebben we alle stand-ups voor deze sprint er weer in gezet.

Deze sprint werken we aan de volgende user stories:
* Als vervoerder wil ik een overzicht van smart zones in een stad kunnen bekijken, zodat ik kan zien waar ik kan parkeren om mijn goederen te laden en/of lossen
* Als vervoerder wil ik, onderweg vanuit mijn voertuig, meer informatie over een smart zone kunnen bekijken, zodat ik kan zien of de zone geschikt is om mijn goederen te laden en / of lossen
* Als vervoerder wil een smart zone kunnen reserveren, zodat ik mijn plek kan bevestigen
* Als gebruiker wil ik een vraag kunnen stellen, zodat ik hulp kan krijgen (nieuw deze sprint)

We hebben weer nieuwe taken aangemaakt en een deel alvast verdeeld tussen ons. We hebben ook nog labels toegevoegd aan de taken volgens het MOSCOW principe.

# Ontwerpen
In de ontwerpfase hebben we verschillende stappen doorlopen

## Eerste schetsen
Naar aanleiding van het college van de sprintplanning hebben we een morphological chart gemaakt om systematisch ideeën te genereren. Deze ziet er als volgt uit:

<img src="https://github.com/CathelijneVisser/connecting-people-realtime-web-app/assets/112859814/dce59230-0fc1-4c5b-9211-df8418b4b1b6" alt="" width="800px">

Daarna hebben we verschillende concepten gemaakt met behulp van de morphological chart:

<img src="https://github.com/CathelijneVisser/connecting-people-realtime-web-app/assets/112859814/284f153a-2ee5-4d01-9a5b-2dfea637627e" alt="" width="800px">

Uiteindelijk is onze keuze gevallen op concept 1.

## Wireflow
Tijdens de workshop UI-stack hebben we het gehad over verschillende states van onze chatbot. Een uitgebreide uitleg hiervan vind je op de [wiki pagina](https://github.com/CathelijneVisser/connecting-people-realtime-web-app/wiki/UI-stack) van de opdracht. Uiteindelijk hebben we een wireflow gemaakt:

<img src="https://github.com/CathelijneVisser/connecting-people-realtime-web-app/assets/112859814/a8261cb0-9690-4741-ba9d-9be436b7eab2" alt="" width="400px"><br>
<img src="https://github.com/CathelijneVisser/connecting-people-realtime-web-app/assets/112859814/7d928c8c-9a30-460c-8eb3-37a68573aadf" alt="" width="400px">

## Breakdownschets
Van de 'ideal state' hebben we een breakdownschets gemaakt:

<img src="https://github.com/CathelijneVisser/connecting-people-realtime-web-app/assets/112859814/2a0dfbf9-389e-4025-b8cb-b24836b06e04" alt="" width="400px">

De breakdownschetsen van de andere states staan in de wiki over de deeltaak.

## Figma
_Dit stuk heeft Celine gedaan:_

Om een beter beeld te krijgen van hoe de chatbot eruit komt te zien, heb ik deze in Figma gemaakt. Dit was ook omdat ik graag beter wil worden met dit programma.

<img src="https://github.com/CathelijneVisser/CTC-A-chatbot/assets/112859814/341a62e7-ac06-4976-962b-e973755ef243" alt="" width="800px">

Ook hebben we de verschillende states gemaakt:

<img src="https://github.com/CathelijneVisser/CTC-A-chatbot/assets/112859814/d5dd28b5-0f1a-47f6-be72-6cb584c60675" alt="">

## Activity diagram
We hebben een activity diagram gemaakt om overzichtelijk te maken welke states aan elkaar verbonden zijn en welke code (html, css en client js) daarbij hoort. De empty, error en ideal state konden we makkelijk uit onze code halen. De loading state hadden we nog niet gemaakt, maar het ontwerp was er wel al. We willen deze een beetje hetzelfde maken als de error state.

![SmartSelect_20230531_115117_Notewise](https://github.com/CathelijneVisser/CTC-A-chatbot/assets/112859814/6fed08e0-e3bc-4433-903d-38cdd70c39a1)

# Bouwen
We hebben beide aan verschillende onderdelen gewerkt. Op deze manier konden we onze kwaliteiten optimaal benutten. Uiteraard hebben we elkaar geholpen indien nodig. 

## Socket.io
_Dit stuk heeft Cathelijne gedaan:_

We hebben een chatroom gebouwd waarin de user een bericht verstuurt, dat bericht komt tevoorschijn op de site en gaat naar de server waarna de server het bericht naar de AI stuurt en dan wat de AI antwoordt weer naar de user stuurt. We zijn begonnen met een formulier maken waar de user een bericht in kan typen. We hebben toen via `npm install socket.io` geïnstalleerd. Vervolgens importeer ik server van socket.io. Toen heb ik in de server een history let aangemaakt. Daarna heb ik ervoor gezorgd dat als er een connectie gemaakt wordt, de history opgehaald wordt en naar de client wordt verzonden. Als er een message binnenkomt, wordt die in de history gezet. Wanneer de AI heeft geantwoord, wordt deze met een client emit naar de user die de vraag heeft gestuurd.  

Client side vangen we eerst de submit van het formulier op en zorgen we dat deze niet verstuurd wordt. We kijken over er iets in de input staat en als dat het geval is kijken we naar wat de inhoud is en dat sturen we meteen naar de functie die een `<li>` creëert met een `<p>` erin om het bericht te laten zien. We geven de functie de role 'user' mee zodat die class op de `<li>` kan komen. Daarna legen we de input en sturen we de input door naar de server.   

``` js
document.querySelector("form").addEventListener("submit", (event) => {
  event.preventDefault()
  const message = input.value
  if (input.value) {
    input.value = ""
    addMessage("user", message)
    ioServer.emit("message", message, ((error) => {
      if (error) {
        return alert(error)
      }
    })
    )
  }
})
```

https://socket.io/get-started/chat  

## Chat GPT
_Dit stuk heeft Cathelijne gedaan:_

Ik ben begonnen de library 'openai' instaleren en importeren. Daarna heb ik een API KEY aangevraagd voor de openai die gebruiken we om de AI te configureren. We roepen de AI aan en geven de AI de history mee waar de message van de user in zit. Dan wachten we op de response, die zetten we in de history en die sturen we door naar de client met de role 'cody'. 

Ik had eerst per ongeluk de dot env config onder de API key die in de dot env staat gezet waardoor ik een error kreeg. 

 ``` js 
conversationHistory.push({ role: 'user', content: message })  //zet binnenkoment message in history
      const completion = await openai.createChatCompletion({   //ai aanroepen
        model: 'gpt-3.5-turbo',
        messages: conversationHistory,  //history aan ai vragen
      })
      const response = completion.data.choices[0].message.content //ai data meegeven aan response
      conversationHistory.push({ role: 'assistant', content: response })  //ai response naar history
```

https://www.npmjs.com/package/openai  

## States
_Dit stuk heeft Celine gedaan:_

Ik heb vooral de styling gedaan. Voor de error state heb ik als basis dezelfde styling als voor de `<ul>` gebruikt. Hierdoor veranderd de chat niet van vorm en neemt de state de ruimte in van de berichten die er stonden. Verder heb ik een icon in het rood toegevoegd en een zinnetje zodat de gebruiker weet wat er aan de hand is.

De empty state is niet helemaal leeg. Hier verschijnt namelijk het eerste berichtje wat (zogenaamd) van de AI komt. Dit heb ik gedaan door alvast 1 `<li>` in de `<ul>` toe te voegen. Om het iets soepeler te laten verlopen, heb ik aan dit berichtje een kleine animatie meegegeven zodat deze niet ineens tevoorschijn komt.

``` ejs
    <ul>
        <li class="empty cody">Hello, my name is Cody. How can I assist you today?</li>
    </ul>
    
    <div class="offline">
        <svg xmlns="http://www.w3.org/2000/svg" width="25" height="25" viewBox="0 0 24 24">
            <path fill="red" d="M12 17q.425 0 .713-.288T13 16q0-.425-.288-.713T12 15q-.425 0-.713.288T11 16q0 .425.288.713T12 17Zm-1-4h2V7h-2v6Zm1 9q-2.075 0-3.9-.788t-3.175-2.137q-1.35-1.35-2.137-3.175T2 12q0-2.075.788-3.9t2.137-3.175q1.35-1.35 3.175-2.137T12 2q2.075 0 3.9.788t3.175 2.137q1.35 1.35 2.138 3.175T22 12q0 2.075-.788 3.9t-2.137 3.175q-1.35 1.35-3.175 2.138T12 22Zm0-2q3.35 0 5.675-2.325T20 12q0-3.35-2.325-5.675T12 4Q8.65 4 6.325 6.325T4 12q0 3.35 2.325 5.675T12 20Zm0-8Z"/>
        </svg>
        <p>It seems like the connection is lost...</p>
    </div>
```

_Dit stuk heeft Cathelijne gedaan:_

We hebben UI states gemaakt voor wanneer de chat leeg is en wanneer de connectie verbreekt.De error state staat standaart op `display: none`. Wanneer er iets misgaat met de verbinding, wordt deze op `display: flex` gezet (zo is deze gestyled). Deze state is gestyled om over alle berichten heen te gaan. Als de verbinding weer terug is dan krijgt de error state weer een `display: none`.

```js
ioServer.io.on("error", (error) => {
  errorState.style.display = "flex"
})

ioServer.io.on("reconnect_attempt", (attempt) => {
  errorState.style.display = "flex"
  console.log("attempting reconnection")
})

ioServer.io.on("reconnect", (attempt) => {
  errorState.style.display = "none"
})
```

## Chatbot
_Dit stuk heeft Celine gedaan:_

Om de chatbot wat makkelijker te kunnen maken, hebben we ervoor gekozen om de 'manage' pagina hiervoor te gebruiken. Hier stond verder namelijk nog geen content in. De chatbot heeft de volgende structuur in de ejs partial:

``` html
<article class="chatbot-frame">

    <header>
        <div>
            <svg>
            <h2>
        </div>
        <button class="chatbot-close-btn">
            <svg>
        </button>
    </header>
 
    <ul>
        <li class="empty cody">Hello, my name is Cody. How can I assist you today?</li>
    </ul>

    <form>
        <input type="text" autocomplete="off" placeholder="...">
        <button type="submit" class="send-message-button" aria-label="Send message">
            <svg>
        </button>
    </form>

</article>
```

Nadat de chat functie werkte, ben ik aan de slag gegaan met de styling. Ik heb ervoor gezorgd dat de chatbot eruit ziet als een pop-up. Deze komt rechts onderin de hoek, maar is niet te verplaatsen door te slepen met de muis. Ik heb zoveel mogelijk het design gevolgd wat ik had gemaakt in figma. Dit is redelijk goed gelukt. Het is alleen niet gelukt om icons bij de berichten te plaatsen omdat ik geen tijd meer had.

Het vlak met berichten (de `<ul>`) heeft een `overflow-y: scroll` zodat berichten niet buiten beeld vallen. Verder heb ik de `<li>` zo gestyled dat het lijkt alsof het tekstballonnetjes zijn. Dit heb ik gedaan door 1 hoek geen `border-radius` mee te geven. Doordat een `<li>` de class 'cody' of 'user' meekreeg, kon ik hier ook mee spelen. Zo komen berichten van 'user' meer aan de rechterkant en van 'cody' aan de linkerkant.

``` css
.cody {
    align-self: flex-start;
    margin-right: 2rem;
    border-radius: 1rem 1rem 1rem 0;
}

.user {
    align-self: flex-end;
    margin-left: 2rem;
    border-radius: 1rem 1rem 0 1rem;
}
```

# Integreren
We hebben 2 keer een pull-request gemaakt omdat we de chatbot niet in 'main' maar in een 'branch' hebben gemaakt. We hebben eerst een pull-request gedaan op github, daarna hebben we via github desktop de conflicts geprobeerd te openen in visual studio code, maar dat lukte niet. Dus toen hebben we via  github het merge conflict geopend en hebben we daar de verkeerde opties verwijdert en zo de conflicts opgelost. Daarna hebben we hem gepulled. 

<img src="https://github.com/CathelijneVisser/CTC-A-chatbot/assets/112859814/fc0965f3-3a30-4ad4-b92d-0ee93ed50211" alt="" width=75%>

Wij hebben onze website live gezet via Adaptable. We hebben veel problemen gehad met websites live zetten. We hadden zowel Railway als Adaptable geprobeerd maar in beide programma’s lukte het ons niet om het live te krijgen. Uiteindelijk zijn we erachter gekomen dat het probleem een `error 503` was en dat dat kwam door dat Adaptable een oudere versie van node gebruikt die geen `fetch` ondersteunt. We hebben gebruik gemaakt van een library (`npm install node fetch`) om ervoor te zorgen dat we wel fetch kunnen gebruiken.  

<img src="https://github.com/CathelijneVisser/CTC-A-chatbot/assets/112855711/19b86c51-74e8-4149-9b2d-6804ceccb37f" alt="" width=75%>

# Testen
_Dit stuk heeft Celine gedaan:_

Zoals bij elk project, testen we onze website. Los van het continu testen terwijl we aan het bouwen zijn, heb ik ook nog een accessibility en performance test gedaan via Lighthouse. Aangezien eerdere versies van deze website al vaker zijn getest, verwacht ik niet veel gekke dingen.

## Accessibility
In ons project besteden wij veel aandacht aan accessibility. Hierdoor hebben we ook altijd wel een hoge score:

<img src="https://github.com/CathelijneVisser/CTC-A-chatbot/assets/112859814/2da1d7d8-df11-41e8-8033-22dfb753bbb0" alt="" width=400px>

Tijdens het 'tabben' door de pagina, kwam ik er achter dat de focus niet meteen op de chatbot gaat zodra je deze hebt geopend. Ik weet niet hoe ik dat moet oplossen en daar heb ik nu ook niet meer genoeg tijd voor. Wie weet kan dit in een later project worden opgelost.

## Performance
We zijn nog niet zo lang bezig met performance. Ons vorige project had een redelijk goede score. Deze keer was de score iets lager:

<img src="https://github.com/CathelijneVisser/CTC-A-chatbot/assets/112859814/7cf5022e-5087-45e3-a381-8ab857530eab" alt="" width=400px>

Ik heb naar de meldingen gekeken en kwam er achter dat adaptable ervoor zorgt dat het langer duurt voordat de pagina geladen is. Hier hebben wij volgens mij zelf geen invloed op. De melding van de afbeeldingen een grootte geven hebben we al eerder gehad, maar deze blijft staan ondanks dat we een `width` en `height` aan afbeeldingen hebben meegegeven in de ejs bestanden .

<img src="https://github.com/CathelijneVisser/CTC-A-chatbot/assets/112859814/e6fa9cb1-bdf6-4866-8faf-8e1921c8e9b6" alt="" width=400px>