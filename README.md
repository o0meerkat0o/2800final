# Discrete Quest

A cute battle-style study game for the CS 2800 final. Pick a zone, fight a monster, and answer discrete math questions to attack. Wrong answers hurt you and get saved to the Mistake Ghost so you can drill them again.

## Play

Open `index.html` in a browser. There is no build step and no install. Progress (XP, per-zone accuracy, missed questions) is saved in your browser's local storage.

Keys 1 to 4 pick an answer, and Enter moves to the next question.

## Zones

Logic, sets, induction, functions and countability, relations, counting, graphs, discrete probability, random variables, concentration bounds, and automata and languages. The Final Boss mixes every topic and hides the topic label, so you have to recognize the idea yourself.

## Adding questions

Questions live in `questions.js`. Each one has a prompt `q`, the correct answer `a`, three wrong answers `w`, and an explanation `e`. Answer order is shuffled at play time. Append to a topic's array rather than reordering, since a question's id is its topic plus its index and the Mistake Ghost tracks those ids.
