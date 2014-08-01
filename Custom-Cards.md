**The *recommended* way of adding custom images to cards is through the use of the `CUSTOM` folder.** In order to do this, follow the steps below:

1) Get the path for the pictures on your computer at: `Settings -> General -> Pictures directory`

2) Go to the path specified by "Pictures directory."

3) You should see 2 folders, `downloadedPics` and `CUSTOM`. Place your custom images in the `CUSTOM` folder.
* **NOTE:** If you don't see a `CUSTOM` folder, simply create one in this location.
* You should name the picture `Card name.full.jpg`
* For example, if you want to use the [promo image for Polukranos, World Eater](http://new.tinygrab.com/fbab5a54fc009eeefc1d0cbd2bcc880e033a8b2c26.png), then you'd name the new image you'd like to see instead of the [default version](http://new.tinygrab.com/fbab5a54fc67eff352bb716d56176b7beda9425328.png) '`Polukranos, World Eater.full.jpg`' and place this new image in the `CUSTOM` folder.

4) Restart Cockatrice to enable the changes you made

***

If you don't want to use the `CUSTOM` folder and still want to manually add cards (in the `cards.xml` or `tokens.xml` files), you can follow the steps below.

**Note: This option is *not recommended* because you run the risk of corrupting your card databases.**

1) Get the path for the database(s) on your computer at: `Settings -> General -> Path to card database`

2) Open the file specified by the "Path to card database" field

3) You'll see a lot of things in this file, starting with a list of sets. You should `CTRL + F` to find the card you'd like to edit.
* Lets say you want to edit the card `Noggle Bandit`, you'd `CTRL + F` for the name and you'll see the following:

```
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
```
4) In order to add a custom image, you'll want to edit the **set** field of the XML file. You should replace the option "MuId=" with the option "picURL=" and place the URL to the image you'd like to use.
* You should change `<set muId="157286">EVE</set>` to `<set picURL="http://example.com/link/to/image.jpg">EVE</set>`

5) Restart Cockatrice to enable the changes you made
