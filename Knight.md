Most decks of playing cards have three face-card ranks, though they may vary
in exactly who is depicted: English decks have Jack / Queen / King, Spanish decks
have Jack / Cavalier / King, Swiss decks have Under / Ober / König.
But there are some with four: Tarot de Marseilles, for example, has
Jack / Knight / Queen / King.

So I allow room for four face-card ranks in OneJoker card values
(see [[Integer representation of playing cards]]).
Most of the time, this shouldn't be an issue, since the relative
ranks are still the same (Jack < Queen < King).
But be mindful of the gap when you are simulating a game like
Poker or Gin that has rank sequences.
A king-high straight, for example, has ranks 9-10-11-13-14.

Though this might seem like a major inconvenience, the fact is that
many games have a bizarre rank sequence anyway: Poker has to deal with
both A-2-3-4-5 and 10-J-Q-K-A straights, Spanish decks have 6-7-J-Q,
Tiến lên has Q-K-A-2, Euchre is, well, let's not talk about Euchre.
So it's really no extra trouble when we'll probably need a lookup table anyway.
