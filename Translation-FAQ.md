# What do you need to know about Translations?

### Want to contribute?

Would you like to see Cockatrice translated in your own language?<br>
Would you like to add that one missing word for your localization?<br>
Would you like to edit some wrong spelling in your localization?<br>
Are the `ALT` Shortcuts for menus and buttons messed up for your language?<br>

**Do it/fix it yourself!**<br>

You don't need to be a code monkey, just join our [Cockatrice community team on Transifex](https://www.transifex.com/projects/p/cockatrice/), check out the FAQ below and get started!<br>
All effort put into translating strings will be useful for everybody using the Cockatrice application.<br>

You'll be requested to login with an existing account (GitHub, GMail, LinkedIn, Facebook, Twitter) or to create a new one.<br>
Once you're logged in, join the translation team of your language and start translating or request a new language you want to work on.

Your contribution will be highly appreciated! ❤️ 

[How to get started as translator?](https://docs.transifex.com/getting-started/translators/)<br>
[Directly jump into translating...](https://www.transifex.com/projects/p/cockatrice/translate/)
<br><br>



### FAQ:

- [My language is not listed in the available ones, what can I do?](https://github.com/Cockatrice/Cockatrice/wiki/Translation-FAQ#q-my-language-is-not-listed-in-the-available-ones-what-can-i-do)
- [What are the `%1`, `%2`, `%3` etc. in translation strings about?](https://github.com/Cockatrice/Cockatrice/wiki/Translation-FAQ#q-what-are-the-1-2-3-etc-in-translation-strings-about)
- [What does the `&` characters in translations stand for?](https://github.com/Cockatrice/Cockatrice/wiki/Translation-FAQ#q-what-does-the--characters-in-translations-stand-for)
- [What are the ⏎ symbols in translations?](https://github.com/Cockatrice/Cockatrice/wiki/Translation-FAQ#q-what-are-the--symbols-in-translations)
- [Which "You" should I go for? My language differs between informal and formal "You"!<br>(or other special characteristics related to your language)](https://github.com/Cockatrice/Cockatrice/wiki/Translation-FAQ#q-which-you-should-i-go-for-my-language-differs-between-informal-and-formal-you)
- [How to deal with diverse gender identities in messages](https://github.com/Cockatrice/Cockatrice/wiki/Translation-FAQ#q-how-to-deal-with-diverse-gender-identities-in-messages)
- [I don't know how to use the interface and the Web Editor in the browser...](https://github.com/Cockatrice/Cockatrice/wiki/Translation-FAQ#q-i-dont-know-how-to-use-the-interface-and-the-web-editor-in-the-browser)
- [I want to get notified about source file updates etc. to adjust my translation strings as soon as possible.](https://github.com/Cockatrice/Cockatrice/wiki/Translation-FAQ#q-i-want-to-get-notified-about-source-file-updates-etc-to-adjust-my-translation-strings-as-soon-as-possible)
- [How can I test my translation?](https://github.com/Cockatrice/Cockatrice/wiki/Translation-FAQ#q-how-can-i-test-my-translation)
- [I'm stuck with translations and need visual support to go on!](https://github.com/Cockatrice/Cockatrice/wiki/Translation-FAQ#q-im-stuck-with-translations-and-need-visual-support-to-go-on)
- [How can I experience the most recent strings in the client? Some strings are different or promote features not available for me!](https://github.com/Cockatrice/Cockatrice/wiki/Translation-FAQ#q-how-can-i-experience-the-most-recent-strings-in-the-client?)
<br><br>
- [Contact & Help](https://github.com/Cockatrice/Cockatrice/wiki/Translation-FAQ#q-im-stuck-with-translations-and-need-visual-support-to-go-on)
<br><br>

---

<br>

#### Q: My language is not listed in the available ones, what can I do?
**A:** You can request a new language from the transifex interface, but you'll have to wait for a team member to approve that language first.
<br><br>

#### Q: What are the `%1`, `%2`, `%3` etc. in translation strings about?
**A:** Some strings contain dynamic text, for example `"You have %1 cards."`. The `%1` is a tag that will be replaced with the actual text when needed. In this case, it's the number of cards that will be inserted automatically: `"You have 6 cards."`<br>
So take care of the grammar and syntax of your language when inserting placeholders!<br><br>
More details can be found here: [Placeholder](https://doc.qt.io/qt-4.8/linguist-translators.html#handling-numbered-arguments-and-plurals)
<br><br>

#### Q: What does the `&` characters in translations stand for?
**A:** Menus and button labels can declare a hotkey that can be pressed to activate them. A classic example is the "File" menu in many programs that can be accessed by using the <kbd>Alt+F</kbd> hotkey. In this case, the translatable string is `"&File"`. The `&` needs to be placed in front of the character that should be the hotkey ("Fil&e" will activate Alt+E hotkey).<br>
It's some kind of science, though. You need to design it for each window separately and care about uniqueness, while still keeping consistency.<br>
If you are not completely sure it's ok to skip the `&` and go ahead without hotkey functionality first. If you review your work later in the client and use it a bit, you'll get a better feeling.<br><br>
More details can be found here: [Alt Key Accelerators](https://doc.qt.io/qt-4.8/linguist-translators.html#alt-key-accelerators)
<br><br>

#### Q: What are the `⏎` symbols in translations?
**A:** `⏎` indicates that there is a line break. `⏎⏎` indicates that there is a new paragraph.<br>
The Transifex Editor in the browser automatically displays them after you hit <kbd>Enter</kbd> and submit your translation. You don't need to use HTML tags like `<br>`.
<br><br>

#### Q: Which "You" should I go for? My language differs between informal and formal "You"!
*(or other special characteristics related to your language)*<br>

**A:** We can't tell you how to do it right in your language... :)<br>
Try to choose idiomatic wordings and orientate yourself towards other computer programs and keep the card games background in mind. Generally speaking, most languages might tend to use a more formal tone for user interfaces.
<br><br>

#### Q: How to deal with diverse gender identities in messages?
**A:** The better solution is to stay neutral.<br>
Since April 2016 we decided to drop the support for different messages based upon the gender of the players. The major motivations are trying to avoid harassment between players and minimize the translator's efforts.
All the messages should now use neutral pronouns when they are available ("they" for English, "hen" for Swedish etc.) but that if there's no acceptable method for it in your language, just use whatever makes sense.
<br><br>

> *under construction!*
> #### Q: multiple identical strings / pluralization
> **A:** -

<br><br>

#### Q: I don't know how to use the interface and the Web Editor in the browser...
**A:** Check out the guide about the [Transifex Web Editor](https://docs.transifex.com/translation/translating-with-the-web-editor)!
<br><br>

#### Q: I want to get notified about source file updates etc. to adjust my translation strings as soon as possible.
**A:** Go to "Account" &rarr; "Notifications" and enable `Receive notifications for updates in files of a project.`<br>
(Notifications for project announcements and messages from users might help with staying up to date, too) 
<br><br>

#### Q: How can I test my translation?
**normal A:** You'll have to wait for someone providing a cockatrice build that includes your updated translations. You can get the most recent development releases from our [official homepage](https://cockatrice.github.com), so it should just be a matter of waiting some time.<br>
We might review it first or wait for more changes to happen before we include it in the app, though.
You could always talk to us and ask for a faster implementation!

**advanced A:** You can [compile your own binaries](https://github.com/Cockatrice/Cockatrice/wiki/Compiling-Cockatrice) - make sure to integrate your changed .ts files downloaded from transifex in `/cockatrice/translations/` and `/oracle/translations/`!
<br><br>

#### Q: I'm stuck with translations and need visual support to go on!
**A:** Drop us a line and we try to include the most recent translation you've done in a weekly build as soon as possible!<br>
[Filing a GitHub issue](https://github.com/Cockatrice/Cockatrice/issues/new) ([How?](https://github.com/Cockatrice/Cockatrice/wiki/How-to-Create-a-GitHub-Ticket)), [joining the Gitter chat](https://gitter.im/Cockatrice/Cockatrice) or writing a message to a Maintainer/Team Manager on [Transifex](https://www.transifex.com/projects/p/cockatrice/) might be best for this.
<br><br>

#### Q: How can I experience the most recent strings in the client?
**A:** Some strings are different in  my Client or promote features not available to you. That might be because you are using `Stable Releases`. Since we need to work on new features in advance and test them the strings for the interface are created before the release and show up earlier in Transifex too, so that translators have some time to finish translations for them. This process secures as much completed strings as possible for each release!
To see or understand how these strings are used in the client, you have to use `Beta Releases` instead.<br>

Simply change one setting in your client and you're good to go: [Release Channels](https://github.com/Cockatrice/Cockatrice/wiki/Release-Channels#development-snapshot-channel)<br>
You can also download the newest beta manually from [here](https://github.com/Cockatrice/Cockatrice/releases) and install it into a new directory on your PC additionally. Make sure to change the your release channel for that second installation and [update](https://github.com/Cockatrice/Cockatrice/wiki/Updating-Cockatrice) that client from time to time. This way you can easily keep up and understand strings that appear on Transifex better.


<br><br>
More information, guides and tutorials can be found here: [Transifex Documentation](https://docs.transifex.com/).

___

Feel always free to contact and join us at:<br>
[GitHub](https://github.com/Cockatrice/Cockatrice) | [Gitter Chat](https://gitter.im/Cockatrice/Cockatrice) | [Reddit](https://www.reddit.com/r/Cockatrice/) | Or try to catch us on a server...

You can also write us a message on [Transifex](https://www.transifex.com/projects/p/cockatrice/) for sure.

If you want to keep track of your and/or other languages we have some [charts](https://github.com/Cockatrice/Cockatrice#translation-status-) for you!