# Frequently Asked Questions (F.A.Q.)
This page will list all frequently asked questions by the players of Cockatrice with appropriate answers

* [Some of my cards don't have art](https://github.com/Cockatrice/Cockatrice/wiki/Frequently-Asked-Questions#some-of-my-cards-dont-have-art)
* [How do I draft on Cockatrice?](https://github.com/Cockatrice/Cockatrice/wiki/Frequently-Asked-Questions#how-do-i-draft-on-cockatrice)
* [How do I update my database to have the latest cards?](https://github.com/Cockatrice/Cockatrice/wiki/Frequently-Asked-Questions#how-do-i-update-my-database-to-have-the-latest-cards)
  * [To Automatically Update](https://github.com/Cockatrice/Cockatrice/wiki/Frequently-Asked-Questions#to-automatically-update)
  * [To Manually Update](https://github.com/Cockatrice/Cockatrice/wiki/Frequently-Asked-Questions#to-manually-update)
  * [To Revert from Manual to Automatic](https://github.com/Cockatrice/Cockatrice/wiki/Frequently-Asked-Questions#to-revert-from-manual-to-automatic)
* [How do I update my tokens to have the latest ones?](https://github.com/Cockatrice/Cockatrice/wiki/Frequently-Asked-Questions#how-do-i-update-my-tokens-to-have-the-latest-ones)
* [I can't see a game another player made](https://github.com/Cockatrice/Cockatrice/wiki/Frequently-Asked-Questions#i-cant-see-a-game-another-player-made)
* [I'm not sure what just happened and need a judge](https://github.com/Cockatrice/Cockatrice/wiki/Frequently-Asked-Questions#im-not-sure-what-just-happened-and-need-a-judge)
* [Are there shortcuts for Cockatrice?](https://github.com/Cockatrice/Cockatrice/wiki/Frequently-Asked-Questions#are-there-shortcuts-for-cockatrice)
* [How do I add custom art for a single card?](https://github.com/Cockatrice/Cockatrice/wiki/Frequently-Asked-Questions#how-do-i-add-custom-art-for-a-single-card)
* [Where are replay files saved?](https://github.com/Cockatrice/Cockatrice/wiki/Frequently-Asked-Questions#where-are-replay-files-saved)

##Some of my cards don't have art

*Follow this step by step and make sure to double check for images after each change.
It is very important to wait some time after each step and to select several different cards to make Cockatice fetch new art from the online image source!*


1. Make sure you're on the [latest build of Cockatrice](http://www.woogerworks.com/files/cockatrice_weeklybuilds/), if you are already, go to step 2

2. Go to `Deck Editor -> Edit Sets` and drag the following sets to the bottom: **`ATH, DKM, DPA, HHO, ITP, and RQS`**

3. Restart Cockatrice. If the issue still occurs, go to step 4

4. Go to `Cockatrice -> Settings` and press  **"Reset/Clear Downloaded Pictures"**

5. Restart Cockatrice. If the issue still occurs, go to step 6

8. [Open a ticket](https://github.com/Cockatrice/Cockatrice/issues/new)

>*As of now: high quality images do NOT work any longer!*<br>
>
>Go to `Cockatrice -> Settings` and see if **"Download high-quality card pictures"** is checked. If not, check it and press **"Reset/Clear Downloaded Pictures"** again
>
>7. Restart Cockatrice. If the issue still occurs, go to step 8



##How do I draft on Cockatrice?
Currently, drafting is not supported in client. Here's a guide for [Drafts.in](http://drafts.in)

1. Go to [Drafts.in](http://drafts.in) (The draft site most commonly used)

2. Once in a draft, single click on a card to add it to your main board

3. You can move cards around to the sideboard from the main board by clicking on them and vice-versa.<br>
   Moving cards to "junk" is done by shift-clicking cards .

4. Once your draft is complete, type a deck name in the `deckname` slot
 * [Here's where to type the deckname you'd like](http://grab.by/CLl4)

5. a) Choose `cod` from the file type drop down menu<br>
   b) Click **download** and save the file<br><br>
   OR<br>
   a) Click **copy** (deck list is created + selected), `CTRL+C`<br>
   b) Go to deck editor within Cockatrice, click inside the empty deck list on the right, `CTRL+V` and save the results

**Important:** Once you hit **download** or **copy** your deck hash is created and can't be changed by clicking again after making changes. So make sure that you're finished with everything and this is the deck you're going to present in game 1 to your opponent. (card count, sideboard cards, sideboard lands if needed, ...)

6. Go into Cockatrice, and when you're prompted to select your deck, select this file

##How do I update my database to have the latest cards?
### **To Automatically Update**
This is the ***recommended*** way to update your cards database and to avoid any potential issues

1. Once you have installed Cockatrice, open the **Oracle** program 
 * **Windows**: `Programs -> Cockatrice -> Oracle`
 * **Mac**: `Spotlight -> "Oracle"`

2. In Oracle, make sure the URL is **http://mtgjson.com/json/AllSets.json.zip**. If not, change it to this.<br>
   (or http://mtgjson.com/json/AllSets.json if you have problems with zip support or an older client version)

3. Click **continue** and Oracle will download the sets to your computer

4. In order to maximize compability, click on **Select All** and then **Continue**
 * If you don't want every set for some reason, tick the boxes next to the sets you want
 * [What the check box page looks like](http://imgur.com/PirPAMJ)

5. Make sure the **Save to the default path** mark is ticked and hit **Save**
 * If you'd like Oracle to save to a different location, when you hit Save it will ask you where it should save

###**To Manually Update**
During spoilers season, you may want to use another tool to generate the XML file

1. To avoid corrupting the main XML, download your XML document and save it to a location on your computer

2. Go into Cockatrice and go to `Settings -> Card Database` and change the path to the location from step 1

3. Restart Cockatrice and your new XML database should be in place. If not, go to step 4

4. [Open a ticket](https://github.com/Cockatrice/Cockatrice/issues/new)

###**To Revert from Manual to Automatic**
If you'd like to go from updating the XML file yourself to using the Oracle

1. Go to `Settings -> Card Database` and update it to the default Oracle path
 * **Windows**: `Users/appdata/local/Cocaktrice/Cockatrice`
 * **Mac**: `~/Library/Application Support/Cockatrice/Cockatrice`

2. Restart Cockatrice. If this doesn't reset your XML to the Oracle default path, go to step 3

3. [Open a ticket](https://github.com/Cockatrice/Cockatrice/issues/new)

##How do I update my tokens to have the latest ones?
1. Download [the master token XML file](https://github.com/Psithief/Cockatrice-tokens)
 * This file is updated whenever new sets or products are released

2. Place the `tokens.xml` file on your computer
 * Keep note of the location where you store it

3. If you didn't use the location found in **`Settings -> Token Database`**, change it to where you store the `Token Database` field.
 * Either move the `tokens.xml` file to the location specified or change the Token Database path in Settings

##I can't see a game another player made
1. In the main chat room, click on "Filter games"

2. In the popup menu, click "Show unavailable games" and "Show password protected games"

3. Click OK

4. If you still can't see your friend's game, please contact an in-client moderator (they have a black & white user icon, and are at the top of the user list).

##I'm not sure what just happened and need a judge
The ***recommended*** way to ask for a judge ruling is through the Judge channel

1. Go to [http://chat.magicjudges.org/mtgrules/](http://chat.magicjudges.org/mtgrules/)

2. Pick a username (You may use the default assigned randomly to you)

3. Ask your question in the chat and wait for a response from a RA or Judge

* In addition, you may also ask in the Cockatrice main chat as we have a number of players who are certified Rules Advisors or Judges.

##Are there shortcuts for Cockatrice?
Yes! Check out [the shortcuts wiki page](https://github.com/Cockatrice/Cockatrice/wiki/Mouse-and-Keyboard-Shortcuts) which has all of the shortcuts available

##How do I add custom art for a single card?
1. Go to your CUSTOM folder
 * **Windows**: `Users/appdata/local/Cocaktrice/Cockatrice/pics/CUSTOM`
 * **Mac**: `~/Library/Application Support/Cockatrice/Cockatrice/pics/CUSTOM`
 * If this folder doesn't exist, create it

2. Find the art for the card you'd like and save it as either a `.PNG` or `.JPG`
 * We recommend checking [magiccards.info](http://magiccards.info) for additional card art

3. Place the image into the CUSTOM folder
 * [What it should look like](http://grab.by/CQl0)

4. Restart Cockatrice

##Where are replay files saved?
 * **Windows**: `Users/appdata/local/Cocaktrice/Cockatrice/replays`
 * **Mac**: `~/Library/Application Support/Cockatrice/Cockatrice/replays`