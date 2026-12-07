# Beat Rush — Agent Tasks

## Task 1 — Create the Game Foundation
**ID:** BR-01

**Goal:** Create a basic game page with a running game loop.

**Steps:**
1. Create the main HTML file.
2. Set up the game screen with a dark background.
3. Create a basic animation loop that continuously updates.
4. Add a small visual indicator to confirm the loop is running.

**Acceptance Checks:**
- The game page opens without errors.
- The screen displays correctly.
- The animation loop continues running.

## Task 2 — Build the Game Layout
**ID:** BR-02

**Goal:** Create the main Beat Rush game screen.

**Steps:**
1. Add a circular play area in the center.
2. Create eight directional target positions around the circle.
3. Add the keyboard control instructions.
4. Add a start button and difficulty selector.
5. Use a bright neon color theme.

**Acceptance Checks:**
- All eight targets are visible.
- Each target has a clear direction.
- The start button and difficulty selector work.
- The layout is readable.

## Task 3 — Create Moving Notes
**ID:** BR-03

**Goal:** Make notes travel toward their matching directional targets.

**Steps:**
1. Create notes that spawn near the center.
2. Assign each note to one of the eight directions.
3. Animate notes moving outward toward their targets.
4. Make notes visually distinct from the targets.

**Acceptance Checks:**
- Notes appear during gameplay.
- Notes move toward the correct targets.
- Notes are visible and easy to distinguish.

## Task 4 — Add Keyboard Controls
**ID:** BR-04

**Goal:** Allow players to hit notes using eight keyboard controls.

**Steps:**
1. Add keyboard input detection.
2. Map Arrow Up to the top target.
3. Map D to upper-right.
4. Map Arrow Right to right.
5. Map S to lower-right.
6. Map Arrow Down to bottom.
7. Map A to lower-left.
8. Map Arrow Left to left.
9. Map W to upper-left.

**Acceptance Checks:**
- Each key activates its matching direction.
- Pressing the correct key can hit a note.
- Incorrect keys do not end the game.

## Task 5 — Add Original Synthesized Music
**ID:** BR-05

**Goal:** Create an original beat that plays during the game.

**Steps:**
1. Use the Web Audio API to generate drum sounds.
2. Create a steady beat that matches the note timing.
3. Synchronize note movement with the beat.
4. Add a sound on/off toggle.

**Acceptance Checks:**
- The game plays original synthesized sounds.
- Notes follow the beat.
- The sound toggle works.
- No copyrighted music is used.

## Task 6 — Add Scoring and Accuracy
**ID:** BR-06

**Goal:** Reward players based on how accurately they hit notes.

**Steps:**
1. Add Perfect scoring worth 100 points.
2. Add Good scoring worth 70 points.
3. Add OK scoring worth 40 points.
4. Add Miss scoring worth 0 points.
5. Track the player's score and accuracy.
6. Display the number of each type of hit.

**Acceptance Checks:**
- Correct hits receive the appropriate score.
- Poor timing receives fewer points.
- Missed notes count as misses.
- The score updates during gameplay.

## Task 7 — Add Difficulty and Song Length
**ID:** BR-07

**Goal:** Give players two difficulty settings and a complete round.

**Steps:**
1. Create Easy mode at 75 BPM.
2. Create Medium mode at 110 BPM.
3. Set Medium as the default difficulty.
4. Generate 32 notes per round.
5. Make sure both difficulties use the same scoring rules.

**Acceptance Checks:**
- Players can select Easy or Medium.
- The beat changes speed based on difficulty.
- Each round contains 32 notes.
- Both modes can be completed.

## Task 8 — Create the Results Screen
**ID:** BR-08

**Goal:** Display the player's performance after the song ends.

**Steps:**
1. Detect when all 32 notes have finished.
2. Display the final score.
3. Display accuracy and hit breakdown.
4. Calculate a final rank from S to D.
5. Add a Play Again button.

**Acceptance Checks:**
- The results screen appears after the song.
- The final score is correct.
- The rank matches the player's accuracy.
- Play Again starts a new round.

## Task 9 — Final Polish and Credits
**ID:** BR-09

**Goal:** Make the game presentable and ready for submission.

**Steps:**
1. Check that all buttons and controls work.
2. Fix visual problems and gameplay bugs.
3. Make sure instructions are easy to understand.
4. Add a credits screen stating that AI tools were used and describing what was created.
5. Check that the game can be restarted and played again.

**Acceptance Checks:**
- The game starts and finishes without errors.
- All eight controls work.
- Scoring and results display correctly.
- The game can be replayed.
- The credits screen is present.
- No copyrighted music or assets are included.
