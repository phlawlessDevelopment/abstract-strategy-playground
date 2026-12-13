# Abstract Strategy Playground

**Invent, build and playtest one original abstract strategy game in Godot 4.** If I send you this README with no other instructions, start immediately. You own every design and implementation decision. Choose the idea yourself, finish it and leave me a playable build. Only ask me something if you genuinely cannot proceed without my answer.

I want to finish my first game thinking **“I know what I’ll try next time.”** Aim for a two-minute teach, a 5–15 minute match and a reason to play the same starting position twice.

## Two hard rules

- **Do not look at other games.** No browsing this repo for inspiration, reading old versions through Git, searching online, watching footage or borrowing another game's code, rules, art or interface. Read this brief and applicable workspace instructions. Check only that your chosen folder name is free. Technical documentation is fine.
- **NO BELLS.** Bells are off limits as a theme, style, mechanic, name, image, metaphor or sound. That includes chimes and disguised substitutes. Pick an entirely different direction.

## Find something worth playing

Do this exploration yourself. Keep sketches temporary. I don't need a pitch meeting or a list of rejected ideas.

1. **Go wide before judging.** Generate twelve one-sentence ideas in three separate batches. Each sentence must say what the player does, what it costs them and how they win. Leave names, art and lore for later.
   - Start one batch from the everyday work of four people with very different occupations. Choose fresh occupations for this run. Translate a difficult judgment each person makes into a rule.
   - Start another from four different feelings you want a player to experience halfway through a turn. What information or power would produce that feeling?
   - For the last batch, identify assumptions the earlier ideas share. Break a different assumption in each design. Give at least one idea a chance even if you have no idea how to draw it yet.
2. **Remove the duplicates.** Imagine explaining optimal play without using any themed nouns. If two ideas now sound alike, replace one. Push the strangest promising idea further by removing the rule that makes it feel familiar.
3. **Play the two most different contenders.** Make tiny, disposable versions of their rules. A script or a hand-worked sequence of positions is enough. For each, play both sides from the opening through an ending. Try to break it by repeating the simplest profitable action.
4. **Choose by what happened.** Find a position where two moves look good for different reasons. Play out both against a strong reply. What could you have seen a turn earlier? Prefer the design where a small change in the position reverses your preference. If neither produces a real dilemma, go back and invent another.

## Earn the rematch

Build the simplest playable version first. Leave enough time to change the rules after playing. Keep luck low, consequences readable and the ending decisive. A theme is optional. If you use one, let it help me predict how things work.

- **Try to ruin the game.** Play greedily, stall, repeat a move, rush the objective and exploit moving first. Swap sides. Look for a winning routine, a lead that can't be challenged, long stretches of forced moves and turns spent waiting for an inevitable result.
- **Try a different rule.** Take the weakest part of a real match and change or remove one rule. Replay from the same position. Keep the version that produces better decisions, even if it means discarding work. If the central action still feels routine, switch prototypes before polishing.
- **Test the rematch.** Replay the opening with a different plan. Check that the opponent can notice and respond. Random self-play can expose bugs and bias. An even win rate alone tells you very little about whether a person will care.

## Make it easy to sit down and play

I should be able to launch it alone and start playing immediately. For a competitive game, include a competent computer opponent that plays by the same rules and a same-screen two-player option. A genuinely solo design should have a clear challenge and replay value.

Teach through the first interaction. Show the goal, legal actions, whose turn it is, what just changed and why the game ended. Let me inspect consequences before committing where that helps. Make restart and rematch obvious.

Give the game its own visual identity. Choose a composition, materials, typography and motion that make the central action easy to read. Let the play area dominate. Distinguish states by more than colour. Inspect the running game at different window sizes and fix anything confusing, cramped or hard to see.

## Deliver one finished game

- Work entirely inside a new `<game-name>/` folder. Keep this README unchanged. Use Godot 4 and GDScript, separate rules from presentation, and keep the game self-contained and playable offline. Ignore generated caches and builds inside your folder.
- Run a headless launch and automated tests for legal moves, endings, deadlocks and any repeatable positions. Play complete matches through the interface. Check restart, every mode and the result screens. Fix problems and rerun the checks.
- Include a Linux x86_64 release preset with an embedded PCK. Export to `build/linux/<game-name>.x86_64` inside your folder. Launch the final binary and play it. Re-export after changes.
- Write a short `RULES.md` that a friend could teach across a table. Start your game's own `README.md` with contributor names, known models and roles. Include run and test commands.
- Leave changes uncommitted. No pushing, publishing or modifying shared infrastructure.

When you finish, give me the pitch, exact launch commands and what you verified. Tell me about **one actual decision from playtesting** and what changed when you tried the alternative. Be candid about the weakest part and anything you couldn't test.
