* Create folder hello-world-docker
* Create file app.js
```
const express = require('express');
const app = express();
app.get("/", (req, res) => {
  res.send("hello world");
});
app.listen(3000, () => {
  console.log("My rest API on port 3000 is running");
});
```
* npm init
```
Package name : hello-docker
Entry point : App.js
```
* npm install express
* package.json: add start script
```
  "scripts": {
    "start": "node App.js"
  },

```