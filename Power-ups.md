# Intro
The power-up system was designed so that it could be extended by the community. This page should serve as a guide for anyone who wants to develop power-ups for the game.

# Constructors and Node Modules
All power-up object types need to have a constructor such that they can be instantiated with `new <power-up name>(config)`. It must accept a single argument which is used by the polyball server and client. 

Each power-up must also be it's own node module, that is, a line like the following would appear at the end of the file, `module.exports = PowerupConstructor`  See the following example from the Blackhole power-up:

``` javascript
var Blackhole = function(config){
    // Any code to initialize the powerup
};

// Some other functions

module.exports = Blackhole;
```

# Extending the Powerup Object Type
All power-up objects must extend the Powerup object from within their constructor, the following is a source code example from the Blackhole powerup:

``` javascript
var Blackhole = function(config){

    // ...

    Powerup.call(this, config);   // <------- This line is how custom power-up objects extend the Powerup object ****
    
    // ...
};

```

# Naming and Instantiation
In order polyball's `powerupFactory` to instantiate custom powerups there are some requirements to be met.

## The power-up Index file
There must be an entry for each power-up in the index file which locates the power-source code within the polyball directory, the following is the default index file for polyball:

```javascript
module.exports = {
    Blackhole: require('polyball/shared/powerups/Blackhole'),
    KingMidas: require('polyball/shared/powerups/KingMidas'),
    BulletTime: require('polyball/shared/powerups/BulletTime')

    // Add custom power-ups here...
};

```

This file is located at `polyball/shared/powerups/index.js` by default

## powerup.name 
There must be a publicly accessible field called `name`. The value of this field must be the same as the *key* in the index.js file. See the following example for Blackhole:

```javascript
var Blackhole = function(config){

    // ...

    Powerup.call(this, config);
    this.name = "Blackhole";    // <----- This is the same string as entered in index.js
    
    // ...
};

```

# Power-up API and Life Cycle
This section contains everything a power-up developer would want to know about the Power-up API. It contains all override-able functions that are called in the power up life cycle.

## activate

```javascript
activate(model)
```
The activate function is called when the power up orb has been struck by a ball, thus activating the powerup. A reference to the current model object will be passed in the function call so that a developer can mutate the model in any way:

* Add a custom behavior
* Add physical objects
* etc

## deactivate

```javascript
deactivate(model)
```
The deactivate function is called when the power-up timer has expired and the power-up should be deactivated. Powerup developers should be sure to clean up any mutations to the model inside this function. That may be removing any added physical bodies, behaviors, etc.

## renderActivate

```javascript
renderActivate(renderer, model)
```

The renderActivate function is called when the power-up is first activated, a power-up developer should use this function for any activation effects or rendering initialization. 

**Note:** This is the only function in which a reference to the renderer is passed. A developer should save this reference for use in the other rendering functions.

## renderUpdate

```javascript
renderUpdate(model)
```

The renderUpdate function is called for every frame displayed to the user. A power-up developer should use this function to update the effects on screen. 

## renderDeactivate

```javascript
renderDeactivate(model)
```

The renderDeactivate function is called when the power-up is being deactivated. This function should be used for any deactivation effects. It should also be used to clean up any effects rendered during the lifetime of the power-up. 

# Important Considerations

## Code efficiency 
Custom power-up source code should be as efficient as possible since it is called during the main game loop and rendering loop. Make good choices for data structures and use efficient operations whenever possible.

## Cleanup
Ensure that custom power-ups clean themselves up properly. With the power to mutate the model in any way a power-up developer see's fit. They should ensure that any changes made are cleaned up again up deactivation.

## Examples
Take a look at the 3 power-ups (Blackhole, KingMidas, BulletTime) for examples of how to add physical objects and behaviors to the game world.
