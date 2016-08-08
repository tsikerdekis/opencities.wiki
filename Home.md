Welcome to the OpenCities wiki!

## Want to help with development? The goal is to get the game in a playable state (~5-10 hours worth of gameplay for starters). Here are the next major milestones:

- Add more builds for cities
- Reduce blueprint complexity for user actions that need to verify using DeviceID (see comment below on how player communicates with server)
- Create a messaging alert system
- Create a chat
- Create android friendly version for game
- Create multiplayer modes (LAN, Steam, Android) that adapt depending on client
- Remodel everything, need less triangles (MUCH less).
- Moving some of the heavy routines from blueprints to c++

## Game Structure
MyOpenCitiesGamemode - contains the clock which is replicated to clients through game state, much of the processing is done in this mode. All the population moves are here to save up computation on clients.
MyGameState - has few variables relating to events
CameraPawnController - the controller of the player

HUDS directory - contains UI features. UI dir also contains UI features.

### How are player actions communicated to server (building something, trading etc.)
There are custom events that run on server and reside on CameraPawnController. These aim to transfer the device ID (unique player identifier currently) to a corresponding event on Gamemode where the device ID will be checked. The approach is meant to provide an extra measure of security for a hacked version of the game and a player. Eventually the routine won't transfer to Gamemode, it will just run on server within the camerapawncontroller and the device ID will be verified through cast to gamemode. 
