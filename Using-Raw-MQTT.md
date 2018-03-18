FarmBotJS wraps common MQTT and [CeleryScript](https://github.com/FarmBot/farmbot-js/wiki/Celery-Script) operations into a single module. This allows you to focus on controlling FarmBot without needing to understand the underlying protocols of the system.

Not every project is written in JavaScript, however, and users occasionally wish to write their own wrapper libraries in a language of choice (Python, Ruby, Java etc...)

# Step 1: Understand the Protocols

FarmBot uses MQTT for realtime data such as sending commands and getting live status updates. Before writing FarmBot control software, **knowledge of MQTT is required**.

We recommend HiveMQ's excellent ["MQTT Essentials" tutorial](http://www.hivemq.com/mqtt-essentials/) for developers who are new to MQTT.

# Step 2: Find Required information

Before sending commands, you need the following information:

1. An API token
2. The device's ID
3. The MQTT server host name.

All of this information is provided by the API when you create an API token. Instructions for generating a token can be found [here](https://github.com/FarmBot/Farmbot-Web-API#q-how-can-i-generate-an-api-token).

Here is an example token:

```
{
  "token": {
    "unencoded": {
      ... EXTRA INFORMATION REMOVED FOR CLARITY ...
      "mqtt": "brisk-bear.rmq.cloudamqp.com",
      "sub": "admin@admin.com",
      "bot": "device_36"
    },
    "encoded": "eyJ0eXAiOiJKV1QiLCJhbGciOiJSUzI1NiJ9.eyJzdWIiOiJlbGl6YWJldGhAaGFuZS5iaXoiLCJpYXQiOjE0OTc2MjM2MTksImp0aSI6IjU4MzE2Zjc3LWMyNDUtNGE0"
 ... EXTRA INFORMATION REMOVED FOR CLARITY ...
}
```

In the token above, we can see the following:

0. The user registration email is `admin@admin.com`. **This is your MQTT server username.**
1. The API token is `eyJ0eX....NGE0`. **Use this as a password when loging into MQTT.**
2. The MQTT host is found in the `mqtt` property of your token. In this case, the MQTT server host is `brisk-bear.rmq.cloudamqp.com`. Your `mqtt` value may be different and host values *may change without notice*. Always grab this value from the token. Never hardcode the `mqtt` host directly into application code- it may change in the future.
3. The device ID is `device_36` **you will need to know this later.**

# Step 3: Subscribing to Topics

Now that you have all the required information we can subscribe to topics (listed below). In all these examples, you can replace `DEVICE_ID_HERE` with your actual device ID. In the example from step two, the device ID would be entered as `device_36`.

 * **bot/DEVICE_ID_HERE/from_clients**: This channel will receive inbound [RPC](https://en.wikipedia.org/wiki/Remote_procedure_call) requests that the device must process.
 * **bot/DEVICE_ID_HERE/from_device**: Responses to inbound RPC requests will be sent back to clients from this channel.
 * **bot/DEVICE_ID_HERE/status**: The bot's "state tree" is constantly updated on this channel. This will include information such as the X/Y/Z coordinates and the bot's sync status.
 * **bot/DEVICE_ID_HERE/logs**: Logs intended to be read by humans are sent here. This is identical to the "ticker" seen in the web app.

# Step 5: Publishing Commands

As mentioned above, commands are sent to the device via the `/from_clients` channel. These commands must be formatted as valid [CeleryScript](https://github.com/FarmBot/farmbot-js/wiki/Celery-Script). If you are unfamiliar with the format, you can see example commands by subscribing to the `/from_clients` channel while using the [Web App](https://my.farmbot.io/).

# Step 6: Getting Support

Developer support is still in a very early phase. We appreciate bug reports and are happy to clarify the documentation as needed.

**If you would like to showcase your project** (and we hope you do!) please raise an issue and we will add it to the documentation.
