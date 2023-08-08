### Here is the example reward
```yml
rewards:
  default:
    permission: "group.default"
    time: "5d 6h 30m 20s"
    message: "&aYou earn reward by default"
    execute: 'PLAYER'
    commands:
      - "me Hi ! I'm back"
```

***

Every reward must be under `rewards` and have **unique id** let me explain some key in this example

* **default**: is **id** of that reward can be everything you want but must be **unique** and can be useable with YAML file
* **permission** is a permssion that player need to earn the reward
* **time** is time player need to be offline to earn reward you need to use [this](https://github.com/RageOfFire/ROF_OfflineReward/wiki/Time-formatter) time formatter
* **message** is a message send to player who got reward you can using `%player%` as player name or any [PlaceholderAPI](https://github.com/PlaceholderAPI/PlaceholderAPI/wiki/Placeholders) you want
* **execute** is a way the command will execute `PLAYER` or `CONSOLE`
* **commands** is a list of commands to execute for that player as a reward you can using `%player%` as player name or any [PlaceholderAPI](https://github.com/PlaceholderAPI/PlaceholderAPI/wiki/Placeholders) you want
