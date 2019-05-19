## Descrizione
Il file server.js è il nodo centrale dell’applicazione; permette di ottenere i tokens per gli accessi ai social network e gestire l’invio del messaggio dal client ai moduli API (operazione gestita tramite code).

-	Effettua il login sui social network selezionati 
-	Richiede l’autorizzazione a postare i contenuti mediante Route66
-	Salva i tokens richiesti per postare immagini/testo
-	Riceve testo/immagine da postare
-	Invia il messaggio da postare alle code dei social network selezionati

Il messaggio ricevuto dal client contiene la lista dei Social Network selezionati sulla homepage, oltre al testo e al path dell’immagine. Per ognuno dei social network selezionati il Server chiede i token di autorizzazione e notifica se la sua richiesta è andata a buon fine oppure no.
