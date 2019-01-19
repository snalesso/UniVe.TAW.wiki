# Match

La pagina "Match" visualizza i controlli per la gestione di tutte le fasi di una partita.
È mappata sulla route `/match/:matchId` ed visualizza il component `app/ui/game/match/match.component.ts`, che a sua volta utilizza i seguenti components:
* `app/ui/game/match/match/fleet-configurator.component.ts`
* `app/ui/game/match/match/own-turn-controller.component.ts`
* `app/ui/game/match/match/enemy-turn-controller.component.ts`
* `app/ui/game/match/match/match-chat.component.ts`

## Fleet Configurator

Questo component controlla la prima fase della partita: la configurazione del proprio schieramento.  
Mette a disposizione i tasti "Randomize" e "Play", i quali permettono rispettivamente di generare un nuovo schieramento randomizzato e di confermalo inviandolo al server.  
Una volta che entrambi hanno terminato la fase di schieramento, il component viene chiuso e il controllo torna al parent component (`match.component.ts`) che visualizza i campi dei giocatori e la chat.

## Own Field Controller & Enemy Field Controller

Questi due componenti visualizzano le griglie dei campi battaglia dei due giocatori.  
* `app/ui/game/match/match/own-field-controller.component.ts` rappresenta il campo del giocatore loggato, visualizza le proprie navi e le coordinate colpite dal nemico
* `app/ui/game/match/match/enemy-field-controller.component.ts` rappresenta visualizza le navi nemiche, i punti già colpiti e, durante il proprio turno, permette di sferrare un attacco tramite click sulla coordinata che si vuole colpire.  
Il nome dell'avversario inoltre è un link alla pagina del profilo del giocatore.

## Match chat

La pagina del match visualizza anche la chat fra i 2 utenti in partita.
La chat elenca tutti i messaggi scambiati in passato e permette di comunicare durante il match.

**Pagina del match - Configurazione**

![](https://github.com/snalesso/UniVe.TAW/blob/master/docs/screenshots/web/match-config.png)

**Pagina del match - In attesa che l'avversario schieri la flotta**

![](https://github.com/snalesso/UniVe.TAW/blob/master/docs/screenshots/web/match-config-waiting.png)

**Pagina del match - Inizio partita**

![](https://github.com/snalesso/UniVe.TAW/blob/master/docs/screenshots/web/match-start.png)

**Pagina del match - Partita in corso**

![](https://github.com/snalesso/UniVe.TAW/blob/master/docs/screenshots/web/match-progress.png)

**Pagina del match - Partita persa**

![](https://github.com/snalesso/UniVe.TAW/blob/master/docs/screenshots/web/match-lost.png)

**Pagina del match - Partita vinta**

![](https://github.com/snalesso/UniVe.TAW/blob/master/docs/screenshots/web/match-won.png)