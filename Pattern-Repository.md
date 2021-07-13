# Pattern Repository

Il **Pattern Repository** implementa la separazione dei concetti tramite l'astrazione dei dati persistenti nella nostra applicazione. 
Il livello di accesso ai dati in genere contiene codice e metodi **specifici** per l'archiviazione per operare sui dati da e verso l'archivio dati.

---
Utilizziamo questo pattern in stretta relazione al [Pattern DAO](https://github.com/AccaEmme/CARE/wiki/Pattern-DAO), per via del fatto che abbiamo bisogno di `modulare` i metodi consentiti ad un determinato `Controller`.

---
L' **interfaccia** utilizzata per dichiarare i **metodi** utilizzati dal rispettivo **Controller** è la seguente:
![interfaccia](https://i.imgur.com/E1wygMA.png)
