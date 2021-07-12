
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

Per poter effettuare una richiesta ad un nodo remoto, non serve altro essere a conoscenza del seriale della sacca che si vuole richiedere. Tutto ciò che si deve fare è effettuare una HTTP request specificando il seriale della sacca ed il nodo dal quale si vuole richiedere quest'ultima