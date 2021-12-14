# User Routes

* Anywhere from nav:
  * Login Modal
  * Signup Modal

* User profile located at:
  * `/profile`
    * Includes links to decks, lists and a lists of badges 


# Decks & Cards (Manabu)

* Create new decks at:
  * `/decks/new`

* Create new cards at:
  * `/decks/:deckId/cards/new`

* Edit your deck at:
  * `/decks/:deckId/edit`

* Edit your cards at:
  * `/cards/:cardId/edit`

* Deck view at:
  * `/decks/:deckId`
    * Buttons to link to edit the deck and each card in the deck 
    * Delete decks on a confirm modal 
    * Delete cards on a confirm delete modal

* Create a deck list at:
  * `/decklists/new`

* View decklist at:
  * `/decklists/:decklistId`
    * option to mix decks
    * Modal to edit deck list 

* Card view at:
  * `/decks/:deckId/manabu`
  * OR `/decklists/:decklistId/manabu` (all mixed cards in decklist)

# Decks (Explore and Search)
  
* View deck categories at:
  * `/manabu/categories`

* Category Pages at:
  * `/manabu/categories/:categoryId` (shows decks in the db in that category, sorted by recently updated)

* View Search Results at:
  * `/manabu/search-results`

# Badges (explore)

* View Available Badges:
  * `/manabu/badges`

* Badge Leader Board:
  * `/manabu/gakusei`













