---
# Home page content. Each block below is one section of the home page
# (layout: layouts/index.html). Text supports Markdown.

hero:
  eyebrow: "Cognitive neuroscience · Human intracranial EEG"
  title: "Laboratory for Human Reasoning"
  lede: "We are a cognitive neuroscience lab dedicated to understanding the neural basis of human reasoning and association. We use cognitive tasks coupled with neural and behavioral recordings to investigate phenomena like logical inference and strategic planning."
  actions:
    - label: "Our mission"
      url: "about/"
    - label: "Join us"
      url: "join/"
      style: "ghost"

mission:
  eyebrow: "Our mission"
  statement: "To construct a faithful computational model of the mesoscale neural dynamics of reasoning in the human brain."
  text: "We are building toward a future in which the neural computations underlying reasoning can be formally described and used to inform clinical and technological innovation."
  link:
    label: "About the lab"
    url: "about/"

approach:
  eyebrow: "How we work"
  title: "Three tightly linked efforts, running in parallel"
  # Label on the arrow that runs from the last step back to the second.
  loop: "Update the model"
  # art: which drawing to show (layouts/partials/lhr/strategy-<art>.html); alt describes it.
  # key: legend entries under the drawing (marks: node, fibre, exc, inh, rec, sim).
  items:
    - title: "Map"
      text: "We use human neuroimaging to construct structural connectivity maps of the brain circuits that support reasoning."
      art: "map"
      alt: "Diagram: four brain regions linked by bundles of white-matter fibers."
      key:
        - { mark: "node", label: "Region" }
        - { mark: "fibre", label: "Connection" }
    - title: "Model"
      text: "We implement neural models on top of these structural circuits to simulate reasoning computations."
      art: "model"
      alt: "Diagram: the same four regions as a neural model. Excitatory connections end in arrows and inhibitory connections end in bars; one region also inhibits itself."
      key:
        - { mark: "exc", label: "Excitatory" }
        - { mark: "inh", label: "Inhibitory" }
    - title: "Test"
      text: "We iteratively test and update these models against empirical human behavioral and neural data collected during reasoning tasks."
      art: "test"
      alt: "Diagram: the four regions placed on a side view of the brain, two of them reached by depth electrodes, above a recorded trace and the model's simulated trace."
      key:
        - { mark: "rec", label: "Recorded" }
        - { mark: "sim", label: "Simulated" }

origins:
  eyebrow: "An ancient question"
  title: "People have tried to write down the rules of reasoning for more than two thousand years."
  text: "Long before anyone could record from a brain, thinkers in Greece, India and China each set out to describe what makes an inference sound. We are asking how the brain draws one."
  items:
    - region: "Greece"
      date: "4th century BC"
      work: "Organon"
      author: "Aristotle"
      image: "images/origins/aristotle-organon.png"
      alt: "Illustrated portrait of Aristotle: a grey-haired, bearded man in a blue cloak fastened with a bronze brooch."
      text: "Aristotle's six works on logic. The *Prior Analytics* sets out the syllogism, the earliest formal study of logic that survives."
      example: "If A is predicated of all B, and B of all C, A must be predicated of all C."
      source: "*Prior Analytics* I.4, trans. A. J. Jenkinson"
    - region: "India"
      date: "c. 6th century BC – 2nd century AD"
      work: "Nyāya Sūtras"
      author: "Attributed to Akṣapāda Gautama"
      image: "images/origins/akshapada-gautama-nyaya-sutras.png"
      alt: "Illustrated portrait of an elderly sage with long white hair in a topknot, a long white beard, prayer beads and an ochre robe."
      text: "The founding text of the Nyāya school counts inference (*anumāna*) among the means of valid knowledge and sets out a five-part argument, from proposition to conclusion."
      example: "There is fire on the hill, because there is smoke. Wherever there is smoke there is fire, as in a kitchen. The hill has smoke. So there is fire on the hill."
      source: "A classic example of the five-part argument"
    - region: "China"
      date: "Late 4th – mid 3rd century BC"
      work: "Mohist Canons"
      author: "The later Mohists"
      image: "images/origins/later-mohists-canons.png"
      alt: "Illustrated portrait of a scholar with dark hair tied up under a cloth cap, a short beard and a grey-blue robe."
      text: "Anonymous followers of Mozi analysed disputation (*biàn*): when a name fits a thing, and when an inference carries over from one statement to a parallel one."
      original: "白馬，馬也；乘白馬，乘馬也。"
      originalLang: "zh-Hant"
      example: "A white horse is a horse; riding a white horse is riding a horse."
      source: "*Mozi*, Lesser Selection (*Xiǎoqǔ*)"

