# Login

La pagina di login è mappata sulla route `/login` e visualizza il component `app/ui/identity/login/login.component.ts`, il quale mette a disposizione il form per l'autenticazione, i cui campi sono:
* Username
* Password

Tramite il servizio `app/services/identity.service.ts` effettua la [procedura di autenticazione](https://github.com/snalesso/UniVe.TAW/wiki/Autenticazione) per ottenere il JWT necessario alla validazione delle richieste successive.

**Pagina di login**

![](https://github.com/snalesso/UniVe.TAW/blob/master/docs/screenshots/web/login.png)