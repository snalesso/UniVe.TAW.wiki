# Registrazione

La pagina di registrazione è mappata sulla route `/signup` e visualizza il component `app/ui/identity/signup/signup.component.ts` il quale mette a disposizione il form per la registrazione, i cui campi sono:
* **Username** (obbligatorio)
* **Password** (obbligatorio)
* **Ripeti password** (obbligatorio)
* Data di nascita (facoltativo)
* Nazione (facoltativo) 

Tramite il servizio `app/services/identity.service.ts` effettua la chiamata a `/users:POST` per eseguire la registrazione.

La richiesta di registrazione può essere inviata solo se tutti i campi obbligatori sono stati compilati e se le password inserite nei campi `Password` e `Ripeti Password` corrispondono.

**Pagina di registrazione**

![Pagina di registrazione](https://github.com/snalesso/UniVe.TAW/blob/master/docs/screenshots/web/signup.png)