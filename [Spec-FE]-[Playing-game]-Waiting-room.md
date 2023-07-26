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
- Item-5: Avatar select pop-up
- Item-6: Close pop-up button
- Item-7: Avatars scroll list
- Item-8: Avatar card
- Item-9: Confirm button
* Item-10: The room's player status.
* Item-11: The room's play button.
* Item-12: Notification popup.
* Item-13: Room information area.
* Item-14: Room theme name and code.
* Item-15: Theme's name and thumbnail.
* Item-16: The room's round number.
* Item-17: The room's language.


### Operations
* Item-0: Drawing screen is a component where you can interact by holding down left mouse and moving your mouse on it. 
* Item-1 is clicked, pen style is change to "brush", now when you interact (hold down left mouse and move your mouse) on Item-0 a free style line will be created.
* Item-2 is clicked, pen style is chaneg to "eraser", it the same as "brush" except color which is the background color (white)
* Item-3 is clicked, pen style is change to "rectangle", from then when you interact on Item-0, a rectangle will be created base on start point and current point.
* Item-4 is clicked, pen style is change to "circle", from then when you interact on Item-0, a circle will be created, the circle center is the start point and its radius is caculated from start point to current point.
* Item-5 is clicked, pen style is changed to "triangle", this triangle is based on start point and current point.
* Item-6 is clicked, fill mode is turned on, from then whenever you draw a rectangle, circle or a triangle, it will be filled with color.
* Item-7 is clicked, pen style is changed to "line", from then whenever you interact on Item-0, a line will be created.
* Item-8 is clicked, pen style is changed to "bucket", from then whenever you click on Item-0, surround pixels being same color with the pixel at current point will be change into current color.
* Item-9 is clicked, pen style is changed to "picker", from then whenever you click on Item-0, current color will be set into the color at that pixel.
* Item-10 is clicked, a pop up will be show to confirm if you want to clear all of Item-0, if you click "Yes", Item-0 will be reset and turn into white.
* Item-11 is a color which allows you chose current color and opacity.
* Item-12 is a basic palette with common colors that you can set to current color.
* Item-13 is just a square displaying the current color, whenever the current color change, its background change.
* Item-14 is a button used to toggle Item-11.
* Item-15 allow you to adjust the width of your brush.
* Item-16 is clicked, an image of Item-0 will be exported.
* When pen style is brush, default cursor will be changed into Item-17
* When pen style is eraser, default cursor will be changed into Item-18
* When pen style is rectangle. triangle or circle, default cursor will be changed into Item-19
* When pen style is picker, default cursor will be changed into Item-20
* When pen style is bucket, default cursor will be changed into Item-21

## Error

# Internal specification

# Extent of the impact

# Restriction
