## General
The player can be stunned by the stun component. It sends a request to the player stun request handler. The request handler looks if the player can be stunned again. If so then it sends a stun intent to the statemachine. This makes this system flexible and easy to add new gameobjects that can stun the player.

***

## Stun component
The stun component use a trigger collider to detect collision. It try to get the player strun request handler. This means if the stun component is set on a gameobject that has a trigger collider it will stun the player. 

### Script link
- [Stun component](https://github.com/MikeHuijgen/Proef-proeve-team5/blob/develop/Proef-proeve/Assets/Scripts/Framework/StunComponent/StunComponent.cs)

***

## Player stun request handler
This class is handling the request from the stun component. Whenever the player gets a collision with a stun component the `player stun request handler` looks if the player is allowed to be stunned. When the player is stunned for the first time a cooldown timer will go off. If the timer is running the player can't be stunned. This is to prevent the player to be stun locked.

### `PlayerStunRequestHandler.cs code explaination`
| Variable name | Explanation |
|------ |------|
| coolDownTime (Float) | This is the time that needs to go by so the player get stunned again |
| stunIntentReference (StateIntentData) | The reference to the stun intent |
| _countDownTimer (CountdownTimer) | The timer that we use for the countdown. Custom made timer |
| OnStunRequest (Event action) | This is an event that goes off when the stun is allowed. The statemachine listen to this event and will switch the state to the given intent |

| Method name | Explanation |
|------ |------|
| RequestStun() | The method that gets called when the `stun component` collides with the player |

### Script link
- [PlayerStunRequestHandler](https://github.com/MikeHuijgen/Proef-proeve-team5/blob/develop/Proef-proeve/Assets/Scripts/Framework/PlayerStunRequestHandler/PlayerStunRequestHandler.cs)

***

## Stun state
This handles all the logic of the stun state. It will have a countdown timer that counts down for a stun cooldown. When the cooldown is over the state will be completed. 

### `StunState.cs`
| Variable name | Explanation |
|------ |------|
| stunDuration | The duration the player will be in the stun state |
| _stunCountdownTimer | The timer we use to countdown the stun duration | 

### Script link
- [Stun state](https://github.com/MikeHuijgen/Proef-proeve-team5/blob/develop/Proef-proeve/Assets/Scripts/Framework/States/StunState.cs)