# Input handler documentation

## General

The input handler is the central place were we handle input reads and respond to input. The event handler is a singleton, this means you don't need a direct reference to this class as we can take the instance and call methods from that. We use the [new input system](https://docs.unity3d.com/Packages/com.unity.inputsystem@1.0/manual/QuickStartGuide.html), this means we read the actions from within the input map we created. 

#### `InputHandler.cs code explanation`
| Variable names | explanation |
| ---- | ---- |
| Instance (InputHandler) | The singleton instance. This variable can be called to get the instance reference to acces the class. |
| OnNewStateIntent (Action) | This event is called when the input map detects player input. This event also gives an intent as argument. |
| playerInput (PlayerInput) | It's a reference to the player input component. In this components the input map is linked and we can see what control scheme is active. |
| inputToIntents (Array) | The list that holds the input to intents link. |
| _idToIntent (Dictionary) | This is the dictionary where the input id (Key) and intents (Value) are linken after the game starts. |

| Methods names | explanation |
| ---- | ---- |
| OnIntentInputDetected(InputAction.CallbackContext context) | The method that is called when input is detected by the input map. If you want to link this method to a different input you need to look at the `OnEnable` and `OnDisable` on how to do it. |
| PopulateDictionaryWithIdAndIntent() | The method takes the `inputToIntents` and populate the dictionary. You can see we don't do the `Input action reference` as the key  but the id. We do this because the context is an input action and not an input action reference, so we can't compare them. This is why we get the id and use this as the key in the dictionary. |
| GetIntentDataByInputId(InputAction.CallbackContext context) | This is the method were we get the intent data from the dictionary using the input action id. |
| GetMoveValue() | Reads the move value from the move action and returns it. |

#### InputHandler code

```c#
using System;
using System.Collections.Generic;
using UnityEngine;
using UnityEngine.InputSystem;

[RequireComponent(typeof(PlayerInput))]
public class InputHandler : MonoBehaviour
{
    public static InputHandler Instance;
    public event Action<StateIntentData> OnNewStateIntent;

    [SerializeField] private PlayerInput playerInput;
    [SerializeField] private InputToIntent[] inputToIntents;

    private Dictionary<Guid, StateIntentData> _idToIntent;

    private void Awake()
    {
        if (Instance != null) Destroy(gameObject);
        Instance = this;

        PopulateDictionaryWithIdAndIntent();
    }

    private void OnEnable()
    {
        playerInput.actions["Move"].performed += OnIntentInputDetected;
    }

    private void OnDisable()
    {
        playerInput.actions["Move"].performed -= OnIntentInputDetected;      
    }

    private void OnIntentInputDetected(InputAction.CallbackContext context)
    {
        var stateIntentData = GetIntentDataByInputId(context);
        if(stateIntentData == null) return;
        OnNewStateIntent?.Invoke( stateIntentData);
    }

    private void PopulateDictionaryWithIdAndIntent()
    {
        _idToIntent = new Dictionary<Guid, StateIntentData>();

        foreach (var inputToIntent in inputToIntents)
        {
            var reference = inputToIntent.inputActionReference;
            if (reference == null && reference.action == null) continue;

            _idToIntent[reference.action.id] = inputToIntent.intentSO;
        }
    }

    private StateIntentData GetIntentDataByInputId(InputAction.CallbackContext context)
    {
        var action = context.action;
        if (action == null) return null;
        _idToIntent.TryGetValue(action.id, out var intentData);
        return intentData;
    }

    public Vector2 GetMoveValue() => playerInput.actions["Move"].ReadValue<Vector2>();
}

```
