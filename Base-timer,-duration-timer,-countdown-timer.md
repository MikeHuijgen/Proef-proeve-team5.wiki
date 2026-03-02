# Base timer, duration timer, countdown timer

## General

We wanted some timer classes to make it much easier for us to add timers in other classes without rewriting a timer method. You have two different timers. The `duration timer` and the `countdown timer`. To use the timers you have to instantiate the classes. You need to make a variable and use the `new` keyword. As example `var timer = new CountDownTimer(reloadSpeed);`. This is also the same for the duration timer, however you can also don't have to give a parameter as the timer will just count up without stopping.  

#### `BaseTimer.cs code explanation`
This is the base class from where all the timers will inherit. It's a abstract class, so it can't be instantiated. In here all the base variables and methods are defined.

| Variable names | Explanation | 
| ---- | ---- |
| timer_duration (Float) | The time duration of the timer. |
| current_time (Float) | The current time of the timer. |
| is_timer_done (Bool) | Used to define if the timer is done or not. |
| is_timer_paused (Bool) | For if the timer is paused. |  
| IsTimerDone (Bool) | Returns the `is_timer_done`. |
| GetCurrentTime (Float) | Returns the `current_time`. | 
| is_timer_active (Bool) | The bool that says if the timer is active or not. |

| Methods names | Explanation | 
| ---- | ---- |
| ResetTimer() | Used to reset the timer for if we ever need it. Every timer can override this method to add logic. |
| UnPauseTimer() | The method to un puase the timer. |
| PauseTimer() | The method to pause the timer. |
| Tick(float deltaTime) | This is the method that lets the timer work. You need to put it in the `Update` method in the class where you want to use the timer. |
| StartTimer() | This method will set the `is_timer_active ` to true to activate the timer. |
| StopTimer() | It will set `is_timer_active ` to false and calls the `ResetTimer()` method. |

#### Timer code

```c#
public abstract class Timer 
{
    protected float timer_duration;
    protected float current_time;
    protected bool is_timer_done;
    protected bool is_timer_paused;

    protected bool is_timer_active;

    public void StartTimer() => is_timer_active = true;

    public void StopTimer()
    {
        is_timer_active = false;
        ResetTimer();
    }

    public virtual void ResetTimer() => is_timer_done = false;
    public void UnPauseTimer() => is_timer_paused = false;
    public void PauseTimer() => is_timer_paused = true;
    public abstract void Tick(float deltaTime);
    public bool IsTimerDone => is_timer_done;
    public float GetCurrentTime => current_time;
    public bool IsTimerActive => is_timer_active;
}
```

***

#### `CountDownTimer.cs code explanation`

This timer is used for countdowns. You can give a float as a parameter that will be the timer duration. 

| Method names | Explanation | 
| ---- | ---- |
| CountdownTimer(float timeDuration) | This is the constructor. When you create a new instance of the timer you call this. |
| Tick(float deltaTime) | It overrides the Tick method from the Timer class to use it's own logic. |

#### CountdownTimer code

```c#
public class CountdownTimer : BaseTimer
{
    public CountdownTimer(float timeDuration)
    {
        timer_duration = timeDuration;
        ResetTimer();
    }

    public override void ResetTimer()
    {
        base.ResetTimer();
        current_time = timer_duration;
    }

    public override void Tick(float deltaTime)
    {
        if (is_timer_done || is_timer_paused || !is_timer_active) return;

        current_time -= deltaTime;

        if (current_time <= 0) is_timer_done = true;
    }
}
```

***

#### `DurationTimer.cs code explanation`

This timer is used to count for x duration. You can give just like the countdown timer a parameter to define the timer duration. The only difference is that you don't have to fill in a paramater as it then just counts up without stopping.

| Method names | Explanation | 
| ---- | ---- |
| DurationTimer() | The constructor without an argument. You can use this to make the timer just count up till you stop it manually. |
| DurationTimer(float timeDuration) | The constructor with the time duration argument. Saves the duration time and reset the timer. |
| Tick(float deltaTime) | It overrides the Tick method from the Timer class to use it's own logic. |

#### DurationTimer code

```c#
public class DurationTimer : BaseTimer
{
    public DurationTimer(){}
    public DurationTimer(float timeDuration)
    {
        timer_duration = timeDuration;
        ResetTimer();
    }

    public override void ResetTimer()
    {
        base.ResetTimer();
        current_time = 0;
    }

    public override void Tick(float deltaTime)
    {
        if (is_timer_done || is_timer_paused || !is_timer_active) return;

        current_time += deltaTime;

        if (timer_duration == 0 &&current_time > timer_duration) is_timer_done = true;
    }
}
```

