---
term: Silhouette
aka:
  - silhouette test
  - silhouette readability
  - one-ink silhouette
kind: concept
plain: "The outer contour a character presents when reduced to a solid black shape. It should stay recognisable at the smallest useful display size, with broad proportions and shape breaks doing the work instead of internal detail."
does: Lets people tell characters apart and read a pose when shading, colour and fine detail disappear.
ask: At the smallest display size, can you identify each figure and tell which way it faces with the names hidden and the shapes filled in?
cues:
  - A solid-black thumbnail still identifies the character
  - Broad proportions and major appendages make different contours
  - The pose reads without facial marks, colour or internal detail
  - Characters keep separate outer contours at the smallest useful size
trouble: "Characters collapse into the same outline, a pose hides their distinguishing masses, or recognition depends on facial marks, colour or tiny accessories."
at: [0.0, 0.55, 0.08]
links:
  - {to: agent-persona, rel: see also}
  - {to: bot-identity, rel: see also}
variants:
  - label: Drawing a small avatar
    items:
      - id: silhouette-outline
        name: One-ink silhouette
        plain: Start with solid shapes at display size. If the figures look alike, change the proportions, stance or outline of a major accessory before adding detail.
        sources:
          - work: jason-mitchell-illustrative-rendering-team-fortress-2
            page: Figure 2 caption, p. 2
            quote: "Even when viewed only in silhouette with no internal shading at all, the characters are readily identifiable to players."
      - id: silhouette-proportions
        name: Exaggerated proportions
        plain: Give the most expressive part of a small sprite more room. A larger head leaves enough pixels for a face and changes the outline at the same time.
        sources:
          - work: raymond-schlitter-top-down-character-sprites
            page: Character Sprite Reference
            quote: "When working with limited size the head usually takes up a third to half of the total sprite."
      - id: silhouette-clusters
        name: Pixel clusters
        plain: If you add a second tone, group its pixels into connected shapes. Check both sides of each edge. For example, two identical holes can make an ear look like a second eye.
        sources:
          - work: cure-pixel-art-tutorial
            page: Pixel Clusters
            quote: "Like puzzle pieces, the borders of a pixel cluster determine the shape of the pixel clusters it borders."
sources:
  - work: jason-mitchell-illustrative-rendering-team-fortress-2
    page: 4.1 Character Modeling, p. 2
    quote: "the silhouettes of the nine classes were carefully designed to be very distinct from one another"
  - work: jason-mitchell-illustrative-rendering-team-fortress-2
    page: Figure 2 caption, p. 2
    quote: "Even when viewed only in silhouette with no internal shading at all, the characters are readily identifiable to players."
  - work: jason-mitchell-illustrative-rendering-team-fortress-2
    page: 4.1 Character Modeling, p. 2
    quote: "The body proportions, weapons and silhouette lines as determined by footwear, hats and clothing folds were explicitly designed to give each character a unique silhouette."
  - work: walt-disney-family-museum-shape-language
    page: Shape Language, p. 1
    quote: "When used in character, object, and background design, shapes can tell a story, show personality, and illicit an emotional response in the viewer without using any words."
---
