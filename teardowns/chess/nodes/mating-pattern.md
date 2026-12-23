---
term: Mating pattern
aka:
  - checkmate pattern
  - mating net
kind: concept
plain: A mating pattern is a recurring arrangement that leaves the checked king with no legal escape, capture, or interposition. Typical patterns include back-rank mates, smothered mates, corridor mates, and the basic king-and-rook or king-and-queen finishes.
does: Gives a player a concrete picture of the final mating net and the defensive squares that must be removed or covered.
ask: Which escape squares, checking piece, and support piece make the mate legal?
cues:
  - Checked king with no escape
  - Checking piece and support piece
  - Back-rank, smothered or corridor arrangement
trouble: The attacker sees a familiar picture but allows stalemate, an interposition, or a king capture.
at: [0.34, 0.16, 0.02]
pattern: pattern-chunking
links:
  - {to: tactical-motif, rel: see also}
  - {to: chunk, rel: made by}
variants:
  - label: Pattern
    items:
      - id: mate-back-rank
        name: "Back-rank mate"
        plain: "A rook or queen checks along the last rank and the king’s own pawns block its way out. A pawn move beside the king usually removes the danger, unless the escape square is covered."
        sources:
          - work: wikipedia-checkmate-pattern
            page: "Back-rank mate"
            quote: "The back-rank mate occurs when a rook or queen checkmates a king that is blocked in by its own pieces (usually pawns) on the first or eighth rank."
      - id: mate-smothered
        name: "Smothered mate"
        plain: "A knight checks a king boxed in by its own pieces. Only a knight can do it, because nothing can block its check."
        sources:
          - work: wikipedia-checkmate-pattern
            page: "Smothered mate"
            quote: "It occurs when a knight checkmates a king that is smothered (surrounded) by his own pieces"
      - id: mate-two-rooks
        name: "Ladder mate"
        plain: "Two rooks, or a rook and a queen, take turns cutting off ranks until the king runs out of board. It needs no help from your own king."
        sources:
          - work: wikipedia-checkmate-pattern
            page: "Ladder mate"
            quote: "two major pieces (which can be two queens, two rooks or one rook and one queen) work together to push the enemy king to one side of the board"
sources:
  - work: fide-chess-for-refugees-curriculum
    page: p. 110
    quote: "The students learn to mate their opponents with rook and king using the step-by-step method of systematically pushing the enemy king to the edge of the board where it will be mated."
  - work: fide-laws-of-chess
    page: Article 1.4.1
    quote: "The player who achieves this goal is said to have ‘checkmated’ the opponent’s king and to have won the game."
---
