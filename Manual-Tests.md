# Chat
## Create channels tests
### channel name
* passed: non latin characters, only _ name, not starting with Latin char, empty space before name, no space in-between, no space at the end, fixed room name length

### general
* passed: private rooms are invisible to non-members
* [ ] minor issue: Chat Room List had an order to list user's room on top and other public rooms below. Now, it's mixed.
* [x] **fixed** error protected w/password: not being able to create protected rooms
* [ ] minor issue protected w/password: clicking the view icon in password part deletes the input

### joining the chat
* passed: join button for public room works, user can join a room with password, leaving and joining again works,

### leaving chat
* passed: leaving a private chat immediately removes it from users room list
* passed: leaving a public chat results in showing the join button
* passed: leaving a public chat as the last user removes the room from the room list

### adding users
* passed: anyone can add anyone (user role plays no role in this - subject says nothing)
* passed: immediately becomes visible to user that has been added (on all connected sockets), if you try to add user thats already in it throws an error
* [ ] minor issue: user can add other users without joining the chat (subject says nothing so it should be fine)
* [ ] minor issue: once you add user to room, add users list does not say already in room immediately, you need click once more to make that feature visible. this is definitely not a priority. writing just for documenting purposes

## Send DM tests
* passed: message button on user card creates DM, user is able to send messages, DM appears on the other user side and other user receives msg immediately and is able to respond
* passed: leave chat button is disabled so no funny room name if someone tries to leave chat

## Block users tests
* passed: see no more DM messages from blocked users, blocking button available and works everywhere (in rooms and DMs)
* passed: normal room msgs are still visible
* passed: throws error when blocking second time
* passed: unblock button appears on DM chat, when unblocked the users can send msgs again
* [ ] minor issue: The message "You cannot send messages to 'user'" only appears after refreshing the page but anyways blocked user is not able to send msgs even though input field is still visible
* [ ] minor issue: the blocked user still has all chat history, the user who blocked only has recent msgs starting from unblocking
* [ ] minor issue: unblock button does not appear on another connection of same user but neither blocked nor the one who blocked are able to send msgs, after refreshing the page unblock appears correctly

## Channel owner/administrator tests
### owner: set, change, and remove password [edit privacy]
* [x] **fixed** error:  user cannot remove the password. backend throws a bad request exception.
* passed: edit privacy is invisible to non-owners
* passed: owner can edit privacy and set/change a password

### owner: set other users as administrator
* passed: only owner can set admins
* passed: once admin is set, the admin immediately sees the ban/mute options on right click

### administrator: ban or mute user for a limited time
* passed: upon being banned, you get a notification and room disappears from your list
* question mark: upon being banned, user loses its role status
* [ ] minor issue: if a admin bans the owner, no one can change the password for a protected room anymore (literal wording of the subject says owner should change the password and does not say anything about protected room any further so technically there is nothing wrong here according to the subject but from a user perspective it's a problem)
* passed: upon being muted, user gets notified, is not able to send msg from all connections (even newly created connections after mute), muted user still received msgs from the chat

## Invite other users to Pong Game through chat

## Access other users' profiles through chat
* passed: user card appears on right click, no message button for self, view profile button works
* passed: when another user becomes friend, online-offline icon appears on user card
* passed: message button works, creates a dm

# User
* passed: OAuth system of 42 intranet works
* passed: two-factor authentication works
* passed: choose a unique name
* passed: o upload an avatar, if not default avatar exists
* [ ] minor issue: after saving profile changes, the website does not direct you to your profile, the edit page remains open.
* passed: add other users as friends and see their current status (online, offline, in a game, and so forth)
* ? to be added stats (wins and losses, ladder level, achievements, and so forth)
* ? to be added Each user should have a Match History including 1v1 games, ladder, and anything else useful. Anyone who is logged in should be able to consult it.


# Minor notes 
* Frontend compiler warning: [@vue/compiler-sfc] `defineEmits` is a compiler macro and no longer needs to be imported.