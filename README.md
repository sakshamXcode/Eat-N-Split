<img src=".github/banner.webp" alt="Eat N Split: who owes whom after dinner" width="100%">

# Eat N Split

**Dinner with friends, minus the maths.** Pick a friend, enter the bill and your part, say who paid, and it keeps the running balance: who owes whom, and how much.

## What is inside

- Add a friend with a name and a picture
- Split one bill at a time. The friend's part is worked out for you
- Red when you owe, green when they owe you

## See it at work

<picture><source media="(max-width: 600px) and (prefers-reduced-motion: reduce)" srcset=".github/film-phone-still.webp"><source media="(prefers-reduced-motion: reduce)" srcset=".github/film-still.webp"><source media="(max-width: 600px)" srcset=".github/film-phone.webp"><img src=".github/film.webp" width="100%" alt="Eat N Split. What: A small React app that keeps one number per friend: what they owe you, or you owe them. Why: After three dinners nobody remembers who paid, and asking is awkward. How: 1. Pick the friend you ate with. Or add a new one. Red: you owe them. Green: they owe you. 2. Type the bill and your part. The bill is 60, your part is 20. So the rest is theirs: 40. 3. Say who paid. You did, so Anthony owes you 40. One number, no discussion."></picture>

## Who it is for

<picture><source media="(max-width: 600px)" srcset=".github/use-phone.svg"><img src=".github/use.svg" width="100%" alt="Who it is for. Friends after dinner who do not want to calculate at the table. People who share a flat and take turns with the shopping. Somebody who starts with React and wants an example that fits in one file."></picture>

## How it works

One number per friend. Plus or minus says who owes.

<picture><source media="(max-width: 600px)" srcset=".github/flow-phone.svg"><img src=".github/flow.svg" width="100%" alt="How Eat N Split works: Pick a friend, then Bill and your part, then The rest is theirs, then Who paid, then New balance. One example, Dinner with Anthony: 1. You ate with Anthony. 2. The bill is 60, your part is 20. 3. 60 − 20: the other 40 are his. 4. You paid. 5. Anthony owes you 40. Next to his name it turns green."></picture>

<details><summary>The same steps in words, with the files that do them</summary>

1. **Pick a friend.** Or add a new one. <sub>you</sub> [`App.js`](src/App.js)
2. **Bill and your part.** Two numbers. <sub>you</sub> [`App.js`](src/App.js)
3. **The rest is theirs.** Bill minus your part. <sub>React</sub> [`App.js`](src/App.js)
4. **Who paid?** Decides plus or minus. <sub>you</sub> [`App.js`](src/App.js)
5. **New balance.** Green: they owe you, red: you owe. <sub>State</sub> [`App.js`](src/App.js) → step 1 (next dinner)

</details>

## Built with

React, with state kept in one place and passed down. No other libraries, which makes it a good first project to read: everything is in [`src/App.js`](src/App.js).

## Run it

```bash
git clone https://github.com/sakshamXcode/Eat-N-Split.git
cd Eat-N-Split
npm install
npm start
```

A practice project from [Jonas Schmedtmann's React course](https://www.udemy.com/course/the-ultimate-react-course/), built to learn how to think in state.

---

More of my projects, and a small toy version of me that dances: **[sakshamxcode.github.io](https://sakshamxcode.github.io)**
