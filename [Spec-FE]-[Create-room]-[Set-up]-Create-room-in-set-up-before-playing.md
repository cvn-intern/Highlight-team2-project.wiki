- [Specification](#specification)
  - [Term](#term)
  - [Create room](#create-room)
    - [Summary](#summary)
    - [Item descriptions](#description)
    - [Operations](#operation)
    - [Theme options (in Item-16)](#theme-options)
  - [Error](#error)
- [Internal specification](#internal-specification)
- [Extent of the impact](#extent-of-the-impact)
- [Restriction](#restriction)



# Specification
You can create rooms to play in 2 ways:
- Non-login
  - You can create rooms with basic configuration without logging in but will only be able to choose the theme with the available guess word

- Login
  - You can create a room with basic configuration by logging in will be able to choose a theme and configure guess word as you like


## Term
The below terms are used in this specifications:
| Term     | Description    |
|-|-|
| Theme | This is a topic in a playroom, guessing words will be based on that theme (example: topic is animal, the words to guess will be cat, dog, lion...) |
| Room | This is the place where the game goes on based on the theme that the host chooses or creates |


## Create room
| Site position     | Home > Room > [Create Room]    |
|-|-|
| Screen |  <img src="https://github.com/cvn-intern/Highlight-team2-project/assets/90364731/df43eba7-9a27-41f8-91da-d0c2d5bcea72" width="300" align="middle"> <br> <hr> <img src="https://github.com/cvn-intern/Highlight-team2-project/assets/90364731/536ac050-c809-4a5c-9421-906d96ef96eb" width="300" align="middle"> <br> <hr> <h3>Screen when non-logged<h3> <img src="https://github.com/cvn-intern/Highlight-team2-project/assets/90364731/82f16953-71c3-44fc-9f06-9ed1f4a4bfe6" width="900" align="middle"> <br> <hr> <h3>Screen when login<h3> <img src="https://github.com/cvn-intern/Highlight-team2-project/assets/90364731/ea31cf98-a295-4f9a-a559-4f401121d3c5" width="700" align="middle"> <br> <hr> <img src="https://github.com/cvn-intern/Highlight-team2-project/assets/90364731/4c79e6fd-930c-4b91-b374-149074fdb2ed" width="800" align="middle"> |







### Summary
When users create a room, they can create a space to play games for everyone and according to the theme, number of people, time, score, and display options (private or public) they want.

### Item descriptions
* Item-1: Adjust the number of players, defaulted to 5 users.
* Item-2: Incremental list for the number of players.
* Item-3: Adjust the points, defaulted to 120 points.
* Item-4: Incremental list for the points.
* Item-5: Visibility setting, defaulted to display as private.
* Item-6: Scroll bar.
* Item-7: Themes list
* Item-8: Theme
* Item-9: Theme avatar
* Item-10: Theme title
* Item-11: Theme category
* Item-12: Create room button, disabled by default.
* Item-13: Exit button.
* Item-14: Login link (non-logged in users).
* Item-15: Filter theme select box (logged in users).
* Item-16: List categories for filtering themes (Your themes, Official, and All), defaulted to “All” (logged in users).
* Item-17: Create theme link button (for logged in users).
* Item-18: Edit theme link



### Operations
* When Item-1 is clicked, Item-2 will be displayed.
* The value of Item-1 will be changed to the selected value in Item-2.
* When clicked anywhere and Item-2 is currently displayed, Item-2 will be hidden.

* When Item-3 is clicked, Item-4 will be displayed
* The value of Item-3 will be changed to the selected value in Item-4.
* When clicked anywhere and Item-4 is currently displayed, Item-4 will be hidden.

* When Item-5 is clicked and in private mode, Item-5 will switch to public mode and be highlighted.
* When Item-5 is clicked and in private mode and Item-5 is already highlighted, Item-5 will switch back to private mode.

* You can scroll Item-6 to display more of Item-7.

* When any Item-8  is clicked:
  * The Item-8 selected will be highlighted
  * Item-12 will be enabled (if no previous Item-8 has been selected).
  * If any previous Item-8  selected exists, it will be unhighlighted and highlighted in the currently selected theme by the user.

* When Item-15 is clicked (logged in users):
* Item-16 will be displayed, About theme category, refer [Theme options]: 
* When clicked anywhere and Item-20 is currently displayed, Item-20 will be hidden.

* When select the option in Item-16: (logged in users):
  * The value of Item-15 will be changed to the selected value in Item-16.
  * Item-7 will be displayed which Item-8 has category matches with the value of Item-15, If the value is “All”, all items will be displayed

* When Item-17 is clicked (logged in users):
  * You will be redirected to the create theme page
  * For more details, please refer to this spec.

* When Item-12 is clicked:
  * The room will be saved with the values entered by the user in Item-1, Item-3, Item-5 , and the Item-8 selected 
  * If no Item-8 has been selected, Item-12 cannot be clicked.

* When Item-13 is clicked, you will be returned to the choose room page.

* When Item-14 is clicked, you will be redirected to the login page. (non-logged in users):
  * For more details, please refer to this spec.

* When hovering any Item-8 of your theme created, Item-18 will be displayed
* When Item-18 is clicked, you will be redirected to the edit theme page
  * For more details, please refer to this spec.


### Theme options (in Item-16)

The options in the select box include:
* Official Themes: a list of trusted topics defined by the system. Topics may include:
  * General: All the things in the world
  * Movies
  * Sports
  * Animals
  * Foods
  * Music
  * Flags
  * Travel
  * Naruto
  * Games
  * Books
  * Fashion
* Your Themes: a list of topics that you have created.
* All Themes: a list of all available themes from the system and the user.


## Error

# Internal specification

# Extent of the impact

# Restriction
