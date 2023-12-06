### Nov 13

We were originally going to use text files to store the game info and conversation history, but are now instead creating a class that just stores a game object instead as it is much easier and has the same functionality we want. Since by our design, games should be played in one sitting, we do not care about data persistence after we close the program, which would be where a text file would help.

### Nov 18

We originally thought of having a different View and ViewModel for the stories (i.e. when the werewolves killed a villager or when a player was voted out), but we decided upon just having a popup display the story instead, as it would be simpler to implement while maintaining the same functionality, as we wouldn't need to create an entire new Continue use case just to switch from a story back into the game.

### Nov 27 

We talked about how we wanted to implement a Player Factory so that it would make role assignment more scalable as we create more Player roles, but since our MVP only has two roles, we have left it out for now, and will consider it for the future.

We also discussed implementing the logic of CheckWin in the VotePlayer use case since technically wins are decided during VotePlayer (i.e. if there are 2 players and 1 werewolf left and a player is voted out, the werewolf is guaranteed to win as he can kill the remaining player at night), but at that point the application and business logic were already tied to doing it in the way such that games end when either all werewolves are dead or all villagers are dead.