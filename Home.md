ESERCIZIO CREAZIONE THREAD


Bisognava realizzare 2 classi che estendevano la classe Thread.
Nella prima Classe "Hi" bisognava scrivere 10 volte "Hi" sullo schermo.
Nella seconda Classe "Hello" bisognava scrivere 10 volte "Hello sullo schermo.
Infine la terza Classe "HiHello" che avvia i due "threads" uno per "Hi" e uno per "Hello".  La specifica implementazione dei thread e dei processi dipende dal sistema operativo, ma in generale un thread è contenuto all'interno di un processo e diversi thread contenuti nello stesso processo condividono alcune risorse, lo spazio d'indirizzamento del processo, mentre processi differenti non condividono le loro risorse. 
Successivamente realizzare 1 classe che estende la classe Thread:
    • Classe "Say" che scrive 10 volte la stringa che gli viene passata come parametro ("cosaDire")
    • Classe "CiaoHiHello" che avvia 3 threads usando sempre la classe "Say"
Questo esercizio vuole sottolineare che si possono creare più threads usando la stessa classe.
