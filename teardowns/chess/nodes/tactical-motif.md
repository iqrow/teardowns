---
term: Tactical motif
aka:
  - named tactic
  - tactical theme
kind: concept
plain: "A tactical motif is the reusable relation that makes a combination work: a fork, pin, skewer, discovered attack, double check, overloaded defender, or removal of a defender. The name is a retrieval handle for the board geometry, not a substitute for checking legality and replies."
does: Lets a player recognise a concrete relation quickly and choose a forcing continuation.
ask: Which named relation is present, and what changes when the defender moves or is removed?
cues:
  - Fork, pin or skewer
  - Discovered attack or double check
  - Overloaded defender
  - Defender removed from a relation
trouble: The label is noticed but the exact geometry, king safety, or final material is not checked.
at: [0.0, 0.0, 0.04]
pattern: pattern-chunking
links:
  - {to: chunk, rel: made by}
  - {to: forcing-moves, rel: made by}
  - {to: mating-pattern, rel: see also}
variants:
  - label: Motif
    items:
      - id: motif-fork
        name: "Fork"
        plain: "One piece attacks two targets at once. Look for it when two loose pieces, or a piece and the king, sit on squares one move can reach."
        sources:
          - work: wikipedia-chess-tactic
            page: "Fork"
            quote: "A fork is a move that uses one piece to attack two or more of the opponent's pieces simultaneously"
      - id: motif-pin
        name: "Pin"
        plain: "A piece cannot safely move because something more valuable stands behind it on the same line. The less valuable piece is in front."
        sources:
          - work: wikipedia-chess-tactic
            page: "Pin"
            quote: "A pin is a move that inhibits an opponent piece from moving, because doing so would expose a more valuable (or vulnerable) piece behind it."
      - id: motif-skewer
        name: "Skewer"
        plain: "The same line as a pin with the order reversed. The valuable piece is in front, has to move, and leaves the other to be taken."
        sources:
          - work: wikipedia-chess-tactic
            page: "Skewer"
            quote: "similar to a pin, except that the enemy piece of greater value is in front of the piece of lesser value"
      - id: motif-discovered
        name: "Discovered attack"
        plain: "One piece moves away and opens a line for the piece behind it. The moving piece can make a second threat of its own."
        sources:
          - work: wikipedia-chess-tactic
            page: "Discovered attack"
            quote: "A discovered attack is a move that allows an attack by another piece."
      - id: motif-double-check
        name: "Double check"
        plain: "A discovered attack in which both pieces give check. Capturing one attacker or blocking one line is not enough, so the king must move."
        sources:
          - work: wikipedia-chess-tactic
            page: "Discovered attack"
            quote: "A double check always forces the opponent to move the king, since it is impossible to defend against attacks from two directions in any other way."
      - id: motif-remove-defender
        name: "Remove the defender"
        plain: "Capture or chase off the piece that guards the target, then take the target. Use it when the target itself is defended just enough."
        sources:
          - work: fide-chess-for-refugees-curriculum
            page: "p. 119"
            quote: "Another way of winning a piece: Remove the defender!"
sources:
  - work: fide-chess-for-refugees-curriculum
    page: pp. 115–116
    quote: "What is a so-called skewer? A skewer is somehow a reversed pin. The difference is that the most valuable piece is under direct attack"
  - work: fide-chess-for-refugees-curriculum
    page: p. 118
    quote: "After a double check, the king must always move."
  - work: fide-chess-for-refugees-curriculum
    page: p. 119
    quote: "Another way of winning a piece: Remove the defender!"
  - work: murray-chandler-how-to-beat-your-dad-at-chess
    page: tactical and mating pattern collection
    flag: book text not opened in this pass
---
