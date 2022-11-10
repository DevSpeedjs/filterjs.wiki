***
### text: `string`

> The text that is being manipulated.

```js
 const message = new TextFilter({text: "hello, world!"})
```

***

### textoveride:`boolean`

> Controls how The text is updated, `textoverride` is false by default

```js 
 const message = new TextFilter({textoveride: true})
```

***

### censorWith: `string`,

> change the blacklist censor symbol to whatever you like,

```js
 const message = new TextFilter({censorWith: "%"})
```

***

### customBlacklist: `string[]`
> Allow you to set a custom blacklist
```js
const message = new TextFilter({
    customBlacklist: ["foo", "boo"]
})
```
censor
```js
message.censor("boo to you") // results "%%%% to you"
```

***
