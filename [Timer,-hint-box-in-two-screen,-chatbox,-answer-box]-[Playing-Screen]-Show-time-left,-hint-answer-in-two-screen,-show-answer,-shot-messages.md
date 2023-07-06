[Timer, hints box in two screen, chatbox, answers box] [Playing Screen] Show time left, hint answer in two screen, show answer, shot messages 

* [Specification ](#_page0_x69.00_y372.68)

  * [**Term** ](#_page1_x69.00_y72.68)

  * [**Show time left, show hints, chat, make answer** ](#_page2_x69.00_y72.68)

    * [**Summary** ](#_page3_x69.00_y72.68)

    * [**Item descriptions** ](#_page3_x69.00_y167.68)

    * [**Operations** ](#_page3_x69.00_y526.68)

  * [**Error** ](#_page4_x69.00_y268.68)

* [Internal specification ](#_page4_x69.00_y313.68)

* [Extent of the impact ](#_page4_x69.00_y359.68)

* [Restriction ](#_page4_x69.00_y406.68)

## <a name="_page0_x69.00_y372.68"></a>Specification 

- Show how much time left in the current playing session 
- In hint box on drawer screen, show the word to be drawn, there are two buttons to show hint (click multiple times for more hint) for other players or skip turn 
- In hint box on chooser screen, show the hint that’s supposed to be shown. 
- In chat box, show messages of users, notifications when a user joined or left the room (all public). 
- In answer box, show the wrong answer, show if one user hit a right answer, show if your answer is close to the correct answer (private), and other information (interval, the final answer, turn of whom) 

## <a name="_page1_x69.00_y72.68"></a>**Term** 

The below terms are used in this specifications: 

|**Term** |**Description** |
| - | - |
|Timer |A circular countdown clock with a rotating hand that moves counterclockwise, marking time countdown to zero. |
|Chatbox |An interactive text-based interface for real- time communication. |
|Answers box |An interactive text-based interface for players’ answer. |
|Hints box |A box show words to draw at drawer screen and show hint, other functions at choosers’ screen. |
|User |A person who are using this game |
|Player |A user who are in a room and playing game |
|Drawer |The player who is drawing |
|Choosers |The players who are guessing the word |

## <a name="_page2_x69.00_y72.68"></a>**Show time left, show hints, chat, make answer** 

|**Site position**|Home > Enter room ID > Play **OR** Home > Rooms > [RoomId]|
| - | - |
|Screen |<p>Play screen for drawers: </p><p>![screen_drawer](https://github.com/cvn-intern/Highlight-team2-project/assets/58035150/576c437c-67cf-46f7-a750-8be37fdf2819)</p><p>Play screen for chooser: </p><p>![chooser](https://github.com/cvn-intern/Highlight-team2-project/assets/58035150/43ee225a-cff7-4fa1-b86a-20f3d15d8963)</p> |
|Word management ||

## <a name="_page3_x69.00_y72.68"></a>**Summary** 

- The timer shows how much time left in this playing session 
- The hints box show the words drawer need to draw at drawer screen and hints at 

chooser screen. 

- The chatbox allow you to chat with others, it shows some other info also. 
- The answers box allow you to make your answers. 

## <a name="_page3_x69.00_y167.68"></a>**Item descriptions** 

- Item-1: The timer 
- Item-2: The hints box at drawer screen. This box has the word user have to draw and two buttons (Item-16 and Item-17). 
  - Item-3: The hints box at choosers screen. This box has the hinted characters that drawer wants  to hint the choosers 
- Item-4: The chat box 
- Item-5: The answers box 
- Item-6: The wrong answer 
- Item-7: Alert for all players when in an interval (break time between playing sessions) 
- Item-8: Alert for all players to show the answer at the end of session 
- Item-9: Alert for all players turn of whom 
- Item-10: Alert for all players when a user hit right answer  
- Item-11: When you make an answer closing to the right answer, this alert will be shown. 
- Item-12: Alert for all players when a user joined 
- Item-13: Alert for all players when a user left 
- Item-14: Alert for all players when a player vote kick another player 
- Item-15: A normal message of a player (Only player who logged in) 
- Item-16: Hint button 
- Item-17: Skip button 
- Item-18: Input field in answers box 
- Item-19: Input field in chatbox 

## <a name="_page3_x69.00_y526.68"></a>**Operations** 

- Items-1: The timer is just a circle at the beginning of playing session, this circle gradually disapears while the time is passing and disapears totally when timeout. 
- The first time drawer click Item-16, other players will be hinted there are how many blank to be filled. Next times drawer clicks Item-16, random characters will be hinted (maximum 3 characters) 
- When drawer click Item-17, he will skip his turn for another player. 
- Item-4: When there is a wrong answer or some events happen, all alert/wrong answers will be shown here. 
- Item-5: Players can see their chats here and they can interact which each other through this box. 
- When a player enters a wrong answer in Item-18, Item-6 will be shown in Item-4 
- When one playing session ends, players in roomhave to wait for a period of time and Item-7 is shown in Item-4. 
- At the of every sessions, when the time is up, Item-8 is shown in Item-4. 
- At the start of every sessions, one player in the room will be chosen to be the drawer. That player name then be shown as Item-9 in Item-4. 
- When a player enters an answer matching the right answer, Item-10 will be shown in Item-4 for all players in room. 
- When a player enters an answer closing to the right answer, Item-11 will be shown in Item-4 for that player only. 
- When a user join the room, Item-12 will be shown in Item-5. 
- When a user leave the room, Item-13 will be shown in Item-5. 
- When a logged player make a message, that message is shown as Item-14 in Item- 6. 
- A player can make a answer by type in Item-18 and press Enter. 
- A logged player can make a message by type in Item-19 and press Enter. 

## <a name="_page4_x69.00_y268.68"></a>**Error** 

## <a name="_page4_x69.00_y313.68"></a>Internal specification 
## <a name="_page4_x69.00_y359.68"></a>Extent of the impact 
## <a name="_page4_x69.00_y406.68"></a>Restriction 
