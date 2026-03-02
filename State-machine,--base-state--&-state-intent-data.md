# State machine, base state & state intent data

## General

To separte the player logic we use a design pattern named the [state machine pattern](https://en.wikipedia.org/wiki/Finite-state_machine). We have multiple states not limited to the move state, jump state or stun state. The state machine is the brain and swaps the states. The state machine gets an state intent and use this to get the state he needs to swap to. A state has logic for that state, so for example the move state has logic to move the player around the planets.  

### State machine

The state machine is a component on the player. The state machine purpose is to handle switching states, making states update and swap to the default state if a state is completed. The state machine listen to an event that is on the input handler. With the `intentData` the state machine looks what state is linked to the given intent. After it gets the state it checks conditions to make sure the state machine can assign the new state to the current state. When everything is correct the state machine let the current state know it needs to exit, then it swaps assigned the new state to the current state and calls the enter method on the now new current state.

#### `StateMachine.cs code explanation`
| Variable name | Explanation |
|------ |------|
| OnNewActiveState ( Action ) | The event that is called when state machine switch states. It also gived the state name as an argument. |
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

#### StateMachine code

```c#
using System;
using System.Collections.Generic;
using UnityEngine;

public class StateMachine : MonoBehaviour
{
    public static event Action<string> OnNewActiveState;

    [SerializeField] private IntentToState[] intentDataToStates;
    [SerializeField] private BaseState defaultState;
    private BaseState _currentActiveState;
    private Dictionary<StateIntentData, BaseState> _intentDataToStateDictionary;

    private void Awake()
    {
        PopulateIntentDataToStateDictionary();
        SwitchState(defaultState);
    }

    private void OnEnable() => InputHandler.Instance.OnNewStateIntent += OnNewStateIntent;

    void OnDisable() => InputHandler.Instance.OnNewStateIntent -= OnNewStateIntent;

    public void OnNewStateIntent(StateIntentData intentData)
    {
        var state = GetStateByIntentData(intentData);
        if (!CheckAllConditions(state)) return;

        SwitchState(state);
    }

    private bool CheckAllConditions(BaseState newState)
    {
        if (newState == null 
        || newState == _currentActiveState 
        || !CheckInterruptPermission(newState)) return false;
        return true;
    }

    private void SwitchState(BaseState newState)
    {
        _currentActiveState?.StateExit();
        _currentActiveState = newState;
        _currentActiveState?.StateEnter(OnStateCompleted);

        OnNewActiveState?.Invoke(newState.ToString());
    }

    private void Update() => _currentActiveState?.StateUpdate(Time.deltaTime);

    private BaseState GetStateByIntentData(StateIntentData intentData)
    {
        _intentDataToStateDictionary.TryGetValue(intentData, out var state);
        return state;
    }

    private void OnStateCompleted() => SwitchState(defaultState);

    private void PopulateIntentDataToStateDictionary()
    {
        _intentDataToStateDictionary = new Dictionary<StateIntentData, BaseState>();

        foreach (var intentDataToState in intentDataToStates)
        {
            if (_intentDataToStateDictionary.ContainsKey(intentDataToState.stateIntentData)) continue;
            _intentDataToStateDictionary.Add(intentDataToState.stateIntentData, intentDataToState.state);
        }
    }

    private bool CheckInterruptPermission(BaseState newState)
    {
        if (_currentActiveState == null) return false;

        foreach (var interruptPermission in _currentActiveState.GetInterruptPermission)
        {
            if (interruptPermission != newState) continue;
            return true;
        }

        return false;
    }
}
```

***

### Base state

The different states are located on the player. Every state is inheritence the base state. In the base state are all the basic logic methods and variables that all states need. When the state is entered it will safe the `OnStateCompleted` to an action, so it can be later used to define if the state is completed. For every action a player neds there is a state. This means all the logic is separated and beacuse of that, it makes it a lot more flexible to add or remove new states or logic.

#### `BaseState.cs code explanation`
| Variable name | Explanation |
|------ |------|
| stateInterruptPromission (List<BaseStates>) | In this list you can add or remove the states that have promission to interrupt this state. |
| isGroundedState (Bool) | Says if the state is a grounded state or not. |
| _onStateCompleted (Action) | This action is is to let the state machine know that the state is complete. When its called the state machine will set the current state to the default state |
| GetInterruptPromission (List<BaseStates>) | It will return the stateInterruptPromission list. |

| Method name | Explanation |
|------ |------|
| StateEnter(Action onStateCompleted) | This method will be called when the state machine starts with this state. The enter will only get called once. |
| StateUpdate(float deltaTime) | This is the update for the states. In the state machine this method is called in the Update method. |
| StateExit() | It's the same as the enter method only this is when the state is switched and has to exit. |

#### BaseState code

```c#
using System;
using System.Collections.Generic;
using UnityEngine;

public abstract class BaseState : MonoBehaviour
{
    [SerializeField] private List<BaseState> stateInterruptPermission = new List<BaseState>();
    [SerializeField] private bool isGroundedState = true;
    protected Action _onStateCompleted;

    public abstract void StateEnter(Action onStateCompleted);
    public abstract void StateUpdate(float deltaTime);
    public abstract void StateExit();

    public List<BaseState> GetInterruptPermission => stateInterruptPermission;
}
```

***

### State intent data
   
The state intent data is a scriptble object that is used to be a key. This way the whole system is writen with the [Open-closed principle](https://en.wikipedia.org/wiki/Open%E2%80%93closed_principle). We have the input handler that reads input and activate an event when input is detected, and we have the state machine that depending on the input activates a state. With the state intent data we have a easy way to handle the conummication between those systems. 

The input handler has an input linked to an intent. For example the move input action is linked to the move intent. The intent is send with the event call as an argument. The state machine listen to this event and gets the intent. In the state machine there is a array that links the intent to a state. Just like how it works with the input handler but the nthe intent is the key. 

 