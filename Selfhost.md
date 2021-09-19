# Start
This documentation describes the setup process for Jotoba on **Debian** servers, if you're using something else, you're on your own.

### Required packages
- build-essential
- pkg-config
- libssl-dev
- (git)

# Resources
You can build most of the required resources with [joto-tool](https://github.com/WeDontPanic/joto_tool) or download them from [here](https://github.com/WeDontPanic/Jotoba-resources).<br>
From here on, we'll assume you have all required resources listed below.

### Required
- storage_data (main resources)
- indexes
- html/assets
- unidic-mecab
- radical map
- sentences.bin

### Optional
- Suggestion files (to enable search-predictions)

# Compile
To compile Jotoba, you need the latest version of rust installed. We recommend you to use [rustup.rs](https://rustup.rs/) to install it easily. <br>
Run `cargo build --release` to compile Jotoba.

# Folder structure
There are a few important folders which have to exist in contain all necessary files in order to get Jotoba up and running properly. Those folders have to be created within the git root.
- /resources
- /indexes
- /suggestions (optional)

In /resources you place following files (the names have to be exactly as written here): `radical_map`, `sentences.bin`, `storage_data` <br>
In /indexes you place **all** (23) index files <br>
In /suggestions you can place all suggestion resource files. If you don't do this, suggestions simply won't be shown

Afterwards you have to compile [unidic-mecab](https://directory.fsf.org/wiki/Unidic-mecab). After that place it in the project root as well.
