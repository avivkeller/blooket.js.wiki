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

## Part 4: Gold Quest Only Events
The blooket.js package has 3 events only for `Gold Quest`. Those events are `getgold`, `swap`, and `steal`.

### Part 4A: `getgold`
The `getgold` event is emitted after the `correct` event. It is emitted to tell you to collect your gold. When this event runs, you **NEED** to handle it with this function `game.getgold(/* 1,2 or 3 */)`. So, a good example is the one below:
```js
game.on("getgold", function() {
game.getgold(1)
})
```
### Part 4B: `swap`
The `swap` event is emitted when the prize chosen by `game.getgold()` is a `swap`. While handling `swap` you **MUST** use the `game.swap(/* Player name or example below*/)` function, for a better example, see below:
```js
game.on("swap", function(p) {
game.swap(Object.keys(p)[0]) /* This function steals from the first player received from the server. */
})
```
