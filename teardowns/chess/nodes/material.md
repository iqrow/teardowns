---
term: Material
aka:
  - material count
  - piece balance
kind: concept
plain: "The relative quantity and conventional value of the pieces and pawns still on the board. It is a concrete comparison, not a verdict by itself."
does: "Shows what has been won or sacrificed and frames whether exchanges, activity, or compensation need closer examination."
ask: "Who has more material, and what does the position give the side with less?"
cues:
  - Pieces and pawns still on the board
  - Captures and sacrifices reflected in the count
range: "A common guide is pawn 1, knight or bishop 3, rook 5, queen 9; the king has no point value."
trouble: "Counting points as the result while ignoring activity, king danger, or the position after an exchange."
at: [-0.62, 0.42, 0.04]
links:
  - {to: exchanges, rel: controls}
  - {to: piece-activity, rel: see also}
variants:
  - label: Imbalance
    items:
      - id: imbalance-bishop-pair
        name: "Bishop pair"
        plain: "Two bishops against a bishop and knight, or against two knights. Open the position when you have them. In a blocked position the knights can be the better pieces."
        sources:
          - work: wikipedia-bishop
            quote: "In an open endgame, a pair of bishops is decidedly superior to either a bishop and a knight, or two knights."
          - work: wikipedia-piece-value
            quote: "Knights gain up to 50% in closed positions"
      - id: imbalance-exchange
        name: "The exchange"
        plain: "A rook against a bishop or knight. The rook is usually worth more. Players still give it up on purpose to wreck a pawn structure or to plant a piece on a strong square."
        sources:
          - work: wikipedia-exchange
            page: "introduction"
            quote: "Having a rook for a minor piece is generally advantageous, since the rook is usually more valuable."
          - work: wikipedia-exchange
            page: "Exchange sacrifice"
            quote: "It is often used to destroy the enemy pawn structure"
      - id: imbalance-three-minors
        name: "Three minor pieces"
        plain: "Three bishops and knights against a queen or two rooks. The count says the sides are about level, and the three pieces are often slightly stronger."
        sources:
          - work: wikipedia-piece-value
            quote: "three minor pieces (nine points) are often slightly stronger than two rooks (ten points) or a queen (nine points)"
sources:
  - work: chess-com-piece-value
    page: What Are Chess Piece Values?
    quote: "Chess piece values give us a relative worth for each piece. This information helps us determine what piece should be traded for another piece, how we evaluate an exchange, and even how computer engines evaluate a position!"
  - work: chess-com-piece-value
    page: What Are Chess Piece Values?
    quote: "These point values don't determine who wins a game (the goal of chess is to deliver checkmate, not to capture the most pieces)."
---
