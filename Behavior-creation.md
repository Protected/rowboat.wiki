Implement a new Behavior to provide a new set of features for Rowboat. New Behaviors should be placed in `behavior/MyBehavior.js`, where `Behavior` should be the name of your new Behavior type.

Start the name of your Behavior with `Custom`, as in `CustomMyBehavior`, if you're creating a local-only behavior that should not be committed to the repository, since that prefix is in gitignore.

All Behaviors must extend the `Behavior`class. The following is an example barebones Behavior that shows the methods you should override (note the behavior type being passed to the superclass in the constructor):

```js
import Behavior from "../src/Behavior.js";

export default class MyBehavior extends Behavior {

    get description() { return "Description of the Behavior type."; }

    get params() { return [
        //List of parameters
    ]; }
    
    get defaults() { return {
        //List of parameter default values
    }; }
    
    get requiredEnvironments() { return {
        //Map of parameters pointing to Environment instances that must exist
    }; }

    get requiredBehaviors() { return {
        //Map of parameters pointing to Behavior instances that must exist
    }; }
    
    get optionalBehaviors() { return {
        //Map of parameters pointing to Behavior instances that may or may not exist
    }; }
    
    get isMultiInstanceable() { return false; }

    constructor(name) {
        super('MyBehavior', name);
        
    }
    
    initialize(opt) {
        if (!super.initialize(opt)) return false;

        //Do things
      
        return true;
    }

}
```

## Parameters

Parameters in Behaviors function [[much like they do in Environments|Environment creation#Parameters]].

Go to [[Config files and parameters]] to learn how to provide values for them.

## Dependencies

## Multi-instanceable paradigm

## Initialization

## Datastores

## HTTP requests

## Shutdown and Cleanup handlers

Shutdown and Cleanup handlers can be registered in Behaviors [[just like in Environments|Environment creation#Shutdown and Cleanup handlers]].

Add then at the top of your initialize method to make sure all of the Behavior's data is properly persisted when Rowboat shuts down.