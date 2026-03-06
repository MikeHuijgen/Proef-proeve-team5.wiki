## State machine

Because the player has multipble action he can take like moveing, jumping, dashing or being stunned we decided to use a state machine and staes to handle this system. You have the main class the `StateMachine.cs` this is the one that handles the transition between states. The state machine listen to an `event` inside the `InputHandler.cs`.  