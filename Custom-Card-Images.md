- [with the use of the CUSTOM folder](https://github.com/Cockatrice/Cockatrice/wiki/Custom-Card-Images#follow-these-steps-if-you-do-want-to-use-the-custom-folder-to-manually-add-custom-card-images)
- [without the use of the CUSTOM folder](https://github.com/Cockatrice/Cockatrice/wiki/Custom-Card-Images#follow-these-steps-if-you-dont-want-to-use-the-custom-folder-but-still-want-to-manually-add-custom-card-images)
- [within the cards.xml (advanced!)](https://github.com/Cockatrice/Cockatrice/wiki/Custom-Card-Images#follow-the-steps-if-youd-like-to-add-your-own-custom-card-to-the-database-maybe-a-card-that-was-spoiled-for-a-future-set-or-a-card-that-you-made-yourself)

---

### Follow these steps if you do want to use the `CUSTOM` folder to manually add custom card images:
* **The option is the *recommended* way of adding your own custom images to cards**

1) Get the path for the pictures on your computer at: `Settings -> General -> Pictures directory`

2) Go to the path specified by "Pictures directory."

3) You should see 2 folders, `downloadedPics` and `CUSTOM`. Place your custom images in the `CUSTOM` folder.
* If you don't see a `CUSTOM` folder, simply create it in this location.
* You should name the picture `Card name.jpg` **OR** `Card name.png` based on the image type.
* For example, if you want to use the [promo image for Polukranos, World Eater](http://new.tinygrab.com/fbab5a54fc009eeefc1d0cbd2bcc880e033a8b2c26.png), then you'd name the new image you'd like to see instead of the [default version](http://new.tinygrab.com/fbab5a54fc67eff352bb716d56176b7beda9425328.png) '`Polukranos, World Eater.png`' and place this new image in the `CUSTOM` folder.

4) Restart Cockatrice to enable the changes you made

***
### Follow these steps if you don't want to use the `CUSTOM` folder, but still want to manually add custom card images:
* **This option is *not recommended* because you may corrupt your database.**



1) Get the path for the card database (cards.xml) on your computer at: `Settings -> General -> Card database`

2) Open the file specified by the "Card database" field

3) You'll see a lot of things in this file, starting with a list of sets. You should `CTRL + F` to find the card you'd like to edit.
* Lets say you want to edit the card `Noggle Bandit`, you'd `CTRL + F` for the name and you'll see the following:

```
        ...
        <card>
            <name>Noggle Bandit</name>
            <set muId="157286">EVE</set>
            <color>U</color>
            <color>R</color>
            <manacost>1U/RU/R</manacost>
            <type>Creature — Noggle Rogue</type>
            <pt>2/2</pt>
            <tablerow>2</tablerow>
            <text>Noggle Bandit can't be blocked except by creatures with defender.</text>
        </card>
        ...
```
4) In order to add a custom image, you'll want to edit the **set** field of the XML file. You should replace the option "MuId=" with the option "picURL=" and place the URL to the image you'd like to use.
* You should change `<set muId="157286">EVE</set>` to `<set picURL="http://example.com/link/to/image.jpg">EVE</set>`

5) Restart Cockatrice to enable the changes you made

***
### Follow the steps if you'd like to add your own custom card to the database (maybe a card that was spoiled for a future set or a card that you made yourself):

* **This option is *not recommended for beginners* because you may corrupt your card database.**
* Only attempt this if you know what you're doing!



1) Get the path for the card database (cards.xml) on your computer at: `Settings -> General -> Card database`

2) Open the file specified by the "Card database" field

3) When you're in the file, scroll to the bottom where you'll see something similar to
```
        ...
        <card>
            <name>Predator's Howl</name>
            <set muId="382333">CNS</set>
            <color>G</color>
            <manacost>3G</manacost>
            <type>Instant</type>
            <tablerow>3</tablerow>
            <text>Test Text</text>
        </card>
    </cards>
</cockatrice_carddatabase>
```

4) Just above the `</cards>` tag, add the following block of code to create your custom card:
```
        <card>
            <name></name>
            <set picURL="">TK</set>
            <color></color>
            <manacost></manacost>
            <type></type> 
            <tablerow></tablerow>
            <text></text>
            <cipt>0</cipt>
        </card>
```

Things to fill in:
* Place your card name between the `<name>` tags
* Place the URL to your image in the `picURL=""` field
* Place the color (1 letter) of your card between the `<color>` tag; Leave blank for colorless
* Place the manacost between the `<manacost>` tags (ex: 5GG, XWBB)
* Place the corresponding number, as found below, for your card between the `<tablerow>` tags
  * **0** for lands
  * **1** for non-creature, non-land permanents (like Planeswalkers, Enchantments, and Artifacts)
  * **2** for creatures (this includes all cards that have the "creature" type like Enchantment Creatures)
  * **3** for non-permanent cards (like Instants and Sorceries)
* Place your card's text between the `<text>` tags
* If your card comes into play tapped, replace the 0 with a '1' in the `<cipt>` field

5) Once you place your custom card into the `cards.xml` file, save the file, and restart Cockatrice

### I modified my cards.xml, how can i ensure it won't create problems?
* **The following procedure can execute a formal validation of a cards.xml card database file**

1) Get the path for the card database on your computer at: `Settings -> General -> Path to card database`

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
