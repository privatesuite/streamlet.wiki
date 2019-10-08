### `db.insert(object)`
```js
let db = new streamlet(path.join(__dirname, 'db.sl'))

async () => {
  await db.init()
  db.insert({item: 'foo', number: 1})
}
```

### `db.insertBulk(array)`
```js
let db = new streamlet(path.join(__dirname, 'db.sl'))

async () => {
  await db.init()
  db.insertBulk([{item: 'foo', number: 1}, {item: 'bar', number: 2}])
}
```