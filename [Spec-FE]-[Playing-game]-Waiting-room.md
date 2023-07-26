- [Specification](#specification)
  - [Term](#term)
  - [Waiting room](#drawing)
    - [Summary](#summary)
    - [Item descriptions](#description)
    - [Operations](#operation)
  - [Error](#error)
- [Internal specification](#internal-specification)
- [Extent of the impact](#extent-of-the-impact)
- [Restriction](#restriction)



# Specification
You will join a waiting room before joining a specific room.

## Term
The below terms are used in this specifications:
| Term     | Description    |
|-|-|
| Canvas  | This is a blank area in which players can draw pictures or letters for others to guess. This drawing board will be visible to the player and the guesser. |
| Drawing tools  | These are the tools that players use to create images on canvas (pen, brush, shape) |
| Color Palette  | This is a set of available colors that players can choose to use when drawing |


## Waiting room

| Site position     | Home > Room > [Code Room]  |
|-|-|
| Screen | <h3>Waiting room UI<h3>![asjdkhsa drawio (8)](https://github.com/cvn-intern/Highlight-team2-project/assets/82590115/aba0ed0c-b5ba-4d42-b317-0e53593bb9f2)<br><h3>Error<h3>![asjdkhsa drawio (7)](https://github.com/cvn-intern/Highlight-team2-project/assets/82590115/02e90eab-b6b9-4e06-b354-6d2cc4282572)<br><h3>**Avatar select popup**</h3><h3>![asjdkhsa drawio (1)](https://github.com/cvn-intern/Highlight-team2-project/assets/82590115/dd77e0d7-306e-42be-8d87-8cac42ee3e55)</h3>|




## Summary
You will join a waiting room before joining room. In this screen, you will see the information of this room include code room, theme, the number of current member, the number of round. Moreover, you can change nickname, avatar or login with google account before playing to join room.

### Item descriptions
* Item-1: Back to homepage button.
* Item-2: Button to choose default avatar.
* Item-3: Nickname input.
* Item-4: Button login with google.
* Item-5: Avatar select pop-up
* Item-6: Close pop-up button
* Item-7: Avatars scroll list
* Item-8: Avatar card
* Item-9: Confirm button
* Item-10: The room's player status.
* Item-11: The room's play button.
* Item-12: Notification popup.
* Item-13: Room information area.
* Item-14: Room theme name and code.
* Item-15: Theme's name and thumbnail.
* Item-16: The room's round number.
* Item-17: The room's language.


### Operations
* Item-1 is clicked, it will redirect you to the home page.
* If users click on Item-2, Item-5 will be shown. Then, the users can choose their own avatar available (Item-8) on Item-7. After finishing choosing, click Item-9 to save the avatar or Item-6 to cancel the actions.
* In item-3, users can change their nickname with max character is 10.
* If users click on Item-4, there will be a popup where users can login by their google account
* Item-14 is the complination of theme's name and the code of the room.
* If the user click on the item-11, the system will check if the input of the nick name is valid or not. It will have 2 cases as below:
  * If the nickname is not empty and less than or equal 10 character, it will direct the user to the coresponding room.
  * If the nickname is invalid, item-12 will popup.

## Error

# Internal specification

# Extent of the impact

# Restriction
