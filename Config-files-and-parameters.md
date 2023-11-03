Rowboat's configuration can be found or created in `config/config.yaml`. A very basic configuration file might look like this:

```yaml
paths:
  #Filesystem paths used by the core.
  logger: "[logs/]Y-MM[.log]"
  data: data/
environments:
  #Environment declaration mapping each instance name to a map of options. 
  Discord:
    type: Discord
behaviorCommon:
  #Common options that will be replicated to every loaded behavior.
  {}
behaviors:
  #Behavior declaration consisting in a list of behaviors in load order.
  - Users
  - Commands
```

The configuration file *can be edited directly*, but there are several command line arguments that can help you manipulate it. For a list, use:

``` 
node . --help
```

In the **paths** section, you'll find the template for Logger filenames - this is a moment.js template, with literals wrapped in [square brackets] - and the data path, where datastores are loaded and saved. Datastores are used by Behaviors for persisting data and use the JSON format.

The **environments** section is a map of environments you want to load. The **type** key is mandatory for each. All the other keys are parameters that are passed to the environment.

The **behaviors** section is a list of behaviors you want to load, in order. If the behavior is just a `STRING`, it acts as an alias for `type: STRING`; once again the **type** is mandatory. You can specify a custom instance name using the **name** key; otherwise the name will be the same as the type. Any other keys are parameters that are passed to the behavior.

**behaviorCommon** is a convenient map of parameters that are passed to every behavior you declare at the same time. Use this section for parameters that you know will have the same value everywhere.

## Parameter files

In addition to `config.yaml`, parameters for Environments and Behaviors can be set in independent files in the config folder. The following diagram shows where Rowboat will look for parameters and in what order.

<p align="center"><img src="config.png" width="60%"></p>

It's recommended to use parameter files for setting parameters containing passwords, tokens and other credentials, so they can't be seen in the main configuration file and aren't accidentally leaked if the configuration file is shared.

In the example above, one could create **discord.env.yaml**: 

```yaml
token: "..."
server: "..."
```
