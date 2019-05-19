## Descrizione
Il file server.js è il nodo centrale dell’applicazione; permette di ottenere i tokens per gli accessi ai social network e gestire l’invio del messaggio dal client ai moduli API (operazione gestita tramite code).

-	Effettua il login sui social network selezionati 
-	Richiede l’autorizzazione a postare i contenuti mediante Route66
-	Salva i tokens richiesti per postare immagini/testo
-	Riceve testo/immagine da postare
-	Invia il messaggio da postare alle code dei social network selezionati

Il messaggio ricevuto dal client contiene la lista dei Social Network selezionati sulla homepage, oltre al testo e al path dell’immagine. Per ognuno dei social network selezionati il Server chiede i token di autorizzazione e notifica se la sua richiesta è andata a buon fine oppure no.

### RabbitMQ
RabbitMQ è un broker di messaggi leggero e facile da distribuire in sede e in cloud. <br>
Un broker di messaggi è un programma intermedio che traduce un messaggio dal protocollo di messaggistica formale del mittente al protocollo di messaggistica formale del ricevitore e Rabbitmq supporta più protocolli di messaggistica.<br>
RabbitMQ può essere implementato in configurazioni distribuite e federate per soddisfare i requisiti di alta disponibilità.<br>
<br>
Nel tipico scenario dello scambio di messaggi, RabbitMQ introduce, oltre la presenza del Publisher, del Consumer e della Queue, un nuovo elemento: l’Exchange. <br>
<br>
Attraverso questa modifica avviene l’implementazione del protocollo AMPQ.<br>
[AMPQ -> Advantage Message Queuing Protocol è uno standard che definisce un protocollo a livello applicativo per il message-oriented middleware. ]<br>

Con RabbitMQ il Publisher non invia più il messaggio direttamente alla coda, ma passa per l’Exchange, il quale crea la comunicazione con la coda attraverso un legame detto binding.<br>

Vi sono diversi tipi di Exchange [Fanout, Direct, Topic],per Route66 è stato utilizzato quello Direct che, nello scambio diretto,il messaggio viene inoltrato alle code la cui chiave di associazione corrisponde esattamente alla chiave di Routing del messaggio

### Messaggi ai Moduli API
Il format usa un flag (0xFF) per separare ogni informazione, qui useremo il simbolo “|” per indicare il flag

**Formato msg:** txt | img_path | access_token | access_secret_token

