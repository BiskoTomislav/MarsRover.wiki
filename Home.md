Welcome to the MarsRover wiki!

# MarsRover 

## Development
Application was developed with intent to learn more about Java FX technology. 

Java 8 was used, while project was developed with Eclipse IDE and SceneBuilder program. Using and playing around with Command and Builder Design patterns and Java 8 lambdas.

## Graphical User Interface

Graphical user interface represents view of a Mars rover through satellite orbiting Mars. 

Rover can be controlled in a three ways:
* with keyboard keys **A** - turn left 90 degrees, **W** - move forward one unit, **D** - turn right 90 degrees
* pressing on **L**, **R**, **F** buttons with mouse
* writing multiple commands in the text input field and pressing _Execute commands_ buttons

## Initial screen
![Initial screen](https://github.com/BiskoTomislav/MarsRover/blob/master/Initial.PNG?raw=true)

## Moving around

While moving, line is drawn behind rover marking its way around Mars. On our screen we can also see coordinates and direction of our rover.

![Moving around](https://github.com/BiskoTomislav/MarsRover/blob/master/MovingAround.PNG?raw=true)

### Executing multiple commands

![Moving around](https://github.com/BiskoTomislav/MarsRover/blob/master/Commands.PNG?raw=true)

## Signal strength

If rover gets to far image signal will get weak and warning will be shown on screen.

![Weak signal](https://github.com/BiskoTomislav/MarsRover/blob/master/weakSignal.PNG)

If we continue to move rover out of satellite image we will lose image of a rover.

![No image](https://github.com/BiskoTomislav/MarsRover/blob/master/SignalLost.PNG?raw=true)

However, our rover still recives our commands and we can get it back to the area where image signal has good strength.