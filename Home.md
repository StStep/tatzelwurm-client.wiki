Welcome to the wiki for the client portion of the game Code-name Tatzelwurm.
It is a simultaneous-turn mass-battle game.

This game targets the following ideas:

* Strategy over tactics
* Feel like planning out a battle
* Units have predictable movement
* Asymmetrical army composition
* Ability to learn and expect movement patterns and actions but still allowing surprise

### Game Flow

A match has the following flow:

1. Faction selection - player knows possible enemy factions
2. Army Selection - player knows selected enemy faction
3. Deployment - player knows about most of the enemy army, terrain, and what the win conditions are
4. Council of War - players knows non-hidden enemy deployment and can perform last minute changes
5. Battle commences, consists of turns
6. Battle ends once a player meets the win conditions, or after a set number of turns

A turn within a battle has the following flow:

1. Give commands to units
2. Click to complete turn
3. Wait for opponent to do the same
4. Review the provided turn resolution
5. Continue to next turn

### Client and Server

The game is split into two applications: client and server.
Two separate clients connect to a common single server to play a match.
The server application contains the simulation process and match arbitration.
The client application contains the user interfaces for match creation, command input, and viewing the turn resolutions.
