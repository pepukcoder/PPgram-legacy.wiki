# Welcome to the PPgram roadmap!

This page is the main Roadmap for the whole PPgram project, including API and UI.

## PPgram API

API:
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

## PPgram UI
Planned features:
* Global errors and notifications handling
* Custom mobile compatible dialog system 