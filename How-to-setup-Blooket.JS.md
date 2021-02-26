To setup Blooket.JS, you can use the following snippet in your JavaScript files.

```js
Blooket = require("blooket.js")
var game = new Blooket()
```

Let's Talk about this: 
> var game = new Blooket()

The `new Blooket()` specifies that `Blooket` is a constructor, and `game` is an instance of `Blooket`

If you don't understand the line above, take a look at the `Understanding blooket.js`, or you pretend that the line above makes perfect cents. 😉 

You can add options when running `var game = new Blooket()`, like so:
```js
var game = new Blooket({
option: value
})
```
Below is a table listing the available options.
  | Option     | Description                                                                | Type                              | Values                | Default Value |
  |------------|----------------------------------------------------------------------------|-----------------------------------|-----------------------|---------------|
  | repeat     | Once the client answers all questions, will it start over                  | Boolean                           | true/false            | true          |
  | blookcash  | (Factory Mode Only) How much cash each block should give.                  | Integer                           | Any number            | 100           |
  | blooktime  | (Factory Mode Only) How long between the books generating cash             | Integer (milliseconds)            | Any Number            | 1000          |
  | answertime | (Battle Royale Mode Only) How long it took the client to answer            | Integer (milliseconds 1 to 20000) | Any number 1 to 20000 | 1             |
  | cafebonus  | (Cafe Mode Only) The amount of cash to give the client after every answer. | Integer                           | Any number            | 100           |
  | towerbonus  | (Tower Defense Mode Only) The amount of cash to give the client after every answer. | Integer                           | Any number            | 1           |

So, if I wanted `repeat` to be `false`
I would say 
```js
var game = new Blooket({
repeat: false
})
```
And, if I wanted `repeat` to be `false`, and `towerbonus` to be `50`
I would say 
```js
var game = new Blooket({
repeat: false,
towerbonus: 50
})
```
That is how to setup Blooket.JS