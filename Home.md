# Route66

### Descrizione<br>
Route66 è un’applicazione web che usa oAuth per garantire un accesso sicuro ai social network sulla sua homepage. 

L’user si può connettere al server tramite una pagina html dalla quale può selezionare il o i social network su cui postare i contenuti, un bottone per selezionare il file e un’area di testo nella quale scrivere lo stato da postare.
L’user effettuerà il login autorizzando Route66 a leggere le informazioni del loro profilo e postare immagini e/o testo.

Il Server comunica con i moduli API tramite code AMPQ, utilizzando chiavi di indirizzamento che dipendono dalle checkbox selezionate nella Home Page. Ogni modulo API riceve solo i messaggi da postare sul proprio social media e gestisce gli errori inviando un codice di errore al server usando AMPQ

### Come usare<br>
- Selezionare il social network su cui si vuole postare<br>
- Scrivere il proprio stato e/o selezionare il file da caricare<br>
- Posta!<br>

### Packages 

Di seguito sono riportati tutti i packages che vengono scaricati dal comando e che l’applicazione necessita per funzionare

- EXPRESS
Framework per applicazioni web Node.js

- EXPESS-SESSION	 			        
Modulo Node.js disponibile attraverso il registro di npm.

- BODY PARSER				
Node.js body parsing middleware.                              
L'oggetto bodyParser espone vari fattori per creare middleware.
Tutti i middleware popoleranno la proprietà req.body con il corpo analizzato quando l'intestazione della richiesta Content-Type corrisponde all'opzione type o ad un oggetto vuoto ({}).
Se non vi è alcun corpo da analizzare, Content-Type o non è stato trovato, o si è verificato un errore. 


- MULTER			
Middleware node.js per la gestione di multipart / form-data, che viene utilizzato principalmente per il caricamento di file.
È scritto sopra il busboy [Un modulo node.js per l'analisi dei dati dei moduli HTML in arrivo] per la massima efficienza.

- OAUTH
Semplice API oauth per node.JS. Permette all’user di autenticarsi con i providers OAuth e comportarsi come un utilizzatore OAuth. 

- AMQPLIB da RabbitMQ
A library for making AMQP 0-9-1 clients for Node.JS, and an AMQP 0-9-1 client for Node.JS v0.8-0.12, v4-v9, and the intervening io.js releases.

- BASE64-IMG			     					       
Converte img in base64 o converte base64 in img

- DEEP_EXTEND							    
Estensione ricorsiva dell'oggetto.

- FS					                      
Questo modulo rende le operazioni delle api semplici, non è necessario preoccuparsi delle uscite dir . e l'api è uguale al nodo del filesystem.

- REQUEST								     
Request è progettata per essere il modo più semplice per effettuare chiamate http.
Supporta HTTPS e segue i reindirizzamenti per impostazione predefinita.


