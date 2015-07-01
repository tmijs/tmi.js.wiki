### First steps
- Remove the ``node_modules/twitch-irc`` directory and remove it from your dependencies in your ``package.json`` file.
- Now install tmi.js ``npm install tmi.js --save``.
- Change ``var irc = require("twitch-irc");`` to ``var irc = require("tmi.js");``

### Configuration
Configuration has changed, some functionalities has been deprecated by Twitch, such as the TWITCHCLIENT. Everything is optional as always. Default for reconnection is now **false** and ``serverType`` has been changed to ``random``.

``options``:
- debug: ``Boolean`` — Show debug messages in the console. (Default: _false_)

``connection``:
- server: ``String`` — Connect to this particular server.
- port: ``Integer`` — Change the default port. (Default: 443)
- reconnect: ``Boolean`` — Reconnect to server when disconnected. (Default: _false_)
- random: ``String`` — Connect to a random server from this type. (Types: _chat, group, event_)

``identity``:
- username: ``String`` — Username on Twitch.
- password: ``String`` — [OAuth token](http://twitchapps.com/tmi/) of your account.

``channels``: ``Array`` — List of channels you would like to join once connected. (Default: _[]_)

### Configuration example

```javascript
var irc = require("tmi.js");

var options = {
    options: {
        debug: true
    },
    connection: {
        random: "chat",
        reconnect: true
    },
    identity: {
        username: "Schmoopiie",
        password: "oauth:838ece1033bf7c7468e873e79ba2a3ec"
    },
    channels: ["#schmoopiie"]
};

var client = new irc.client(options);
```

### Events

- **PONG** event has changed and no longer return the latency. We tried to PING Twitch servers using WebSocket but they don't PONG us back ;-(
- **CHAT** and **ACTION** events have changed a lot. **It is now triggered when the client sends a message with ``client.say()`` and ``client.action()``**, so be careful. We are also sending you exactly what Twitch sends you when you receive a message. We still had to make some changes to make it not crash your application.

  - ``emote`` became ``emotes``.
  - Empty tag values now return ``null`` instead of ``true``.
  - ``0`` and ``1`` values are returned as booleans.
  - ``emotes`` is transformed to an object but the raw data is sent in the ``emotes-raw`` tag.
  - No more ``specials`` tag, use the new ``user-type`` by Twitch.
```javascript
{ color: '#FFFFFF',
  'display-name': 'Schmoopiie',
  emotes: { '25': [ '0-4' ] },
  subscriber: false,
  turbo: true,
  'user-type': 'mod',
  'emotes-raw': '25:0-4',
  username: 'schmoopiie' }
```
- **ROOMSTATE** is fired when joining a channel. Can be useful is you want to know if the channel is in subscribers-only mode or anything like that. We have modified it to include the channel name.
```javascript
client.on("roomstate", function(channel, state) {
    console.log(state);
});

// Returns:
{ 'broadcaster-lang': null,
  r9k: false,
  slow: false,
  'subs-only': false,
  channel: '#schmoopiie' }
```
- **SLOWMODE** no longer returns the length in seconds. We are using the new NOTICE system by Twitch and it is still not perfect.
- **WHISPER** has been added as an event. First parameter is the username and seconds is the message. You have to be connected on the group server to send and receive whispers. Twitch is planning to move it to a new system, so it might break in the next weeks / months.
- **HOSTING** returns the channel name in lowercase and with a hashtag (#channel).

### Functions

- Use ``client.getUsername()`` to get your current username.
- Use ``client.getOptions()`` to get the current options.

### Utils

- Removed **utils.capitalize** because Twitch now sends you the display-name in the tags (provided by the CHAT and ACTION events).
- Use **utils.cronjobs** only in node.js and io.js, it cannot be browserified.

### Database

- Changed the database system a bit. Now using an updated version and you can call it using ``client.nosql.``. You can change the path of the database using ``client.nosql.path("./db");``.
```javascript
client.nosql.path("./db");

client.nosql.insert('monsters', [
    {name: "sphinx", mythology: "greek", eyes: 2, sex: "f", hobbies: ["riddles","sitting","being a wonder"]},
    {name: "hydra", mythology: "greek", eyes: 18, sex: "m", hobbies: ["coiling","terrorizing","growing"]},
    {name: "huldra", mythology: "norse", eyes: 2, sex: "f", hobbies: ["luring","terrorizing"]},
    {name: "cyclops", mythology: "greek", eyes: 1, sex: "m", hobbies: ["staring","terrorizing"]},
    {name: "fenrir", mythology: "norse", eyes: 2, sex: "m", hobbies: ["growing","god-killing"]},
    {name: "medusa",  mythology: "greek", eyes: 2, sex: "f", hobbies: ["coiling","staring"]}
]).then(function() {
    console.log("Inserted data, now getting cid 3..");
    
    client.nosql.get('monsters', 3).then(function(data) {
        console.log(data);
    });
});
```

### Logger

The logger has changed a lot. We have made it compatible with browsers. There is no logging to file capabilities yet. Enable this in your options by setting ``debug`` to ``true``.

### Commands

- Use ``client.whisper(username, message);`` to send a whisper. You have to be connected on the group server to send and receive whispers. Twitch is planning to move it to a new system, so it might break in the next weeks / months.

### Group chat

Group chat is supported but it is still using the IRC protocol. As soon as Twitch releases a WebSocket server for group chat we will work on it. Since we are using IRC, it is not compatible with browsers. Group chat doesn't return a lot of informations when viewers are chatting, we are planning to improve it but it's not a priority as long as it is not using WebSocket.

### API and OAUTH

Not yet implemented, use the ``request`` module if you need to query the API.