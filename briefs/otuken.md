# Brief: Ötüken (a 5v5 hero shooter, offline against bots)

Read AGENT_BRIEF.md first: its tools, rules and final report all apply. Only the goal
changes, because Ötüken is a game with no account.

The whole game is drawn by the engine in one canvas (Godot), so the accessibility tree is
nearly empty. Read the screen from screenshots and tap by coordinates. The emulator renders
3D in software, so the game runs slowly. Wait a few seconds after each tap before you judge
that nothing happened.

- Out of scope: "Player match" (rooms on the local network) and "Feedback" (never send a
  report). If a microphone permission prompt appears, deny it.
- The game starts in Turkish. The ENGLISH / TÜRKÇE button at the top right switches the
  language. Try the game in your persona's language if offered (only Turkish and English
  exist), and report any text left in the other language.
- Your goal, as your persona: on the home screen, find out what your hero does. Then change
  to a hero that suits you from the HEROES / KAHRAMANLAR tab, read one ability, and press
  SELECT / SEÇ. Pick a battlefield and a rival strength, then start a match with VS BOTS /
  BOTLARA KARŞI.
- In the match: move with the left thumb area (drag), look by dragging on the right side,
  shoot with the big round button at the bottom right, and use the skill buttons around it.
  Try to reach the objective named at the top (the tree, the enemy tuğ banner, or the cart).
  Pause with the button at the top left, then go back to the menu.
- Open Settings / Ayarlar and go through all four tabs. Change the graphics quality and the
  HUD size, then check that the HUD still fits the screen in a match.
- Report especially:
  - buttons that are too small to hit or overlap the screen edge or the notch;
  - text cut off, overlapping or unreadable over the 3D scene;
  - taps that do nothing;
  - anything you could not understand: what a button does, why you died, what the objective
    is;
  - screens that freeze for more than ten seconds.
