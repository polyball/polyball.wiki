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

