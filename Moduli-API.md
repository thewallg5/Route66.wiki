## API Modules
I moduli API sono gestiti da due code, una per ciascun social network. 

Social Queue
Questo file gestisce la coda del suo specifico social media, quindi è responsabile per l’effettivo upload del post. 
Utilizza i servizi oAuth perché la maggior parte dei social network richiede un’autorizzazione per postare e le code sono create mediante AMPQ. Ogni modulo API interagisce con una singola coda, che riceve messaggi dal server mediante specifiche chiavi di routing.

**Formato messaggio:** txt | img_path| access_token | access_secret_token 

Nello specifico, ogni queue genera un client utilizzando come parametri i tokens di autorizzazione dell’app e i token oAuth trasportati dal messaggio 

**Links:**
- <a href="https://developer.twitter.com/en/docs.html">Twitter API</a> 
- <a href="https://www.tumblr.com/docs/en/api/v2">Tumblr API</a>
- <a href="https://www.flickr.com/services/api/">Flickr API</a> 


### oAuth

OAuth consente l'emissione di un token di accesso da parte di un server autorizzativo ad un client di terze parti, previa approvazione dell'utente proprietario della risorsa cui si intende accedere.
È comunemente utilizzato come modalita' per gli utenti in Internet per garantire alle applicazioni ed ai siti web l'accesso alle proprie informazioni senza fornire loro alcuna password; 
 
In Route66, OAuth è fondamentale per poter condividere sul Social che si preferisce i propri contenuti poiché garantisce l’accesso ad uno dei servizi Rest proteggendo le credenziali dell’utente.
