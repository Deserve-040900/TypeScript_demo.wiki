# Get a full fake REST API
### Install JSON Server

```cmd
npm install -g json-server
```
Create a db.json file with some data or you can run the statement below it will automatically create a db.json file
```cmd
json-server --watch db.json
```
```json
{
  "posts": [
    { "id": 1, "title": "json-server", "author": "typicode" }
  ],
  "comments": [
    { "id": 1, "body": "some comment", "postId": 1 }
  ],
  "profile": { "name": "typicode" }
}
```
### Start JSON Server
```cmd
json-server --watch db.json
```
Now if you go to http://localhost:3000/, you'll get the Home page of JSON Server

> **Note:** you must go to a directory outside your current directory or create a new directory to install JSON-Server

Normally the port of the server and the client port is usually http://localhost:3000, to avoid the program running with the same port you can `set PORT` in `package.json` or use cmd to set port for Server

```cmd
serve -s build -l 4000
```
For environment using `Node` and `Express` you can be researching on [Static Server](https://create-react-app.dev/docs/deployment/)