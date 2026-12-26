# 🎄 Jingle Match

A Christmas memory game for Year 3. Play solo to beat your move count, or split the class into **Elves** and **Reindeer** for a team challenge on one shared screen.

**18 numbered cards** · **9 matching pairs** · **No timer**

## Start a game

Open `index.html` in a modern browser. If you downloaded the project as a ZIP, extract it first. No installation or account is required.

The game opens in **Solo** mode. Choose **2 Teams** for a whole-class game. Each round uses nine pictures chosen at random from a set of sixteen.

## How to play

1. Choose two different numbered cards to reveal their pictures.
2. If the pictures match, both cards stay face up. If they differ, they turn back over. Try to remember which picture was under each number.
3. Keep playing until all nine pairs are face up.

| Mode | Scoring | Goal |
| --- | --- | --- |
| **Solo** | Every two cards you turn over count as one move, including misses. | Find all nine pairs in as few moves as possible. A perfect round takes nine moves. |
| **2 Teams** | Elves start. A match earns one point and another turn. A miss passes play to the other team. | Finish with the most pairs. Five pairs guarantee a win, but play continues until all nine are found. |

## Classroom activity

**Learning intention** — I can remember where a picture was and explain how that helped me choose a card.

Display the board and ask one student from the active team to call out the first number. Once the picture appears, invite a teammate to choose the second card and explain their thinking. Rotate speakers after each turn, even when the same team plays again.

> “I think the bell is under 12 because we saw it when we turned over 4 and 12.”

After the round, ask which was easier to remember — the card number, its position on the board or a nearby picture.

## Controls

| Control | What it does |
| --- | --- |
| **?** | Shows the rules for both modes. |
| **Speaker** | Turns sound effects on or off. |
| **New game** | Clears the score and shuffles a fresh board. Choose **Keep playing** to cancel during a round. |
| **See board** | Leaves the completed board visible for discussion. |
| **Play again** | Starts another round in the same mode. |

## Teacher and hosting notes

- The finish message says “Happy holidays, Year 3!” To adapt it for another class, search for that phrase in `index.html`.
- Scores last for the current round. Refreshing the page starts a new solo game.
- The game skips confetti when the device requests reduced motion.
- The game logic, styles and sound effects are contained in `index.html`. The supplied file also references an external Cloudflare Web Analytics script after the closing `</html>` tag. The game does not depend on that script. Remove it if you want a copy with no external script requests.
