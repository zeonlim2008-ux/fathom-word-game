# Fathom

An underwater word-guessing game. Find the hidden 4, 5 or 6 letter word before your diver runs out of air.

## How to play

Each guess takes the diver 10 m deeper. Every letter reports back:

- **Anchored** (coral circle): right letter, right place.
- **Adrift** (arrow): the letter is in the word, and the arrow points toward where it belongs.
- **Sunk** (small dark circle): no (more) of that letter in the word.

Once per round, a **sonar ping** reveals one letter in place but costs a dive.

- 4-letter words: 6 dives. 5 and 6-letter words: 5 dives.
- **Daily** mode gives everyone the same word each day; **Free** mode never runs out.
- Stats are saved in your browser, and you can copy a spoiler-free result to share.

## Run it

No build step. Open `index.html` in a browser, or serve the folder:

```
python -m http.server
```

## Files

- `index.html`: the whole game (HTML, CSS and JavaScript).
- `words.js`: answer words and accepted guesses.

## Credits

Word lists derived from SCOWL (Kevin Atkinson; see the notice in `words.js`) and the MIT-licensed npm package `an-array-of-english-words`.
