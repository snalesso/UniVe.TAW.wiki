# Match

La pagina "Match" è mappata sulla route '/match/:matchId' e visualizza il component `app/ui/game/match/match.component.ts`, da cui è possibile controllare tutte le fasi della partita.  
Questo component visualizza a sua volta i seguenti components:
* `app/ui/game/match/match/fleet-configurator.component.ts`
* `app/ui/game/match/match/own-turn-controller.component.ts`
* `app/ui/game/match/match/enemy-turn-controller.component.ts`
* `app/ui/game/match/match/match-chat.component.ts`

## Fleet Configurator

Questo component controlla la prima fase della partita: la configurazione del proprio schieramento.  
Mette a disposizione i tasti "Randomize" e "Play", i quali permettono rispettivamente di generare un nuovo schieramento randomizzato della flotta e di confermare la disposizione delle navi.  
Una volta confermato lo schieramento, il componente resta in attesa finchè anche l'avversario non ha terminato la fase di confirazione della flotta.  
Una volta che entrambi hanno terminato, il component viene chiuso e il controllo torna al parent component (`match.component.ts`) che visualizza i campi dei giocatori e la chat.

## Own Turn Controller & Enemy Turn Controller

