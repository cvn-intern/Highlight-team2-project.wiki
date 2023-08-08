- [Specification](#specification)
  - [Term](#term)
  - [Sending and Receiving messages](#sending-and-receiving-messages)
    - [Summary](#summary)
    - [Item descriptions](#item-descriptions)
    - [Operations](#operations)
  - [Error](#error)
- [Internal specification](#internal-specification)
- [Extent of the impact](#extent-of-the-impact)
- [Restriction](#restriction)

# Specification

- Allow players to send and receive messages.

## Term

The below terms are used in this specifications:



|**Term**|**Description**|
| - | - |
|Players|Any user who has joined the current room.|
|Painter|The player that is in turn of drawing. |

## Sending and Receiving messages



|**Site position**|Home > Room > [Code Room]|
| - | - |





|**Screen**|![image](https://github.com/cvn-intern/Highlight-team2-project/assets/92099362/e9ab03a9-c426-4e8d-be86-fc8983cf6cc5)|
| - | - |
|**Word management**||
## Summary

Players can send and receive messages from other players. Beside that player can also see who has joined and left the room.

## Item descriptions

- Item-1: Message Input field
- Item-2: List of players’ message content and attendance of current from
- Item-3: Notification of player leaving room
- Item-4: Player’s message
- Item-5: Notification of player joining room
- Item-6: Notification type icon
- Item-7: Player’s username
- Item-8: Player’s action

## Operations

- Players can insert their messages in Item-1.
- Item-1 is disabled if player is the painter of the current round
- When a player hits the Enter key and Item-1’s content is not empty then their message will be displayed in Item-2.
- Player’s message will be displayed in form of Item-5
- The content in Item-2 is visible to all players in current and players who join the room later.
- Item-2 is scrollable if its content is too long to display
- Whenever a player joins the room Item-5 will appear in Item-2 with relevant information of the player who has just joined the current room.
- Whenever a player leaves the room Item-3 will appear in Item-2 with relevant information of the player who has just left the current room.
- Item-3, Item-4 and Item-5 have the same pattern with Item-6, Item-7 and Item-8 as their components. With:
- Item-6 showing correspond icon of the action
  - Sending message: chat bubble icon
  - Leaving room: door and arrow icon
  - Joining room: information icon
- Item-7 is username of the player who have commit that action
- Item-8 is additional information about the committed action
  - Sending message: correspond message
  - Joining room: a string “joined”
  - Leaving room: a string “left”

## Error

# Internal specification
# Extent of the impact 
# Restriction
