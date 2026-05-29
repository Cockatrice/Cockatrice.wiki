
- [Adding Custom Card Art](#to-add-custom-art-for-cards-the-easiest-way-is-to-use-the-custom-folder)
- [Adding Custom Cards: Cockatrice v4 format](#to-add-your-own-custom-cards-follow-these-steps)
- [Adding Custom Cards: old Cockatrice v3 format](#custom-cards-for-old-v3-format)
- [Adding Custom Sets](#to-add-custom-sets-follow-these-steps)
- [How to Fix your Card Database](#diagnosing-problems-in-your-xml-file)
- [Custom Card Databases by the Community](#custom-card-databases-by-the-community)

---

### To add custom art for cards, the easiest way is to use the CUSTOM folder.

1) Go to the Deck Editor. On the top tabs, go to `Card Database → Open custom image folder`.

2) Your computer should now open the `CUSTOM` folder in a separate window.
* The `CUSTOM` folder will accept **.png, .jpeg, or .jpg** image files only.

3) Download the desired card art from any source, preferable from [Scryfall](https://scryfall.com/) and save it to the folder from the previous step. You must use a file name in one of the following formats:

| File Name Format | Meaning | Example |
|:--:|:---:|:--:|
| `Name` | Overrides all printings with this card name | Polukranos, World Eater.png |
| `Name_Set` | Overrides all printings in this set with this card name | Polukranos, World Eater_DDL.png |
| `Name_Set_Collector` or `Set_Collector_Name` | Override a specific printing in this set with this card name and collector number | Polukranos, World Eater_DDL_43.png | 
| `Name_ProviderId` | Override a specific printing with this unique provider ID | Polukranos, World Eater_8b5a1182-c707-4024-9000-de57793fba0d.png | 
| `Set_Folder_Name_ProviderId` | |
| `Set_Folder_Name_Set_Collector` | |

You may use `_` or `-` as a separator.

4) Restart Cockatrice to enable the new pictures you placed into the `CUSTOM` folder.

*Notes on Special Card Names:*

*Split cards should be stored as `FirstcardSecondcard.jpg`; for example, **Fire // Ice** should be stored as `FireIce.jpg`.*

_Tokens with the same name should be differentiated with differing numbers of spaces between the card name and the file extension (for example `elemental.jpg` and `elemental .jpg`). To see how many spaces a specific token needs, search for that token in the deck editor, select the name cell for that token, use `ctrl + c` / `cmd + c` to copy the name, and then paste this in the name of the image file. On Windows, you will need to disable hiding file extensions in order to preserve the spaces in the file name._

***

### To add your own custom cards follow these steps.

* This can be useful for spoilers and/or cards that you make yourself.

1) Go to the Deck Editor. On the top tabs, go to `Card Database → Open custom sets folder`.

2) When you're in the folder, create a new XML file and give it a name starting with a number.
* Example: `01.customcards.xml`

3) Open this file with a decent text editor that supports UTF-8 like [Notepad++](https://notepad-plus-plus.org/) or [Sublime Text](https://www.sublimetext.com/). Dumb editors like Windows's notepad will break on special characters and vowels with accent marks. In this new file you've made, start with the following information:
```xml
<?xml version="1.0" encoding="UTF-8"?>
<cockatrice_carddatabase version="4">
  <sets>
  ...
  </sets>
  <cards>
  ...
  </cards>
</cockatrice_carddatabase>
```

4) Define new sets in the card database. If all the cards will be defined as part of sets that already exists on another card database, the sets don't need to be declared again.
For each set that you want to define, inside the `<sets>...</sets>` section add a new set definition:
```xml
<set>
  <name>XXX</name>
  <longname>My awesome custom card set</longname>
  <settype>Custom</settype>
  <releasedate>2019-04-20</releasedate>
</set>
```

The following information will give you assistance in filling in the set fields you see above:

* Place the set code in between the <kbd>name</kbd> tags. Set codes are usually a short 3-4 characters identification code.

