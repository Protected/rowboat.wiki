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
        //Map of parameter default values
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

Behaviors can reference Environments and other Behaviors in two ways: Through the declaration of dependency parameters (recommended), or directly through lower level methods, which can be useful if you need to implement different ways to store and access these references.

With rare exceptions, cross-Behavior method calls are proxied and asynchronous.

### Dependency parameters

The `requiredEnvironments`, `requiredBehaviors` and `optionalBehaviors` overrides that you can see in the example at the top all return maps of the `PARAMETER: TYPE` format.

For example, if you add `myEnvironment: MyEnvironmentType` to `requiredEnvironments`, a parameter `myEnvironment` is implicitly declared (though you can, you don't need to declare it in `params()`) that is expected to contain a reference to an Environment of the type `MyEnvironmentType` in the [[config file|Config files and parameters]].

If `myEnvironment` is missing from the config file or doesn't reference a valid `MyEnvironmentType` instance, startup will fail. That means you can be confident that an instance of MyEnvironmentType will be available to your Behavior.

In order to minimize configuration errors, the following rules apply to dependency parameters:

- **requiredEnvironments** parameters are mandatory parameters and must be explicitly provided in config. If you want to use the same Environment for everything that requires that type of environment, you can provide it through [[behaviorCommon|Config files and parameters]].
- **requiredBehaviors** parameters are optional parameters; their default value is the same as the Behavior type, which is the default instance name for Behaviors. The target Behavior is still required (it must be loaded), but you don't need to reference it explicitly in the config for the Behavior you're writing, unless you want to redirect the dependency to a different Behavior name.
- **optionalBehaviors** parameters are optional parameters; their default value is null, which means the target Behavior will not be available to the Behavior you're writing. It will only be available if the parameter is explicitly provided in the config.

### Accessing dependencies

To obtain a proxy for a dependent Environment or Behavior, you can use `this.env("myEnvironment")` and `this.be("myBehavior")`, where myEnvironment and myBehavior are the names of the parameters that contain the reference to the desired Environment or Behavior.

You can then call methods on the remote Environment or Behavior, without forgetting that the result will be a Promise. Additionally, any properties of the remote class whose name begins with an underscore can't be accessed remotely. For example:

```js
class MyBehaviorA extends Behavior {

    get requiredBehaviors() {
        BehaviorOfTypeMyBehaviorB: "MyBehaviorB"
    }

    constructor(name) {
        super('MyBehaviorA', name);
    }

    initialize(opt) {
        if (!super.initialize(opt)) return false;

        this.be("BehaviorOfTypeMyBehaviorB").usefulMethod()
            .then(result => {
                //result = 42
            });

        return true;
    }

}

class MyBehaviorB extends Behavior {

    constructor(name) {
        super('MyBehaviorB', name);
    }

    usefulMethod() {
        return 42;
    }

}
```

requiredEnvironments and requiredBehaviors are guaranteed to exist. Before calling a method on an optionalBehavior, you can check if it exists using `this.optBeExists("myBehavior")`.

Finally, use `this.env()` without arguments to obtain a proxy that calls methods in every initialized Environment at the same time. This is mainly useful if you want to register an event on every Environment, such as if you want your Behavior to listen to messages on every Environment. When using `this.env()` without an argument, you don't need any explicit reference in `requiredEnvironments`.

### Lower level methods

If you want to reference Environments and Behaviors directly without requiring config file parameters, that can be done using methods that Core passes to your `initialize` method. 

```js
    initialize(opt) {
        if (!super.initialize(opt)) return false;

        let {envExists, beExists, envProxy, beProxy} = opt;

        if (envExists("MyEnvironment", "MyEnvironmentType")) {
            envProxy("MyEnvironment").msg("Protected", "Hello!");
        }

        if (beExists("MyBehavior")) {
            beProxy("MyBehavior").usefulMethod();
        }

        return true;
    }
```

envExists and beExists will return true if an Environment/Behavior with the given name have been loaded. If a second argument is passed, the type of the Environment/Behavior is validated to be equal to that argument.

envProxy/beProxy will create a proxy for the Environment/Behavior with the given name.

## Multi-instanceable paradigm



## Initialization

## Datastores

## HTTP requests

## Shutdown and Cleanup handlers

Shutdown and Cleanup handlers can be registered in Behaviors [[just like in Environments|Environment creation#Shutdown and Cleanup handlers]].

Add then at the top of your initialize method to make sure all of the Behavior's data is properly persisted when Rowboat shuts down.