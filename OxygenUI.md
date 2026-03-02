### General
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
