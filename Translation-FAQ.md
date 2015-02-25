# What do you need to know about Translations?

### Want to contribute?

Would you like to see Cockatrice translated in your own language?<br>
Would you like to add that one missing word for your localization?<br>
Would you like to edit some wrong spelling in your localization?

Do it yourself! You don't need to be a code monkey, just [join our Cockatrice team on Transifex](https://www.transifex.com/projects/p/cockatrice/) and check out the FAQ below!<br>
You'll be requested to login with an existing (github, gmail, linkedin, facebook, twitter) account or to create a new one.<br>
Once you're logged in, join the translation team of your language and start translating or request a new language you want to work on.

Your contribution will be highly appreciated!

[Directly jump into translating...](https://www.transifex.com/projects/p/cockatrice/translate/)
<br><br>


### FAQ:

##### Q: My language is not listed in the available ones, what can I do?
**A:** You can request a new language from the transifex interface, but you'll have to wait for a team member to approve that language.
<br><br>

##### Q: What are the `%1`, `%2`, `%3` etc. in translation strings?
**A:** Some strings contain dynamic text (e.g. "You have %1 cards."). The %1 is a tag that will be replaced with the actual text when needed. In this case, it's the number of cards that will be inserted. (--> "You have 6 cards.")<br>
More details can be found here: [Placeholder](http://qt-project.org/doc/qt-4.8/linguist-translators.html#alt-key-accelerators)
<br><br>

##### Q: What are the `&` characters in translations?
**A:** Menus and button labels can declare a hotkey that can be pressed to activate them. A classic example is the "File" menu that can be accessed by using the Alt+F hotkey. In this case, the translatable string is "&File". The "&" needs to be placed in front of the character that should be the hotkey ("Fil&e" will activate Alt+E hotkey). If you are not sure it's ok to leave out the "&".<br>
More details can be found here: [Alt Key Accelerators](http://qt-project.org/doc/qt-4.8/linguist-translators.html#alt-key-accelerators)
<br><br>

##### Q: What are the `⏎` symbols in translations?
**A:** "⏎" indicates that there is a line break. "⏎⏎" indicates that there is a new paragraph.<br>
The Transifex Editor in the browser automatically displays them if you hit `Enter` and submit your translation. You don't need to use HTML tags like `<br>`.
<br><br>

##### Q: I don't know how to use the interface and the in-browser-editor...
**A:** Check out the guide about the [Transifex Editor](http://docs.transifex.com/guides/txeditor)!
<br><br>

##### Q: How can I test my translation?
**normal A:** You'll have to wait for someone providing a cockatrice build that includes your updated translation. You can get a weekly build from [woogerworks.com](www.woogerworks.com), so it should just be a matter of waiting some time.<br>
We might review it first before including it in the app, though.

**advanced A:** You can [compile your own binaries](https://github.com/Cockatrice/Cockatrice/wiki/Installing-Cockatrice) - make sure to integrate your changed .ts files downloaded from transifex in `/cockatrice/translations/` and `/oracle/translations/`!
<br><br>

##### Q: I'm stuck with translations and need visual support to go on!
**A:** Drop us a line and we try to include the most recent translation you've done in a weekly build as soon as possible!<br>
[Filing a GitHub issue](https://github.com/Cockatrice/Cockatrice/issues/new), [joining the Gitter chat](https://gitter.im/Cockatrice/Cockatrice) or writing a message to a Maintainer/Team Manager on [Transifex](https://www.transifex.com/projects/p/cockatrice/) might be best for this.

<br><br>
More Information, Guides and Tutorials can be found here: [Transifex Documentation](http://docs.transifex.com/).

___

Feel always free to contact and join us at:<br>
[GitHub](https://github.com/Cockatrice/Cockatrice) | [Gitter Chat](https://gitter.im/Cockatrice/Cockatrice) | [Reddit](http://www.reddit.com/r/Cockatrice/) | [woogerworks.com Cockatrice Server](http://www.woogerworks.com/) ...

You can also write us a message on [Transifex](https://www.transifex.com/projects/p/cockatrice/) for sure.

If you want to keep track of your and/or other languages we have some [charts](https://github.com/Cockatrice/Cockatrice#translation-status-) for you!