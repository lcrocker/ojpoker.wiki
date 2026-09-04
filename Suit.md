The Suit class enum with a few methods for getting properties and
converting to/from text and such.
Although I assign values below,
the library does not yet make any provision for non-French-suited decks
or decks with more than four suits like Ganjifa.

These numbers are also not used in the [[Card]] class--see [[Integer representation of playing cards]].
Though it is important that the standard suits have their exact values below so that
conversions between these values and card values work as expected.

Value       | Suit (French, Latin [ES, IT, PT], German, Swiss, Tarot)
------------|------
0           | None / Invalid / Joker
1           | Clubs / Batons / Acorns / Acorns / Wands
2           | Diamonds / Coins / Bells / Bells / Pentacles
3           | Hearts / Cups / Hearts / Roses / Cups
4           | Spades / Swords / Leaves / Shields / Swords

## Source files

(https://github.com/lcrocker/ojpoker/blob/main/onejoker_core/src/suit.rs)

## Questions, comments?