# Sampaguita_Group2_repository
# Overclocked Odds: Exploit, Breach, & Memory

In this skill-based and memory practice game, you play as a teenager pulled inside a rigged gambling game. Instead of relying on luck or pay-to-win strategies, you must use logic, pattern recognition, memory practices, and rewriting exploits against Robot opponents to break out of the game.

**Computer Science 2 — Yearlong Programming Project**  
**Grade & Section:** 8 - Sampaguita (Group 2)  
**Team Members:** Xyrene Adrian P. Galvan, Nathalie Kate B. Subido, Brentt Ethann R. Yap  
**Repository:** `Sampaguita_Group2_repository`

---

## About the Game

Many luck-heavy and pay-to-win games treat players who want to win through skill unfairly. Overclocked Odds: Exploits, Breach, & Memory uses a completely different mechanic where you must play fairly against the rigged system.

To win, you have to:
- Outplay rigged game rounds using exploits while managing suspicion risk so you do not trigger alert guards.
- Be more focused and lower suspicion through memory challenges focused on sequences, patterns, and recall.
- Track your performance across sessions to spot strong modes, risk habits, and areas for improvement.

---

## Game Modes & Mechanics

### Rigged Games (vs. Robot Opponent)
- Uno: Exploit unfair card rules and recolor or adjust cards/rules to gain to gain an advantage.
- Mini-Roulette: Bet on colors or numbers on an 8-slot wheel where the Robot cheats and rigs unfair picks but can be countered with X-Ray Peek, nudging, or adjusting bets after deployment.
- Dice Battles: Roll 3 dice against the Robot (whose dice are locked toward 5s and 6s) and deal damage equal to the total difference, using abilities like Flip, Value Swap**, Copy Paste, Freeze Screen, and skill-timed Super Swipe to manage suspicion and trigger combo loops.

### Memory Challenges
- Sequence Recall: Memorize and repeat sequences of numbers or cards in order.
- Information Recall: Remember key details, passwords, or codes needed later in gameplay.
- Pattern Recognition: Spot missing numbers and recognize patterns or combinations.
- Memory Training Mode: Lets players practice memory exercises.

### Progression & Risk
- Advance through security zones and gambling games  toward the Core AI Mainframe boss encounter.
- Balance exploit usage against suspicion levels and mainframe overload risks while chaining combos and memory accuracy.

## Application & Record Management Features

- Full CRUD on Session Logs: Create, view, update, search, filter, sort, and delete match and memory records with input validation and confirmation prompts.
- Statistics & Progress Reports: Calculate win rates, exploit counts, average suspicion levels, combo streaks, and memory scores, and generate breakdowns of your strongest/weakest modes, risk patterns, and next steps.
- Persistent JSON Storage:  Loads session data at startup (with safe handling for missing or empty files) and saves updates on save or exit.

## Data Structure
Each round or memory challenge is saved locally in a JSON file (such as `data/sessions.json`) with no personal info collected. Every record stores:

- `record_id` (string): Unique ID like `"SES-001"`
- `date` (string): Date played (`YYYY-MM-DD`)
- `mode` (string): Minigame or memory drill played (e.g., `"Dice Battles"`, `"Sequence Recall"`)
- `outcome` (string): Result like `"Win"`, `"Loss"`, or `"Completed"`
- `damage` (integer): Score or damage dealt
- `exploit_used` (integer): Number of exploits used
- `suspicion_level` (integer): Suspicion level during or after the run
- `combo_streak` (integer): Best combo or loop streak
- `memory_score` (floar): Memory challenge score or accuracy
- `notes` (string): Short note about the run

## Programming Concepts & Planned Stack

Built in Python using core CS2 concepts and standard libraries:
- Functions & Arguments for game logic, record operations, and displaying.
- Loops (`while` / `for`) & Conditionals (`if-elif-else`) for menus, turn loops, validation, exploit effects, and searching and filtering
- Python Lists for `session_records`, hands/rolls, exploits, and sequences/patterns
- Libraries: `json`, `random`, `datetime`, and `time`

---

## Inspiration & References

- *Dispatch* (AdHoc Studio, 2025) — hacking minigames, point systems, and choice-driven outcomes
- *Pony Island* (Daniel Mullins Games, 2016) — being trapped inside a deceptive arcade game
- *Dr Kawashima's Brain Training for Nintendo Switch* (Nintendo, 2020) — sequence, pattern, and information recall drills and accuracy tracking
```[cite: 1.2, 1.7]

<ElicitationsGroup message="How would you like to build on this README?">
  <Elicitation label="Add installation, run, and folder structure sections" query="Expand the README with planned folder structure, Python run instructions, and sample JSON usage."/>
  <Elicitation label="Trim into a shorter GitHub overview" query="Condense the README into a shorter, punchier version suited for a class project repository."/>
</ElicitationsGroup>
