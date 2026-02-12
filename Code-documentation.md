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
  <summary>Statemachine & states</summary>



</details>