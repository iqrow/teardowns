---
term: "Aiming and accuracy"
aka: [aim, leading the target, shot prediction, aim skill, spread]
kind: process
plain: "How the AI picks the point it shoots at, and how far its shots may miss."
does: "Sets how dangerous an armed opponent feels. A computer can work out a perfect shot with ease, so its error has to be designed."
ask: "Where will the target be when the shot arrives, and how large an error should this opponent make?"
cues: ["Shots that land ahead of a running player", "First shots that miss and later ones that close in", "A rocket aimed at the floor beside the target"]
range: "With projectile weapons in Quake III, an aim skill above 0.4 leads the target in a straight line, and above 0.8 predicts its exact movement."
trouble: "Shots spray around a target that stands still, trail behind one that runs, or never miss."
at: [-0.2, -0.02, 0.03]
links:
  - {to: target-selection, rel: see also}
  - {to: reaction-time, rel: see also}
  - {to: deliberate-mistakes, rel: see also}
  - {to: difficulty-levels, rel: see also}
variants:
  - label: "Aim point"
    items:
      - id: aim-current
        name: "Where the target is"
        plain: "Aim at the target's present position. Choose it for a weapon that hits instantly. With a slow projectile it is the mark of an unskilled bot, because a moving target has gone when the shot arrives."
        sources:
          - work: van-waveren-quake-iii-arena-bot
            page: "Section 13.2, p. 70"
            quote: "When the bot is using an instant hit weapon like the rail gun then the spot to aim at is always right on the enemy."
          - work: van-waveren-quake-iii-arena-bot
            page: "Section 13.2, p. 70"
            quote: "If the bot is not very skilled it will not take enemy movement into account at all when firing."
      - id: aim-lead
        name: "Straight-line lead"
        plain: "Aim where the target will be if it keeps its speed and direction. Choose it for projectiles that take time to arrive. A target that jumps, turns or meets a wall breaks the guess."
        sources:
          - work: van-waveren-quake-iii-arena-bot
            page: "Section 13.2, p. 70"
            quote: "When the bot is a little bit more skilled the bot will linearly extrapolate the position of the enemy."
          - work: id-software-quake-iii-arena-source
            page: "ai_dmq3.c, BotAimAtEnemy"
            url: "https://raw.githubusercontent.com/id-Software/Quake-III-Arena/master/code/game/ai_dmq3.c"
            quote: "//best spot to aim at VectorMA(entinfo.origin, (dist / wi.speed) * speed, dir, bestorigin);"
      - id: aim-simulate
        name: "Predicted path"
        plain: "Run the target's movement forward with the game's own physics and geometry, then aim at the result. Choose it when targets fall, jump or run into walls. Quake III keeps it for its most skilled bots."
        sources:
          - work: van-waveren-quake-iii-arena-bot
            page: "Section 13.2, p. 70"
            quote: "These bots take the physics and surrounding geometry into account to predict where to aim to get the projectile to hit the enemy."
          - work: van-waveren-quake-iii-arena-bot
            page: "Section 8.2, p. 50"
            quote: "> 0.8 & <= 1.0 = enemy exact movement leading"
      - id: aim-splash
        name: "The ground beside it"
        plain: "Hit the floor or a wall next to the target with a shot that explodes. Choose it for weapons with a damage radius, unless the target is so close that the blast would hit the shooter too."
        sources:
          - work: van-waveren-quake-iii-arena-bot
            page: "Section 13.2, p. 70"
            quote: "For instance projectiles that inflict radial damage when exploding on impact can be aimed at nearby geometry."
          - work: van-waveren-quake-iii-arena-bot
            page: "Section 13.3, p. 71"
            quote: "firing a rocket launcher close to the enemy is not very wise because the explosion of the rocket would also damage the bot."
      - id: aim-reappear
        name: "Where it will reappear"
        plain: "Shoot at the spot where a hidden target should come back into view. Quake III's bot assumes the shortest path towards itself, so a player who waits or takes another way is not there."
        sources:
          - work: van-waveren-quake-iii-arena-bot
            page: "Section 13.2, p. 70"
            quote: "The bot always assumes the enemy is coming back into view using the shortest path towards the bot."
  - label: "Accuracy"
    items:
      - id: accuracy-fixed
        name: "Fixed spread"
        plain: "Work out the perfect shot, then add a random error drawn from the same spread every time. It serves in many cases. With visible projectiles it looks wrong, because the spread never tightens on a target that stands still."
        sources:
          - work: young-ai-follies-targeting
            quote: "This is serviceable in many cases, but falls apart when the enemy is using visible projectiles."
          - work: young-ai-follies-targeting
            quote: "Even if both the bot and their target were stationary, the bot would keep the same bullet spread."
      - id: accuracy-settling
        name: "Settling aim"
        plain: "Start inaccurate and improve as the fight goes on. Choose it when the player needs time to react to a surprise attack, as in BioShock."
        sources:
          - work: young-ai-follies-targeting
            quote: "For AI, the accuracy should start out very low on a moving target and go up to near 100% as the AI draws a bead on the player."
          - work: pc-gamer-hidden-game-design
            quote: "This lets the designers spring surprise attacks, but still give the player time to react to incoming fire."
            flag: "A news report of a GDC talk that drew on developers' tweets."
          - work: pc-gamer-hidden-game-design
            quote: "Enemies have an accuracy curve that increases the longer they're in a battle, so they start extremely inaccurate and become quite accurate over the length of an encounter."
            flag: "A news report of a GDC talk that drew on developers' tweets."
sources:
  - work: van-waveren-quake-iii-arena-bot
    page: "Section 8.2, p. 50"
    quote: "> 0.4 & <= 0.8 = enemy linear leading"
  - work: young-ai-follies-targeting
    quote: "The old-school approach was to just have the enemy determine the perfect shot (an effortless calculation) and then have their aim randomly spread around that point in some sort of Gaussian distribution."
  - work: van-waveren-quake-iii-arena-bot
    page: "Section 7.1, p. 47"
    quote: "These limitations will have to be explicitly implemented in the bot AI to make the bot appear more human-like."
---
