# Socket.io
Om de chat mogelijk te maken heb ik socket.io moeten gebruiken. Deze heb ik met npm eerst geïnstalleerd. Hieronder is de code.
``` javascript
import * as path from 'path'

import { Server } from 'socket.io'
import { createServer } from 'http'
import express from 'express'

const app = express()
const http = createServer(app)
const io = new Server(http)
const port = process.env.PORT || 4242
// const apiUrl = 'https://whois.fdnd.nl/api/v1/squad?id=cldcspecf0z0o0bw59l8bwqim'

const historySize = 50

let history = []
let membersLoaded = false
let htmlMemberList = null

// Serveer client-side bestanden
app.use(express.static(path.resolve('public')))

io.on('connection', (socket) => {
  // Log de connectie naar console
  console.log('a user connected')
  // Stuur de historie door, let op: luister op socket, emit op io!
  io.emit('history', history)

  // Luister naar een message van een gebruiker
  socket.on('message', (message) => {
    // Check de maximum lengte van de historie
    while (history.length > historySize) {
      history.shift()
    }
    // Voeg het toe aan de historie
    history.push(message)
    // Verstuur het bericht naar alle clients
    io.emit('message', message)
  })

  // Luister naar een disconnect van een gebruiker
  socket.on('disconnect', () => {
    console.log('user disconnected')
  })
})
```

# HTML Opmaak
Ik heb in de html een gebruik gemaakt van een form op comments te kunnen versturen en een ul om de comments in een lijst te zetten.
``` html
  <main>
    <section class="chat">
      <section class="title">
        <h1>Visual Thinking</h1>
      </section>
      <ul></ul>
      <form>
        <input type="text" autocomplete="off" placeholder="Schrijf een comment...">
        <button><span>Send</span></button>
      </form>
    </section>
  </main>
```

# Javascript
Door middel van de volgende javascript heb ik de berichten kunnen doorsturen naar de server waar ze opgeslagen werden
``` javascript
let socket = io()
let messages = document.querySelector('section ul')
let input = document.querySelector('input')

document.querySelector('form').addEventListener('submit', (event) => {
  event.preventDefault()
  if (input.value) {
    socket.emit('message', input.value)
    input.value = ''
  }
})

socket.on('message', (message) => {
  addMessage(message)
})

socket.on('whatever', (message) => {
  addMessage(message)
})

socket.on('history', (history) => {
  history.forEach((message) => {
    addMessage(message)
  })
})

function addMessage(message) {
  messages.appendChild(Object.assign(document.createElement('li'), { textContent: message }))
  messages.scrollTop = messages.scrollHeight
}

```