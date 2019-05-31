# Peer Object

The peer is an object containing all informations of an user.
In our example, msg.**to** is the peer object.

## Object:

* `peer_id` = Integer(chat/user id)

* `id` = String

* `phone` = String

* `peer_type` = String

* `flags` = Integer

* `first_name` = String

* `last_name` = String

* `print_name` = String

* `username` = String

* `title` = String

* `members_num` = Integer

* `kicked_count` = Integer

* `participants_count` = Integer

* `admins_count` = Integer

## Methods:

### `peer.send("message")`

message = string

### `peer.sendImage(path)`

path = string(path to an image)

### `peer.foward(id)`

id = string(id of the message to foward)

### `peer.sendDocument(path)`

path = string(path to a file)