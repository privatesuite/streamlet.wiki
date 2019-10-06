Data is never actually deleted from the database file<sup>1</sup>, Instructions are appended to the file instructing the parser to ignore the data.

### `db.delete(id)`
```js
let db = new streamlet(path.join(__dirname, 'db.sl'))

async () => {
  await db.init()
  db.delete('hFkEXrkuRyGQAf8t7vzshw/0000000000')
}
```


<sup>1: As of now</sup>