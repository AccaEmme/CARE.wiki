
## Peer to Peer 
Nelle telecomunicazioni **peer to peer** indica un modello di architettura logica di rete informatica in cui i nodi non sono gerarchizzati unicamente sotto forma di **client** o **server** fissi, ma anche sotto forma di _nodi equivalenti_ o 'paritari' (_peer_), potendo fungere al contempo da client e server verso gli altri nodi terminali **host** della rete.

Il modello di architettura peer to peer può portare molti vantaggi se utilizzato in un sistema dove la comunicazione deve sempre essere garantita. 
Se da una parte l'architettura **client-server** può avere serie difficoltà in caso di malfunzionamento del server centrale, l'architettura **peer to peer** non soffre dello stesso problema.

<img src="https://i.imgur.com/GG4buYj.jpg"  width="400" height="400" />

Nel caso del **peer to peer** ogni nodo può fungere sia da client che da server, potendo quindi sempre essere in comunicazione con gli altri nodi collegati.

---
### Implementazione Java
Per capire come viene implementato il p2p nel sistema **CARE**, la prima cosa da capire è come vengono inviate le richieste al sistema stesso.
Per comunicare col sistema ci avvaliamo delle cosiddette **HTTP Requests** :


<img src="https://i.imgur.com/s6odugs.png"  width="596" height="336" />

Un'HTTP request non è altro che un modo per comunicare con il codice java, che ci permette di "triggerare" una porzione di codice ed eseguirla. La porzione di codice riportata sopra, non fa altro che effettuare una **query SQL** al database locale, alla ricerca di tutte le richieste presenti.

---

Per poter effettuare una richiesta ad un nodo remoto, non serve altro essere a conoscenza del seriale della sacca che si vuole richiedere. Tutto ciò che si deve fare è effettuare una HTTP request specificando il seriale della sacca ed il nodo dal quale si vuole richiedere quest'ultima:
![remote add](https://i.imgur.com/PSmKi9o.png)

Il seriale della richiesta viene specificato nel body della HTTP request: 

<img src="https://i.imgur.com/OnYbJ0u.png"  width="620" height="336" />

Notiamo però che nel metodo `addp2pRequestRemote` viene utilizzata la classe `P2PManager`.
Questa classe serve per poter inviare delle HTTP Requests lato java, in modo da poter eseguire una request su un computer remoto, specificando l'indirizzo.

---
L'indirizzo viene ricavato a partire dal `nodeID`: 
Attraverso una `Routing Table` possiamo mappare ogni `nodeID` ad un indirizzo: 

<img src="https://i.imgur.com/JPkbOBA.png"  width="620" height="336" />

In questo caso siamo in un contesto **locale**, ma qualora il committente lo volesse, gli indirizzi locali potrebbero essere modificati con degli indirizzi pubblici statici, per poter accedervi da una qualsiasi parte del mondo.

---
La richiesta viene quindi inviata attraverso il `P2PManager`, più precisamente attraverso il metodo:
![sendget](https://i.imgur.com/zNBay7v.png)
Questo metodo non fa altro che inviare, all'indirizzo specificato nel costruttore, una richiesta HTTP di tipo **GET**, che viene interpretata dal sistema CARE del nodo remoto, inviando una risposta, sotto forma di `JSON Body` o, in caso di più elementi, sotto forma di `JSON Array`.
Nel caso l'HTTP Request dovesse non contenere un body di risposta, il metodo ritorna `NULL`.

Così facendo viene quindi inviata una richiesta al nodo remoto, che potrà essere accettata o rifiutata.

---
### Accettare una richiesta
Per poter accettare una richiesta il meccanismo lato software è molto simile:
la richiesta viene accettata tramite una HTTP Request locale:
come prima cosa, viene ricercata all'interno del database locale la richiesta avente il seriale richiesto.
![accept](https://i.imgur.com/LEN41fe.png)
Successivamente, vengono effettuati dei controlli preliminari sulla richiesta.
![controlli](https://i.imgur.com/ueQQj9h.png)
Se tutti i controlli hanno successo, avvengono in ordine le seguenti operazioni:

- Lo stato della richiesta (`locale`) viene aggiornato con `Transfered`.
- Viene inviata lato java una HTTP Request in locale, con lo scopo di ricevere la sacca di sangue avente il dato seriale.
- Questa sacca viene trasformata in un `Body` di tipo `JSON`, che viene utilizzato per eseguire una HTTP Request remota sul computer richiedente.
- La richiesta remota eseguita è una semplice richiesta di `ADD`, dove la sacca passata come `HTTP Body` viene aggiunta al database remoto.
- L'HTTP Request è l'ultima operazione eseguita, e se eseguita correttamente, ritorna un `Body` contenente le specifiche della sacca inviata.
 
![azioni](https://i.imgur.com/WZpzcL9.png)

---
Dobbiamo prestare attenzione, però, allo stato della sacca salvata nel database remoto:
![receiving](https://i.imgur.com/7V1hpX3.png)
In questo caso, la sacca viene segnata come `in arrivo` perché la sacca è stata effettivamente spedita, ma non è realmente ancora arrivata al nodo richiedente; quindi, qualora la si volesse usare non sarebbe possibile.
La sacca verrà finalmente cambiata di stato nel momento in cui arriverà effettivamente al nodo richiedente, attraverso il metodo:
![import](https://i.imgur.com/RVPzCTk.png)

Con questo metodo, Lo `Store Manager` del nodo richiedente potrà scannerizzare tramite **QR Code**, o scrivere manualmente, il serial della sacca ricevuta, ed aggiungerla al database locale,
In realtà, la sacca, come abbiamo visto, è già presente nel DB locale, quindi l'unica operazione da effettuare sarà quella di **cambiamento di stato**, da `in arrivo` a `disponibile`.