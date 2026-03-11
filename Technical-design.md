## Design pattern's we use
- State pattern
- Observer pattern
- Singleton pattern

## Multi touch system/filter

### The problem we had 
Before this system we had the problem that if the player used the `stick` to move it also rotated the camera. We wanted that the player only can rotate the camera if they drag on the screen. Of course this felt bad and very unresponsive. We looked for some fixes and ended up at [Enhanched touch support](https://docs.unity3d.com/Packages/com.unity.inputsystem@1.0/api/UnityEngine.InputSystem.EnhancedTouch.EnhancedTouchSupport.html).

### How do we use the enchanced touch support to make the multi touch system/filter
By using the method `OnFingerDown` we can detect when someone put their finger on the phone screen. We get the `finger` as an argument. Because we get the finger as an argument we can get the `index`, the index is the fingers place in the list of all fingers that are on the screen at the moment. For example you have two fingers on the screen. The first finger has the index `0` the secnond finger has the index `1`.

In the `OnFingerDown method` we save the index as an `id`. We look if the finger is over some UI element. If this is `true` we save the `id` in a `list`. This list stores all the fingers id's that are on UI. 

To look for the finger that is used to move the camera we can look if the id of the finger is inside the list. If this is `false` we know that we have a finger that is just on the screen and not on some UI. This finger index we save as the `camara finger id`. When the finger is the camera finger we fire off an event where the `camlook.cs` listen to. When the event goes off called `OnCameraFingerTouchDown`. The camlook will know that it's allowed to do the camera rotation logic.

We also use the `OnFingerUp method`. We use the same logic of the OnFingerUp. We look if the finger id is inside the list if it's not then we fire an event called `OnCameraFingerTouchUp`. The camlook will know it need to stop the camera rotation logic.

The cam look now ask the method `GetCameraValue` what the `vector2 delta` is of the camera finger. Because we saved the id we can now look through all the active touches and see if one is the same value as the camera id. If we have the right finger we can `return the delta`. This means the camera always have the right value to rotate the camera.

#### On finger down 
```mermaid
graph LR
OnFingerDownMethod[OnFingerDown method] 
SavesTheFingerIndex[Saves the finger index as an id]
LooksIfFingerIsTouchingUI[Look if the finger is touching UI]
IfFingerIsTouchingUI{Is touching UI}
IfFingerNotTouchingUI{Is not touching UI}
SaveFingerIdInList[Add the finger index in the UI finger id's list]
SaveFingerAsTheCameraFinger[Saves the finger index as the camera finger id]
FireOfOnFingerDownEvent[Fire the OnCameraFingerTouchDown event]
CamLookSetBoolTrue[Cam look listen and enable camera logic]

OnFingerDownMethod-->SavesTheFingerIndex
SavesTheFingerIndex-->LooksIfFingerIsTouchingUI
LooksIfFingerIsTouchingUI-->IfFingerIsTouchingUI
IfFingerIsTouchingUI-->SaveFingerIdInList
LooksIfFingerIsTouchingUI-->IfFingerNotTouchingUI
IfFingerNotTouchingUI-->SaveFingerAsTheCameraFinger
SaveFingerAsTheCameraFinger-->FireOfOnFingerDownEvent
FireOfOnFingerDownEvent-->CamLookSetBoolTrue

```
### On finger up
```mermaid
graph LR
OnFingerUpMethod[OnFingerUp method]
SavesTheFingerIndexUp[Saves the finger index as an id]
ChecksIfTheFingerIsTheCameraFinger[Check if the finger id is the same as the camera finger id]
IsNotCameraFinger{If finger is not the camera finger}
RemoveFingerOutOfList[Remove the finger id from the UI finger list]
IsCameraFinger{If finger is camera finger}
ResetCameraFinger[Reset the camera finger variable]
FireOnFingerUpEvent[Fire the OnCameraFingerTouchUp event]
CamLookSetBoolfalse[Cam look listen and disable camera logic]

OnFingerUpMethod-->SavesTheFingerIndexUp
SavesTheFingerIndexUp-->ChecksIfTheFingerIsTheCameraFinger
ChecksIfTheFingerIsTheCameraFinger-->IsNotCameraFinger
IsNotCameraFinger-->RemoveFingerOutOfList
ChecksIfTheFingerIsTheCameraFinger-->IsCameraFinger
IsCameraFinger-->ResetCameraFinger
ResetCameraFinger-->FireOnFingerUpEvent
FireOnFingerUpEvent-->CamLookSetBoolfalse
```
### Get camera value
```mermaid
graph LR
GetCameraValue[GetCameraValue method]
CheckIfCameraFingerIdIsNotDefault[It checks if the camera finger id is not default value]
IfCameraFingerIsDefaultVlaue{If camera finger is the default value}
IfCameraFingerIsNotDefaultVlaue{If camera finger is not the default value}
ReturnZero[Return vector2.zero]
GetTheRightTouch[Go through all active touches and comparing the index with the camera finger id]
ChecksIfTouchIsNotNull[Checks if the touch is not null]
IfIsNull{If the touch is null}
IfIsNotNull{If the touch is not null}
ReturnsZeroIfNull[Return vector2.zero]
ReturnsTheFingerDelta[Return the finger vector2 delta]


GetCameraValue-->CheckIfCameraFingerIdIsNotDefault
CheckIfCameraFingerIdIsNotDefault-->IfCameraFingerIsDefaultVlaue
CheckIfCameraFingerIdIsNotDefault-->IfCameraFingerIsNotDefaultVlaue
IfCameraFingerIsDefaultVlaue-->ReturnZero
IfCameraFingerIsNotDefaultVlaue-->GetTheRightTouch
GetTheRightTouch-->ChecksIfTouchIsNotNull
ChecksIfTouchIsNotNull-->IfIsNull
IfIsNull-->ReturnsZeroIfNull
ChecksIfTouchIsNotNull-->IfIsNotNull
IfIsNotNull-->ReturnsTheFingerDelta


```


## State machine system
Because the player has multipble action like moving, jumping, dashing and stunned we decided to use a state machine and states to handle this system. 

### How does it work
When the player use the movement joystick or any button
