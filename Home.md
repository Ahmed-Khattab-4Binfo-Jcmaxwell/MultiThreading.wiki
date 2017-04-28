Ciò che ho imparato (concetti) in questa esperienza (Esercizio1):

In informatica THREAD e' è una suddivisione di un processo in due o più filoni che lavorando insieme e gestiti dal main portano alla costruzione del programma.

I Thread contengono un oggetto appartenente a una classe RUNNABLE;

I Thread possono essere eseguiti, interrotti e avviati sia singolarmente che tutti insieme;

Possono essere inviati dati (paramentri) all'interno del costruttore della classe RUNNABLE;

Anche il main può oppure è un Thread quindi può essere terminato prima di far finire tutti gli altri thread;

per generare un tempo Random tra due numeri è necessarioscrivere:

 int casuale=tempoIniziale+(int)(Math.random()*tempoFinale);

in questo caso:
```
 int casuale=100+(int)(Math.random()*300); 
```
il quale genera un numero random tra 100 e 300, successivamente è necessario effettuare un controllo:

```
 try {

                TimeUnit.MILLISECONDS.sleep(casuale);

            }
```

che verrà seguito da un controllo e se necessario verranno gestite le eccezioni.