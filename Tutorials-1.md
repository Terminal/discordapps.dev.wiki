# Introduction
You've just found out about Discord bots, and you are excited to discover what you can do with them.

A Discord bot is a user account which can be controlled by the Discord API, which you can subsequently control with your own custom application.
They can be identified with the `[bot]` tag next to their name and in their profile

This means you can create solutions which respond to your messages.

![Slough.](https://user-images.githubusercontent.com/13886925/54727576-7bfb5500-4b70-11e9-93dc-33a4b6ba27de.png)
> An example of a bot responding to a request for weather  
> I'm pretty sure everybody loves Slough. _Slough..._

Bots can do many things, such as:
- Listen in to when users join the server and greet them
- Tell you the weather
- Automate actions, such as renaming multiple users
- Play rudimentary games
- Play music **(advanced)**
- _...and more!_

Over the course of the tutorials, you will be learning JavaScript from the rudimentary basics to making basic bots.
Before you even start, you need to get some software installed.

# Getting Started
In order to create a program to control a bot, you first need to select a programming language.
We have selected JavaScript in this tutorial, because of the ease of use, and ease of entry into.

Don't worry if you don't know anything.
We're gonna start from the bottom.

## Software
### Notes
Read these first.
The download links are a bit further down.

1. Tick this box in the Node.js installer.  
![msiexec_2019-03-21_00-40-33](https://user-images.githubusercontent.com/13886925/54727835-f24c8700-4b71-11e9-8d08-a72a868722fd.png)

### Links
Name and Website to download from                    | Description
---------------------------------------------------- | ----------------------------
[Node.js](https://nodejs.org/en/)                    | A program which runs JavaScript programs
[Visual Studio Code](https://code.visualstudio.com/) | An advanced text editor by Microsoft to create programs in

## Using Visual Studio Code
![Code_2019-03-21_00-47-57](https://user-images.githubusercontent.com/13886925/54727999-f7f69c80-4b72-11e9-998e-7232a1db85e2.png)

To get started, click the big blue `Open Folder` button.
Create a new folder where you would like to save your programs, and then select it.  
Afterwards, create a `New File`, by clicking (`File` > `New File`)

![Code_2019-03-21_00-51-24](https://user-images.githubusercontent.com/13886925/54728074-76533e80-4b73-11e9-8773-b527bac5826a.png)

Type `hello.js` as the name, and then copy in the following.

```js
let variableOne = 'Wumpus';
const variableTwo = 17;

if (variableTwo > 10) {
  console.log(variableOne);
}
```

Press `F5`. You should discover in the `Debug Console` that the word "Wumpus" appears.
This confirms that Node.js is working well.
