[Spec FE] [Answer Box][Playing Game] Using Answer Box

- [Specification](#specification)
  - [Term](#term)
  - [Sending and Reviewing answer](#sending-and-reviewing-answer)
    - [Summary](#summary)
    - [Item descriptions](#item-descriptions)
    - [Operations](#operations)
  - [Error](#error)
- [Internal specification](#internal-specification)
- [Extent of the impact](#extent-of-the-impact)
- [Restriction](#restriction)

# Specification

- Allow players to send and review their answers.

## Term

The below terms are used in this specifications:



|**Term**|**Description**|
| - | - |
|Players|Any user who has joined the current room.|

## Sending and Reviewing answer


|**Site position**|Home > Room > [Code Room]|
| - | - |



|**Screen**|![answer-box](https://github.com/cvn-intern/Highlight-team2-project/assets/92099362/f183a7a0-3fde-476b-8ece-7cc101208e3d)|
| - | - |
|**Word management**||




### Summary

Players can send their answer in this Answer Box, their answer then will be validated for correctness. The answer status then will be updated on screen and displayed to other players.

### Item descriptions

- Item-1: Answer Input field
- Item-2: List of players’ answer
- Item-3: Wrong answer
- Item-4: Answer that close to the correct answer
- Item-5: Correct answer
- Item-6: Answer status icon
- Item-7: Player’s username
- Item-8: Answer status notification

### Operations

- Players can type their answer in Item-1
- When players hit the Enter key their answer will be validated for correctness, the Enter key only take effect if their answer is not empty
- If player’s answer is wrong, their answer will be displayed as Item-3
- If player’s answer is close to the correct answer, their answer will be displayed as Item-4
- If player’s answer is correct, their answer will be displayed as Item-5
- All of players’s answers are visible on Item-2, and the content in Item-2 is the same for all players.
- Item-2 is scrollable in case the list of answer is too long to be shown fully on Item-2
- Item-6 will change respect to answer status
- Wrong answer: a cross icon
- Close answer: a bolt icon
- Correct answer: a check icon
- Item-7’s content is generated respect to the username of the player who sent that answer
- Item-8 will be the player's answer if that answer is wrong, but their answer will be hidden if that answer is correct or close to correct.
  - Wrong answer: player’s answer
  - Correct answer: the string “hit”
  - Close answer: the string “answer is close!”
- Item-3 and Item-4 are displayed with the color of black
- Item-5 is displayed with green color

## Error

# Internal specification 

# Extent of the impact 

# Restriction
