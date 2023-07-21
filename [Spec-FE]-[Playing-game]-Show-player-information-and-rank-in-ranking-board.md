[Player information and rank in ranking board] [Playing game] Show player information and rank in ranking board

* [**Specification**](#_page0_x72.00_y285.35)

  * [Term](#_page1_x72.00_y72.00)

    * [Summary](#_page3_x72.00_y513.61)
 
    * [Item descriptions ](#_page4_x72.00_y72.00)[Operations](#_page4_x72.00_y385.44)

    * [Ranking Mechanism ](#_page5_x72.00_y421.11)

  * [Error](#_page6_x72.00_y290.19)

* [**Internal specification** ](#_page6_x72.00_y335.35)

* [**Extent of the impact** ](#_page6_x72.00_y396.35)

* [**Restriction**](#_page6_x72.00_y463.34)

<a name="_page0_x72.00_y285.35"></a>Specification

- Informing the players in the ranking board when playing the game.
- Show the green tick for players who guess the word correctly.
- Show which player is the host of the room.
- Show and notice players turn to draw the word.
- Can “vote kick” or “block” other players.
- Players will be ranked by their points on the Ranking Board. With a special displaying mechanism will be applied for the top three players.

<a name="_page1_x72.00_y72.00"></a>**Term**

The below terms are used in this specifications:



|**Term**|**Description**|
| - | - |
|Painter|It's the user who is chosen to draw to illustrate their chosen word for the players in the room to guess.|
|Player|Any user who has joined the current room.|
|Gold Player|Player that ranks first on the Ranking Board|
|Silver Player|Player that ranks second on the Ranking Board|
|Bronze Player|Player that ranks third on the Ranking Board|
|Normal Player|Player that is not in the top three|
|Empty Slot|Slot on Ranking Board that is not occupied by any player|

Show player information and rank in ranking board



|**Site position**|Home > Room > [Code room]|
| - | - |
|**Screen**|<p>**User information in ranking board**</p><p>![dsfb drawio](https://github.com/cvn-intern/Highlight-team2-project/assets/93875063/904b4639-aed0-459f-9b00-7333c2c5da26)</p><p>**Profile pop-up screen**</p><p>![dsfb (3)](https://github.com/cvn-intern/Highlight-team2-project/assets/93875063/15608188-0ed3-40e4-82b3-f7b6dc69dbd7)
</p>|
|**Word management**||

**Summary**

The ranking board is a crucial component of the game that displays the names of other players along with their respective points. Additionally, it provides important information such as the current drawer, players who answered correctly, and the host of the game. It also has a pop-up for the player to block or vote to kick other players.

All players will be ranked by their point on the Ranking Board, players are displayed in descending order. The top three players will be displayed differently. They are marked with a small circle on the bottom right corner of their avatar. Each of them has a different color.

- The Gold Player is marked with a yellow circle
- The Silver Player is marked with a light gray circle
- The Bronze Player is marked with a brown circle

<a name="_page4_x72.00_y72.00"></a>**Item descriptions**

- Item-1: User frame indicates the rank of the user on the ranking board
- Item-2: Small circle indicates the top 3 players of the game.
- Item-3: Player’s name.
- Item-4: Player’s point in that round of the game.
- Item-5: Label informs who will be the next painter.
- Item-6: Blue brush icon indicates who is currently a painter.
- Item-7: Green tick icon indicates the players who get the answer correctly.
- Item-8: House icon indicates the player who currently is the host of the game.
- Item-9: Pop-up screen.
- Item-10: Profile label.
- Item-11: Avatar of the player.
- Item-12: Player’s name.
- Item-13: Vote kick button.
- Item-14: Block button.
- Item-15: Close icon to close the pop-up screen.
- Item-16: Displaying of an Empty Slot
- Item-17: A ranked list consists of all players in the room.
- Item-18: Block icon indicates the player who is blocked.
- Item-19: Remove vote button.
- Item-20: Unblock button.

<a name="_page4_x72.00_y385.44"></a>**Operations**

- Item-1’s position on the Ranking Board indicates the player's rank in the current room.
- Item-2 will:
  - Has the color yellow if that player is Gold Player.
  - Has the color light gray if that player is Silver Player.
  - Has the color brown if that player is Bronze Player.
  - Disappear if the player is Normal Player.
- Item-5 will show:
  - “Next to draw” when that player will be the painter in the next round.
  - “1 turn” when that player will be the painter in the next 2 rounds.
  - “2 turn” when that player will be the painter in the next 3 rounds.
- Item-6 will appear to the left of the Item-1 of the user who is currently the painter of that game round
- When the Item-6 appears, Item-3 and Item-4 will change its color to blue.
- Item-7 will appear to the left of the Item-1 of the player when that player gets the correct answer.
- When the Item-7 appears, Item-3 and Item-4 will change its color to green.
- Item-8 will appear to the right of the Item-1 of the user who is the host of that game.
- Item-9 will appear when the user clicks on Item-1 and it will show:
- Item-10: Profile label.
- Item-11: Avatar of the player.
- Item-12: Player’s name.
- Item-13: Vote kick button.
- Item-14: Block button.
- Item-15: Close icon to close the pop-up screen.
- Item-9 will disappear when the user clicks on the Item-15.
- When clicking on the Item-13:
  - Item-13 will disappear
  - Item-19 will show up.
  - A message will appear in the Chat Box showing that you have voted to kick that player.
  - If the vote of that player is larger than 50%, that player will be kicked.
- When clicking on the Item-14:
  - Item-14 will disappear.
  - Item-18 will appear on that user avatar.
  - Item-20 will show up.
  - The chat of the player will no longer be showing up in your answer box and chat box but the other user can still see that user message.
- Item-16 always appears statically at the bottom of the Ranking Board.
- The number of Item-16 on the Ranking Board depends on the number of Empty Slot in that room.
- Item-16 will transform to Item-1 (with according information) when there is a new player.
- Item-17 can contain Empty Slot.
- Item-17’s length depends on the maximum number of players in the playing room.
- Content in Item-17 is scrollable.

<a name="_page5_x72.00_y421.11"></a>**Ranking Mechanism**

All players are being displayed in descending order of points. With the top three players being marked with item-2. The order of players on the Ranking Board will change when the ranking changes. The reordering involves some animation

- The displaying of players who achieve higher rank (compared to the rank of previous ranking state) will move up to appropriate position,
- The displaying of players who achieve lower rank (compared to the rank of previous ranking state) will move down to the appropriate position.

The ranking changes when:

- A player gets a right answer leading to the change of point, which impacts the correctness of current ranking.
- A player leaves the room.

Player’s points are calculated based on their correct answer and answer time. When a player gets an answer right their points will increase with the amount of guessing time they have left (time is measured by second). With every right answer, the maximum point a player can get equals the total guessing time of each word.

When a round ends, all player’s points reset to 0, however their ranking stays the same for the first word of next round (until an event changes the ranking).

In case the total number of player is smaller than 4 player:

- 3 players: Bronze Player is displayed as Normal Player, meaning there is no Bronze Player in this case.
- 2 players: Bronze Player and Silver Player are displayed as Normal Players, meaning there is no Bronze Player and Silver Player in this case.

It means that the Ranking Board will always have one Gold Player and at least one Normal Player.

If two (or more) players have the same point, the player who gets that point earlier will be displayed higher on the Ranking Board. If more than one player gets to the same amount of points at the same time (which is very unlikely), they will be ranked based on their username.

<a name="_page6_x72.00_y290.19"></a>**Error**

<a name="_page6_x72.00_y335.35"></a>Internal specification 

<a name="_page6_x72.00_y396.35"></a>Extent of the impact 

<a name="_page6_x72.00_y463.34"></a>Restriction
* * * * * * * * * 