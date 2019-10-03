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
* Dockerfile
```FROM node:9-slim
WORKDIR /App
COPY package.json ./App
RUN npm install
COPY . /App
CMD ["npm","start"]
```
* Build the docker image (six steps described above)
```
docker build -t node-docker-tutorial .
```
* Error message ... No output found???
Step 6/6 : CMD ["npm","start"]
 ---> Using cache
 ---> 922222d9d872
Successfully built 922222d9d872
Successfully tagged node-docker-tutorial:latest
SECURITY WARNING: You are building a Docker image from Windows against a non-Windows Docker host. All 
files and directories added to build context will have '-rwxr-xr-x' permissions. It is recommended to 
double check and reset permissions for sensitive files and directories.