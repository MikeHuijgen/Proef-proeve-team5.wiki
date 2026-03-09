# General idea of the game

Space crash is a 3D platformer mobile game. You as the player start at a planet where you crash with your space ship. You can move the player around the surface of planet with a joystick on your screen. You also have a jump button on your screen, which you can use in the levels to jump over obstacles and move from platform to platform. The player has a dash button on the screen that can only be utilizes when the player is grounded. 

The objective of the player is to go from planet to planet. This can be done with an escape pod that is located at the end of each planet level until the third planet. After this planet you go to the space station. When the player walk intro the escape pod it will shoot the pod towards the next planet. Across each planet there will be checkpoints that the player can use when they fail to dodge the obstacles. Each planet has one checkpoint/oxygen station.

The player need to be carefull as you have limited oxygen. The player can see how much oxygen they have left on the backside of the player character. The player can refill their oxygen by the oxygen station that are shattered across each planets.

***

## Multi touch input
Because we make a phone game were we can move the camera and move the player at the same time we decided to use multi touch input that unity provides. 
This mean you can do the following but not limited input combinations:
- You can use the movement stick to move the character and rotate the camera by using the rest of the screen
- Move your player and use the jump button
- Move your player and use the dash button 

***

## mechanics

### player movement
You can control the player with a set of inputs, these are an on screen joystick, a jump button and a dash button.

#### Basic movement
The basic movement around the planet is controlled with the joystick inputs. The player bases its direction on where the joysyick is pointing in relation to the camera. An integral part of the player movement is that it can fully move around planets, the gravity should always point to the center of the planet and the player bases its forward direction on the planet curve.

#### Jumping
The player can jump when pressing the jump button it has a set jump height of 3 units. You have a gravity force of -10 which pulls you down when you are in the air. 

#### Dashing
The player also has a dash ability when the dash button is pressed it moves the player forward in the direction they are currently moving by 4 units. A dash can only be performed when the player is grounded.

***

### Player stun
The stun is designed to let the player know when they do something wrong.  

#### How does the player trigger the stun
The stun will be triggered when the player walks in range of the shock platform. When the player triggers the stun the player will be stunned for `3 seconds`.

#### Effect of the stun
When the player is stunned the player will see the following effects:
- The player can't move the character anymore this includes moving, jumping and dashing
- The player character will play a stun animation
- Above the players head there will be a collection of star to make the stun even more visualized

#### What happens after the stun
Whenever the stun duration is completed the following effects will happen:
- The player gets full control again over the player character
- The player will be immune for `2 seconds` after the stun has ended, so they won't get hard stunned
- The stun animation is stopped and goes to the default animation
- The stars above the head of the player will disappear

*** 

## Obstacles

### Sinking ice platform

### Shock platform

### 

***

### Camera
The player can move the camera from everywhere on the screen. The only exception is when the player touch UI. When this happens the touch is ignored.

### How to rotate the camera
The player can swipe up, down, left, righ. When the player drag over the screen the camera will rotate with the given direction. For example: Player moves right the camera rotates towards the right.

  

***

## world design
The game is located in space. On the background yo ucan see stars, other planets and the sun.

The three planets that the player travel through and from are as followed:
- (starter planet) This will be a water/ice planet with broken space ship parts. THe two ostacles you will find on this planet are the shock platform and sinking ice platform. The player jumps from platform to platform. At the middle of the planet there is a checkpoint/oxygen station. At the end of the planet a escape pod is located. 
- (Second planet) This planet has a saturn like astroid belt. The astroid's move slightly up and down. The player needs to jump across the astroid's to reach the end of the planet. The player has also to dodge the shocking platform just like the starter planet.
- (Third and finale platform) This planet is broken and has a black hole in the middle of the planet. Because of the black hole the gravity is around 2x as strong then the other planets. The player has to jump on chuncks of the broken planets. Between the broken chuncks the sinking platforms and the shock platforms return. Some platforms/astroid's will be pulled towards the black hole.   