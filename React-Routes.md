# User Routes

* User profile located at:
  * `/profile`
    * Includes links to decks, lists and a lists of badges 

# Decks & Cards (Manabu)

* Create new decks at:
  * `/decks/new`

* Create new cards at:
  * `/decks/:deckId/add-card`

* Deck view at:
  * `/decks/:deckId`

* Create a deck list at:
  * `/decklists/new`

* View decklist at:
  * `/decklists/:decklistId`
    * option to mix decks
    * Modal to edit deck list 

* Card/Study view at:
  * `/decks/:deckId/benkyou`
  * OR `/decklists/:decklistId/benkyou` (all mixed cards in decklist)

* Shuffled Study view at:
  * `/decks/:deckId/shuffle-benkyou`
  * OR `/decklists/:decklistId/shuffle-benkyou` (all mixed cards in decklist)

# Decks (Explore and Search)
  
* View deck categories at:
  * `/benkyou/categories`

* Category Pages at:
  * `/benkyou/categories/:categoryId` (shows decks in the db in that category, sorted by recently updated)

* View Search Results at:
  * `/benkyou/search-results`

# Badges (explore)

* View Available Badges:
  * `/benkyou/badges`

* Badge Leader Board:
  * `/benkyou/gakusei`













