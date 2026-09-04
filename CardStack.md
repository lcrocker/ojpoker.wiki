[[CardStack]] is the underlying data structure for the various `Deck` types.
It operates in such a way that printing one to the console shows the cards
in top-down order, drawing cards from the deck takes them from the top,
and putting cards into the deck places them on top (though it is optimized
for removal, that being the common operation).

## Source files

(https://github.com/lcrocker/onejoker/blob/main/onejoker/src/containers/card_stack.rs)

## Questions, comments?

