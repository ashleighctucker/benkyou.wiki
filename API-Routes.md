# Decks

* As a logged in user, I can get my decks (cards eager loaded in deck)
  * GET `/api/users/:userId/decks/`

* As a logged in user, I can create a new deck
  * POST `/api/decks/`

* As a logged in user, I can edit one of my decks
  * PUT `/api/decks/:deckId/`

* As a logged in user, I can delete one of my decks 
  * DELETE `/api/decks/:deckId/`


# Cards

* As a logged in user, I can create a new card 
  * POST `/api/cards/`

* As a logged in user, I can edit a card
  * PUT `/api/cards/:cardId/`

* As a logged in user, I can switch the deck of a card 
  * PUT `/api/move/:cardId/`

* As a logged in user, I can delete a card 
  * DELETE `/api/cards/:cardId/`

# Deck Lists 

* As a logged in user, I can get my deck lists 
  * GET `/api/users/:userId/decklists/`

* As a logged in user, I can create a deck list
  * POST `/api/decklists/`

* As a logged in user, I can edit my deck list
  * PUT `/api/decklists/:decklistId/`

* As a logged in user, I can add a deck to my deck list
  * PUT `/api/decklists/:decklistId/add/:deckId/`

* As a logged in user, I can remove a deck from my deck list
  * PUT `/api/decklists/:decklistId/remove/:deckId/`

* As a logged in user, I can delete my deck list
  * DELETE `/api/decklists/:decklistId/`

# Search

* As a user, can search decks 
  * GET `/api/search/:term/`

# Badges

* As a logged in user, I can see my badges 
  * GET `/api/users/:userId/badges/`