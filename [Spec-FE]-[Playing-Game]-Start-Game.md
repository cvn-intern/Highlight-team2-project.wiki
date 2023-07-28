- [Specification](#specification)
  - [Term](#term)
  - [Host starting game](#host-starting-game)
    - [Summary](#summary)
    - [Item descriptions](#item-descriptions)
    - [Operations](#operations)
  - [Error](#error)
- [Internal specification](#internal-specification)
- [Extent of the impact](#extent-of-the-impact)
- [Restriction](#restriction)

# Specification

- Allow the host to start the game.

## Term

The below terms are used in these specifications:



|**Term**|**Description**|
| - | - |
|Player|Any user who has joined the current room.|
|Host|A player who has the right to start the game.|

## Host starting game



|**Site position**|Home > Room > [Code Room]|
| - | - |


|**Screen**|<p>![waiting-screen](https://github.com/cvn-intern/Highlight-team2-project/assets/92099362/7533e391-17a9-45d2-bb09-d9093fbcfec5)</p><p>**The screen when there are more than one player in the room**</p><p>![start-game-screen](https://github.com/cvn-intern/Highlight-team2-project/assets/92099362/5c188591-dd48-4826-b545-a685ff02db23)</p>|
| - | - |
|**Word management**||
### Summary

Host of a room can start a game when there are more than one player in the room or wait for more players to join the room.

### Item descriptions

- Item-1: Title screen
- Item-2: Message to players
- Item-3: Start button to start the game

### Operations

- When a player join a room that is not started yet, the first screen will be shown to them
- The first screen will also be shown to the host of the room, but when there is another player joining the room Item-3 will appear on screen. In other word, Item-3 will appear when there are more than one player in the room
- Item-3 only appears on host’s screen
- Host can click on Item-3 to start the game or wait for more players to join the room
- Item-1 and Item-2 are static and remain unchanged on screen.

## Error
# Internal specification
# Extent of the impact
# Restriction