* Place a longer set description between the <kbd>longname</kbd> tags.

* State the set type between the <kbd>settype</kbd> tags, eg. Core, Expansion or Promo. This information can be useful to sort or filter sets in the set editor.

* Place the set release date between the <kbd>releasedate</kbd> tags; ensure it is in the yyyy-mm-dd format. This information can be useful to sort or filter sets in the set editor.

5) Add custom cards by adding one <kbd>card</kbd> tag for each card inside the `<cards>...</cards>` section:
```xml
<card>
  <name>Card name</name>
  <text>Card description and oracle text, including actions, effects, etc..</text>
  <prop>
    <layout>normal</layout>
    <side>front</side>
    <type>Instant</type>
    <maintype>Instant</maintype>
    <manacost>R</manacost>
    <cmc>1</cmc>
    <colors>R</colors>
    <coloridentity>R</coloridentity>
    <pt>0/2</pt>
    <loyalty>4</loyalty>
    <format-standard>legal</format-standard>
    <format-commander>legal</format-commander>
    <format-modern>legal</format-modern>
    <format-pauper>legal</format-pauper>
  </prop>
  <set rarity="common" uuid="12345678-abcd-1234-abcd-1234567890ab" num="42" muid="123456" picurl="http://.../image.jpg">XXX</set>
  <related>Another card name</related>
  <reverse-related>Another card name</reverse-related>
  <token>1</token>
  <tablerow>3</tablerow>
  <cipt>1</cipt>
  <upsidedown>1</upsidedown>
</card>
```

The following information will give you assistance in filling in the card fields you see above:
* Place the card's name in between the <kbd>name</kbd> tags.

* Place the card's description and oracle text (including actions, effects, etc..) in between the <kbd>text</kbd> tags.

