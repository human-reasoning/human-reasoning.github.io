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
  items:
    - title: "Map"
      text: "We use human neuroimaging to construct structural connectivity maps of the brain circuits that support reasoning."
    - title: "Model"
      text: "We implement neural models on top of these structural circuits to simulate reasoning computations."
    - title: "Test"
      text: "We iteratively test and update these models against empirical human behavioral and neural data collected during reasoning tasks."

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
    changes: "colour-toned for this site"
  board:
    # Position after 7...Ne7, the move Tal is playing in the photograph.
    fen: "rnbqk2r/pp2nppp/4p3/b2pP3/1P1p2Q1/P1N5/2P2PPP/R1B1KBNR w KQkq - 1 8"
    from: "g8"
    to: "e7"
    label: "Chess diagram: the position after 7...Ne7 in Fischer vs. Tal, Leipzig Olympiad 1960. Black's knight has just moved from g8 to e7."
    title: "The position on the board"
    game: "Fischer – Tal, Leipzig Olympiad 1960 · drawn"
    moves: "1.e4 e6 2.d4 d5 3.Nc3 Bb4 4.e5 c5 5.a3 Ba5 6.b4 cxd4 7.Qg4 Ne7"

quote:
  text: "Human thought put a man on the moon."
  question: "Our question is: **How did it do that?**"
  caption: "Single-precision sine and cosine, Apollo 11 Lunar Module guidance computer"
  code: |
    SPCOS       AD  HALF
    SPSIN       TS  TEMK
                TCF SPT
                CS  TEMK
    SPT         DOUBLE
                TS  TEMK
                TCF POLLEY
                XCH TEMK
                INDEX TEMK
                AD  LIMITS
    POLLEY      EXTEND
                MP  TEMK
                TS  SQ
                EXTEND
                MP  C5/2
                AD  C3/2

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
