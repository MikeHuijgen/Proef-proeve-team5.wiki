## General
This system is seperated into three classes. The oxygen component that handles the oxygen for the player and the oxygen station that handles filling the oxygen when the player is close.

### Oxygen component
The oxygen component is the class that handles the basics of the player ogygen. This class holds the oxygen value and will decrease it every frame with `Time.DeltaTime`. It also has a method that will increase the oxygen with a given amount. This method will be caled from the oxygen station. 

#### `OxygenComponent.cs code explanation`
| Variable name | Explanation |
| ----- | ------ |
| maxOxygen (Float) | The maximum oxygen the player can have. The default is 100 |
| OnNoOxygenLeft (Unity event) | This will be called if the `_currentOxygen` is 0. You can link methods to this event through the inspector |
| OnUpdatedOxygen (Event action) | This event is invoked when the `_currentOxygen` is changed. The UI listen to this event to know the new ocygen value |
| _currentOxygen (Float) | This is the oxygen value we increase or decrease throughout the game |
| _isRefillingOxygen (Bool) | Used to know when the player is refilling at an oxygen station. If this is true it will stop decreasing the `_currentOxygen` |
| _oxygenIsMaxed (Bool) | A bit as the same as `_isRefillingOxygen` only this one is used to make sure when the `_currentOxygen` is the same as the `maxOxygen` then it will stop increasing |

| Method name | Explanation |
| ----- | ------ |
| RefillOxygenByAmount(float amount) | This is the method that increase the `_currentOxygen` by some amount when the player is near an oxygen station |
| DecreaseOxygen() | This will decrease `_currentOxygen` by delta time every frame |
| ResetOxygen() | Reset all the avlues to there default |
| ExitOxygenStation() | This will let the class know that the player exit the oxygen station |

#### Script link
- [Oxygen component](Not yet in develop)

***

### Oxygen station

This will be the point were the player can refill their oxygen. This works with a simple box collider. When the player enters it will call the `RefillOxygenByAmount` method. 

#### `OxygenStation.cs explanation`
| Variable name | Explanation |
| ----- | ------ |
| refillAmountPerSecond (Float) | The amount it will refill the oxygen per second. This value multiplied by Time.DeltaTime and then it's send to the oxygen component|
| _oxygenComponent (OxygenComponent) | Reference to the oxygen component on the player |

#### Script link
- [Oxygen station](Not yet in develop)
