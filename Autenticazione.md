# **TODO: Aggiungere Workflow e verificare HTTPS**

L'autenticazione è stata implementata utilizzando [passport](https://github.com/jaredhanson/passport) (e [passport-http](passport-http)).

Per autenticarsi un utente deve inviare all'endpoint /login una richiesta di tipo POST contenente l'header "Authorization" con le credenziali di accesso in formato "[Basic](https://it.wikipedia.org/wiki/Basic_access_authentication)": una stringa in formato "Basic username:password" codificata in base 64.  
Questa tecnica non protegge le credenziali prima di trasmetterle al server ma le offusca soltanto, delegando la protezione delle informazioni al protocollo HTTPS.

Il server, dopo aver validato le credenziali, restituisce un JWT (Javascript Web Token) generato utilizzando [jsonwebtoken](https://github.com/auth0/node-jsonwebtoken)

passport-http.BasicStrategy si occupa del parsing del campo authorization, estraendo username e password per poi validarli tramite una funzione definita dall'utente. Questa funzione può passare ad express un oggetto come errore oppure, nel caso le credenziali siano valide, confermare la validazione fornendo un oggetto contente un oggetto "utente" con i dati che si voglio mettere a disposizione dell'endpoint.
Nel secondo caso, il middleware passerà il controllo alla funzione dell'endpoint da cui era stato chiamato, il quale avrà a disposizione i dati dell'utente identificato da passport nel campo "user" dell'oggetto request di express.