Every game or simulation begins with a full deck of some kind, but those
decks vary by region and game.
Those variants are represented by `DeckType`, and enumeration.

This determines the initial state of the "live" decks actually
used for dealing cards, and such things as which cards are allowed, whether
duplicates are allowed, etc.
If you are playing Skat, for exmaple, you would begin with a 32-card German
deck with no cards below seven.
The `DeckType` also determines whether aces are high
or low, and does appropriate adjustments and error checking.

`DeckType`s are generally named after the place where they are commonly used,
or the specific games they are designed for playing, and you can choose the deck
for your game either from the enumeration constants or name of the game.
The common English/American 52-card deck most of you are familiar with can be
summoned by the enum `DeckType::English` or names like "english" or "poker" or "bridge",
for example.
If your game is California lowball, where aces are low and a joker is included
in the deck, ask for a "lowball" deck (`DeckType::OneJokerLow`).

## Source files

(https://github.com/lcrocker/onejoker/blob/main/onejoker/src/deck_type.rs)

## Questions, comments?