IN QUESTO TERZO PROGETTO ABBIAMO INTRODOTTO I SEGUENTI CONCETTI:

Il monitor permette di aggiungere alla definizione di tipo di dati astratto
una specifica della sincronizzazione fra i threads per mezzo
dell’invocazione dei seguenti metodi:

- **wait()**: tale metodo rilascia il lock sull'oggetto e
sospende il thread che lo invoca in attesa di una notifica.

- **notify()**: tale metodo risveglia un thread scelto casualmente tra
quelli sospesi(ovvero in stato di wait()) sull'oggetto in attesa di notifica. Il thread risvegliato
compete per acquisire il lock sull'oggetto.

- **notifyAll()**: tale metodo risveglia tutti i thread sospesi (in stato di wait()) sull'oggetto in
attesa di notifica. I thread risvegliati competono per acquisire il lock
sull'oggetto.

-**Enum**: sono variabili enumerative, le quali possiedono valori costanti dichiarati in una classe,assegnati in fase di dichiarazione,esse vengono usate per assumere un insieme limitato di valori.

Tali metodi wait(), notify() e notifyAll() devono essere invocati dall'interno
di un metodo o blocco sincronizzato