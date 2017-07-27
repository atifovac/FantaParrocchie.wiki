* GET /user/{username}
    * restituisce l'utente con l'username specificato

* GET /user/
    * restituisce la lista con tutti gli utenti

* PUT /user/
    * inserisce un nuovo utente
    * INPUT
        * String username
        * String password
        * String email
    * OUTPUT
        * Long idUtente

* POST /user/{oldUsername}
    * esegue l'update delle informazioni dell'utente specificato
    * INPUT
        * String username
        * String password
        * String email
    * OUTPUT
        * Long idUtente

* DELETE /user/{username}
    * cancella l'utente selezionato