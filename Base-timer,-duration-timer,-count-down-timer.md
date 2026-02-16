# Base timer, duration timer, count down timer

## General

We wanted some timer classes to make it much easier for us to add timers in other classes. You have two different timers. The `duration timer` and the `count down timer`. To use the timers you have to instantiate the classes. You need to make a variable and use the `new` keyword. As example `var timer = new CountDownTimer(reloadSpeed);`. This is also the same for the duration timer, however you can also don't have to give a parameter as the timer will just count up without stopping.  

### `BaseTimer.cs`
This is the base class from where all the timers will inherit. It's a abstract class, so it can't be instantiated. In here all the base variables and methods are defined.

| Variable names |  | 