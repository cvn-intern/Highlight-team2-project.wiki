- [Specification](#specification)
  - [Term](#term)
  - [Drawing](#drawing)
    - [Summary](#summary)
    - [Item descriptions](#description)
    - [Operations](#operation)
  - [Error](#error)
- [Internal specification](#internal-specification)
- [Extent of the impact](#extent-of-the-impact)
- [Restriction](#restriction)



# Specification
You can draw and using drawing tools so other players can guess your drawing

## Term
The below terms are used in this specifications:
| Term     | Description    |
|-|-|
| Canvas  | This is a blank area in which players can draw pictures or letters for others to guess. This drawing board will be visible to the player and the guesser. |
| Drawing tools  | These are the tools that players use to create images on canvas (pen, brush, shape) |
| Color Palette  | This is a set of available colors that players can choose to use when drawing |


## Drawing
| Site position     | Home > Room > [Code Room]  |
|-|-|
| Screen | <h3>Canvas<h3>![canvas2](https://github.com/cvn-intern/Highlight-team2-project/assets/58035150/dea230c6-5020-4ff2-8ce0-362edee415e9)<br><h3>Tools for drawing and editing<h3>![super_paint_tools](https://github.com/cvn-intern/Highlight-team2-project/assets/58035150/c97d60de-1089-4a3d-b566-00969bd95acd)<h3>Cursor for each pen style<h3>![Untitled Diagram drawio (2)](https://github.com/cvn-intern/Highlight-team2-project/assets/58035150/2b7091dd-4ce1-4995-aad3-9949457951bb)



## Summary
You can draw and create images on the artboard using tools like pen, brush and shape. The player can adjust the size and color of the drawing tools and can erase or undo lines drawn on the canvas.

### Item descriptions
* Item-1: Drawing screen
* Item-1: Brush button
* Item-2: Eraser button
* Item-3: Rectangle button
* Item-4: Circle button
* Item-5: Triangle button
* Item-6: Fill button
* Item-7: Line button
* Item-8: Bucket button
* Item-9: Color picker button
* Item-10: Clear canvas button
* Item-11: Color picker
* Item-12: Palette containing most used colors
* Item-13: A square show which color is being used
* Item-14: A button allow to toogle Item-11
* Item-15: A type range input 
* Item-16: Export image button
* Item-17: Cursor: pen tool
* Item-18: Cursor: eraser
* Item-19: Cursor: plus
* Item-20: Cursor: color picker
* Item-21: Cursor: bucket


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
