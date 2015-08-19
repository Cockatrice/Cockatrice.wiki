# Frequently Asked Questions (F.A.Q.)
This page will list all frequently asked questions by the players of Cockatrice with appropriate answers

* [Some of my cards don't have art](https://github.com/Cockatrice/Cockatrice/wiki/Frequently-Asked-Questions#some-of-my-cards-dont-have-art)
* [How do I draft on Cockatrice?](https://github.com/Cockatrice/Cockatrice/wiki/Frequently-Asked-Questions#how-do-i-draft-on-cockatrice)
* [How do I update my database to have the latest cards?](https://github.com/Cockatrice/Cockatrice/wiki/Frequently-Asked-Questions#how-do-i-update-my-database-to-have-the-latest-cards)
* [How do I update my tokens to have the latest ones?](https://github.com/Cockatrice/Cockatrice/wiki/Frequently-Asked-Questions#how-do-i-update-my-tokens-to-have-the-latest-ones)
* [I can't see a game another player made](https://github.com/Cockatrice/Cockatrice/wiki/Frequently-Asked-Questions#i-cant-see-a-game-another-player-made)
* [I'm not sure what just happened and need a judge](https://github.com/Cockatrice/Cockatrice/wiki/Frequently-Asked-Questions#im-not-sure-what-just-happened-and-need-a-judge)
* [Are there shortcuts for Cockatrice?](https://github.com/Cockatrice/Cockatrice/wiki/Frequently-Asked-Questions#are-there-shortcuts-for-cockatrice)
* [How do I add custom art for a single card?](https://github.com/Cockatrice/Cockatrice/wiki/Frequently-Asked-Questions#how-do-i-add-custom-art-for-a-single-card)
* [Where are replay files saved?](https://github.com/Cockatrice/Cockatrice/wiki/Frequently-Asked-Questions#where-are-replay-files-saved)

##Some of my cards don't have art

*Follow this step by step and make sure to double check for images after each change.
It is very important to wait some time after each step and to select several different cards to make Cockatice fetch new art from the online image source!*


1. Make sure you're on the [latest build of Cockatrice](http://www.woogerworks.com/files/cockatrice_weeklybuilds/)

2. Re-run `Oracle` and make sure in **Cockatrice &rarr; Settings** that Cockatrice is loading the correct database XML file

3. Go to **Deck Editor &rarr; Edit Sets** and drag the following sets to the bottom: **`ATH, DKM, DPA, HHO, ITP, and RQS`** then hit save and restart Cockatrice

4. Go to **Cockatrice &rarr; Settings** and press  **"Reset/Clear Downloaded Pictures"**

5. Go to **Cockatrice &rarr; Settings** and change the **Picture cache size** to <u>**2047**</u> (it's maximum value). Now, restart Cockatrice. If the issue still occurs, please [open a ticket](https://github.com/Cockatrice/Cockatrice/issues/new) so we can better assist you

##How do I draft on Cockatrice?
Currently, drafting is not supported in client. Here's a guide for [Drafts.in](http://drafts.in)

1. Go to [Drafts.in](http://drafts.in) (the draft site most commonly used - there might be others with different UI controls!)

2. Once in a draft, single click on a card to add it to your main board

3. You can move cards around to the sideboard from the main board by clicking on them and vice-versa.<br>
   Moving cards to "junk" is done by shift-clicking cards .

4. Once your draft is complete, type a deck name in the `deckname` field
 * [Here's where to type the deckname you'd like](http://grab.by/CLl4)

5. a) Choose `cod` from the `file type` drop down menu<br>
   b) Click **download** and save the file<br><br>
   OR<br>
   a) Click **copy** (a deck list is created + selected), press <kbd>Ctrl+C</kbd> to copy it<br>
   b) Go to deck editor within Cockatrice, click inside the empty deck list on the right, press <kbd>Ctrl+V</kbd> to paste it into Cockatrice and save the results as a deck file

**Important:** Once you hit **download** or **copy** your deck hash is created and can't be changed by clicking again after making changes. So make sure that you're finished with everything and this is the deck you're going to present in game 1 to your opponent. (card count, sideboard cards, sideboard lands if needed, ...)

6. Go into Cockatrice, and when you're prompted to select your deck, select this file

##How do I update my database to have the latest cards?
Check out [the updating page on the wiki](https://github.com/Cockatrice/Cockatrice/wiki/Updating-Your-Card-Database/) for information on updating your database.

During spoilers season, you may want to use another tool to generate an additional card database with unreleased cards. Check out the [custom cards wiki page](https://github.com/Cockatrice/Cockatrice/wiki/Custom-Cards-&-Sets#follow-the-steps-if-youd-like-to-add-your-own-custom-cards-to-cockatrice) for more information.


##How do I update my tokens to have the latest ones?

- **update automatically**<br>
Newer versions of Cockatrice support token data fetching within Oracle.
Just start Oracle manually or run it out of Cockatrice by selecting `Cockatrice` &rarr; `Check for card updates...`.<br>
Oracle will fetch new or changed card & token data and automatically includes them into your cards.xml and tokens.xml databases.

- **update manually**

  - Download the token XML file manually from the [main](https://github.com/Cockatrice/Magic-Token) or an [alternative](https://github.com/Psithief/Cockatrice-tokens) source.<br>
These files will be updated whenever new sets or products are released. Keep in mind that there might be small differences between these two files.<br>If you update with Oracle, tokens will be fetched from the main source!
  - Move the `tokens.xml` file to the location specified in **Settings &rarr; Paths / Token Database**,<br>
or change the path in the `Token Database` field to where you store the file.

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
Yes! Check out [the shortcuts wiki page](https://github.com/Cockatrice/Cockatrice/wiki/Custom-Keyboard-Shortcuts) to learn how to customize them.

##How do I add custom art for a single card?
Check out [this page](https://github.com/Cockatrice/Cockatrice/wiki/Custom-Card-Images#follow-these-steps-to-use-the-custom-folder-to-add-custom-card-images) for more assistance!

##Where are replay files saved?
 * **Windows**: `Users/appdata/local/Cocaktrice/Cockatrice/replays`
 * **Mac**: `~/Library/Application Support/Cockatrice/Cockatrice/replays`