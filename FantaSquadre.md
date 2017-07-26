* GET /fantasquadra/{nome}
    * restituisce la fantasquadra con quel nome
    * OUTPUT:
        * FantaTeam
* GET [/fantasquadra/](http://localhost:8080/rest/fantasquadra/)
    * restituisce una lista di tutte le fantasquadre presenti nel DB
    * OUTPUT:
        * List\<FantaTeam>
* PUT /fantasquadra/
    * permette il salvataggio di una fantasquadra con i dati passati
    * INPUT:
        * String nome
        * String presidente
        * Long fantaSoldi \[da indicare in unità]
    * OUTPUT:
        * FantaTeam
* POST /fantasquadra/{vecchioNome}
    * permette l'aggiornamento dei dati relativi a  una fantasquadra
    * INPUT \[tutti facoltativi\]:
        * String nome
        * String presidente
        * Long fantaSoldi \[da indicare in unità]
    * OUTPUT:
        * FantaTeam
* DELETE /fantasquadra/{nome}
    * permette di cancellare la fantasquadra con quel nome dal DB
* manca la documentazione della chiamata per l'inserimento e la rimozione di un giocatore dalla rosa