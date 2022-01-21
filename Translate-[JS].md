# Intro
UI elements created after the inital page was loaded (like success / error messages) need to have their texts translated with a different approach.<br>
Therefore JS uses the file _html\assets\js\page\overlay\notifications.js_ to keep track on those words and sentences.<br>
In this file you will find a JSON that matches keywords with the translation of the given language.


# Adding a new language
Adding a new language varies a bit from the [[Page]](https://github.com/WeDontPanic/Jotoba/wiki/Translate-%5BPage%5D/_edit)'s approach.<br>
You need to add a new entry to the JSON using the language code **like they are in the cookies**. To make it simpler, here is a list of all possibilities:<br>
* en-US - English
* de-DE - German
* es-ES - Spanish
* fr-FR - French
* nl-NL - Dutch
* sv-SE - Swedish
* ru - Russian
* hu - Hungarian
* sl-SI - Slovenian
* ja-JP - Japanese


# Translate a language
The locale "en-US" will always contain all words and sentences that need to be translated. Therefore you can take a look on all its entries and copy them down to the language you need them in. When adding things "in the middle", please make sure to always keep the same order as the english one to make it easier to understand what parts have already been translated.<br><br>
Any unused identifier will fall back to the english result, so there is no need to add everything if you only want to translate some of the entries.