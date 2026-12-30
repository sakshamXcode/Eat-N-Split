<img src=".github/banner.webp" alt="Eat N Split: who owes whom after dinner" width="100%">

# Eat N Split

**Dinner with friends, minus the maths.** Pick a friend, enter the bill and your part, say who paid, and it keeps the running balance: who owes whom, and how much.

## What is inside

- Add a friend with a name and a picture
- Split one bill at a time. The friend's part is worked out for you
- Red when you owe, green when they owe you

## How it works

One number per friend. Plus or minus says who owes.

<a href=".github/flow.svg"><picture><source media="(max-width: 600px)" srcset=".github/flow-phone.svg"><img src=".github/flow.svg" width="100%" alt="How Eat N Split works: Pick a friend, then Bill and your part, then The rest is theirs, then Who paid, then New balance"></picture></a>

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
