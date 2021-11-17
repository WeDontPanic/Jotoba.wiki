# Intro
This documentation describes the setup process for Jotoba on **Debian** servers, if you're using something else, you're on your own. If you have less than 4GB of RAM available, you should install enough SWAP space in order to get this to work (at least 4-8GB of swap is still recommended).

**IMPORTANT:** <br>
We still need some time before we can release our resources or joto-tool.<br>
Setting up this server locally will currently **not** be possible!


## How it works
_(Optional read)_<br>
A short introduction in how Jotobas storage works. You can skip this part if you simply want to set it up. If you want to better understand what you'll do below, read this section. <br>
Jotoba stores everything in memory. Yes everything. If there is not enough RAM, it takes advantage of Linux's swapping. This is still way faster than having it stored in eg. a database. This in-memory storage allows very highly efficient indexing and searching. There are index files which contain all searchable resources indexed in binary format. This allows a very highly efficient search algorithm which was derived from the [vector space modell](https://en.wikipedia.org/wiki/Vector_space_model) approach. This is fast. Fucking fast. Most of the actual displayed data is within the `storage_data` file. This file gets parsed at startup and loaded into rust structures. The `radical_map` file contains a mapping from radicals to kanjis built with them. This is required for the radical picker. The suggestion files have contain all occurring terms which will (potentially) being suggested while you type. Those are lexicographical ordered in order to be able to apply binary search on them. In reality the suggestions algorithm is more more complex than that but we don't need to go in detail about that here. The `unidic-mecab` directory contains a dictionary for a japanese language parser which is applied for search indexing and detecting and splitting up sentences you type into the search bar. 

# Requirements

### Required packages
- build-essential
- pkg-config
- libssl-dev
- libleptonica-dev 
- libtesseract-dev 
- clang
- tesseract-ocr-jpn
- (git)

```shell
sudo apt install build-essential pkg-config libssl-dev libleptonica-dev libtesseract-dev clang tesseract-ocr-jpn
```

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
In /indexes you place **all** (35) index and .tree files <br>
In /suggestions you can place all suggestion resource files. If you don't do this, suggestions simply won't be shown

Afterwards you have to compile [unidic-mecab](https://directory.fsf.org/wiki/Unidic-mecab). After that place it in the project root as well.
