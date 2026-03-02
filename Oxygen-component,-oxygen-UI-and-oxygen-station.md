## General
This system is seperated into three classes. The oxygen component that handles the oxygen for the player, the ocygen UI that just handles the UI text of the oxygen and the oxygen station that handles filling the oxygen when the player is close.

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

#### Code snippet

```c#
using System;
using UnityEngine;
using UnityEngine.Events;

public class OxygenComponent : MonoBehaviour
{
    [SerializeField] private float maxOxygen = 100f;
    public UnityEvent OnNoOxygenLeft = new UnityEvent();
    public static event Action<float> OnUpdatedOxygen;

    private float _currentOxygen;
    private bool _isRefillingOxygen;
    private bool _oxygenIsMaxed;

    private void Awake() => ResetOxygen();
    private void Update() => DecreaseOxygen();

    public void RefillOxygenByAmount(float amount)
    {
        if (_oxygenIsMaxed) return;
        _isRefillingOxygen = true;
        _currentOxygen += amount;
        OnUpdatedOxygen?.Invoke(_currentOxygen);

        if (_currentOxygen < maxOxygen) return;
        _oxygenIsMaxed = true;
        _currentOxygen = maxOxygen;
    }

    private void DecreaseOxygen()
    {
        if (_isRefillingOxygen) return;
        _oxygenIsMaxed = false;
        _currentOxygen -= Time.deltaTime;
        OnUpdatedOxygen?.Invoke(_currentOxygen);

        if (_currentOxygen > 0) return;
        OnNoOxygenLeft?.Invoke();
    }

    private void ResetOxygen()
    {
        _currentOxygen = maxOxygen;
        _isRefillingOxygen = false;
        _oxygenIsMaxed = true;
        OnUpdatedOxygen?.Invoke(_currentOxygen);
    }

    public void ExitOxygenStation() => _isRefillingOxygen = false;
}
```

***

### Oxygen UI
This a simple UI element. This just shows the current oxygen value on a text mesh pro text.

#### `OxygenUI.cs code explanation`

| Variable name | Explanation |
| ----- | ------ |
| oxygenValueText (TextMeshProUGUI) | An reference to the text mesh pro text object |

| Method name | Explanation |
| ----- | ------ |
| OnUpdatedOxygen(float newOxygenValue) | Updates the text with the new oxygen value |

#### Code snippet 

```c#
using System;
using UnityEngine;
using TMPro;

public class OxygenUI : MonoBehaviour
{
    [SerializeField] private TextMeshProUGUI oxygenValueText;

    void OnEnable() => OxygenComponent.OnUpdatedOxygen += OnUpdatedOxygen;
    void OnDisable() => OxygenComponent.OnUpdatedOxygen -= OnUpdatedOxygen;

    private void OnUpdatedOxygen(float newOxygenValue) => oxygenValueText.text = $"Oxygen: {newOxygenValue.ToString("F2")}";
}
```

***

### Oxygen station

This will be the point were the player can refill their oxygen. This works with a simple box collider. When the player enters it will call the `RefillOxygenByAmount` method. 

#### `OxygenStation.cs explanation`
| Variable name | Explanation |
| ----- | ------ |
| refillAmountPerSecond (Float) | The amount it will refill the oxygen per second. This value multiplied by Time.DeltaTime and then it's send to the oxygen component|
| _oxygenComponent (OxygenComponent) | Reference to the oxygen component on the player |

#### Code snippet

```c#
using System;
using UnityEngine;

public class OxygenStation : MonoBehaviour
{
    [SerializeField] private float refillAmountPerSecond = 3f;
    private OxygenComponent _oxygenComponent;

    private void Update()
    {
        if (_oxygenComponent == null) return;
        _oxygenComponent.RefillOxygenByAmount(refillAmountPerSecond * Time.deltaTime);
    } 

    private void OnTriggerEnter(Collider other)
    {
        if (!other.TryGetComponent<OxygenComponent>(out _oxygenComponent)) return;
    }

    private void OnTriggerExit(Collider other)
    {
        _oxygenComponent.ExitOxygenStation();
        _oxygenComponent = null;
    }
}
```
