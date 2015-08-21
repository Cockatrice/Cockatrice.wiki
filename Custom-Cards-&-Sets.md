- [Custom Card Images using the `CUSTOM` folder **(Recommended)**](https://github.com/Cockatrice/Cockatrice/wiki/Custom-Cards-&-Sets#follow-these-steps-to-use-the-custom-folder-to-add-custom-card-images)
- [Without using the CUSTOM folder](https://github.com/Cockatrice/Cockatrice/wiki/Custom-Cards-&-Sets#follow-these-steps-to-avoid-using-the-custom-folder-to-add-custom-card-images)
- [How to Fix your Card Database](https://github.com/Cockatrice/Cockatrice/wiki/Custom-Cards-&-Sets#i-modified-my-cardsxml-how-can-i-ensure-it-wont-create-problems)
- [Custom Card Sets using the `customsets` folder **(Recommended)**](https://github.com/Cockatrice/Cockatrice/wiki/Custom-Cards-&-Sets#follow-the-steps-if-youd-like-to-add-your-own-custom-cards-to-cockatrice)

---

### Follow these steps to use the `CUSTOM` folder to add custom card images:
* **The option is the *recommended* way of adding your own custom images to cards**

1) Go to the Deck Editor. On the top tabs, go to **Card Database &rarr; Open custom image folder**.

2) You should be in the `CUSTOM` folder on your computer now. Place your custom card images here.
* You should name the picture `Card name.jpg` **OR** `Card name.png` based on the image type.
* For example, if you want to use the [promo image for Polukranos, World Eater](http://new.tinygrab.com/fbab5a54fc009eeefc1d0cbd2bcc880e033a8b2c26.png), then you'd name the new image you'd like to see instead of the [default version](http://new.tinygrab.com/fbab5a54fc67eff352bb716d56176b7beda9425328.png) '`Polukranos, World Eater.png`' and place this new image in the `CUSTOM` folder.

3) Restart Cockatrice to enable the changes you made.

***
### Follow the steps if you'd like to add your own custom card(s) to Cockatrice
* This can be useful for spoilers and/or card sets you make yourself.

1) Get the path for the card database (cards.xml) on your computer at: **Settings &rarr; General &rarr; Card database**.

2) Go to the folder `customsets`, which should be in the same directory.

3) When you're in the folder, create a new XML file and give it a name.

4) In this new file, add the following information:
```
<cockatrice_carddatabase version="3">
  <cards>

  </cards>
</cockatrice_carddatabase>
```

5) To add your custom cards, in between the two `<cards>` tags, add a `<card>` tag with information similar to the following:
```
<card>
    <name></name>
    <set picURL="">SETCODE</set>
    <related></related>
    <color></color>
    <manacost></manacost>
    <cmc></cmc>
    <type></type> 
    <pt></pt>
    <tablerow></tablerow>
    <text></text>
    <cipt>0</cipt>
</card>
```

Things to fill in:
* Place your card name between the <kbd>name</kbd> tags
* Place the URL to your image in the <kbd>set</kbd> field. You may have multiple <kbd>set</kbd> tags per card.
* Change SETCODE to the official set code / whatever you'd like the set code to be
* Place the card name that is related to the current card in the <kbd>related</kbd> tags
* Place the color (1 letter) of your card between the <kbd>color</kbd> tag; Leave blank for colorless. You may have multiple <kbd>color</kbd> tags per card.
* Place the manacost between the <kbd>manacost</kbd> tags (ex: 5GG, XWBB)
* Place the CMC cost (integer) between the <kbd>cmc</kbd> tags
* Place the card's power/toughness in the <kbd>pt</kbd> tags, if applicable, in the format X/Y
* Place the corresponding number, as found below, for your card between the <kbd>tablerow</kbd> tags
  * **0** for lands
  * **1** for non-creature, non-land permanents (like Planeswalkers, Enchantments, and Artifacts)
  * **2** for creatures (this includes all cards that have the "creature" type like Enchantment Creatures)
  * **3** for non-permanent cards (like Instants and Sorceries)
* Place your card's text between the <kbd>text</kbd> tags
* If your card comes into play tapped, replace the 0 with a '1' in the <kbd>cipt</kbd> field

6) Keep adding cards to the database until you're satisfied.

7) Once you finish your edits to your custom additional database, restart Cockatrice.
* Please note that you may only have up to **25 additional databases** and they are loaded in numerical/alphabetical order. (If there's a card in database `01.custom.xml` and you have the same card name in `02.custom.xml`, then it will load the card from the 01 database and ignore the 02 databases' version of the card.)

***

### Follow these steps to avoid using the `CUSTOM` folder to add custom card images:
* **We highly recommend you do NOT ever manually edit your `cards.xml` file and instead add a custom database to the `customsets` folder instead.**

1) Get the path for the card database (cards.xml) on your computer at: **Settings &rarr; General &rarr; Card database**.

2) Open the file specified by the "Card database" field.

3) You'll see a lot of things in this file, starting with a list of sets. You should use the <kbd>CTRL+F</kbd> shortcut to find the card you'd like to edit.
* Example: Lets say you want to edit the card `Noggle Bandit`, you'd hit <kbd>CTRL+F</kbd> to start searching for the name and you'll see the following:

```
        ...
        <card>
            <name>Noggle Bandit</name>
            <set muId="157286">EVE</set>
            <color>U</color>
            <color>R</color>
            <manacost>1U/RU/R</manacost>
            <cmc>3</cmc>
            <type>Creature — Noggle Rogue</type>
            <pt>2/2</pt>
            <tablerow>2</tablerow>
            <text>Noggle Bandit can't be blocked except by creatures with defender.</text>
        </card>
        ...
```
4) In order to add a custom image, you'll want to edit the **`<set>`** field of the XML file. You should replace the option **"MuId="** with the option **"picURL="** and place the URL to the image you'd like to use.
* You should change `<set muId="157286">EVE</set>` to `<set picURL="http://example.com/link/to/image.jpg">EVE</set>`.

5) Restart Cockatrice to enable the changes you made.

***

### I modified my cards.xml, how can i ensure it won't create problems?
* **The following procedure can execute a formal validation of a cards.xml card database file**

1) Get the path for the card database on your computer at: **Settings &rarr; General &rarr; Path to card database**

2) Grab the "cards.xsd" schema file from the "doc" subdirectory of your Cockatrice installation directory. An updated copy is also available [here](https://raw.githubusercontent.com/Daenyth/Cockatrice/master/doc/cards.xsd).

3) You'll need xmllint:
* under Linux, it's available on the libxm2 package;
* under OSX, it's available in the developer tools;
* under Windows, you can download a binary package [here](http://xmlsoft.org/downloads.html);

4) Run xmllint from a terminal (Command Prompt under windows) with the following parameters, adjusting the paths as needed:
```
xmllint --schema cards.xsd cards.xml
```

5) The command should print a nicely formatted version of the file and report any error found.
