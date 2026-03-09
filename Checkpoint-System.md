# Checkpoint System #

The Checkpoint System allows the player to interact with checkpoints in the game world, saving their progress when they reach a checkpoint. If the player dies or falls into a death zone, the system respawns the player at the most recently activated checkpoint. The system is designed to be simple to integrate and configure within Unity, requiring only the correct tags to be set on objects.

### Tags and Setup ###

To ensure the checkpoint system works correctly, the following tags must be used in your Unity project:

Player Tag:
Tag Required: Player
The player object must be tagged with Player for the checkpoint system to detect collisions and activate when the player enters a checkpoint.

Death Zone Tag:
Tag Required: Death
Objects that act as death zones (e.g., pits or hazards) should be tagged with Death. When the player enters a death zone, the system will trigger a respawn at the last touched checkpoint.

Checkpoint Tag:
Tag Required: Checkpoint
The Checkpoint has a child object called "SpawnPointTrigger". This object should have the Checkpoint Tag assigned in the prefab.

## How the System Works ##

Checkpoint Activation:
- When the player enters a checkpoint trigger (collider with isTrigger enabled), the OnTriggerEnter method of the Checkpoint class is called.
- The checkpoint system will check if the object that entered the trigger is the player (using the Player tag).
- If the player touches the checkpoint, it activates the checkpoint and saves it as the current checkpoint in the CheckpointSystem. This is done by calling the SetCheckpoint method, which assigns the touched checkpoint as the active one.

Checkpoint Memory:
-The checkpoint system remembers the last activated checkpoint using the _currentCheckpoint variable in the CheckpointSystem script. Whenever a new checkpoint is touched by the player, the system updates the current checkpoint and activates it (using the Activate() method on the checkpoint). The Activate method triggers a particle effect for visual feedback, showing that the checkpoint has been reached.

Respawning:
If the player enters a death zone (an object tagged as Death), the PlayerDeath script will call the RespawnPlayer method from the CheckpointSystem.
The RespawnPlayer method will move the player to the last touched checkpoint, or the default spawn point if no checkpoint has been set. The player will be placed at the checkpoint's position and rotation.