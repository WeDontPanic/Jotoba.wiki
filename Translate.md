# Intro
***
Translations for Jotoba are based on the files found in _lib/locales_. Here you can find two different file types:<br>
**.po** and **.mo**<br>
<br>
**.po** contains the translations in a human-readable structure and is the file that needs to be created / edited.<br>
**.mo** will be generated based on the **.po** files.

# Adding a new language file
***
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
***
For every String, the file contains the following structure:<br>
_(**msgctxt**)_<br>
**msgid**<br>
**msgstr**<br>
<br>
In some cases there are plural forms needed. In these cases there lines:<br>
_(**msgctxt**)_<br>
**msgid**<br>
**msgid_plural**<br>
**msgstr[0]**<br>
_(**msgstr[1]**)_<br>
<br>
**msgid** always contains the original english text. **msgstr** should contain the translation.
<br>
<br>
**Be aware** that the sentence structure may vary depending on the language. Sentences are often made up of multiple translations. Therefore, you should also check whether your sentence makes sense once it is printed on the page.