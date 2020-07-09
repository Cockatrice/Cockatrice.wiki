This page will list all frequently asked questions by the players of Cockatrice with appropriate answers

## General Gameplay
* [Are there shortcuts for Cockatrice?](#are-there-shortcuts-for-cockatrice)
* [Where are replay files saved?](#where-are-replay-files-saved)

## Playing on Public Servers
* [How to register an account?](#how-to-register-an-account)
* [Where to enter the account activation token?](#where-to-enter-my-account-activation-token)
* [I forgot my account password. How to reset it?](#how-to-reset-my-account-password)

## Multiplayer
* [How do I draft on Cockatrice?](#how-do-i-draft-on-cockatrice)
* [What do all the different pawn colors and combinations mean?](#what-do-the-different-pawn-combinations-mean)
* [I can't see a game another player made](#i-cant-see-a-game-another-player-made)
* [I'm not sure what just happened and need a judge](#im-not-sure-what-just-happened-and-need-a-judge)

## Updates and Release Channels
* [What are release channels?](#what-are-release-channels)
* [How do I update Cockatrice application?](#how-do-i-update-cockatrice-application)
* [How do I update my database to have the latest cards?](#how-do-i-update-my-card-database-to-have-the-latest-cards)
* [How do I update my tokens to have the latest ones?](#how-do-i-update-my-tokens-to-have-the-latest-ones)

## Custom Art
* [How do I add custom art for a single card?](#how-do-i-add-custom-art-for-a-single-card)

## Game Variants
* [I want to play other game variants - am I covered?](#i-want-to-play-other-game-variants---am-i-covered)

## Technical
* [How does Cockatrice perform a shuffle? Is shuffling broken?](#how-does-cockatrice-perform-a-shuffle-is-shuffling-broken)
* [How can I organize a tournament with Cockatrice?](#how-can-i-organize-a-tournament-with-cockatrice)

## Operating System Specific
* [Developer cannot be verified pop up message](#developer-cannot-be-verified-pop-up-message-macos) <kbd>macOS</kbd>

<br>

---

<br>

## General Gameplay

### Are there shortcuts for Cockatrice?
Yes! Check out [the shortcuts wiki page](https://github.com/Cockatrice/Cockatrice/wiki/Custom-Keyboard-Shortcuts) to learn how to customize them.
<br><br>


### Where are replay files saved?
*(This just applies to downloaded replays from the server, of course!)*
 * **Windows**: `Users/appdata/local/Cocaktrice/Cockatrice/replays`
 * **Mac**: `~/Library/Application Support/Cockatrice/Cockatrice/replays`
<br>


## Playing on Public Servers

### How to register an account?
First, make sure you're using a recently downloaded version of the client.<br>
If you're on **Windows**, click on the <kbd>Cockatrice</kbd> menu and then <kbd>Register to server...</kbd><br>
If you're on **Mac OS X**, click on <kbd>Actions</kbd> and then on <kbd>Register to server...</kbd>

When the dialogue appears, fill out the desired server information.<br>
*You'll most likely find them on the server's website or in our [list of public servers](https://github.com/Cockatrice/Cockatrice/wiki/Public-Servers)!*

Some servers require the activation/authentication of accounts. They'll send you an email with an activation token that you have to enter during registration.<br>
**Make sure to also check your spam folder for that mail!**<br>
<br>
Problems with entering your activation token? [Click here!](#where-to-enter-my-account-activation-token)
<br><br>


### Where to enter my account activation token?

Sometimes users have an issue with activating their accounts because the window to input the activation token is already closed.

Connect to the server using the `username` and `password` you used when registering.
Upon connection, you will be asked to enter your activation token.
 - If it tells you that's something wrong about your credentials, than you are using the wrong password.
 - If it tells you that's something wrong about your registration, than you are using the wrong username. The correct username is usually cited in the email.
<br>


### How to reset my account password?
First, make sure you're using the most recent version of the client.<br>
If you're on **Windows**, click on the <kbd>Cockatrice</kbd> menu and then <kbd>Connect...</kbd><br>
If you're on **Mac OS X**, click on <kbd>Actions</kbd> and then on <kbd>Connect...</kbd>

When the dialogue appears, click the padlock next to the password field.<br>
![image](https://user-images.githubusercontent.com/36401181/78371162-de7e9200-75c7-11ea-8690-261f679ffccb.png)<br>
Double check that your information matches your account at that particular server.<br>
You have to enter the email address associated with your account to verify yourself, you'll then receive a fresh activation token to your account's email address.<br>
**Make sure to also check your spam folder for that mail!**
<br><br>


## Multiplayer

### How do I draft on Cockatrice?
**Same applies to other limited formats like `Sealed`, `Chaos Draft` or `Cubes`!**

Currently, drafting is not supported in client, but there is [dr4ft.info](http://dr4ft.info/) as a web-based application.

*The huge advantage with dr4ft over other sites (like mtgen.net or magicdrafting.com for example) is that you can see your opponents `deck hash` and double check it in Cockatrice as well to make sure he's using the same deck that he actually drafted/build and isn't cheating!*

Here's a guide for dr4ft.info:

1. Go to dr4ft.info<br>
(This draft site is most commonly used - there might be others with different UI controls!)

2. Once in a draft, double click on a card to add it to your main board<br>
(single clicking it will mark it for `autopick` when the timer ends)

3. You can move cards around to the sideboard from the main board by clicking on them and vice-versa.<br>
   Moving cards to "junk" is done by shift-clicking cards .

4. Once your draft is complete, type a deck name in the `deckname` field
   * [Here's where to type the deckname you'd like](http://grab.by/CLl4)

5. a) Press "Make copyable text"<br>
   b) Copy the text (Ctrl+C)<br>
   c) In Cockatrice's Deck tab, Load deck from clipboard under Deck Editor (Ctrl+V)

   Alternatively:<br>
   a) Choose `cod` from the `file type` drop down menu<br>
   b) Click **download** and save the file

6. Go into Cockatrice, and when you're prompted to select your deck, select this file
<br>


### What do the different pawn combinations mean?
For the _default_ options based on the main repository, [check this page](https://github.com/Cockatrice/Cockatrice/wiki/Pawn-Identification-Chart) for more information.
<br><br>


### I can't see a game another player made
1. In the main chat room, click on "Filter games"

2. In the popup menu, click "Show unavailable games" and "Show password protected games"

3. Click OK

4. If you still can't see your friend's game, please contact an in-client moderator (they have a black & white user icon, and are at the top of the user list).
<br>


### I'm not sure what just happened and need a judge
The ***recommended*** way to ask for a judge ruling is through the Judge channel

1. Go to [http://chat.magicjudges.org/mtgrules/](http://chat.magicjudges.org/mtgrules/)

2. Pick a username (You may use the default assigned randomly to you)

3. Ask your question in the chat and wait for a response from a RA or Judge

*In addition, you may also ask in the Cockatrice main chat as we have a number of players who are certified Rules Advisors or Judges.*
<br><br>


## Updates and Release Channels

### What are release channels?
<!-- release-channels -->
As of `Cockatrice: Thopter Pie Network`, release channels have been implemented into the program. These channels will allow you to choose what kinds of updates you would like to receive.

<!-- how to swap channels -->
You can change which channel you are on by going to <kbd>Cockatrice → Settings → General → Update Channel</kbd> and selecting the desired channel from the dropdown:
<br>

#### `Stable Releases` Channel
<!-- brief description of channel -->
The **`Stable Releases`** channel is for major releases of Cockatrice.<br>
Stable releases are also known as named releases, which have a unique code name denoting the version (e.g. `Gatewatchers` and `Unwrapped`).
You can see the full list of past stable releases [here](https://github.com/Cockatrice/Cockatrice/releases).

<!-- pros/cons -->
- **Pros:**
    - More stable then development builds

- **Cons:**
    - Lag behind in features
    - Released infrequently

<!-- how often does this channel update? -->


#### `Beta Releases` Channel
<!-- brief description of channel -->
The **`Beta Releases`** channel is for pre-released Cockatrice versions in development.<br>
These pre-releases are unnamed and have a <kbd>beta</kbd> tag in their file name (e.g. `Cockatrice-2.5.1-beta.3-win64.exe`)

<!-- pros/cons -->
- **Pros:**
    - Up to date on the latest features of the program
    - Released every time a important fix or several other changes piled up (every now and then)

- **Cons:**
    - Might have bugs & unfinished features
<br>

If you want to help Cockatrice, you can become a beta tester by running on the `Beta Releases` channel. Every time you update, feel free to take a look at what changes have been made and test them out. If you find anything that seems incorrect, please [open a ticket](https://github.com/Cockatrice/Cockatrice/issues/new) so we can improve Cockatrice. You will play a key role in the Cockatrice development cycle if you are on this channel.

<!-- how often does this channel update? -->
<br><br>


### How do I update Cockatrice application?
There is an build-in client updater which checks for software updates.<br>
Just click on <kbd>Help &rarr; Check for Client Updates</kbd> to run it.

Check [this wiki page](https://github.com/Cockatrice/Cockatrice/wiki/Updating-Cockatrice) for details and help on the process.

>Keep in mind, that **this doesn't update your card database**, you need to [run Oracle](#how-do-i-update-my-card-database-to-have-the-latest-cards) additionally for that!
>
>We recommend doing so after each update of Cockatrice in case the database structure changed for example. This could cause several problems, like certain features couldn't be available or Cockatrice couldn't read all card information correctly.

<br><br>


### How do I update my card database to have the latest cards?
You update your card database by running the `Oracle` application:
* **Windows & Linux**:<br>
Inside Cockatrice, click on <kbd>Cockatrice &rarr; Check for Card Updates...</kbd> and "Oracle" will open.<br><br>
**Starting with v2.7.5, the "Check for Card Updates..." menu entry will move to the <kbd>Help</kbd> menu as well, right next to the client update option!**<br>

* **macOS**:<br>
Inside Cockatrice, click on <kbd>Actions &rarr; Check for Card Updates...</kbd> and "Oracle" will open.<br><br>
**Starting with v2.7.5, the "Check for Card Updates..." menu entry will move to the <kbd>Help</kbd> menu as well, right next to the client update option!**<br>

During spoilers season, you may want to use another tool to generate an additional card database with unreleased cards. Check out the [custom cards wiki page](https://github.com/Cockatrice/Cockatrice/wiki/Custom-Cards-%26-Sets#to-add-custom-sets-follow-these-steps) for more information.
<br><br>


### How do I update my tokens to have the latest ones?

- **update automatically**<br>
  - Newer versions of Cockatrice support token data fetching within Oracle.<br>
Just start Oracle manually or run it out of Cockatrice ([Check here how to do so](https://github.com/Cockatrice/Cockatrice/wiki/Frequently-Asked-Questions-%28FAQs%29#how-do-i-update-my-card-database-to-have-the-latest-cards))<br>
Oracle will fetch new or changed card & token data and automatically includes them into your cards.xml and tokens.xml databases.

- **update manually**
  - Download the token XML file (`tokens.xml`) manually from [this GitHub page](https://github.com/Cockatrice/Magic-Token). ([direct link to the file](https://raw.githubusercontent.com/Cockatrice/Magic-Token/master/tokens.xml))<br>
This file will be updated whenever new sets or products are released.
  - Move the `tokens.xml` file to the location specified in **Settings &rarr; Paths / Token Database**, or change the path in the `Token Database` field to where you store the file.
<br>


## Custom Art

### How do I add custom art for a single card?
Check out [this page](https://github.com/Cockatrice/Cockatrice/wiki/Custom-Cards-&-Sets) for more assistance!
<br><br>


## Game Variants

### I want to play other game variants - am I covered?
We can't tell for sure, but the app itself is designed to support many different games and game variants!<br>
Check [this list](https://github.com/Cockatrice/Cockatrice/wiki/Custom-Cards-&-Sets#custom-card-databases-by-the-community) to find a (incomplete) list of games and card databases created by the community.

For MtG we know about these:
- [Momir Generator](http://magic-league.com/zach/momir/), created by a team member
- [MoJhoSto Generator](https://tmiguelt.github.io/MormirGenerator/), created by a user ([release announcement](https://www.reddit.com/r/Cockatrice/comments/4c9nq9/i_made_a_card_generator_for_playing_mormir/))
<br>


## Technical

### How does Cockatrice perform a shuffle? Is shuffling broken?
See a [simple and quick answer](https://github.com/Cockatrice/Cockatrice/issues/2945#issuecomment-350475733) or a [more technical one](https://github.com/Cockatrice/Cockatrice/issues/475#issuecomment-65662556).
<br><br>


### How can I organize a tournament with Cockatrice? ##
Check out the free online service [Challonge](http://challonge.com/) to have a transparent and easy to use way for planning and organizing your tournament.<br>
Users can signup in advance and you can choose from different tournament types and many other settings to help you with presenting rules or communicating with the participants.<br>
<br>
Make sure to announce your tournament in our [reddit](https://www.reddit.com/r/Cockatrice/) or in the server chat to let all community know!
<br><br>


## Operating System specific

### "Developer cannot be verified" pop up message <kbd>macOS</kbd>
>Read the [official support information from Apple](https://support.apple.com/guide/mac-help/mh40616/mac)!

Starting with macOS 10.15.x Apple introduced their "Gatekeeper" tool, and this warning is the default behavior once an app is not signed.<br>
Unfortunately, we do not have such keys from Apple and are unlikely to get them at all as that would require us to buy a code-signing certificate with a yearly fee.<br>

As long as `cockatrice.github.io` is shown as file source and you downloaded it from there (which is our official site) or directly from the [Cockatrice GitHub repo](https://github.com/cockatrice/cockatrice/releases), you are good and can safely run the application via right click on the file and selecting "Open".<br>
