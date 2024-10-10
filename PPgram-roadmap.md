# Welcome to the PPgram roadmap!

This page is the main Roadmap for the whole PPgram project, including API and UI.

## PPP - PPProto(low priority):
1. Write the PPProto, which will be a protocol for usage of PPgram API:
- The main purpose is to unite API and UI, so that any change in API won't cause any unnecessary changes on the client side
- PPproto will be written purely in C/C++
- It will provide easy-to-use wrappers for C# and Rust
- It must be staticly compiled and linked
- Automatic communication with PPgram API
- It must provide all existing messages as Structs, without using any Json for the safety purpose
- Automatic Optimization Features 

## PPgram API

1. Last Seen online
2. Profile & Messages editing, deletion
3. Groups
- Members
- Info(photo, username)
4. Profile & Groups descriptions(About Me)
5. Pins(in PM and Groups)

Server(intern) features:
1. Move database from Cassandra to Scylla for the performance purpose
2. Max RAM size for session
3. Database Connections Pool:
 - Restrain connections to 200
 - If no more connections are available, give the least busy connection
4. Refactor messages
5. SSL/TLS
6. Subscribe every user in the group to one centralized Connection, which will relay every event in the chat to all of the users without traversing all sessions 
7. If user didn’t explicitly mark the previous messages as read, and sends a new one, all previous messages are automatically marked as read
8. photo and video preview generation

## PPgram UI
Planned features:
- [x] Global errors and notifications handling
- [x] Custom mobile compatible dialog system 
- [x] Show hand pointer on buttons
- [x] Customizable desktop layout
- [x] Logic migration from old PPgram-desktop
- [x] New messages design
- [ ] Media UI support
> - [x] Files
> - [x] Images (preview)
> - [ ] Open media internally
> - [ ] Image compression (low priority)
- [ ] Text formatting support
- [ ] Cross platform app file management
- [ ] More functional input field design (choose reply/attachment)
- [ ] Advanced chat history UI 
- [ ] Message manipulation (edit/delete etc.)
- [ ] Profile page
- [ ] Profile settings 
- [ ] Group creation
- [ ] Group settings
- [ ] Side Panels
> - Customizable row
> - Show/Hide panels
- [ ] Mobile UI


Low priority features:
* Profile cosmetics
* UI Animations
* Localization
* Theming
* GIF/Emoji support
* Voice messages support
* Add color to dialog buttons

**VERY** long planned features:
* Wall (Rename)
* Calls (Video included)
* Call groups 