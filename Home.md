ESERCIZIO CREAZIONE THREAD


Bisognava realizzare 2 classi che estendevano la classe Thread.
Nella prima Classe "Hi" bisognava scrivere 10 volte "Hi" sullo schermo.
Nella seconda Classe "Hello" bisognava scrivere 10 volte "Hello sullo schermo.
Infine la terza Classe "HiHello" che avvia i due threads uno per "Hi" e uno per "Hello".  La specifica implementazione dei thread e dei processi dipende dal sistema operativo, ma in generale un thread è contenuto all'interno di un processo e diversi thread contenuti nello stesso processo condividono alcune risorse, lo spazio d'indirizzamento del processo, mentre processi differenti non condividono le loro risorse. 
Successivamente realizzare 1 classe che estende la classe Thread:
    Classe "Say" che scrive 10 volte la stringa che gli viene passata come parametro ("cosaDire")
    Classe "CiaoHiHello" che avvia 3 threads usando sempre la classe "Say"
Questo esercizio vuole sottolineare che si possono creare più threads usando la stessa classe.
Realizzare 1 classe che estende la classe Thread - classe Inc1000 al cui interno possiede una variabile STATIC (count) e che esegua un ciclo for che incrementi la variabile (count = count +1) 1000 volte. classe TestInc1000 che avvia 2 thread usando la classe Inc1000 e quindi stampi il risultato su schermo. Nota Bene: Per accedere alla variabile count posso usare la seguente sintassi: inc1000.count... per quale motivo? Questo esercizio vuole mostrare che anche main viene eseguito in un thread e può terminare prima degli altri threads che avvia.
dare spiegazione del motivo che posso accedere alla variabile count usando il nome della classe invece del nome dell'oggetto.
dare spiegazione del risultato ottenuto
Modificare il main dell'esercizio 1 per aspettare che i 2 threads avviati terminino prima di stampare su schermo il risultato. Questo esercizio vuole mostrare il verificarsi dei conflitti durante l'accesso alla variabile condivisa.
dare spiegazione del risultato ottenuto
Modificare il codice per eliminare il conflitto tra i 2 threads
usare la parola chiave syncronized con il metodo inc1() che esegue l'incremento di 1.
dare la spiegazione teorica del risultato ottenuto