* If the card is a token (thus a card that can't be played in a deck and is created somehow by other card interactions), place a '1' in between the <kbd>token</kbd> tags. If not, then you must remove this tag.

* If the card comes into play tapped, place a '1' in between the <kbd>cipt</kbd> tags. If not, then you must remove this tag.

* If the card's picture must be shown upside down (eg. flip cards), place a '1' in between the <kbd>upsidedown</kbd> tags. If not, then you must remove this tag.

* Place the corresponding number, as found below, in between the <kbd>tablerow</kbd> tags to allow the card to appear in the correct row in game: 

  * **0** → lands
  * **1** → non-creature, non-land permanents (like Planeswalkers, Enchantments, and Artifacts)
  * **2** → creatures (this includes all cards that have the "creature" type like "Enchantment Creature")
  * **3** → non-permanent cards (like Instants and Sorceries)

* For each set this card appears in, add a correspondent <kbd>set</kbd> tag. You need to add at least one <kbd>set</kbd> tag on a card. The minimal set declaration must contain at least the set code:
```
  <set>XXX</set>
``` 

* Optional attributes can be used to add specific informations about the card in that set.
These are the attributes that are commonly used:

| Attribute name | Description |
|:--- |:---:|
| rarity | A textual description of the card's rarity in that set. This information can be useful to sort or filter cards in the deck editor. Common values are <kbd>rare</kbd>, <kbd>uncommon</kbd>, <kbd>common</kbd>. |
| uuid | A [universally unique identifier](https://www.wikipedia.org/wiki/Universally_unique_identifier) of this card in this set that must be unique for every single card. This can be used to reference the card on external resources, eg. to load a card picture from a website. |
| num | The card's collector number in the set. This can be used to reference the card on external resources, eg. to load a card picture from a website. |
| muid | The card's multiverse id. This is a special code assigned to each card in a specific game (MtG). |
| picurl | The complete URL (including the protocol prefix, eg. http://) to a picture of this card. This url will be used to download the card picture. |

> Note: if you change a picurl later Cockatrice will not detect such a change and it will not refresh the previously downloaded image, all users need to remove the stored images whenever a picurl is edited or the image is updated, the simplest way to do so is using the button at Settings>Card Sources>Delete Downloaded Images.

* If the card can create or transform itself into another card (eg. create a token or flip), you can add one or more <kbd>related</kbd> tags, adding the related card name inside the tag.

* Instead, if the card can be created by another card (eg. this card is a token that can be created by another card), you can add one or more <kbd>reverse-related</kbd> tags, adding the reverse-related card name inside the tag.

* There's no need to create both relationships between 2 cards. You just need to add the <kbd>related</kbd> tag to the original card (eg. a Sorcery that spawn tokens) _or_ the <kbd>reverse-related</kbd> tag to the token card, but not both.

* Card relations can accept these optional attributes:

| Attribute name | Description |
|:--- |:---:|
| count | The number of cards that will be created; eg. for a card that creates three equal tokens, set it to 3 ) |
| attach | If the created card must be attached to the original card, set it to <kbd>attach</kbd>. If the created card transforms from the orginal card, set it to <kbd>transform</kbd>.|
| exclude | If you want the "Create all related cards" action to exclude this card from being created, set it to <kbd>exclude</kbd> |
| persistent | If the created card should not be deleted when it leaves play, set it to <kbd>persistent</kbd> |

These attributes should be included within the `related` or `reverse related` tag label and should be specified as strings with `""`. e.g. `<reverse-related count="3" exclude="exclude">Name of card that makes it</reverse-related>`

* All the generic card properties are nested inside the <kbd>prop</kbd> tag.
Each property is represented by a new tag that must be added inside the <kbd>prop</kbd> tag and contain a value.
These are the properties that are normally used:

| Property name | Description |
|:--- |:---:|
| layout | The card layout, eg. <kbd>normal</kbd>, <kbd>split</kbd>, <kbd>transform</kbd> |
| side | For normal cards this property defaults to <kbd>front</kbd>. Set it to <kbd>back</kbd> to specify that this card is the back side of another card. |
| type | The full type of the card, eg. Legendary Creature — Spirit Cleric |
| maintype | The main type of the card, eg. Creature |
| manacost | Card mana cost, eg. 1WU |
| cmc | Card converted mana cost, eg. 3 |
| colors | card colors, eg. UW. If your card is colorless, then you may safely omit this tag. |
| coloridentity | Card color identity, eg. WU. If your card is colorless, then you may safely omit this tag. |
| pt | Card's power/toughness. If the card doesn't have a p/t, you may safely omit this tag. |
| loyalty | Card's starting loyalty total. If the card doesn't have a starting loyalty, you may safely omit this tag. |
| format-* | Specify that the card is legal of that game format, where <kbd>*</kbd> is the game format, eg. <kbd>standard</kbd>, <kbd>modern</kbd>. The property value must be <kbd>legal</kbd>. You can add one or more <kbd>format-*</kbd> tags for each format |

5) Once you've saved this database and are ready for it to be used by the client, restart Cockatrice.
* Please note that you may only have up to **25 additional databases** and they are loaded in numerical/alphabetical order. (If there's a card in database `01.custom.xml` and you have the same card name in `02.custom.xml`, then it will load the card from the 01 database and ignore the 02 databases' version of the card.)

***

### Custom cards for old v3 format.

* Cockatrice version before 2.7 only supported the "version 3" card database format.
* This section describes the how to create a card database using the old format.

1) Create a new card database file and start with the following information:
```xml
<cockatrice_carddatabase version="3">
  <cards>
  ...
  </cards>
</cockatrice_carddatabase>
```

2) To add your custom cards, replace the `...` with as many <kbd>card</kbd> tags as necessary, found below.
```xml
<card>
    <name></name>
    <set picURL=""></set>
    <related></related>
    <color></color>
    <manacost></manacost>
    <cmc></cmc>
    <type></type> 
    <pt></pt>
    <loyalty></loyalty>
    <tablerow></tablerow>
    <text></text>
    <token></token>
    <cipt></cipt>
</card>
```

