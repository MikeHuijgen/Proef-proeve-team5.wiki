# Input handler documentation

## General

The input handler is the central place were we handle input reads and respond to input. The event handler is a singleton, this means you don't need a direct reference to this class as we can take the instance and call methods from that. We use the [new input system](https://docs.unity3d.com/Packages/com.unity.inputsystem@1.0/manual/QuickStartGuide.html), this means we read the actions from within the input map we created. 

### `InputHandler.cs`
| Variable names | explenations |
| ---- | ---- |
| | |