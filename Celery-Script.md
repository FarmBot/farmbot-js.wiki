# Celery Script Developer Guide

The Farm Bot system has [many moving parts](https://software.farmbot.io/docs). Data must be exchanged between systems in a way that is predictable and asynchronous. To accomplish this, we use a special [remote procedure call](https://en.wikipedia.org/wiki/Remote_procedure_call) and data interchange format called "Celery Script"

# Who is This For?

This document is intended for advanced software development and debugging. Many software developers can avoid the low level details of Celery Script by using the [FarmBotJS library](https://github.com/FarmBot/farmbot-js). All of the low level details of Celery Script are abstracted away when using a wrapper library.

Celery Script knowledge is required only if you prefer to not use the wrapper library, are developing new features for the FarmBot platform, or are trying to debug specific problems with the system. Please see the [main docs](https://github.com/FarmBot/farmbot-js) for basic usage.

# Disclaimer
 Celery Script nodes are added, modified and removed often. The latest list of Celery Script nodes can be found [here](https://github.com/FarmBot/farmbot-js/blob/master/dist/corpus.d.ts). Please [raise an issue](https://github.com/FarmBot/farmbot-js/issues/new?title=docs%20out%20of%20date) if you see any out of date information in this document.

# What is it?

As stated in the introduction, it is a special way to form JSON when talking to FarmBot and related systems.

# Where is it Used?

Celery Script is used:

 * To build an [AST structure](https://en.wikipedia.org/wiki/Abstract_syntax_tree) for sequences in the [sequence editor](https://software.farmbot.io/v1.0/docs/sequences).
 * To send one-off [movement commands](https://software.farmbot.io/v1.0/docs/controls) to a device.
 * To send messages between users and devices over [MQTT](https://software.farmbot.io/v1.0/docs/mqtt-broker)
 * To build [3rd party "Farmware"](https://farmbot-software.readme.io/v1.0/docs/farmware-dev) (plugins) that talk directly to FarmBot
 * Internal functionality such as changing device configuration on-the-fly and triggering firmware updates.

# History of RPCs in FarmBot

In the early days of FarmBot, we chose [JSON RPC](http://json-rpc.org/wiki/specification) as a means of sending commands between systems. It accomplished the job, but suffered from some issues:

 * JSON RPC 1.0 used positional arguments, which were easily placed in the wrong order and difficult to teach to new developers.
 * JSON RPC 2.0 was built with a server / client architecture in mind, which did not represent the relation between users, devices and APIs well.
 * FarmBot features a visual sequence builder, which had its own data format to represent custom built sequences. Having a separate data format for stored sequences essentially created two RPC formats.
 * Sequences were far more complex than traditional RPCs. Sequences built within FarmBot required recursion and other features that JSON RPC was not intended to address.
 * As the number of commands increased, it became increasingly difficult to spot spelling errors and out-of-date messages between systems.
# Nodes

With exception to the [REST API](https://github.com/FarmBot/Farmbot-Web-API) and some other edge cases, all communication that happens between FarmBot users, devices and systems is wrapped in a Celery Script node.

A node is a specially formatted JSON document. It is a composable building block that can be nested and arranged to create trees of commands, similar to the way an [abstract syntax tree](https://en.wikipedia.org/wiki/Abstract_syntax_tree) is used to create programming languages.

Here is an example of an `install_farmware` Celery Script node, which tells a device to download and install a 3rd party add-on:

```javascript
{
    // THE "kind" ATTRIBUTE:
    // Every CS node MUST have a "kind" attribute.
    // This is the nodes name.
    // Legal "kind" types are listed here:
    // https://github.com/FarmBot/farmbot-js/blob/master/dist/corpus.d.ts#L353
    "kind": "install_farmware",

    // THE "args" (arguments) FIELD:
    // Every node has an "args" object. It is REQUIRED.
    // The arguments for a node will vary based on the "kind".
    "args": { url: "http://foo.bar/xyz.zip" },
    
    // THE "comment" FIELD:
    // You do not need to use this (or even include it), but you can if it is helpful.
    // We use comments for tracing and debugging.
    "comment": "Optional. Useful when debugging, but ignored by the system.",

    // THE "body" FIELD:
    // Not every node will have a body.
    // If a node does have a body, it will ONLY contain other celery script nodes.
    // Example: The body of a "sequence" node may contain a "move_relative" node.
    body: []
}
```

At a minimum, every node has a `kind` and `args` attribute, which will vary based on the use case. It may also have a `body` and `comment` in some circumstances. No other attributes are allowed.

The types of nodes that are available, as well as the format of arguments is available within the [corpus.d.ts](https://github.com/FarmBot/farmbot-js/blob/master/dist/corpus.d.ts) file.

# Commands and Multiplexing

FarmBot has the ability to send many commands over a single MQTT channel. Messages do not follow a call/response cycle seen with HTTP servers. Unlike HTTP, MQTT connections are persistent, full duplex connections. If you send three commands to a FarmBot, they might not come back in the order that they were received.

```
     | BROWSER  Request "ABC"             DEVICE
     |        ------------------------->         
     |          Request "DEF"                   
Time |        ------------------------->         
     |          Request "GHI"                   
     |        ------------------------->         
     |          Response to "DEF"                   
     |        <-------------------------         
     v          Response to "ABC"                   
              <-------------------------         
                Response to "GHI"                   
              <-------------------------
```

To make sense of which messages have been acknowledged, the `rpc_request`, `rpc_ok` and `rpc_error` nodes all contain a `label` argument. The `label` serves as a unique identifier for a message. Assigning unique IDs to each RPC message allows re-assembly of message order on arrival.

In the case of an `rpc_error`, it allows us to specify not only that an error has occured, but also *which command* caused the error to occur.

Here is an example of a `move_relative` command sent to a device over MQTT:

```javascript
// Message published to MQTT channel:
// '/bot/device_123/from_clients'
{
    kind: "rpc_request",
    // Any unique identifier can be used as a label.
    // UUIDs are highly recommended.
    args: { label: "adslkjhfalskdha" },
    body: [
      { kind: "move_relative", args: { x: 0, y: 0, z: 0, speed: 800 } }
    ]
}
// ... after some time the bot will respond on MQTT channel `/bot/device_123/from_device`

{
    kind: "rpc_ok",
    // The "label" here matches the "label" of the move_relative request (shown above).
    args: { label: "adslkjhfalskdha" }
}

```

# Example Sequence

As mentioned previously, a sequence is just a collection of nested celery script nodes.

Creating this sequence in the web app...

![](http://i.imgur.com/u5Us3hG.jpg)

...results in the creation of the following CeleryScript:

```javascript
{
  "kind":"sequence",
  "args":{
    // This flag is set by the server; Tells us if it was using an old Celery Script version.
    "is_outdated":false,
    // The actual version of this sequence.
    "version":4
  },
  "body":[
    // Each body item is what the user sees as a "step" in the editor.
    {
      "kind":"_if",
      "args":{
        // "left hand side"
        "lhs":"pin1",
        // Operator
        "op":"is",
        // "right hand side"
        "rhs":1,
        // Main branch
        "_then":{
          "kind":"execute",
          "args":{
            "sequence_id":68
          }
        },
        // Else branch
        "_else":{
          "kind":"nothing",
          "args":{

          }
        }
      }
    },
    // Pause for 2.3 seconds.
    {
      "kind":"wait",
      "args":{
        "milliseconds":2300
      }
    }
  ]
}
```

