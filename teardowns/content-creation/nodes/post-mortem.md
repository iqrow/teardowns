---
term: Post-mortem
aka:
  - video review
  - what worked
  - retro
kind: process
plain: After publishing, compare the video’s numbers with your channel’s usual
  numbers, find the cause of each difference, and write down what to keep and
  what to change.
does: Turns each video into a lesson for the next.
ask: Compared with my usual video, what was different, and why?
trouble: "You read the click rate an hour after upload and panic, or you read the numbers, feel good or bad, and change nothing."
at:
  - 0.732
  - 0.135
  - 0.012
pattern: pattern-build-test-learn
links:
  - {to: packaging, rel: see also}
  - {to: hook, rel: see also}
variants:
  - label: What the numbers say
    items:
      - id: read-package
        name: "Few clicks, long watch"
        plain: "People who open the video stay, but few open it. Look at whether your viewers want the topic, then at the title and thumbnail. The edit is not the first suspect. Check that the video was not simply shown to far more people than usual."
        sources:
          - work: alec-opperman-three-analytics-numbers
            page: "Click-through Rate"
            quote: "If your YouTube videos are generating long watch times but your channel is struggling to grow, you might have a click-through problem."
          - work: alec-opperman-three-analytics-numbers
            page: "You’ve got a bad title and thumbnail"
            quote: "Sometimes the video is great, but the title and thumbnail aren’t enough to draw a viewer in."
            flag: "Leaving the edit until last is our inference."
          - work: alec-opperman-three-analytics-numbers
            quote: "There are some topics that your target audience might not be interested in, no matter how creative your thumbnail and title are."
      - id: read-promise
        name: "Many clicks, short watch"
        plain: "The title and thumbnail promise something the opening does not give. Fix the promise or get to it sooner. It is not always clickbait: an honest video with a slow start reads the same way."
        sources:
          - work: youtube-help-impressions-click-through-rate-faqs
            quote: "You can tell if your thumbnail is clickbait if it's getting high CTR but low average view duration and lower than expected Impressions."
          - work: alec-opperman-three-analytics-numbers
            page: "Your thumbnail and intro don’t align"
            quote: "This is usually a symptom of clickbait, but not always. If your video promises a comprehensive Descript tutorial, but spends the first 5 minutes talking about your personal journey to find Descript, viewers will inevitably stop watching and hurt your watch time."
      - id: read-spread
        name: "Click rate falls as reach grows"
        plain: "Leave it alone. The video is being shown to people beyond your usual viewers, and they click less. If reach is flat and the click rate still falls, this is the wrong reading."
        sources:
          - work: youtube-help-impressions-click-through-rate-faqs
            quote: "If a video gets a lot of impressions (such as if it appears on the Home Page), it's natural for the CTR to be lower."
          - work: alec-opperman-three-analytics-numbers
            page: "When to ignore these signals"
            quote: "If your click-through rate is low because the video is gaining a huge audience, know that you can rest easy."
      - id: read-outranked
        name: "Good rates, few impressions"
        plain: "The video beats your usual ones, but other channels’ videos may be beating it. Compare it with those, and be wary of the good rates: a small, loyal audience lifts them."
        sources:
          - work: youtube-help-impressions-click-through-rate-faqs
            quote: "Even if a video is performing well compared with other videos on your channel, it may be that videos from other channels are performing even better."
          - work: youtube-help-impressions-click-through-rate-faqs
            quote: "Videos with fewer impressions and views can sometimes have higher click-through-rates or average view durations because they've been viewed by a narrower, more loyal audience."
sources:
  - work: youtube-help-impressions-click-through-rate-faqs
    quote: "It’s important to look over your click-through-rate after getting a substantial number of impressions. Avoid checking your click-through-rate immediately after uploading."
  - work: youtube-help-content-tab-analytics-tips
    page: Appeal, engagement, satisfaction and same-type comparisons
    quote: Comparing against your typical retention will show if that video is performing better than average.
  - work: youtube-help-measure-key-moments-for-audience
    page: Key moments and detailed activity
    quote: "We suggest that you review your dips to better understand why audiences lost interest in a particular segment."
---
