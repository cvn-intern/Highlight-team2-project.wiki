# [Painter chooses word] [Playing game] Show word for painter chosen in playing game
- [Specification](#_page0_x72.00_y418.89)
  - [Term](#_page0_x72.00_y544.07)
  - [Show words for painter chosen](#_page0_x72.00_y706.72)
    - [Summary](#_page1_x72.00_y685.24)
    - [Item descriptions](#_page2_x72.00_y101.09)
    - [Operations](#_page2_x72.00_y255.98)
  - [Error](#_page2_x72.00_y599.96)
- [Internal specification](#_page2_x72.00_y645.12)
- [Extent of the impact](#_page3_x72.00_y72.00)
- [Restriction](#_page3_x72.00_y118.99)

# <a name="_page0_x72.00_y418.89"></a>Specification

- Informing the players in the room that this is their turn to become a painter.
- Painter can choose any word from two displayed words before drawing.
- When the painter doesn't choose a word, Informing for their that they have lost their turn.
- Informing the players in the room that a new user is chosen to become a painter.

## <a name="_page0_x72.00_y544.07"></a>**Term**

The below terms are used in this specifications:



|**Term**|**Description**|
| - | - |
|Painter|It's the user who is chosen to draw to illustrate their chosen word for the players in the room to guess.|

## <a name="_page0_x72.00_y706.72"></a>**Show words for painter chosen**


|**Site position**|Home > Room > [Code room]|
| - | - |


|**Screen**|<p>**Screen choose word**</p><p>![image1](https://github.com/cvn-intern/Highlight-team-2-research/assets/82590115/d83b13a3-8d8c-4baa-aaec-b176da232a7c)</p><p>**Screen out of time**</p><p>![inactive](https://github.com/cvn-intern/Highlight-team2-project/assets/92099362/d00e4387-e768-4c68-9d6f-631979cbe613)</p><p>**Screen inform switch turn**</p><p>![new-turn](https://github.com/cvn-intern/Highlight-team2-project/assets/92099362/eafdb52e-94b6-4947-a44a-1c04075cde2c)</p>|
|**Word management**||
### <a name="_page1_x72.00_y685.24"></a>**Summary**

When a user is chosen to become a painter, they can choose 1 in 2 words displaying on screen.

If the time for your turn has expired, System will inform and assign for another person in the current room.

### <a name="_page2_x72.00_y101.09"></a>**Item descriptions**

- Item-1: Title screen
- Item-2: The first word to choose
- Item-3: Button choose word for the first word
- Item-4: Progress bar to run time
- Item-5: Label informs who painter is
- Item-6: Avatar of painter
- Item-7: The second word to choose for the second word
- Item-8: Button choose word for the second word

### <a name="_page2_x72.00_y255.98"></a>**Operations**

- Item-1 default is “IT’S YOUR TURN”
- Item-1 will change when
  - out of time for choosing words. It will be changed to “INACTIVE”
  - informing a new turn. It will be changed to “NEW TURN”
- When item-3 is clicked, item-2 will be chosen to illustrate in the round and the screen will show a paint tool for the painter.
- When item-8 is clicked, item-7 will be chosen to illustrate in the round and the screen will show a paint tool for the painter.
- Item-4 will run when the new screen shows.
  - screen “NEW TURN”. If the item-4 in this screen runs out, It will show the drawing board.
  - screen “INACTIVE”. If the item-4 in this screen runs out, It will show the screen “NEW TURN” for normal players and "IT'S YOUR TURN" for painter.
  - screen “IT’S YOUR TURN” (only show with painter). If the item-4 in this screen runs out, It will show the screen “INACTIVE”.
- Item-5 show nickname of user who chooses to become a painter
- Item-6 shows the avatar of the painter.

Note:

- Screen “IT’S YOUR TURN” only shows for painter of current round
- Screen “INACTIVE” and “NEW TURN” show for all players

## <a name="_page2_x72.00_y599.96"></a>**Error**

# <a name="_page2_x72.00_y645.12"></a>Internal specification

# <a name="_page3_x72.00_y72.00"></a>Extent of the impact 
Screen playing game
# <a name="_page3_x72.00_y118.99"></a>Restriction
