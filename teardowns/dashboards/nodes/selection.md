---
term: Filter selection
aka: [multi-select, checkboxes, radio buttons]
kind: knob
plain: The choices that can be active together.
does: Use one choice for mutually exclusive periods. For several channels, show checkboxes. Spell out the result as “Email or chat, assigned to me” so people can predict which rows qualify.
ask: Can I add chat without losing email, and what does clearing both mean?
cues: [Checked channels, Visible matching condition]
trouble: A second selection silently replaces the first.
at: [-0.7, 0.5, 0.09]
variants:
  - label: Allowed choices
    items:
      - id: many
        name: Multiple
        plain: Include more than one channel.
        sources:
          - work: ibm-carbon-filtering
            quote: Use a multiselect filter when the user has the option to pick more than one attribute
      - id: one
        name: Single
        plain: Choose one period.
        sources:
          - work: ibm-carbon-filtering
            quote: Use a single-selection filter when the user can pick only one attribute
sources:
  - work: ibm-carbon-filtering
    quote: Use a multiselect filter when the user has the option to pick more than one attribute
---
