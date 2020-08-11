Component organization:
* `Root`
   * `App`
      * `NavBar`
      * `Modal`
      * (main component)
      * `Footer`

The following routes, defined in `App`, will render components between `NavBar` and `Footer`:
* `/`
   * `splash` 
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
* `/team/:id`
     * `ArticlesItem`
     * `ScoresItem`
