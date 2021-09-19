# Start
This documentation describes the setup process for Jotoba on **Debian** servers, if you're using something else, you're on your own.

### Required packages
- build-essential
- pkg-config
- libssl-dev
- (git)

# Resources
You can build most of the required resources with [joto-tool](https://github.com/WeDontPanic/joto_tool). From here on, its expected that you have built them.

### Required
- storage_data (main resources)
- indexes
- html/assets
- unidic-mecab

### Optional
- Suggestion files (to enable search-predictions)