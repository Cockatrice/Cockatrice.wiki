When adding a custom download link, you'll probably need to use a few references in order to find the exact card you're looking for. Here's a list of all the current reference points we support. If there's one that you feel should be added, please open a ticket.

+ **!name!** &rarr; Card Name
    + Example: `Polukranos, World Eater`
+ **!name_lower!** &rarr; Card Name (lowercase)
    + Example: `polukranos, world eater`
+ **!corrected_name!** &rarr; Corrected Card Name
    + Example: `FireIce` (instead of "Fire // Ice")
+ **!corrected_name_lower!** &rarr; Corrected Card Name (lowercase)
    + Example: `fireice` (instead of "fire // ice")
+ **!cardid!** &rarr; Card ID (Gatherer Multiverse ID)
    + Example: `373549`
+ **!uuid!** &rarr; Universally Unique Identifier (by [mtgjson](https://mtgjson.com/docs.html))
    + Example: `0b23cdc8-d413-4fb1-8470-474221b10fe2`
+ **!setcode!** &rarr; Three Letter Set Code
    + Example: `THS`
+ **!setcode_lower!** &rarr; Three Letter Set Code (lowercase)
    + Example: `ths`
+ **!setname!** &rarr; Set Name
    + Example: `Theros`
+ **!setname_lower!** &rarr; Set Name (lowercase)
    + Example: `theros`
+ **!collectornumber!** &rarr; Number of the card in the set (previously called !setnumber!)
    + Example: `5`

<hr>

The default URL is to Gatherer:
+ `http://gatherer.wizards.com/Handlers/Image.ashx?type=card&multiverseid=!cardid!`

<hr> 

Your custom URL **<u>must</u>** start with either `http://` or `https://` in order to properly function.

Will Work:
+ `http://example.com/`
+ `https://example.com/`

Will NOT Work:
+ `example.com/`

---

Some potential custom URLs for better quality MtG images are:<br>
- Scryfall: `https://api.scryfall.com/cards/multiverse/!cardid!?format=image` or<br>
`https://api.scryfall.com/cards/!setcode_lower!/!collectornumber!?format=image`