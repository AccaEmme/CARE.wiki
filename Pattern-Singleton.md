## Pattern Singleton
Il singleton è un design pattern creazionale che ha lo scopo di garantire che di una determinata classe venga creata _una e una sola_ istanza, e di fornire un punto di accesso globale a tale istanza.
Serve principalmente a separare la **parte applicativa** dalla **persistenza dei dati**, ed il vantaggio sta nel non dover ridefinire i metodi come `delete()`, `put()`; 
possiamo quindi passare da un database `SQL` ad un altro database `relazionale`.

---
### Perché non usare anche in questo caso il pattern DAO ?
Essendo **MongoDB** un database `non relazionale`, abbiamo preferito sfruttare la sua peculiarità dell'avere **dati non strutturati**, feature che, usando il **DAO**, non avremmo potuto utilizzare.

---
### Implementazione
![singleton](https://i.imgur.com/na6yuSQ.png)
L'implementazione di base è molto semplice: l'obbiettivo è quello di avere una singola istanza della nostra classe, quindi poniamo le condizioni adatte per ottenere il risultato voluto.
- Facciamo in modo che il costruttore della classe sia privato, quindi accessibile solo dall'interno della classe stessa.
- Definiamo un metodo statico che ci permetta di invocare il costruttore; questo metodo ogni volta che viene invocato effettua un controllo, verificando che l'istanza della classe sia `NULL` (se così non fosse vorrebbe dire che esiste già un'istanza della classe).

---