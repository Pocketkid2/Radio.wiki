Welcome to the Radio wiki!

# Commands
| Command | Description | Needed permission |
| ------- | ----------- | ----------------- |
| `/radio give <tier>` | Gives you a radio with the tier specified | `radio.give` |
| `/radio frequency <3 digits>` | Sets the radio in your hand to the frequency specified by the 3 digits | `radio.use` |
| `/radio broadcast <message>` | Broadcasts the given message to all users in range with a similar radio frequency | `radio.use` |
| `/radio on` | Turns on the radio in your hand | `radio.use` |
| `/radio off` | Turns off the radio in your hand | `radio.use` |

# Permissions
| Permission | Description | Default (No perms) |
| ---------- | ----------- | ------------------ |
| `radio.use` | Lets you use most features | everyone |
| `radio.give` | Allows you to give yourself a radio using the command | Only Ops |

# Configuration
| Config Entry | Type | Description and Usage |
| ------------ | ---- | --------------------- |
| `broadcast-format` | String | The format for displaying radio chat messages |
| `radios` | `Map of Integers` | The list of tier numbers and their respecting radius's (Must be in tier order) |

# Crafting and Default Ranges (range can be changed in config)
* Tier 1 Radio Range:1000
![Tier 1 Radio Range:1000](http://i.imgur.com/goeEk3j.png)
* Tier 2 Radio Range:3000
![Tier 2 Radio Range:3000](http://i.imgur.com/ZSStyi2.png)
* Tier 3 Radio Range:10000
![Tier 3 Radio Range:10000](http://i.imgur.com/eAzfqSv.png)

# Todo
* Add GUI to control radios
* radio interaction with ships
* radio towers to increase the range of the portable radios and broadcast messages from radio towers