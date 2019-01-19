# Match Finder

Questa pagina fornisce lo strumento per la ricerca e creazione delle partite.
È mappata sulla route `/match-finder`, in cui viene caricato il component `app/ui/game/match-finder/match-finder.component.ts`.  
È possibile unirsi alle partite "in attesa" aperte da altri utenti tramite la lista delle partite disponibili, oppure aprirne una propria ed attendere che qualcuno raccolga la sfida.  
Nel caso non si voglia più attendere è sempre possibile chiudere la propria partita in attesa e unirsi ad un'altra partita in attesa.

Quando ci si unisce ad un partita in attesa si viene reindirizzati alla pagina [`Match`](https://github.com/snalesso/UniVe.TAW/wiki/WebApp.Pages.Match) ad essa relativa.  
Il reindirizzamento avviene anche nel caso qualcuno si unisca alla partita in attesa creata dall'utente corrente mentre egli si trova nella pagina `Match Finder`.

**Match finder**

![](https://github.com/snalesso/UniVe.TAW/blob/master/docs/screenshots/web/match-finder.png)

**Match finder con stato "in attesa"**

![](https://github.com/snalesso/UniVe.TAW/blob/master/docs/screenshots/web/match-finder-waiting.png)

**Match finder con partite disponibili**

![](https://github.com/snalesso/UniVe.TAW/blob/master/docs/screenshots/web/match-finder-matches-available.png)