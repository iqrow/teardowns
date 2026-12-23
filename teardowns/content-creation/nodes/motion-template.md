---
term: Motion graphics template
aka:
  - MOGRT
  - title template
  - Essential Graphics template
  - preset
kind: part
plain: A motion graphics template packages an animated design with a few easy controls, so an editor can reuse it without rebuilding the motion.
does: Protects the design logic while exposing only the text, colours, sizes, timing or media that a safe handoff needs.
ask: Which controls can another editor change, and what must stay protected so the motion still works?
cues:
  - "A template card with editable text, colour or numeric controls"
  - "The same entry, exit and layout behaviour surviving different words"
  - "A title, lower third or generator dropped into an editor's timeline"
range: "MOGRTs expose only the controls the author publishes; a Final Cut Generator can be static or animated."
trouble: A field is not exposed, a long name breaks the layout, or too many controls let the template drift away from the package.
at: [-0.36, 0.18, 0.02]
variants:
  - label: Published form
    items:
      - id: template-mogrt
        name: MOGRT
        plain: A .mogrt file made in After Effects or Premiere, then dropped into a Premiere timeline and changed through its controls.
        why: A MOGRT is defined by its packaged composition and exposed controls, not by a particular title, colour or software version.
        sources:
          - work: adobe-premiere-mogrt-overview
            page: Motion Graphics templates in Premiere
            quote: "A Motion Graphics template is a file type (.mogrt) that can be created in Adobe Premiere or Adobe After Effects. Packaged as templates with easy-to-use controls designed to be customized in Premiere, these templates give you the power of After Effects motion graphics."
      - id: template-final-cut
        name: Final Cut Pro template
        plain: A Motion project published as a Final Cut effect, transition, title or generator.
        why: It is a Final Cut template because a published Motion project appears in a Final Cut browser, not because it uses one particular browser category.
        sources:
          - work: apple-motion-final-cut-templates
            page: Intro to Final Cut Pro templates in Motion
            quote: "When you save a Final Cut Pro template in Motion, the resulting effect, transition, title, or generator automatically becomes available in one of the Final Cut Pro browsers."
      - id: template-packaged-media
        name: Packaged media template
        plain: "A template that carries its own still images, video clips and audio, with slots where the editor can swap in new ones. A MOGRT can be built this way."
        why: The shared feature is that the media travels inside the template, whatever the design looks like.
        sources:
          - work: jarle-leirpoll-mogrt-guide
            page: What a MOGRT can and can’t do
            quote: "MOGRTs can contain text, shape layers, solids, still images, video clips and audio."
          - work: jarle-leirpoll-mogrt-guide
            page: What a MOGRT can and can’t do
            quote: "MOGRTs can be made for media replacement, and can include placeholder video clips or still images that can be swapped out by the user."
sources:
  - work: adobe-premiere-mogrt-overview
    page: Motion Graphics templates in Premiere
    quote: "A Motion Graphics template is a file type (.mogrt) that can be created in Adobe Premiere or Adobe After Effects. Packaged as templates with easy-to-use controls designed to be customized in Premiere, these templates give you the power of After Effects motion graphics."
  - work: jarle-leirpoll-mogrt-guide
    quote: "They want the user to only be able to choose between a limited number of colors and fonts, so that they get a coherent look across all their videos on all platforms."
  - work: apple-motion-final-cut-templates
    page: Intro to Final Cut Pro templates in Motion
    quote: "A Final Cut Generator is nearly identical to any other Motion project—it can include text, shapes, replicators, camera moves and lighting, generators, and so on. It can be static or animated."
---
