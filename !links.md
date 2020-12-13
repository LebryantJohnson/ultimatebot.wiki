**NOTE THIS GUIDE IS MORE ADVANCED**

This section will cover configuring the links command if you don't like the 3 different links provided (twitter, store, website). 

Firstly you will need an editor such as [Visual Studio Code](https://code.visualstudio.com/).

Next, Navigate to the commands folder and open up [links.js](https://github.com/LebryantJohnson/ultimatebot/blob/master/commands/links.js).

From here we are going to change a few things. On line 15 change website_link to (blank)_link or you can leave it as a website. Replace blank with the desired name.

Next on line 16 instead of `${config.Website_Link}`); make it `${config.blank_Link}`); replacing blank with what you just put in line 15. Repeat these steps on each of the if statements.

For the statements on line 27 replace if(config.Website_Link === '-NONE' && config.Store_Link === '-NONE' && config.Twitter_Link === '-NONE') with

if(config.blank_Link === '-NONE' && config.blank1_Link === '-NONE' && config.blank2_Link === '-NONE'). Rememer case counts.


Now navigate to your [config.yml](https://github.com/LebryantJohnson/ultimatebot/blob/master/config.yml).

On line 56 change Youtube_Link: "https://www.youtube.com/channel/UCJmbe08ZnysYHj8Zjt92HgQ"

to blank_Link"yourlink". Repeat this step for all three links!

Save both files and now restart your bot!





