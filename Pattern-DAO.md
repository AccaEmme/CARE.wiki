# Pattern DAO 
In informatica, nell'ambito della programmazione Web, il _**DAO**_ (_Data Access Object_) è un **pattern** architetturale per la gestione della persistenza: si tratta fondamentalmente di una **classe** con relativi **metodi** che rappresenta un'entità tabellare di un **RDBMS** (relational database management system).
Il vantaggio relativo all'uso del DAO è dunque il mantenimento di una rigida separazione tra le componenti di un'applicazione, le quali potrebbero essere il "Modello" e il "Controllo" in un'applicazione basata sul paradigma MVC.

---
Una classe `DAO` viene strutturata nel seguente modo:
![bloodbag dao](https://i.imgur.com/LS3mzLw.png)

Per prima cosa, la classe viene `Taggata`, in modo da definire a priori le sue peculiarità:

- `@Entity` : La classe rappresenta un'entità, di conseguenza deve essere salvata all'interno del database sotto forma di tabella.
- `@Table (name = "bloodbags")` : Questo tag serve a rinominare la tabella nel database; il nome di default sarebbe `blood_bag_dao`.

Inoltre, anche le variabili d'istanza vengono opportunamente taggate:

- `@Id` : la variabile rappresenta l'identificativo della tabella.
- `@Column` : possiamo usare `unique` e `nullable` per specificare se una determinata variabile può assumere valore `NULL` o meno, oppure se la variabile deve essere `unica` (unique).

---
La classe DAO permette quindi di **modellare** un'entità. 
Abbiamo però anche il bisogno di gestire, aggiornare ed aggiungere al database elementi del tipo voluto.
Per svolgere questo compito utilizziamo una classe `Controller`:
![controller](https://i.imgur.com/3xlVV6r.png)
Questa classe utilizza un oggetto di tipo `Repository` per effettuare le varie `queries` sul database:
![repository](https://i.imgur.com/pbRkFlC.png)
La classe `BloodBagRepository` non è altro che un'interfaccia, utilizzata per decidere quali metodi la classe `BloodBagController` può utilizzare.

---
Nella classe `BloodBagController` troviamo tutti i metodi utilizzati dal sistema per comunicare all'esterno:
![filter](https://i.imgur.com/nqigjSG.png)
Il metodo riportato permette, tramite un' HTTP Request, di trovare tutte le sacche di sangue aventi un determinato `gruppo stato`.

---
Possiamo quindi inviare un'HTTP Request (per la dimostrazione usiamo Postman) :
![postman](https://i.imgur.com/d537Jvz.png)
Riceveremo come risposta un `Body` contenente una lista (`Iterable<>`) di BloodBags.