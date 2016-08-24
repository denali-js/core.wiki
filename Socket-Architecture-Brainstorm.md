This page tracks our discussion / brainstorming around how Denali should support socket transports.

## Key Tasks

- [ ] What are common use cases for sockets?
- [ ] What are the fundamental primitives we'll use to represent sockets?
- [ ] Which specific underlying libraries will we use?
- [ ] What does the implementation look like?

## Use cases

* Chat
  * Many "rooms"
  * Presence in the room
  * Data sent may or may not be "resource" based (i.e. there may be a Message model, or may not)
  * Authentication required (usually needs to auth as same user via HTTP for management/prefs and sockets for actual chat)
* Live / streaming data
  * I.e. stock ticker, analytics "live" feed
  * Resourceful data pushed as updates
  * Authentication may or may not be required
* Notifications
  * I.e. "you have a new message"
  * Data sent may or may not be "resource" based (i.e. there may be a Notification model, or may not)
  * Authentication required
* App updates
  * I.e. notify the browser of a deploy so it can show a "Refresh to get new version" screen
  * Data is probably not "resource" based
  * Authentication probably not required
  * "Broadcast" style - send to all connected clients

## Primitives

* Channels / Rooms
  - Along the lines of `this.channel('chat.{id}', 'chatRoom')` in the router.
* "Unified" actions (i.e. actions that can be invoked by HTTP or sockets, with the transport's specifics abstracted away)

## Library options

* Socket.io?
* Primus?
* Websockets?
* Third party vendors?
  * Pusher
  * Pubnub

## Implementation notes

* Does Denali ship with a client side library? I.e. something that would handle room/channel membership, presence, etc (if the underlying primitive supports that)