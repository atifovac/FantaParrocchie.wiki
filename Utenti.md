* GET /user/{username}
    * restituisce l'utente con l'username specificato

* GET /user/
    * restituisce la lista con tutti gli utenti

* POST /user/new
    * inserisce un nuovo utente
    * INPUT
        * String username
        * String password
        * String email
    * OUTPUT
        * Long idUtente

* POST /user/{username}/update
    * esegue l'update delle informazioni dell'utente specificato
    * INPUT
        * String nuovoUsername
        * String password
        * String email
    * OUTPUT
        * Long idUtente

* POST /user/{username}/delete
    * cancella l'utente selezionato

* POST /user/login
    * fa il check per la login
    * INPUT
        * String username
        * String password
    * OUTPUT
        * Boolean validità