# [Show word for drawer] [Playing game] Show word for drawer

- [Specification](#_page0_x72.00_y404.35)
  - [Term](#_page0_x72.00_y514.98)
  - [Show word for drawer in playing game](#_page0_x72.00_y652.33)
    - [Summary](#_page1_x72.00_y464.96)
    - [Item descriptions](#_page1_x72.00_y576.20)
    - [Operations](#_page1_x72.00_y687.45)
  - [Error](#_page2_x72.00_y159.28)
- [Internal specification](#_page2_x72.00_y204.44)
- [Extent of the impact](#_page2_x72.00_y265.43)
- [Restriction](#_page2_x72.00_y332.42)

# <a name="_page0_x72.00_y404.35"></a>Specification

- Show word for drawer when one round starts.
- Allow drawer to skip the turn.
- Allow drawer to hint the word.

## <a name="_page0_x72.00_y514.98"></a>**Term**

The below terms are used in this specifications:



|**Term**|**Description**|
| - | - |
|Player|It’s user who joined room to play|
|Drawer|It’s player who is a drawer in a game round|

## <a name="_page0_x72.00_y652.33"></a>**Show word for drawer in playing game**





|**Site position**|Home > Room > [Code room]|
| - | - |
|**Screen**|<p>**The screen show word for drawer**</p><p>
![image](https://github.com/cvn-intern/Highlight-team2-project/assets/85026053/a3ba65ad-e225-4c4a-b02d-afa04ebff0a2)
</p>|
|**Word management**||
### <a name="_page1_x72.00_y464.96"></a>**Summary**

When one round of the game start

- Drawer can see the word that he needs to draw something to describe that word for other players to guess the word
- Drawer can hint some characters of the word to other players
- Drawer can skip his turn

### <a name="_page1_x72.00_y576.20"></a>**Item descriptions**

- Item-1: Round word
- Item-2: Hint button
- Item-3: Skip button

### <a name="_page1_x72.00_y687.45"></a>**Operations**

- Item-1: show the word of the round.
- If drawer clicks on Item-2, other players will see one character of the word. There would be maximum times (about 3) that drawer can hint the word.
- If drawer clicks on Item-2, drawer will skip his turn and the round will be restart with the next drawer.

## <a name="_page2_x72.00_y159.28"></a>**Error**

# <a name="_page2_x72.00_y204.44"></a>Internal specification 
# <a name="_page2_x72.00_y265.43"></a>Extent of the impact 
# <a name="_page2_x72.00_y332.42"></a>Restriction
