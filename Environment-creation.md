Implement a new Environment type to allow Rowboat to connect to a new type of remote service. New Environments should be placed in `environment/EnvMyEnvironment.js`, where `MyEnvironment` should be the name of your new Environment type.

All Environments must extend the `Environment` class. The following is an example barebones Environment that shows the methods you should override (note the environment type being passed to the superclass in the constructor):

```js
import Environment from '../src/Environment.js';

export default class EnvMyEnvironment extends Environment {

    get description() { return "Description of the Environment type."; }

    get params() { return [
        //List of parameters
    ]; }
    
    get defaults() { return {
        //List of parameter default values
    }; }
    
    constructor(name) {
        super('MyEnvironment', name);
        //Class instance initialization
    }

    connect() {}
    disconnect() {}
    msg(targetid, msg, options) {}
    notice(targetid, msg, options) {}

    idToDisplayName(id) { return null; }
    displayNameToId(displayName) { return null; }
    
    idToMention(id) { return null; }
    
    idIsSecured(id) { return false; }
    idIsAuthenticated(id) { return false; }
    
    listUserIds(channel) { return []; }
    
    listUserRoles(id, channel) { return []; }
    
    channelIdToDisplayName(channelid) { return null; }
    channelIdToType(channelid) { return "regular"; }
    
    roleIdToDisplayName(roleid) { return null; }
    displayNameToRoleId(displayName) { return null; }
    
    normalizeFormatting(text) { return text; }
    applyFormatting(text) { return text; }

}
```

The input values for these methods assume your Environment understands the following concepts:

**Channel**: Colloquially also known as a "room". Multiple users can be subscribed to a channel, and all users subscribed to a channel receive messages delivered to that channel.

**ID**, **User ID** and **Channel ID**: A string that uniquely identifies a user or channel within the remote service. The format used by your Environment for IDs can be constructed by you, as long as it's self-consistent.

**Role**: A role is a virtual qualifier that can be assigned to one or more users. Each user may also have multiple roles. The concept of a role is often used to differentiate the permissions available to a user in a remote service.

**Secured** and **Authenticated**: A user is secured when using a secure communication channel to access the remote service. A user is authenticated when their identity - their right to be identified as their User ID - has been reliably verified. It's possible that in certain remote services, visible users are always secured and authenticated; it's also possible that in others, they never are.

## Parameters

Parameters can be used for configuring an instance of your Environment type.

Declare parameters supported by the Environment type in the list returned by the `params()` getter. Each entry in this list is an object with the following format:

```js
{n: "parameterName", d: "parameterDescription"}
```

Values for declared parameters can be provided in [[Configuration files|Config files and parameters]] and can be accessed in your class using `this.param("parameterName")`.

The `defaults()` getter returns a map of parameter names to their default values. If a parameter has a default value (even if it's `null`), it becomes **optional**, and does *not* have to be provided by the configuration file stack. Otherwise, it's a **required** parameter and must be provided by the configuration file stack, or initialization will fail.

## Shared modules

Environments can reference one or more shared module instances that are the same for every environment. This is useful when your Environment type creates virtual instances that make use of the same shared remote service client.

To declare a shared module, first override the `sharedModules()` getter:

```js
    get sharedModules() { return [
        'MySharedModule'
    ]; }
```

The shared module will be imported from `environment/MySharedModule.js` and should export a default object to be supplied to each Environment instance. Please note that if you export a class, you must instantiate it yourself, like so (note the `new`):

```js
export default new class MySharedModule {
    ...
}
```

To use the shared module in your Environment, you must intercept it by overriding the `initialize(opt)` method, which is run by Core during startup:

```js
    #mySharedModule = null;

    initialize(opt) {
        if (!super.initialize(opt)) return false;

        this.#mySharedModule = opt.sharedInstances.MySharedModule;

        return true;
    }
```

Keep in mind that startup will fail if `initialize` returns `false`.

## Events

## Methods to override

## Cleanup handlers