chess:
  eyebrow: "Strategic planning"
  statement: "If you've ever wondered how the mind thinks its way through a game of chess, so do we!"
  text: "At the 1960 Chess Olympiad in Leipzig, world champion Mikhail Tal reaches for his knight while 17-year-old Bobby Fischer studies the board. Every move is a small act of logical inference and strategic planning, the kind of reasoning we study in the brain."
  photo:
    src: "images/bundesarchiv-bild-183-76052-0335-tal-fischer-1960.jpg"
    alt: "Black-and-white photograph of a tournament chess game. Bobby Fischer, hand pressed to his forehead, watches Mikhail Tal move a piece. Name placards for the USA and the Soviet Union and a chess clock sit on the table, and a crowd of spectators stands behind them."
    caption: "Mikhail Tal vs. Bobby Fischer, Chess Olympiad, Leipzig, 1960"
    credit: "Bundesarchiv, Bild 183-76052-0335 / Kohls, Ulrich"
    source: "https://commons.wikimedia.org/wiki/File:Bundesarchiv_Bild_183-76052-0335,_Schacholympiade,_Tal_(UdSSR)_gegen_Fischer_(USA).jpg"
    license: "CC BY-SA 3.0 DE"
    licenseUrl: "https://creativecommons.org/licenses/by-sa/3.0/de/deed.en"
  board:
    # Position after 7...Ne7, the move Tal is playing in the photograph.
    fen: "rnbqk2r/pp2nppp/4p3/b2pP3/1P1p2Q1/P1N5/2P2PPP/R1B1KBNR w KQkq - 1 8"
    from: "g8"
    to: "e7"
    label: "Chess diagram: the position after 7...Ne7 in Fischer vs. Tal, Leipzig Olympiad 1960. Black's knight has just moved from g8 to e7."
    title: "The position on the board"
    game: "Fischer – Tal, Leipzig Olympiad 1960 · drawn"
    moves: "1.e4 e6 2.d4 d5 3.Nc3 Bb4 4.e5 c5 5.a3 Ba5 6.b4 cxd4 7.Qg4 Ne7"