The following information will give you assistance in filling in the card fields you see above:
* Place the card's name in between the <kbd>name</kbd> tags.

* Place the image URL in the <kbd>picURL</kbd> parameter in the <kbd>set</kbd> tag. You may have multiple <kbd>set</kbd> tags per card.

* Place the (usually) 3 letter set code in between the <kbd>set</kbd> tags.

* If your card is a flip card, place the opposite card's name in between the <kbd>related</kbd> field. If not, then you may safely remove this tag.

* Place the card's color (1 per tag) in between the <kbd>color</kbd> tag. If your card is colorless, then you may safely remove this tag. You may have multiple <kbd>color</kbd> tags per card.

* Place the card's mana cost in between the <kbd>manacost</kbd> tags.

* Place the card's converted mana cost in between the <kbd>cmc</kbd> tags.

* Place the card's power/toughness in between the <kbd>pt</kbd> tags. If the card doesn't have a p/t, you may safely remove this tag.

* Place the card's starting loyalty total in between the <kbd>loyalty</kbd> tags. If the card doesn't have a starting loyalty, you may safely remove this tag.

* Place the corresponding number, as found below, in between the <kbd>tablerow</kbd> tags to allow the card to appear in the correct row in game: 

  * **0** → lands
  * **1** → non-creature, non-land permanents (like Planeswalkers, Enchantments, and Artifacts)
  * **2** → creatures (this includes all cards that have the "creature" type like "Enchantment Creature")
  * **3** → non-permanent cards (like Instants and Sorceries)

* Place the card's text in between the <kbd>text</kbd> tags.

* If your card is a token (thus a card that can't be played in a deck and is created somehow by other card interactions), place a '1' in between the <kbd>token</kbd> tags. If not, then you may safely remove this tag.

* If your card comes into play tapped, place a '1' in between the <kbd>cipt</kbd> tags. If not, then you may safely remove this tag.

***

### To add custom sets follow these steps.
**(e.g. for spoiled sets before they release, other games or your own developments)**

*A set is always a collection of one or more cards wrapped with the `<cards> </cards>` tag inside a `.xml` file. Information about the set are placed at the beginning of the file inside a `<sets> </sets>` tag*

1) Go to the Deck Editor. On the top tabs, go to `Card Database → Open custom sets folder`.

2) Your computer should now open the `customsets` folder in a separate window.
* The `customsets` folder will accept **.xml** files only.

3) Restart Cockatrice to make the client recognize the new set(s) you placed into the `customsets` folder.
You will get shown a message box that asks you if you want to enable the newly found sets. Just confirm and hit `Yes`. Your new set(s) will be enabled and displayed in your Deck Editor. If you need to adjust or disable a set go to `Card Database → Edit sets...`.

***

### Diagnosing problems in your xml file
* **The following procedure can execute a formal validation of a cards.xml card database file**

1) Get the path for the card database on your computer at: `Settings → General → Path to card database`.

2) Grab the "cards.xsd" schema file from the "doc" subdirectory of your Cockatrice installation directory. An updated copy is also available [here](https://github.com/Cockatrice/Cockatrice/blob/master/doc/carddatabase_v4/cards.xsd).

3) You'll need `xmllint`:
* Linux → it's available on the libxml2 package (`libxml2-utils` on ubuntu)
* OSX → it's available in the developer tools
* Windows → it's available in [chocolatey](https://chocolatey.org): `choco install xsltproc`

4) Run `xmllint` from a terminal (Command Prompt under Windows) with the following parameters, adjusting the paths as needed:
```
xmllint --schema ./path/to/cards.xsd ./path/to/cards.xml
```

5) The command should print a nicely formatted version of the file and report any errors found.


***

### Custom Card Databases by the Community

Here you can find card databases created by community members available for download.<br>

*The Cockatrice Project takes no responsibility for any cards, decks, or sets posted to the public wiki.*<br>

