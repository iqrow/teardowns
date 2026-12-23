---
term: Theoretical position
aka:
  - known endgame position
  - table position
kind: concept
plain: A theoretical position is a reduced-material arrangement whose result or method is known from endgame theory. Players steer their trades towards the ones they can win or hold. It is a pattern to verify and understand, not a shortcut around legal calculation.
does: Supplies a tested reference point for deciding whether to simplify, seek a win, hold a draw, or calculate a race exactly.
ask: Does this position match a known win, draw, or loss, and what is the human plan behind the verdict?
cues:
  - Reduced-material arrangement
  - King-and-pawn key-square position
  - Basic rook ending
  - Standard mating finish
trouble: A remembered rule is applied to a changed move order, pawn file, king square, or 50-move context.
at: [0.0, 0.36, 0.03]
pattern: pattern-chunking
links:
  - {to: tablebase, rel: measured by}
  - {to: passed-pawn, rel: see also}
  - {to: opposition, rel: see also}
variants:
  - label: Ending
    items:
      - id: ending-lucena
        name: "Lucena position"
        plain: "Rook and pawn against rook. The pawn is on the seventh rank, away from the edge files, with its king in front of it and the defending king cut off by at least one file. It is a win: the rook comes to the fourth rank to block the checks."
        why: "The attacking king stands in front of its pawn. When the defending king stands there, look at the Philidor position."
        sources:
          - work: wikipedia-lucena
            page: "introduction"
            quote: "If the side with the pawn can reach this type of position, they can forcibly win the game."
      - id: ending-philidor
        name: "Philidor position"
        plain: "The same material, with the defending king on or beside the promotion square and its rook on its third rank before the enemy king or pawn gets there. It is a draw: the rook waits on that rank until the pawn steps there, then checks from behind."
        sources:
          - work: wikipedia-philidor
            page: "introduction"
            quote: "The defending side should try to reach the Philidor position; the attacking side should try to reach the Lucena position."
      - id: ending-king-pawn
        name: "King and pawn against king"
        plain: "Usually a draw if the defending king blocks the square in front of the pawn. A win if the attacking king keeps the defender off the two squares in front of the pawn, as in the drawing. A pawn on an edge file is the exception."
        sources:
          - work: wikipedia-chess-endgame
            page: "King and pawn versus king"
            quote: "A draw results if the defending king can reach the square in front of the pawn or the square in front of that (or capture the pawn)."
          - work: wikipedia-chess-endgame
            page: "King and pawn versus king"
            quote: "If the attacking king can prevent that, the king will assist the pawn in being promoted to a queen or rook, and checkmate can be achieved."
      - id: ending-opposite-bishops
        name: "Opposite-coloured bishops"
        plain: "Each side has one bishop and they run on different colours. Two extra pawns may still not win, so the side that is behind wants this ending. The drawing is a draw with two extra pawns."
        sources:
          - work: wikipedia-opposite-bishops
            page: "introduction"
            quote: "Many players in a poor position have escaped a loss by trading down to such an endgame."
      - id: ending-wrong-bishop
        name: "Wrong bishop"
        plain: "Also called the wrong rook pawn. A bishop and an edge pawn cannot win if the bishop does not control the corner where the pawn promotes and the defending king reaches that corner. With the other bishop the same position is a win."
        sources:
          - work: wikipedia-wrong-bishop
            page: "Bishop and rook pawn"
            quote: "In an endgame with a bishop and a rook pawn, the wrong bishop is one that does not control the promotion square of the pawn."
sources:
  - work: chesscom-endgames-10-principles
    page: "Rule #9"
    quote: "What if you realized that in the majority of the endgames you play, the result is likely already decided or forced if the best moves are played by both sides?"
  - work: chesscom-endgames-10-principles
    page: Rule #9
    quote: "the endgame requires more knowledge of specific positions and patterns."
---
