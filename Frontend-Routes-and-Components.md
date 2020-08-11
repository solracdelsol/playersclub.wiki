Component organization:
* `Root`
   * `App`
      * `PlayersBar`
      * `Modal`
      * (main component)
      * `Footer`

The following routes, defined in `App`, will render components between `NavBar` and `Footer`:
* `/`
   * `HomePage` 
* `/login`
     * `SessionForm`
* `/signup`
     * `SessionForm`
* `/home`
     * `UserPreferencesComponent`
* `/search`
     * `SearchForm`
* `/sports/:id`
     * `ArticlesItem`
     * `ScoresItem`
* `/teams/:id`
     * `ArticlesItem`
     * `ScoresItem`
