---
term: "Claims and the arbiter"
aka:
  - "touch-move"
  - "illegal move"
  - "claiming a draw"
  - "resigning"
  - "referee"
kind: concept
plain: "Who has to speak up when something happens at the board: you, your opponent or the arbiter."
does: "Decides results the position alone does not. A threefold repetition is worth nothing until someone claims it, and a touched piece has to move if it legally can."
ask: "Does this happen by itself, or must someone claim it before the next move?"
cues:
  - "A player stops the clock and calls the arbiter"
  - "Two minutes added to the opponent’s clock"
trouble: "A player repeats the position three times, plays on without claiming, and then loses."
at: [0.44, -0.44, 0.04]
links:
  - {to: draw-rules, rel: see also}
  - {to: time-trouble, rel: see also}
variants:
  - label: What happened
    items:
      - id: claim-touch-move
        name: "A piece was touched"
        plain: "Touch your own piece on purpose and you must move it. Touch an opponent’s piece and you must capture it, if that is legal. Say “I adjust” first if you only want to straighten it."
        sources:
          - work: fide-laws-of-chess
            page: "Article 4.3"
            quote: "one or more of his/her own pieces, he/she must move the first piece touched that can be moved"
      - id: claim-repetition
        name: "The position repeats"
        plain: "The third time, the player to move may claim a draw. To claim with your next move, write it down and tell the arbiter before you touch a piece. The game goes on if nobody claims. The fifth time it is drawn automatically."
        sources:
          - work: fide-laws-of-chess
            page: "Article 9.2"
            quote: "The game is drawn, upon a correct claim by a player having the move, when the same position for at least the third time"
          - work: fide-laws-of-chess
            page: "Article 9.6"
            quote: "If one or both of the following occur(s) then the game is drawn: 9.6.1 the same position has appeared, as in 9.2.2 at least five times."
      - id: claim-illegal-move
        name: "An illegal move was played"
        plain: "In a classical game the position goes back to before the move and the opponent gets two extra minutes. A second one by the same player loses. In rapid, and in blitz with few arbiters, the penalty is one minute. With few arbiters the move also stands if the opponent does not claim before replying and the arbiter does not step in."
        sources:
          - work: fide-laws-of-chess
            page: "Article 7.5.5"
            quote: "the arbiter shall give two minutes extra time to his/her opponent; for the second completed illegal move by the same player the arbiter shall declare the game lost by this player"
          - work: fide-laws-of-chess
            page: "Appendix A.5.2"
            quote: "If the opponent does not claim and the arbiter does not intervene, the illegal move shall stand and the game shall continue."
          - work: fide-laws-of-chess
            page: "Appendix A.3"
            quote: "The penalties mentioned in Articles 7 and 9 of the Competitive Rules of Play shall be one minute instead of two minutes."
      - id: claim-flag
        name: "A flag falls"
        plain: "The flag counts as fallen once the arbiter sees it or a player claims it. The player who ran out of time loses, unless the opponent has no way left to give mate. Then it is a draw."
        sources:
          - work: fide-laws-of-chess
            page: "Article 6.8"
            quote: "A flag is considered to have fallen when the arbiter observes the fact or when either player has made a valid claim to that effect."
          - work: fide-laws-of-chess
            page: "Article 6.9"
            quote: "the game is drawn if the position is such that the opponent cannot checkmate the player’s king by any possible series of legal moves"
      - id: claim-draw-offer
        name: "A draw is offered"
        plain: "Make your move, offer the draw, then press the clock. The offer stands until the opponent accepts it or turns it down. Some events forbid early offers."
        sources:
          - work: fide-laws-of-chess
            page: "Article 9.1.2.1"
            quote: "A player wishing to offer a draw shall do so after having made a move on the chessboard and before pressing his/her clock."
          - work: fide-laws-of-chess
            page: "Article 9.1.1"
            quote: "The regulations of an event may specify that players cannot offer or agree to a draw, whether in less than a specified number of moves or at all"
      - id: claim-resign
        name: "A player resigns"
        plain: "Resigning ends the game at once. It throws away every trick still on the board, so check for a stalemate or a perpetual check first."
        sources:
          - work: fide-laws-of-chess
            page: "Article 5.1.2"
            quote: "The game is lost by the player who declares he/she resigns (this immediately ends the game)"
sources:
  - work: fide-laws-of-chess
    page: "Article 12.6"
    quote: "The arbiter must not intervene in a game except in cases described by the Laws of Chess."
---