apollo:
  eyebrow: "Apollo 11 · 1969"
  intro: "This is the [subroutine](https://github.com/chrislgarry/Apollo-11/blob/master/Luminary099/SINGLE_PRECISION_SUBROUTINES.agc) from the mission guidance computer onboard the Apollo 11 Lunar Module that computes single-precision sine and cosine."
  aside: "Cool? We think so too."
  text: "It’s a practical solution to a hard problem, built under tight constraints, by people who had to accomplish a mission."
  quote: "Human thought put a man on the moon."
  question: "Our question is: **How did it do that?**"
  listing:
    title: "Single precision sine and cosine"
    meta: "Luminary099 · p. 1102"
    caption: "From Luminary 1A (build 099), the Lunar Module's guidance software for Apollo 11. This listing was assembled on July 14, 1969, two days before launch."
    source: "https://github.com/chrislgarry/Apollo-11/blob/master/Luminary099/SINGLE_PRECISION_SUBROUTINES.agc"
    sourceLabel: "Full source on GitHub"
    # Columns: label, instruction, operand, original comment. Keep the 6-space base indent.
    code: |2-
              COUNT*  $$/INTER
      SPCOS   AD      HALF      # ARGUMENTS SCALED AT PI
      SPSIN   TS      TEMK
              TCF     SPT
              CS      TEMK
      SPT     DOUBLE
              TS      TEMK
              TCF     POLLEY
              XCH     TEMK
              INDEX   TEMK
              AD      LIMITS
              COM
              AD      TEMK
              TS      TEMK
              TCF     POLLEY
              TCF     ARG90
      POLLEY  EXTEND
              MP      TEMK
              TS      SQ
              EXTEND
              MP      C5/2
              AD      C3/2
              EXTEND
              MP      SQ
              AD      C1/2
              EXTEND
              MP      TEMK
              DDOUBL
              TS      TEMK
              TC      Q
      ARG90   INDEX   A
              CS      LIMITS
              TC      Q         # RESULT SCALED AT 1
  notes:
    title: "Reading the listing"
    items:
      - label: "SPCOS"
        text: "Cosine is sine shifted by a quarter turn. Angles are scaled so that 1 means 180°, so adding `HALF` adds 90°."
      - label: "SPSIN · SPT"
        text: "Fold any angle into the range −90° to +90°, where the polynomial is accurate, using sin(180° − θ) = sin θ."
      - label: "POLLEY"
        text: "Sine as a polynomial in four multiplications: sin(90°·x) ≈ 1.5706x − 0.6432x³ + 0.0727x⁵, within about 0.0001. The constants are stored at half size to fit the 15-bit word, and `DDOUBL` doubles the answer back."
      - label: "ARG90"
        text: "At exactly ±90° the answer, ±1, is too big for the word, so the routine returns the largest value a word can hold instead."

landscape:
  eyebrow: "How we think about it"
  title: "In the brain, reasoning is a trajectory across a neural subspace."
  text: "So how does the brain do it? We can think of it geometrically. Each well in this landscape is a step in the reasoning process, and the path moves from one step to the next."
  figure:
    image: "images/landscape/surface.png"
    alt: "Illustration: a curved surface with four wells, the third much deeper than the others. A dashed path of arrows runs from a dot in the first well through the second and third wells to a dot in the fourth. Labels mark a dot as a representation, an arrow as an operation and the surface as the grammar."
    caption: "An illustrative landscape, not measured data."
  # The first three labels are drawn on the figure, in this order.
  terms:
    - label: "Representation"
      text: "Each dot is a representation: a compressed state of the problem."
    - label: "Operation"
      text: "Each arrow is an operation, which transforms one representation into the next."
    - label: "Grammar"
      text: "The surface itself is the grammar: the rules and priors that make some operations easy and others hard."
  steps:
    title: "One path through the wells"
    items:
      - "Start with raw information"
      - "Prune it to what's relevant"
      - "Pull in a schema from memory and operate on it"
      - "Search and evaluate, then settle on an answer"
  thesis: "Reasoning, then, is the trajectory of representations and operations across its grammar."
  reading:
    title: "Further reading"
    items:
      - text: "Momennejad, I. (2026). Algorithmic grammar of flexible cognition: A walk through latent operations. *PsyArXiv* (preprint)."
        doi: "10.31234/osf.io/cjv3g_v1"
      - text: "Kazanina, N., & Poeppel, D. (2023). The neural ingredients for a language of thought are available. *Trends in Cognitive Sciences*, 27(11), 996–1007."
        doi: "10.1016/j.tics.2023.07.012"

methods:
  eyebrow: "Methods"
  items:
    - "Human intracranial EEG"
    - "Eye tracking"
    - "Computational neural models"
    - "Structural connectivity"
    - "Cognitive tasks"

join:
  title: "We are actively seeking collaborators and new team members."
  text: "If you are interested in working together, please get in touch!"
  action:
    label: "How to get in touch"
    url: "join/"
---
