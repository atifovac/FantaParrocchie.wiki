* GET /player/{id}
    * restituisce il giocatore con quell'id
    * OUTPUT:
        * Player
* GET [/player/](http://localhost:8080/rest/player/)
    * restituisce una lista di tutti i giocatori presenti nel DB
    * OUTPUT:
        * List\<Player>
* PUT /player/
    * permette il salvataggio di un giocatore con i dati passati
    * INPUT:
        * String nome
        * String cognome
        * String squadraReale
        * String nomeFantaSquadra (se il giocatore è svincolato passare null o stringa vuota o "svincolato")
    * OUTPUT:
        * Player
* POST /player/{id}
    * permette l'aggiornamento dei dati relativi a un giocatore
    * INPUT \[tutti facoltativi\]:
        * String nome
        * String cognome
        * String squadraReale
        * String nomeFantaSquadra (se il giocatore è svincolato passare null o stringa vuota o "svincolato")
    * OUTPUT:
        * Player
* POST /loadData/fromFile/player
    * permette il caricamento dei giocatori su db da csv
    * INPUT
        * MultipartFile file
    * OUTPUT
        * int player_inseriti
    * ATTENZIONE: è una beta, per ora non sovrascrive i giocatori già presenti
* DELETE /player/{id}
    * permette di cancellare il giocatore con quell'id dal DB
