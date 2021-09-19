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
To compile Jotoba, you need the latest version of rust installed. You can use [rustup.rs](https://rustup.rs/).