There are two classes used to implement decks of cards:

- [[Deck]] is sharable, and can distribute cards to multiple hands conveniently
- [[FreeDeck]] is independent, and can be used for some applications where speed is critical

A deck object represents the "live" deck from which cards are drawn during a game,
and must be created with a specific [[DeckType]].

## Source code

[Rust](https://github.com/lcrocker/onejoker/blob/main/onejoker/src/containers/deck.rs)

## Questions, comments?
