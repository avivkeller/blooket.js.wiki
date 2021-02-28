# Using Blooket.JS

## Part 1: Joining
To join a game using Blooket.js, use the following command:
```js
game.join(PIN,"NAME","BLOOK")
```
This runs the `join` function, which then connects you to the game.

## Part 2: Events
Throughout the game, `blooket.js` emits events. For more information on these events, see [Events at `blooket.js.org`](https://blooket.js.org/#line5)

## Part 3: Answering
To answer a question, catch `QuestionStart` like so:
```js
game.on("QuestionStart", function() {
  game.answer(game.autocorrect())
})
```
or 
```js
game.on("QuestionStart", function() {
  game.answer(/* Number 1-4 */)
})
```