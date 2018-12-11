# **TODO: Aggiungere Workflow e verificare HTTPS**

L'autenticazione è stata implementata utilizzando [passport](https://github.com/jaredhanson/passport) (e [passport-http](passport-http)).

Per autenticarsi un utente deve inviare all'endpoint /login una richiesta di tipo POST contenente l'header "Authorization" con le credenziali di accesso in formato "Basic", ossia la stringa "Basic " seguita da una stringa con formato "username:password" codificata in base 64.  
Questa tecnica non offusca le credenziali prima di trasmetterle al server, assumendo che esse siano protette dal protocollo HTTPS.

Il server, dopo aver validato le credenziali, restituisce un JWT (Javascript Web Token) generato utilizzando [jsonwebtoken](https://github.com/auth0/node-jsonwebtoken)