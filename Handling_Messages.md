# Handling Messages

In index.js we've already added a system that routes all commands to a file to make the code more ordinated and the framework simplier to use.

To make a new command, make a new file in the folder **commands** with the name of the command (example: "**CommandName**.js") and write in it:
```javascript
exports.run = (message, msg, admin) => {
//code goes here
}
```
## Methods
These are all the methods we've made:

### `msg.send(message)`

message = string

### `msg.forward(id)`

id = string(valid telegram chat id)

### `msg.reply(message)`

message = string

### `msg.deleteMsg()`

Deletes the message arrived.

### `msg.sendImage(path)`

path = string(valid image file path)

### `msg.sendDocument(path)`

path = string(valid file path)

## Update Fields

* service = String
* event String
* reply_id String(or null if the message wasn't replying to anything)
* id String
* from [Peer](github.com/zRattly/NodeTGUserBot/wiki/Peer)
* to [Peer](github.com/zRattly/NodeTGUserBot/wiki/Peer)
* flags Integer
* out Boolean
* unread Boolean
* date Integer
* text String(the text received)
