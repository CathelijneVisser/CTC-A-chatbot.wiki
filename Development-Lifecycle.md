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
Om een beter beeld te krijgen van hoe de chatbot eruit komt te zien, hebben we deze in Figma gemaakt.

<img src="https://github.com/CathelijneVisser/CTC-A-chatbot/assets/112859814/341a62e7-ac06-4976-962b-e973755ef243" alt="" width="800px">

Ook hebben we de verschillende states gemaakt:

<img src="https://github.com/CathelijneVisser/CTC-A-chatbot/assets/112859814/d5dd28b5-0f1a-47f6-be72-6cb584c60675" alt="">

## Activity diagram


# Bouwen

## Socket.io

Wij hebben een chatroom gebouwd waarin de user een bericht verstuurt dat bericht komt te voor schijn op de site en gaat naar de server waar na de server het bericht naar AI stuurt en dan wat de AI antwoordt weer naar de user stuurt. We zijn begonnen met een formulier maken waar de user een bericht in kan typen. We hebben toen via npm install socket.io geïnstalleerd. Dan importeer ik server van socket.io. Toen hebben we in de server een history let aangemaakt. Daarna hebben we gezorgd dat als er een connectie gemaakt wordt de history opgehaald wordt en naar de client word verzonden. Dan als er een message binnenkomt zetten we die in de history. En wanneer de AI heeft geantwoord dan sturen we die met een client emit naar de user die de vraag heeft gestuurd.  

Client side vangen we eerst de submit van het formulier op en zorgen we dat die niet de niet verstuurd. We kijken over er iets in de input staat en als dat het geval is kijken we naar wat dat dan is en dat sturen we meteen naar de functie die een li creëert met een p erin om het bericht te laten zien. We  geven de functie de role user mee zodat die class op het li kan komen. Daarna legen we de input en sturen we de input door naar de server.   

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

Wij zijn begonnen de library openai instaleren en importeren. Daarna hebben we een API KEY aangevraagd voor de openai die gebruiken we om de ai te configuren. We roepen de AI aan en geef de AI al bericht de history waar de message van de user in zit. Dan wachten we op de response en die zetten we in de history en die sturen we door naar de client met de role assistant. 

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

We hebben UI states gemaakt voor wanneer de chat leeg is en wanneer de connectie verbreekt. Dus we hebben een empty en een error state. De empty state is een li die gestyled is alsof het een bericht van de AI is. De error state staat standaart op display none. Wanneer er iets misgaat met de verbinding wordt die op display inline gezet. Hij is gestyled om over alle berichten heen te gaan. Als de verbinding weer terug is dan krijgt de error state weer een display none.

```js
ioServer.io.on("error", (error) => {
  errorState.style.display = "inline"
})

ioServer.io.on("reconnect_attempt", (attempt) => {
  errorState.style.display = "inline"
  console.log("attempting reconnection")
})

ioServer.io.on("reconnect", (attempt) => {
  errorState.style.display = "none"
})
```

## Chatbot

# Integreren

Omdat wij geen chatroom nodig hebben maar een chatbot gaan maken hebben wij geen pull request gemaakt maar in plaats daar van zijn wij op nieuw begonnen met een chatroom maken.  

Wel hebben we 2 keer een merge request gemaakt omdat wij de chatbot niet in de main maar in een branch hebben gemaakt. We hebben eerst een merge request gedaan op github daarna hebben we via github desktop de merge conflicts geprobeerd te openen in visual studio code maar dat lukte niet. Dus toen hebben we via  github de merge conflict geopend en hebben we daar de verkeerde opties verwijdert en zo de merge conflicts opgelost. Daarna hebben we hem gemerged.  

Wij hebben onze website live gezet via Adaptable. We hebben veel problemen gehad met websites live zetten. We hadden zowel Railway als Adaptable geprobeerd maar in beide programma’s lukte het ons niet om het live te krijgen. Uiteindelijk zijn we erachter gekomen dat het probleem een error 503 was en dat dat kwam door dat Adaptable een oudere versie van node gebruikt die geen fetch ondersteunt. We hebben gebruik gemaakt van een library om ervoor te zorgen dat we wel fetch kunnen gebruiken.  

<img src="https://github.com/CathelijneVisser/CTC-A-chatbot/assets/112855711/19b86c51-74e8-4149-9b2d-6804ceccb37f" alt="">


# Testen
