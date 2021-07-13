## Pattern Enumerator
Durante il progetto, abbiamo sentito il bisogno di avere un **pattern** di programmazione generale associato a `String`, o un qualsiasi oggetto di quel tipo.
Grazie alle classi di `Enum`, possiamo definire una serie di `Stringhe` default, in modo da poterle utilizzare tra le varie classi, e soprattutto, limitare i vari valori che una determinata stringa può assumere.

---
Nel progetto, utilizziamo `Enum` in diverse occasioni:
![enum1](https://i.imgur.com/2qtZAMq.png)
In questo caso, abbiamo definito gli unici valori che un **gruppo sanguigno** può assumere. 
Definendo una classe `Enum per i gruppi sanguigni`, _obblighiamo_ il programmatore (o utente) ad utilizzare **solo** i valori preimpostati.

---
### Non solo una lista di stringhe
Con la classe **Enum** possiamo anche **mappare** degli elementi:
![map](https://i.imgur.com/fmEVjJ1.png)
In questo modo, possiamo definire una **Mappa** `chiave-valore`:

- **Chiave** : Gruppo sanguigno definito dalla classe enum.
-  **Valore** : Lista di gruppo sanguigni definiti dalla classe enum.

Grazie alla **Mappa**, con un semplice metodo possiamo fornire un `Gruppo sanguigno` e ricevere tutti i gruppi a cui il dato gruppo **può donare**.

---
Ovviamente, lo stesso discorso vale anche per capire da quali `gruppi sanguigni` un determinato **gruppo** può ricevere: 
![can receive from](https://i.imgur.com/XtVLsOW.png)
Utilizziamo l'Enum anche per modellare aspetti degli `Users`:
![user roles](https://i.imgur.com/wLNwSPC.png)

- Per modellare i **Ruoli** degli users.

![user states](https://i.imgur.com/sAJWEcU.png)

- Per modellare gli **Stati** degli users.

---

### Quando l'Enum non basta
Avevamo iniziato ad implementare un altro esempio di classe Enum, molto simile alla precedente:
![enum routing](https://i.imgur.com/QzdgjZq.png)
Questa classe doveva essere utilizzata per la definizione di una routing table, in modo da poter comunicare in modo remoto con gli altri nodi, ma abbiamo preferito un approccio più dinamico tramite un file **XML** :
![routing table](https://i.imgur.com/JPkbOBA.png)
