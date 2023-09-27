Welcome to the Farmhand Shuffle wiki!

# Game concept

### Overview

Farmhand Shuffle is a dueling card game based on [https://www.farmhand.life/](https://www.farmhand.life/). It is a turn-based video game. The goal of a Farmhand Shuffle duel is to win by forcing the opponent to go bankrupt.

### Design constraints

* Farmhand Shuffle's overall design should be able to be implemented as a physical card game.

### Deck constraints

* Decks must be 60 cards
* There may be no more than 4 of any given card in a deck, except for water cards for which there is no limit.

### Play area

* Each player plays across from each other
* Each player has:
    * A hand of cards that is hidden from the others' view
    * Their deck, face down
        * Once the last card is drawn from the deck, the player must shuffle their discard pile and place it face-down to serve as their new deck
            * If there is nothing in the player's discard pile when the last card from the deck is drawn, they must shuffle their hand and place it face-down to serve as their new deck
    * A Field area
        * May contain up to 6 played Crop cards
        * May contain any number of played, active Tool cards
    * A discard pile of cards that have been used
    * Some number of coins

### Starting conditions

* Each player has 50 coins
* Each player has their own deck, shuffled
* Each player draws 7 cards from their deck

### Duel win conditions

Meeting any of these conditions results in a player victory:

* Other player loses

### Duel lose conditions

Meeting any of these conditions results in a player loss:

* Player runs out of money
* Other player wins

### Anatomy of a turn

1. Turn begins
    * Player pays 5 coins to the community fund in taxes.
    * Player draw the topmost card from their deck.
    * A crop is randomly chosen to sell for double during the player's turn.
    * A different crop is randomly chosen to sell for half during the player's turn.
2. Mid-turn
    * Player can play any number of crop cards from their hand until the Field is full.
    * Player can place up to one water card on a crop of their choosing.
    * Player can choose to sell any number of their mature crops to the community.
        * Players are paid based on what the crop is worth.
        * If there are fewer coins in the community fund then the crop is worth, then the player. only gets what's in the community fund and loses the full value of the crop.
    * Player can play up to one Event card from their hand.
    * Player can play any number of Tool cards from their hand.
3. Player chooses to end the turn, and the opponent begins their turn.

### Crop card mechanics

* When first set in the Field, it is in "seed" state.
* Crop cards in seed state cannot be sold.
* Crops cannot be returned to the player's hand once played.
* Each crop requires some number of water cards (specified on each card) to mature.
* Once the crop is mature, it can be sold to the community.
    * When sold, the card is moved to the player's discard pile.
    * Funds can only be paid from the Community Fund if they are available. If not, the player loses that portion of the payment.
    * For every crop sold after the first crop in a given turn, a bonus multiplier of two coins is paid from the Community Fund to the player (if available).

### Event card mechanics

* Can be played from a player's hand up to once per turn
* Has some sort of effect on one or both players simultaneously, defined per card. Examples:
    * Rain: Each player may immediately place up to one Water card from their hand to each crop in their field.
    * Frost: Players must move all of their played Crop cards to their discard pile along with any attached Water cards.
    * Crows: Choose one of opponent's played Crop cards and move it to their discard pile along with any attached Water cards.
    * Bandit: Take 5 of your opponent's coins.

#### Season card mechanics

Season cards are a subset of Event cards. Season cards remain on the table until another Season cards is played by either player. Examples:

* Summer: Summer crops take two turns less to mature. When this card is played, destroy up to two crops in the opponent's Field. Doesn't apply to crops which are already matured.
* Spring: Spring crops take two turns less to mature. When this card is played, destroy up to three crops in the opponent's Field and allow the player to draw a card. Doesn't apply to crops which are already matured.
* Winter: Winter crops take two turns less to mature. When this card is played, remove and discard one Water card from each of the opponent's crops.

### Tool card mechanics

* Can be played from a player's hand an unlimited amount of times per turn.
* Some tool cards can be played from a player's hand during the opponent's turn (this would be specified on the card).
* Has some sort of effect on the player who played the card, defined per card. Examples:
    * Shovel: Draw two cards from the deck.
    * Scarecrow: You can choose to play this card when the opponent plays a Crows card. When this card is played, the effects of the Crows card is negated and the card is discarded. Then, discard this Scarecrow.
    * Fertilizer: Choose one of the seeds in your field. That seed is now immediately matured into its crop.
    * Rainbow Fertilizer: This card can only be played when you also have two Fertilizers in your hand. When played, place this card in your Field and discard the Fertilizers from your hand. All seeds in your Field are now immediately matured into their respective crops.
    * Traveling Salesperson: Pay 5 coins to the community fund. Search your deck for any card of your choosing and move it to your hand. Then, shuffle your deck.
    * Mini Composter: Discard 2 cards from your hand and draw 2 cards from your deck.
    * Industrial Composter: Discard your hand and draw 7 cards.
    * Plough: When played, this card permanently adds a Crop space to your Field. If you Field already has 8 Crop spaces, this card does nothing when played.
    * Weed: Place this card in an open plot in your opponent's Field. While present, no seeds may be planted in this Weed's place. When your opponent plays a card that removes this Weed, move it to your discard pile.
    * Scythe: Remove a Weed from your Field.

### Wireframes

Table wireframe courtesy of [Rampage on Discord](https://discord.com/channels/714539345050075176/1137139587081318400/1139592569748209878):

![Table wireframe](https://user-images.githubusercontent.com/366330/260250432-c95510c3-3987-4752-bc1d-618046a4b32d.png)

> Grey- plantation area
>
> Dark blue- turn number and phase of the turn
>
> Yellow and stars- that maybe thing
>
> Green- on going event/season
>
> Light blue- on field buffs like scarecrow or boosts
>
> Red- deck
>
> Orange- discarded/used/destroyed card pile (graveyard?)