# The Jade Rabbit

**Play it here: https://arthur-dussaix.github.io/jade-rabbit/**

A small detective game where you interrogate three suspects by chatting with them.

A priceless jade figurine vanished from a hotel gallery during a seven-minute blackout. Question the art dealer, the night manager and the pianist in your own words, collect clues, catch the lies, then accuse the thief with the right evidence.

## How the chatbot works

There is no AI model behind it: each suspect is a rule-based chatbot.

- **Intent matching:** each question is normalised and matched against topic keywords (alibi, blackout, keys, fuse box…). A Levenshtein distance check tolerates small typos.
- **Personality:** every suspect has their own lines for each topic, and rotates them to avoid repeating themselves.
- **Memory:** clues you learn go into a notebook. The guilty suspect reacts differently once you know a clue and bring it up.
- **Stress:** confronting a suspect with contradictions raises their stress meter. Push the right one far enough and they crack.
- **Ending:** accuse the wrong person, or the right person with weak evidence, and the thief walks free.

## Run it

It's a single `index.html` file with no dependencies. Open it in a browser. Progress is saved in your browser.

## License

MIT. See `LICENSE`.
