# Quick start

#### installation

```sh
 npm i devspeed-filterjs
```
#### setup

```js
const {TextFilter} = require('devspeed-filterjs');

const message = new TextFilter({
  text: "shut the **** up", // set the text that is being manipulated
  disableBlackList:  false, // set to false by default.
  customBlacklist: ['foo', 'aah'], // create the custom blacklist.
})
```

***


# FilterTextOptions 
## text: `string`

> The text that is being manipulated


