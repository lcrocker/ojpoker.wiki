Cards in the OneJoker libraries are recorded to and retrieved from text using the popular convention:
Each card is a 2-letter abbreviation with a one-letter uppercase rank and a one-letter lowercase suit.
Ranks are `2`, `3`, ... `9`, `T`, `J`, `Q`, `K`, and `A`. Suits are `c`, `d`, `h`, and `s`.
This format is used in lots of data files of card games around the net,
such as PHH (https://arxiv.org/html/2312.11753v2) poker hand history format.
`"AsKsQsJsTs"` is a royal flush in spades, for example.

I also recognize a few extensions: `C` for knight/cavalier, `Jk` for joker, `Jb` for the black/uncolored joker in games that distinguish between them, and `Jw` for the third "white" joker.
I allow the Unicode suit symbols in place of the letters, for example `"K♦"`.
Whitespace between cards is ignored, but is not allowed between rank and suit, and is never produced on output.
On input only, I also accept `10` for tens as well as `T`.

### Dealing with OneJoker's high and low [[Ace]]s

Aces can be high or low in OneJoker, but default to high.
Usually the library is able to figure this out fron the [[DeckType]] you are using.
For example, if you are using a Lowball deck and reading and writing cards from it,
the library will write `"Ac"` and will accept `"Ac"` as the low aces for that game.
In contexts where you want to clarify or break the rules, you can write `"1d"` and the library will interpret that as the low-ace of diamonds.
In debug strings, the system will print `À` and  `Á` to distinguish the two.
