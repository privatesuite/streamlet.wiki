Streamlet is a "Flat File Database" that takes advantage of JS Streams

An example program implementing streamlet with an Express application might look similar to this:
```js
const app = require('express')()
const streamlet = require('streamlet')
const path = require('path')

const config = {
  port: "3000"
  dbPath: path.join(__dirname, "db.sl")
}

let db = new streamlet(config.dbPath)

app.listen(config.port, async () => {
  await db.init()
  // Rest of your Application
})
```

Ensure that before any operations on the database are done that `await db.init()` this will open an append stream on the file noted in `config.dbPath`

# Variables of importance
| Variable | Type | Description | Example
| --- | --- | --- | --- |
| file | String | The direct path to the database file | `path.join(__dirname, 'db.sl')`
