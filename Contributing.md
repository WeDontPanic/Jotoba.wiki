Following types of contributions are accepted by the Jotoba dev team:
- Website translations
- Code contributions

Following types are **not** accepted as contributions:
- Sentences
- Words/Glosses
- Names
- Kanji
- Low effort PRs (typo fix, untested code)
- ..

You can refer to the corresponding [data source origins](https://jotoba.de/about) if you want to add own words/sentences/... most of them accept contributions. Jotoba updates its data sources frequently, so your words will be added to Jotoba too.

For a guide to translate Jotoba itself refer to the [translation page](https://github.com/WeDontPanic/Jotoba/wiki/Translate). This page covers **only code contributions**.

## Requirements
- Each new function requires proper documentation and a covering unit test (rust only)
- Bigger changes in existing codebase have to be justified
- Typos or other contributor-status only intending PRs are not being merged but cherry picked
- The changes general intention has to be described
- Website has been tested

## Code structure
```
├── html
│   ├── assets         // HTML static assets. Served to frontend
├── indexes            // Search indexes
├── jotoba_bin
│   └── src            // Jotoba webserver confing and main function
├── lib
│   ├── api            // Jotobas API logic
│   ├── config         // Config file logic
│   ├── error          // Various errors
│   ├── frontend       // Frontend templates and actix endpoint routing 
│   ├── japanese       // Japanese related functions and algorithms
│   ├── localization   // Translation logic
│   ├── resources      // Data structures for resource data and parsing logic
│   ├── search         // Search algorithms
│   └── utils          // static helping functions
| 
├── locales            // Translations
├── suggestions        // Suggestion files
```