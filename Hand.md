There are four classes in the OneJoker library that represent hands of cards.

- [[Hand]] represents a hand of up to 15 cards associated with a [[Deck]].
- [[BigHand]] holds up to 63 cards.
- [[FreeHand]] is a 15-card hand *not* associated with a `Deck`.
- [[BigFreeHand]] is a 63-card hand not associated with a `Deck`.

Most of the time, you should just use the [[Hand]] type unless you have
a specific need for one of the others.
```
var d = Deck::by_game("poker");
var h = Hand::new(&d);
```
When you create a `Hand`, you must pass a pointer to the associated `Deck`.
`Deck` is a sharable object, so you can create more than one hand from the
same deck, then each hand can call functions like `h.draw(2)` to draw cards
from the same deck, and all works as expected.

## Source code

(https://github.com/lcrocker/onejoker/blob/main/src/containers/hand.rs)

## Questions, comments?
