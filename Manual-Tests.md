# Chat
## Create channels tests
### channel name
* passed: non latin characters, only _ name, not starting with Latin char, empty space before name, no space in-between, no space at the end, fixed room name length
### public
* minor issue: Chat Room List had an order to list user's room on top and other public rooms below. Now, it's mixed.
### private
### protected w/password
* error: not being able to create protected rooms
* minor issue: clicking the view icon in password part deletes the input

***

## Send DM tests

***

## Block users tests
### see no more messages from them

***

## Channel owner/administrator tests
### owner: set, change, and remove password
### owner: set other users as administrator
### administrator: ban or mute user for a limited time

***

## Invite other users to Pong Game through chat

***

## Access other users' profiles through chat
# 

# User
## Login


# Minor notes 
* Frontend compiler warning: [@vue/compiler-sfc] `defineEmits` is a compiler macro and no longer needs to be imported.