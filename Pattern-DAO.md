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

