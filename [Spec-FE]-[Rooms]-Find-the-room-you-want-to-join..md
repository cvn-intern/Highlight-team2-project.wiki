# [Find room] [Rooms] Find the room you want to join.

- [Specification](#_page0_x72.00_y289.69)
  - [Term](#_page0_x72.00_y385.77)
  - [Find room](#_page0_x72.00_y537.66)
    - [Summary](#_page2_x72.00_y72.00)
    - [This is the page where users can choose the room they want to join. They can filter rooms by their word language and theme. Moreover users can also search by filling the theme or room code in the input field.](#_page2_x72.00_y135.61)
  - [Item descriptions](#_page2_x72.00_y154.15)
  - [Operations](#_page2_x72.00_y413.50)
- [Error](#_page3_x72.00_y130.19)
- [Internal specification](#_page3_x72.00_y175.34)
- [Extent of the impact](#_page3_x72.00_y236.34)
- [Restriction](#_page3_x72.00_y303.33)

# <a name="_page0_x72.00_y289.69"></a>Specification

- Players can select specific room they want to join
- Players can also search by the room’s theme and code or filter rooms by the room’s theme and word language

## <a name="_page0_x72.00_y385.77"></a>**Term**

The below terms are used in this specifications:



|**Term**|**Description**|
| - | - |
|user|It’s user using the app|

## <a name="_page0_x72.00_y537.66"></a>**Find room**



|**Site position**|Home > Rooms|
| - | - |
|**Screen**|<p>![adsfsadf](https://github.com/cvn-intern/Highlight-team2-project/assets/93875063/27dd8585-5a16-4f8b-bb31-5ccafe28809b)</p><p>Find rooms screen</p><p>![Screenshot 2023-08-07 164803](https://github.com/cvn-intern/Highlight-team2-project/assets/93875063/d570c1ea-9bc6-4e69-958e-8564f43a9980)</p><p>No rooms found screen</p>|
|**Word management**||
### <a name="_page2_x72.00_y72.00"></a>**Summary**

This is the page where users can choose the room they want to join. They can filter rooms by their word language and theme. Moreover users can also search by filling the theme or room <a name="_page2_x72.00_y135.61"></a>code in the input field.

### <a name="_page2_x72.00_y154.15"></a>**Item descriptions**

- Item-1: Back to homepage button
- Item-2: Search input field
- Item-3: Word language filter
- Item-4: Theme filter
- Item-5: Word language options drop down
- Item-6: Theme options drop down
- Item-7: Rooms list
- Item-8: Room card
- Item-9: Room theme
- Item-10: Room code
- Item-11: Number of users who joined the room over room’s max players number
- Item-12: Room’s word language
- Item-13: Highest point of a player over room’s max point at the moment
- Item-14: New room button
- Item-15: Play button

## <a name="_page2_x72.00_y413.50"></a>**Operations**

- If users click on Item-1, they will be navigated back to homepage
- Users can fill in Item-2 to search rooms based on room’s theme and room’s code
- User can filter rooms by choosing one specific word language with Item-3
- User can filter rooms by choosing one specific room’s theme with Item-4
- Item-5 will be shown when users click on Item-3
- Item-6 will be shown when users click on Item-4
- Item-7 will show all available rooms at default or rooms that matches with user filtering. If there’s no rooms found, users will see the “**No rooms found screen**”
- Item-8 shows room information
- Item-9 is the room’s theme
- Item-10 is the room’s code
- Item-11 shows number of users who joined the room over room’s max players number
- Item-12 shows room’s word language
- Item-13 shows highest point of a player over room’s max point at the moment
- If users click on Item-14, they will be navigated to “create new room “ page
- Item-15 will be disabled at default, when users click on Item-8 then it will be active

Note:

When Item-15 is active, users can click on it to join the room they selected.

## <a name="_page3_x72.00_y130.19"></a>**Error**

# <a name="_page3_x72.00_y175.34"></a>Internal specification 
# <a name="_page3_x72.00_y236.34"></a>Extent of the impact 
# <a name="_page3_x72.00_y303.33"></a>Restriction
