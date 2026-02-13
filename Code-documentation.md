# Code documentation 
Within this page we write all our documentation about all the mechanics we build for this game. 

## Framework
<details>
  <summary>InputHandler.cs</summary>

The `InputHandler.cs` is used to have a central place to handle the users input. The InputHandler works with the new input system Unity provides. This means the InputHandler need to have the player input component on the same gameobject.

<img width="457" height="791" alt="image" src="https://github.com/user-attachments/assets/11f2762f-4b2a-421d-90c4-a07a5a7fdaa8" />

When input is detected an event invokes. A different class can subscribe to this event. The event gives a `StateIntentData` as an argument. With this data you can see what type of input is deteced. For example the statemachine will use this data to see to which state he need to switch. 

</details>

<details>
  <summary>State machine & states</summary>

wat is de state machine en de states?
Uitleg over de state machine en de methods in het script?
Uitleg over de states en alles werkt?

### General
To separte the player logic we use a design pattern named the [state machine pattern](https://en.wikipedia.org/wiki/Finite-state_machine). We have multiple states not limited to the move state, jump state or stun state. The state machine is the brain and swaps the states. The state machine gets an state intent and use this to get the state he needs to swap to. A state has logic for that state, so for example the move state has logic to move the player around the planets.  

### State machine
The state machine is a component on the player. The state machine purpose is to handle switching states, making states update and swap to the default state if a state is completed. The state machine listen to an event that is on the input handler. With the `intentData` the state machine looks what state is linked to the given intent. After it gets the state it checks conditions to make sure the state machine can assign the new state to the current state. When everything is correct the state machine let the current state know it needs to exit, then it swaps assigned the new state to the current state and calls the enter method on the now new current state.

| Variable name | Explanation |
|------ |------|
| OnNewActiveState ( Event handler ) | The event that is called when state machine switch states. It also gived the state name as an argument. |
| intentDataToStates ( Array ) | The array where you can link an intent with a state. This array will be converted into a dictionary later in a method. |
| defaultState ( BaseState ) | The default state for when there is no input or if a state is done. | 
| _currentActiveState ( BaseState ) | The active state at the current moment. So when you move the move state is the _currentActiveState. | 
| _intentDataToStateDictionary ( Dictionary ) | The dictionary that will save the links between the intents and the states. | 

| Method name | Explanation |
|------ |------|
| OnNewStateIntent(object sender, StateIntentData intentData) | When the state machine listen to the input handler and there is input this method will be called. It gets two arguments `sender` and `intentdata`. With the intentData the method will get the state linked to the intent, checks the conditions and switch the state. |
| CheckAllConditions(BaseState newState) | This method will check conditions with the given state. If it pass everything it `returns true` if any of the conditions is not met then it will `return false`. |
| SwitchState(BaseState newState) | The method will switch the current state to the given state. It calls the exit method on the old state and the calls the enter method on the new state. It also fires the `OnNewActiveState` event. | 
| GetStateByIntentData(StateIntentData intentData) | Will return the state by using the intentData. | 
| OnStateCompleted() | This method will be send as a argument with the enter method on the state. When a state is completed it can call this method and it will switch the current state with the default state. | 
| PopulateIntentDataToStateDictionary() | Convert the intentDataToStates array into this dictionary to make it easier to later check which intent is linked to which state. |
| CheckInterruptPromission(BaseState newState) | The method will check if the newState has promission to interrupt the current state. |

</details>