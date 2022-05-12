# Chat.vue

###  template
- Buttons to create a room 
- Listing all the rooms user has access
- Chat box to open up when a room is clicked
- Chat admin?
- Some other buttons i.e. join room, change room mode etc.

###  script
- mounted() 
	- a socket for the connecting user ( socket = io(localhost:3000/chat)
	- register some events to load real time data with the websockets i.e. messages, rooms etc.

- methods() -> functions to call when an event is triggered
	- create a chat room
	- join room / leave room
	- change mode
	- send message
 	- more: is admin, is owner, create game etc.


### more
additional components ideas: ChatBox, ChatListing, ChatAdmin, CreateChat








> mainly for teammates working together on chat, may be deleted later

