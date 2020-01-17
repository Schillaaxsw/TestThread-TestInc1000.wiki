Creazione di due Thread

Consegna esercizio

Creazione di due Thread: L'obiettivo è realizzare due classi che estendono la classe Thread, la classe Hi e la classe Hello. Il metodo "run" di entrambe le classi stampano 10 volte, rispettivamente, "Hi" ed "Hello", ma quando vengono eseguiti i due thread nel main si può notare che le due parole vengono stampate casualmente e non in ordine; e non è detto che un thread termini la sua esecuzione prima dell'inizio dell'altro thread.

Spiegazione risultati
Si può notare che effettivamente vengono stampate le due parole, ma in modo casuale e disordinato;e non è detto che termini l'esecuzione di un thread prima che incominci l'altro

Creazione di più Thread con una sola classe
Consegna esercizio
Classe Say che scrive 10 volte la stringa che gli viene passata come parametro (cosaDire) Classe CiaoHiHello che avvia 3 threads usando sempre la classe Say una per dire Ciao una per dire Hi e una per dire Hello Questo esercizio vuole sottolineare che si possono crare più threads usando la stessa classe

Spiegazione risultati
Questo esercizio mostra che si possono creare più thread con una sola classe. Tuttavia, l'ordine e il tempo di esecuzione sono lo stesso indefiniti.

Conflitto tra thread
Consegna esercizio
1.Realizzare 1 classe che estende la classe Thread - classe Inc1000 al cui interno possiede una variabile STATIC (count) e che esegua un ciclo for che incrementi la variabile (count = count +1) 1000 volte. (Nota Bene: inserire tra un incremento e il successivo un intervallo di 1ms usando la seguente instruzione: Thread.sleep(1);) - classe TestInc1000 che avvia 2 thread usando la classe Inc1000 e quindi stampi il risultato su schermo. Nota Bene: Per accedere alla variabile count posso usare la seguente sintassi: inc1000.count... per quale motivo? Questo esercizio vuole mostrare che anche main viene eseguito in un thread e può terminare prima degli altri threads che avvia.

dare spiegazione del motivo che posso accedere alla variabile count usando il nome della classe invece del nome dell'oggetto. dare spiegazione del risultato ottenuto

2.Modificare il main dell'esercizio 1 per aspettare che i 2 threads avviati terminino prima di stampare su schermo il risultato. Questo esercizio vuole mostrare il verificarsi dei conflitti durante l'accesso alla variabile condivisa.

dare spiegazione del risultato ottenuto

3.Modificare il codice per eliminare il conflitto tra i 2 threads

usare la parola chiave syncronized con il metodo inc1() che esegue l'incremento di 1. dare la spiegazione teorica del risultato ottenuto

Spiegazioni risultati
Si può accedere alla variabile count grazie al nome della classe proprio perché è una variabile "static" o di classe, cioè una variabile che viene creata quando viene creato la classe ed è comune per tutti gli oggetti della classe. Essendo il main anch'esso un thread, i due thread da noi creati non riescono a finire l'esecuzione perché il main stamperà il risultato prima, per questo motivo il risultato sarà un numero di valore quasi pari a 0. Nella seconda parte dell'esercizio abbiamo messo nel main il comando join() per permettere ai due thread di poter ultimare il loro compito. Dopo aver fatto ciò possiamo notare che i due thread arriveranno ad un numero tra 1000 e 2000, questo perché avvengono dei conflitti tra i due thread. Ad esempio magari il primo ha letto il numero nella variabile count, l'ha incrementato e prima di poterlo scrivere il turno passa al secondo thread. Il secondo legge lo stesso numero che ha letto il primo e anche lui lo incrementa ma questa volta lo scrive e passa il turno. A questo punto il primo thread scrive lo stesso numero che aveva già scritto il secondo thread. Per evitare che questo accada individuiamo l'operazione critica e la mettiamo in un metodo synchronized. Questo comando serve per far finire sì o sì l'operazione senza che possa cambiare il turno.