As long as they are designed correctly, Cockatrice lists them as a individual set in `Edit sets...` once you import them as [Custom Set](https://github.com/Cockatrice/Cockatrice/wiki/Custom-Cards-&-Sets#to-add-custom-sets-follow-these-steps).
**Feel free to add your own set of cards/game to the list!**

**Games:**

- `52 Standard Cards + Joker + Poker Chips/Buttons` (Playing Cards) by *[MrAmericanHam0](https://www.reddit.com/user/This_meme_is_dank)*<br>
[Announcement & Information](https://www.reddit.com/r/Cockatrice/comments/7pi5td/created_xml_for_playing_cards_standard_52_with/) — [Download](https://drive.google.com/open?id=18X6qgkPAL-ToZfR--uGmw_xQzWCHALsg)

- `Arcmage` (Free Open Source Card Game) by *[WTactics](http://wtactics.org)*<br>
[Website](https://arcmage.org/)

- `Conspiracy: Game of Thrones` (Custom Game) by *[SchecterDjentleman37](https://www.reddit.com/user/SchecterDjentleman37)*<br>
[Announcement & Information](https://www.reddit.com/r/Cockatrice/comments/9f2usc/conspiracy_game_of_thrones_cockatrice_drafts/) — [Website](http://www.planesculptors.net/set/conspiracy-game-of-thrones)

- `Digimon` (TCG) by *[Peter J. Schroeder](https://github.com/peterjschroeder)*<br>
[Download](https://github.com/peterjschroeder/cockatrice-custom-sets)

- `Disney Lorcana` (TCG) by *[LorcanaJSON](https://lorcanajson.org)*<br>
[Download](https://lorcanajson.org/#downloads-cockatrice)

- `Duel Masters` (TCG+OCG) by *[Dabu](https://gitea.com/dabu)*<br>
[Download](https://gitea.com/dabu/duelmasters-cockatrice)

- `Fire Emblem 0 (Cipher)` by [*LunaticCat*](https://github.com/LunyaticCat)<br>
[Download](https://raw.githubusercontent.com/LunyaticCat/cipher-cockatrice-converter/main/cipher.zip)

- `Final Fantasy` (CCG) by *[attaxer](https://www.reddit.com/user/attaxer)* and *[ghorticus_ff](https://www.reddit.com/user/ghorticus_ff)*<br>
[Announcement & Information](https://www.reddit.com/r/Cockatrice/comments/75zzrb/fftcg_opus_2_3_on_cockatrice_xpost_from_rfftcg) — [Download](https://drive.google.com/file/d/0B5UwFOWCG82WQWJabjBxRFJFeUU/view?usp=sharing)

- `Final Fantasy` (CCG) by *[Japnix](https://github.com/japnix)*<br>
[Download](https://github.com/japnix/fftrice)

- `Hearthstone` (DCCG) by *???*<br>
[Website](https://hearthstoneport.wordpress.com/) — [Install Instructions](https://hearthstoneport.wordpress.com/userguide/)

- `Hearthstone` (DCCG) by [*Qriist*](https://www.reddit.com/u/Qriist)<br>
[Download](https://od.lk/fl/OV8xNzM1OTQxOV8)
    - XML is automatically re-compiled and uploaded every Friday at 07:00 AM (UTC)
    - Some cards do not have images. They will automatically be added when the API adds them.

- `Grand Archive` (TCG) by [*anoda*](https://substack.com/@anoda)<br>
[Download](https://www.mediafire.com/file/wt9z2xkyperz7s6/Grand_Archive_Cockatrice.zip/file) — [Install Instructions](https://anoda.substack.com/p/grand-archive-on-cockatrice)

- `I Cavalieri Dello Zodiaco` (CCG) by *[ARKMe](https://github.com/ARKMe)*<br>
[Download](https://github.com/ARKMe/Cockatrice_CDZ)

- `One Piece` (CCG) by *[ARKMe](https://github.com/ARKMe)*<br>
[Download](https://github.com/ARKMe/Cockatrice_OnePiece)

- `Kaijudo` (CCG) by *[Dead](https://github.com/DeadeyeN)*<br>
[Website & Download](https://deadeyen.github.io/Kaijudo/)

- `KeyForge` (UDCG) by *[Cards of KeyForge](https://github.com/cardsofkeyforge)*<br>
[Website & Download](https://cardsofkeyforge.github.io/)
    - Only Portuguese for now

- `KeyForge` (UDCG) by *[Jason200101](https://www.reddit.com/user/Jason200101)*<br>
[Announcement & Information](https://www.reddit.com/r/KeyforgeGame/comments/a0ijqc/keyforge_on_cockatrice/) — [Download](https://mega.nz/#!AhxGXQ6L!UcWs0GLEaCSgnmvMlqwMbTMv1k32Q4gWx3eTAcBUOEg)

- `KeyForge` (UDCG) by *[This_meme_is_dank](https://www.reddit.com/user/This_meme_is_dank)*<br>
[Announcement](https://www.reddit.com/r/Cockatrice/comments/acsgp8/any_interest_in_a_keyforge_xml/) — Download missing as of now

- `Lightseekers` (CCG) by [*Qriist*](https://www.reddit.com/u/Qriist)<br>
[Download](https://od.lk/fl/OV8xNzM1OTQxOV8)
    - XML is automatically re-compiled and uploaded every Friday at 07:00 AM (UTC)

- `Planescape - Blood Wars` (CCG) by *[ieksobeh](https://github.com/ieksobeh)*<br>
[Download](https://files.catbox.moe/2kp945.7z) — [Mirror](https://psyop.hu/bloodwars_cockatrice.7z)

- `Pokémon` (CCG) by *[MrAmericanHam0](https://www.reddit.com/user/This_meme_is_dank)*<br>
[Announcement & Information](https://www.reddit.com/r/Cockatrice/comments/7p9awk/i_have_created_the_first_6_sets_of_the_pok%C3%A9montcg/) — [Download](https://drive.google.com/open?id=1b8OpvER83h9H6e71kmUDbwbKJmm9kT0j)

- `Pokémon` (CCG) by [*Qriist*](https://www.reddit.com/u/Qriist)<br>
[Announcement & Information](https://www.reddit.com/r/Cockatrice/comments/7s3kti/every_pokemontcg_cards_in_one_xml/) — [Download](https://od.lk/fl/OV8xNzM1OTQxOV8)
    - XML is automatically re-compiled and uploaded every Friday at 07:00 AM (UTC)
    - Currently only the first encountered print of a particular card is available, promo images coming soon.
    - banned/restricted text coming soon

- `Ramen Fury` (CG) by *???*<br>
[Announcement & Information](https://www.reddit.com/r/Cockatrice/comments/i52q8w/you_can_now_play_ramen_fury_on_cockatrice/) — [Discord](https://discord.gg/Y2G4Kbw)
    - Card data download can be found on the Discord server

- `Redemption` (CCG) by *Reth*<br>
[Forum](https://www.cactusforums.com/rtsonline-play/new-client-enabled-for-redemption-online-gaming-cockatrice/msg605096/#msg605096) — [Discord](https://discord.gg/EPAFGumx)
    - Further details and download links can be found in the Forum or on Discord

- `Shadowverse Evolve` (CCG) by *[Flamel31](https://github.com/Flamel31)*<br>
[Download](https://github.com/Flamel31/Cockatrice_ShadowverseEvolve)

- `Star Wars: The Gathering` (Custom Game) by *[SoulofZendikar](https://www.reddit.com/user/SoulofZendikar)*<br>
[Announcement & Information](https://www.reddit.com/r/magicTCG/comments/3y674j/star_wars_the_gathering_complete_2nd_draft/) — [Website](http://www.starwarsthegathering.com/)

- `Star Wars Unlimited` (TCG) by [*anoda*](https://substack.com/@anoda)<br>
[Download](https://www.mediafire.com/file/m0wb35w5801hb6c/Star_Wars_Unlimited_Cockatrice.zip/file) — [Install Instructions](https://anoda.substack.com/p/how-to-play-star-wars-unlimited-tcg)

- `The Caster Chronicles` (CCG) by *[Dead](https://github.com/DeadeyeN)*<br>
[Website & Download](https://deadeyen.github.io/The-Caster-Chronicles/)

- `The Simpsons` (TCG) by *[Peter J. Schroeder](https://github.com/peterjschroeder)*<br>
[Download](https://github.com/peterjschroeder/cockatrice-custom-sets)

- `Unstable Unicorns` (CG) by *[Tyler](https://github.com/TylerBernardo)*<br>
[Download](https://github.com/TylerBernardo/CockatriceUnstableUnicorns)

- `Vampire: The Eternal Struggle (VTES)` (TCG/LCG) by *[ieksobeh](https://github.com/ieksobeh)*<br>
[Download](https://psyop.hu/vtes_cockatrice.7z) — [Mirror](https://files.catbox.moe/qbpbn1.7z)

- `Vs. System 2PCG` (CG) by *[Peter J. Schroeder](https://github.com/peterjschroeder)*<br>
[Download](https://github.com/peterjschroeder/cockatrice-custom-sets)

- `Yu-Gi-Oh!` (CCG) by [*Qriist*](https://www.reddit.com/u/Qriist)<br>
[Download](https://od.lk/fl/OV8xNzM1OTQxOV8)
    - XML is automatically re-compiled and uploaded every Friday at 07:00 AM (UTC)
    - banned/restricted info is present in the card's text.
    - NOT MAINTAINED SINCE 2022

- `Yu-Gi-Oh!` (TCG) by [*LunaticCat*](https://github.com/LunyaticCat)<br>
[Download](https://raw.githubusercontent.com/LunyaticCat/ygoCockatriceDeckCreator/main/ygopro_cockatrice.zip)
    - XML is automatically re-compiled and uploaded every first day of the month.
<br>

- `Vibes` (TCG) by [*CFBerryhill*](https://github.com/CFBerryhill)<br>
[Download](https://downgit.github.io/#/home?url=https://github.com/CFBerryhill/vibes_tcg_cockatrice)
    - cards up to s2
<br>

**Additions to particular games:**

- `Magic: The Gathering` (CCG)<br>
    - Pre-constructed decks (based on [this](https://github.com/Asthner/MtG-Preconstructed-decks-in-the-.cod-format), which was announced [here](https://www.reddit.com/r/Cockatrice/comments/6p39bi/preconstructed_decks_collection_almost_full/))<br>
[Website](https://github.com/mtgtrice/mtg-decks/) — [Download](https://github.com/mtgtrice/mtg-decks/archive/master.zip)
    - [Planesculptors](http://www.planesculptors.net/) holds a database of custom Magic sets made by their community
    - [Expanded Kingdoms role cards](https://drive.google.com/open?id=1haajKeqQ_WGWO42J4UdVcHfLXJ_qXvTg) for the EDH variant.
    - [Kingdoms Role Creator](https://od.lk/fl/OV8xNzM1OTQxOV8) This will automatically create the role tokens for a normal or expanded kingdoms game. Place this prog in the customsets folder of cockatrice, run it, and follow the simple on-screen instructions. 
    - [Custom Art Repository](https://mega.nz/#F!UdYzRKRA!YD0tl9Gf4L_fFSyIrOPUYQ) Folder of custom art for 600+ MTG cards compiled by user CallMeCJ_. They are named so they can be pasted directly into the Custom Art folder and they will work. Message him on Discord @ The Batsu-sama#3012 if you would like to contribute/request a piece.
<br>

*For problems and support with these games, sets, and/or decks, please contact their creators/maintainers. Also, check [here](https://github.com/Cockatrice/Cockatrice/wiki/Custom-Cards-&-Sets#to-add-custom-sets-follow-these-steps) to see how to add custom sets.*
