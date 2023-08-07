- [Specification](#specification)
  - [Term](#term)
  - [Create room](#create-room)
    - [Summary](#summary)
    - [Item descriptions](#description)
    - [Operations](#operation)
  - [Error](#error)
- [Internal specification](#internal-specification)
- [Extent of the impact](#extent-of-the-impact)
- [Restriction](#restriction)



# Specification
The theme edit function allows players to edit their own theme 

## Term
The below terms are used in this specifications:
| Term     | Description    |
|-|-|
| Words  | This refers to a meaningful word or phrase the player needs to guess. Players try to guess the correct word or phrase to get points. |


## Create room
| Site position     | Home > Room > [Create Room] > [Edit Theme]    |
|-|-|
| Screen |  ![adsfsadf (1)](https://github.com/cvn-intern/Highlight-team2-project/assets/93875063/31b1cc96-1c23-4da5-b3ed-c78ec1757853) <br> <hr> <h3>The screen when no words are created<h3> ![asdfasdf (3)](https://github.com/cvn-intern/Highlight-team2-project/assets/93875063/8e3135b7-0324-4210-8e2b-ecde7f6da6d7) <br> <hr> <h3>The modal confirm delete this theme<h3> ![asdfasdf (2)](https://github.com/cvn-intern/Highlight-team2-project/assets/93875063/05db9ca6-6269-49b4-901d-774e6b2b881a)




## Summary
Once you have created your own theme, you can edit or delete the words and edits or delete the theme

### Item descriptions
* Item-1: Theme select box
* Item-2: List available theme
* Item-3: Input word
* Item-4: Button insert new word, the button will disable if there isn't word in the input
* Item-5: Difficulty levels radio button (easy, medium, hard), the "easy" level is checked by default
* Item-6: Number words created by level (easy is green, medium is yellow and hard is red)
* Item-7: Total words created
* Item-8: Display screen (for words)
* Item-9: Notification of empty words
* Item-10: Word created
* Item-11: Error area. This item is hidden by default
* Item-12: Icon delete word (only created when there's Item-10)
* Item-13: Input search word
* Item-14: Button update theme
* Item-15: Button delete theme
* Item-16: Modal confirm delete theme
* Item-17: Button accept 
* Item-18: Button cancel 


### Operations
* When Item-1 is clicked, Item-2 will be displayed.
* The value of Item-1 will be changed according to the value selected in Item-2.
* When clicked anywhere and Item-2 is displayed, Item-2 will be hidden.

* When Item-3 is inputted, Item-4 will be enabled.

* You can choose the difficulty level for the word by checking the desired level in Item-5 

* When Item-4 is clicked:
  * Item-9 will be hidden
  * Item-10 will be displayed on Item-8 with the value from Item-3.
  * Item-7 will be increased by 1.
  * Item-6 will be increased by 1 (but it will only increase for the respective level of the word) (e.g., when creating 1 word with a "medium" level, the count of the "medium" level in Item-6 will be increased by 1)
  * If the input in Item-3 matches the content of any Item-10, Item-11 will be displayed and Item-4 will be disabled until the user enters a different content that doesn't match Item-10.
  * If Item-3 doesn't have any input, Item-4 cannot be clicked.

* When Item-12 is clicked:
  * This Item-10 will be deleted with this Item-12.
  * The count of each level in Item-6 will be reduced by 1 for the level of the deleted item (e.g., when deleting an Item-10 with the "hard" level, the count of the "hard" level in Item-6 will be decreased by 1).
  * If the last Item-10 is deleted, Item-9 will be displayed on Item-8.

* When Item-13 is entered:
  * Item-8 will display every Item-10 whose content partially matches the input content of Item-13.
  * If no matching content is found, Item-9 will be displayed.

* Item-9 is only shown in Item-8 in case the content of Item-8 is empty.

* When Item-14 is clicked:
  * A theme will be updated with the content of Item-1 and every Item-10.
  * If no Item-10 are in Item-8, Item-14 cannot be clicked.
  * If there are fewer than 10 Item-10, Item-14 cannot be clicked.

* When Item-15 is clicked:
  * Item-16 will display 
  * If you clicked Item-18, Item-16 will be hidden
  * If you clicked Item-17, This theme you created will be deleted and return to the create room page


Note: you must select the difficulty before clicking Item-4, otherwise the default value will be "easy".



## Error

# Internal specification

# Extent of the impact

# Restriction
