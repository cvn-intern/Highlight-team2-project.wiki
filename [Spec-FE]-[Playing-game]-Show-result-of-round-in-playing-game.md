# [Show result of round] [Playing game] Show result of round in playing game

- [Specification](#_page0_x72.00_y404.35)
  - [Term](#_page0_x72.00_y514.98)
  - [Show the result of round in playing game](#_page0_x72.00_y652.33)
    - [Summary](#_page1_x72.00_y464.96)
    - [Item descriptions](#_page1_x72.00_y576.20)
    - [Operations](#_page1_x72.00_y687.45)
  - [Error](#_page2_x72.00_y159.28)
- [Internal specification](#_page2_x72.00_y204.44)
- [Extent of the impact](#_page2_x72.00_y265.43)
- [Restriction](#_page2_x72.00_y332.42)

# <a name="_page0_x72.00_y404.35"></a>Specification

- Show screen result when one round finishes.
- Informing the players that nobody hit the answer.
- Screen result includes the answer key and the number of players who answers correctly.

## <a name="_page0_x72.00_y514.98"></a>**Term**

The below terms are used in this specifications:



|**Term**|**Description**|
| - | - |
|Player|It’s user who joined room to play|

## <a name="_page0_x72.00_y652.33"></a>**Show the result of round in playing game**





|**Site position**|Home > Room > [Code room]|
| - | - |
|**Screen**|<p>**The screen result when minimum one user hit answer**</p><p>![image1](https://github.com/cvn-intern/Highlight-team-2-research/assets/82590115/fd883a0d-8de0-47a1-a6ea-2981f13a9270)</p><p>**The screen result when nobody hit answer**</p><p>![image2](https://github.com/cvn-intern/Highlight-team-2-research/assets/82590115/8f91a9a1-1f1f-455d-91e4-62d1584a24dd)</p>|
|**Word management**||
### <a name="_page1_x72.00_y464.96"></a>**Summary**

When one round of the game finishes

- If anyone hits the answer, the result screen will show the answer and the number of players who answer correctly.
- If nobody hits the answer, the result screen will show a label to inform that “Nobody hit the answer :)”.

### <a name="_page1_x72.00_y576.20"></a>**Item descriptions**

- Item-1: Title screen
- Item-2: Answer of the current round
- Item-3: The number of players who answer correctly
- Item-4: Progress bar to run time
- Item-5: Text informs “Nobody hit the answer”

### <a name="_page1_x72.00_y687.45"></a>**Operations**

- Item-1 default is “INTERVAL” and unchanged.
- Item-2 shows the answer of the current round.
- Item-3 shows the number of players who hit the answer correctly on total players in the room.
- Item-4 will run when the screen is changed. When item-4 runs out, it will go to the next round.
- Item-5 default don't show. When round finished, if nobody hits the answer, it will be showed the content "Nobody hit the answer :(".

## <a name="_page2_x72.00_y159.28"></a>**Error**

# <a name="_page2_x72.00_y204.44"></a>Internal specification 
# <a name="_page2_x72.00_y265.43"></a>Extent of the impact 
Screen playing game
# <a name="_page2_x72.00_y332.42"></a>Restriction
