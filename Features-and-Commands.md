# Features
Here you will find the Bot's Commands and Features in a List with an Explanation.

## Table of Content
* [/timestamp](https://github.com/Tino-Botted/Bot/wiki/Features-and-Commands#timestamp)
* [/datestamp](https://github.com/Tino-Botted/Bot/wiki/Features-and-Commands#datestamp)
* [/achivement](https://github.com/Tino-Botted/Bot/wiki/Features-and-Commands#achivement)
* [/boop](https://github.com/Tino-Botted/Bot/wiki/Features-and-Commands#boop)
* [/calculate](https://github.com/Tino-Botted/Bot/wiki/Features-and-Commands#calculate)
* [/mcskin](https://github.com/Tino-Botted/Bot/wiki/Features-and-Commands#mcskin)
* [/random color](https://github.com/Tino-Botted/Bot/wiki/Features-and-Commands#random-color)
* [/random number](https://github.com/Tino-Botted/Bot/wiki/Features-and-Commands#random-number)

### /timestamp
With this Command, you can create a Discord Timestamp using the Bot, so there's no need to visit external websites. A Discord Timestamp can show how long is left until that event and updates the time remaining of how much time is actually remaining. It automatically adjusts to the Time Zone you have while for someone in a different Time Zone it also is changed for them.
Here's an example of a Timestamp in Discord 

![image](https://github.com/user-attachments/assets/5b1f2369-4bc0-48ea-825c-d57883ed4f96)

You will have multiple command options. 
**mode:** will choose the mode. There are many different Options, for example R (Relative Time) shows how much time is left until that event. F (Long Date) will show the date and hours/minutes when that even is happening. 
Here are all the avaible modes:

![image](https://github.com/user-attachments/assets/06f595cc-c9cb-497a-ad38-9a4e171ecf09)
source: https://discord.com/developers/docs/reference#message-formatting-timestamp-styles

**days, hours, minutes, seconds** They are all basically the same, enter the number of days, hours, minutes or seconds until the event and hit enter! If you leave any of those options empty, they will automatically be zero, meaning that they won't be calculated, so you don't have to worry about that


### /datestamp
This Command is just like the timestamp command. The only difference is that it creates a timestamp at a specific date and not in ... amount of time. You can also use the R (Relative Time) mode to see how long it is until that day.

**mode** just like on the timestamp command, it uses that timestamp mode. Check the timestamp command above to see the avaible styles or choose one form the menu inside of discord.

**day, month, year** These are Optional and set the date you want it to be. If you don't enter anything it will automatically choose the current day, month or year.

**hour, minute** These are Optional and the timestamp will be at 12am or 00:00 if you leave it empty. This Controls on which hour or minute it is.


### /achievement
Generate a minecraft achievement/advancement using this Command. It will give an image of an achievement as an embed over an API.
> **block** decide the Block you want to have shown in the achievement. It will appear on the top left corner of the Image.
> **title** choose what Title the Achievement should have. It will appear in yellow text on the top of the Image.
> **text1** decide the Text you want to have shown on the achivement. In normal minecraft It's the Name of the Achievement.
> **text2** If you need more space for the text, enter something here.

### /boop
Boop someone like in hypixel. It sends a message in the channel you're in saying "To <member>: Boop!". It uses emojis for the Boop! part and @ mentions the User you decided.
> **member** The member you want to boop.  Choose someone and they will be pinged with thw other part of the message.

### /calculate
Calculate an equation. You can use + for addition, - for subtraction, * for multiplication and / for division and maybe some more I don't know about.
> **equation** What to calculate. Enter the math problem here to get an answer with the result.

### /mcskin
Get the Minecraft Skin over a Username. The Command will send an Embedded link in the channel you executed the Command from. This is using an API
> **username** Choose the Minecraft Player's Username.
> **mode** Choose one of the available modes for the API to use. Modes are how the player is positioned and what part of the Skin should be shown.
> **scale** The Scale of the Image of the Skin. It's defaulted to what the API has defaulted but I would recommend you using the scale 20 for an Image with a good resolution.

### /random color 
Chooses a random Random Color using hex and then displaying that Color as the Embed Color (the colored line on the left side).

### /random number
Choose a random number between 2 numbers.
> **starting_number** The Number that decides the start of the range that decides the number.
> **ending_number** The Number that decides the end of the range that chooses the Number.