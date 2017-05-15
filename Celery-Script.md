# Celery Script Developer Guide

The Farm Bot system has [many moving parts](https://software.farmbot.io/docs). Data must be exchanged between these systems in a way that is predictable and asynchronous. To accomplish this, we use a special [remote procedure call](https://en.wikipedia.org/wiki/Remote_procedure_call) and data exchange protocol called "Celery Script"

# Who is This For?

This document is intended for advanced software development and debugging. Many software developers can avoid the low level details of Celery Script by using the [FarmBotJS library](https://github.com/FarmBot/farmbot-js). All of the low level details of Celery Script are abstracted away when using a wrapper library.

Celery Script knowledge is required only if you prefer to not use the wrapper library, are developing new features for the FarmBot platform, or are trying to debug specific problems with the system. 

# Where is it Used?

Celery Script is used:

 * To build an [AST structure](https://en.wikipedia.org/wiki/Abstract_syntax_tree) for sequences in the [sequence editor](https://software.farmbot.io/v1.0/docs/sequences).
 * To send one-off [movement commands](https://software.farmbot.io/v1.0/docs/controls) to a device.
 * To send messages between users and devices over [MQTT](https://software.farmbot.io/v1.0/docs/mqtt-broker)
 * To build [3rd party "FarmWare"](https://farmbot-software.readme.io/v1.0/docs/farmware-dev) (plugins) that talk directly to FarmBot
 * Internal functionality such as changing device configuration on-the-fly and triggering firmware updates.


# History of RPCs in FarmBot

In the early days of FarmBot, we chose [JSON RPC](http://json-rpc.org/wiki/specification) as a means of sending commands between systems. It accomplished the job, but suffered from some issues:

 * JSON RPC 1.0 used positional arguments, which were easily placed in the wrong order and difficult to teach to new developers.
 * JSON RPC 2.0 was built with a server / client architecture in mind, which did not represent the relation between users, devices and APIs well.
 * FarmBot features a visual sequence builder, which had its own data format to represent custom built sequences. Having a seperate data format for stored sequences essentially created two RPC formats.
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

# Commands and Multiplexing (Work in Progress)

FarmBot has the ability to send many commands over a single MQTT channel. Messages do not following a call/response cycle seen with HTTP servers. If you send three commands to a FarmBot, they might not come back in the order that they were received.

# Sequences (work in progress)
