
### RELAZIONE TECNICA PROGETTO

1. Introduzione <br>
1.1 Propositi <br>
1.2 Obiettivi <br>
1.3 Riferimenti <br>
1.4 Panoramica <br>
1. Descrizione generale <br>
2.1 Funzionalità del prodotto <br>
2.2 Caratteristiche utente <br>
2.3 Vincoli generali <br>
2.4 Assunzioni e dipendenze <br>
1. Requisiti specifici <br>
3.1 Requisiti di interfaccia esterna <br> 
&nbsp;&nbsp;&nbsp;&nbsp;  3.1.1 Interfaccia utente <br> 
&nbsp;&nbsp;&nbsp;&nbsp; 3.1.2 Interfaccia hardware <br> 
&nbsp;&nbsp;&nbsp;&nbsp;  3.1.3 Interfaccia software <br> 
3.2 Requisiti funzionali <br> 
   &nbsp;&nbsp;&nbsp;&nbsp;3.2.1 Inserimento di un nuovo todo <br> 
   &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; 3.2.1.1 Introduzione <br> 
   &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; 3.2.1.2 Input <br> 
   &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; 3.2.1.3 Elaborazione <br> 
   &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; 3.2.1.4 Output <br> 
   &nbsp;&nbsp;&nbsp;&nbsp;3.2.2 Cancellazione di un todo <br> 
   &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; 3.2.2.1 Introduzione <br> 
   &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; 3.2.2.2 Input <br> 
   &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; 3.2.2.3 Elaborazione <br> 
   &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; 3.2.2.4 Output <br> 
3.3 Requisiti di prestazione <br> 
3.4 Vincoli di progetto

***

1. Introduzione <br>
1.1 Propositi <br>
Il proposito di questo documento è quello di specificare i requisiti della nostra applicazione "TodoList" per facilitarne la comprensione. Questo documento è redatto seguendo le indicazioni contenute nel documento “IEEE Recommended Practice for Software Requirements Specifications” avente riferimento IEEE Std 830-1993 (Revision of IEEE Std 830-1984).

	1.2 Obiettivi <br>
	Si desidera fornire un servizio che permetta di gestire i Todo.

	1.3 Riferimenti <br>
	Nessuno.

	1.4 Panoramica <br>
	Il servizio che forniamo deve permettere all'utente di inserire i Todo, visualizzarli 				eliminarli e salvarli.


2.&nbsp;Descrizione generale <br>
&nbsp;&nbsp; 2.1 Funzionalità del prodotto <br>
&nbsp;&nbsp; &nbsp;&nbsp; &nbsp;&nbsp; L'applicazione "TodoList" deve : <br>
&nbsp;&nbsp; &nbsp;&nbsp; &nbsp;&nbsp; - permettere all'utente di inserire un nuovo todo; <br>
&nbsp;&nbsp; &nbsp;&nbsp; &nbsp;&nbsp; - permettere all'utente di eliminare un todo; <br>
&nbsp;&nbsp; &nbsp;&nbsp; &nbsp;&nbsp; - permettere all'utente di visualizzare i todo inseriti; <br>
&nbsp;&nbsp; &nbsp;&nbsp; &nbsp;&nbsp; - permettere all'utente di salvare i todo. <br>
&nbsp;&nbsp; &nbsp;&nbsp; &nbsp;&nbsp; - permettere all'utente di modificare i todo. <br>
 

&nbsp;&nbsp; 2.2 Caratteristiche utente <br>
&nbsp;&nbsp; L’utente dell’applicazione non deve avere particolari abilità in campo informatico, deve sapersi &nbsp;&nbsp;&nbsp;muoversi all’interno di una pagina web.

&nbsp;&nbsp; 2.3 Vincoli generali <br>
&nbsp;&nbsp; Nessuno

&nbsp;&nbsp; 2.4 Assunzioni e dipendenze  
&nbsp;&nbsp; L’applicazione “TodoList” dovrà essere utilizzata su macchine dotate di un browser. 

3.&nbsp;Requisiti specifici <br>
&nbsp;&nbsp; 3.1 Requisiti di interfaccia esterna <br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; 3.1.1 Interfaccia utente <br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; L’applicazione “TodoList” deve essere dotata di una friendly user interface, con form per &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;l'inserimento di un nuovo todo e una lista per visualizzare i todo. <br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; 3.1.2 Interfaccia hardware <br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; L’applicazione “TodoList” non deve interfacciarsi con nessun sistema hardware. <br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; 3.1.3 Interfaccia software <br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; L’applicazione “TodoList” non deve interfacciarsi con nessun sistema software. <br>

&nbsp;&nbsp; 3.2 Requisiti funzionali <br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; 3.2.1 Inserimento di un nuovo todo <br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; 3.2.1.1 Introduzione <br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; Consente all'utente di poter inserire un nuovo todo. <br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; 3.2.1.2 Input <br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; Inserimento del nuovo todo tramite un campo di testo. <br> 
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; 3.2.1.3 Elaborazione <br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; Premendo sul pulsante "Add" questo verrà aggiunto alla lista completa di tutti i todo inseriti. <br> 
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; 3.2.1.4 Output <br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; Come output verrà visualizzato questo todo all'interno di una lista contenente tutti i todo. <br> 
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; 3.2.1 Cancellazione todo <br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; 3.2.1.1 Introduzione <br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; Consente all'utente di poter eliminare un todo. <br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; 3.2.1.2 Input <br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; Premere il bottone "trash" sul relativo todo. <br> 
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; 3.2.1.3 Elaborazione <br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; Verrà individuato il todo selezionato ed eliminato dalla lista completa di tutti i todo inseriti. <br> 
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; 3.2.1.4 Output <br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; Come output verrà aggiornata la lista. <br> 
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; 3.2.1 Modifica di un todo <br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; 3.2.1.1 Introduzione <br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; Consente all'utente di poter modificare un nuovo todo. <br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; 3.2.1.2 Input <br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; Premere il bottone "pencil" sul relativo todo. <br> 
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; 3.2.1.3 Elaborazione <br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; Premendo sul pulsante "pencil" questo verrà eliminato dalla lista  di tutti i todo inseriti, e verrà &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;inserito nel campo di testo per l'input. <br> 
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; 3.2.1.4 Output <br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; Come output verrà visualizzato questo todo all'interno di una lista contenente tutti i todo. . <br> 

&nbsp;&nbsp; 3.3 Requisiti di prestazione <br>
&nbsp;&nbsp; Sono richiesti tempi di risposta ragionevolmente contenuti per la stampa a video della lista dei &nbsp;&nbsp;&nbsp;todo.

&nbsp;&nbsp; 3.3 Vincoli di progetto <br>
&nbsp;&nbsp; Nessuno.









