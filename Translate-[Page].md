# Intro
Translations for Jotoba are based on the files found in the _/locales_ directory. Here you can find two different file types:<br>
**.po** and **.mo**<br>
<br>
**.po** contains the translations in a human-readable structure and is the file that needs to be created / edited.<br>
**.mo** will be generated based on the **.po** files.<br><br>
Make sure to also have a look at how to translate [[JS-generated texts]](https://github.com/WeDontPanic/Jotoba/wiki/Translate-%5BJS%5D)

# Adding a new language file
To add a new language, copy the **en.po** file and rename it to the 2-letter code of your target language. This may look like this:<br>
* en - English
* de - German
* es - Spanish
* fr - French
* nl - Dutch
* sv - Swedish
* ru - Russian
* hu - Hungarian
* sl - Slovenian

# Continuing an existing language file
For every String, the file contains the following structure:<br>
**msgctxt**<br>
**msgid**<br>
**msgstr**<br>
<br>
In some cases there are plural forms needed. In these cases there are some additional lines:<br>
**msgctxt**<br>
**msgid**<br>
**msgid_plural**<br>
**msgstr[0]**<br>
**msgstr[1]**<br>
<br>
**msgid** always contains the original english text. **msgstr** should contain the translation.<br>
If there are plural forms needed, you will find that msgstr exists twice:<br>
**msgstr[0]** containing the singular variant and <br>
**msgstr[1]** containing the plural variant.
<br>
<br>
**Be aware** that the sentence structure may vary depending on the language. Sentences are often made up of multiple translations. Therefore, you should also check whether your sentence makes sense once it is printed on the page.

# Creating .mo files
After you are done translating, you need to make sure the .po files get converted to .mo files.<br>
To do so you need to use the tool _msgfmt_ from [gettext](https://www.gnu.org/software/gettext/).<br>
Refer to their page and tutorial if you are unsure how it is done. Once installed, it is as simple as:<br>
`msgfmt [input] -o [output]`
<br><br>
_If you can't get it to work and still want to contribute, we can also help with this step._

# Enabling translations in the frontend
In `lib\frontend\templates\subtemplates\settings.rs.html` you will find a div with the id `page-lang-select`.<br>
Here you need to find the language you want to translate and do the following changes:<br>
1. replace `choices__item--disabled` with `choices__item--selectable`<br>
2. move your language above every non-translated language<br>
<br>
The order of selectable languages should be the same as seen inside the div `search-lang-select`.