> [!IMPORTANT]
> These instructions show you how to install the latest changes on Citra using LayeredFS Patching.  
> Alternatively you can use a Release to patch a CIA or 3DS file and run it on Citra by following [Installing on Citra (Release)](https://github.com/Ich73/NikkisQuiz-FanTranslation/wiki/Installing-on-Citra-(Release)).

Navigation:
  1. [Prerequisites](#prerequisites)
  2. [Setup Workspace](#setup-workspace)
     1. [The CIA](#the-cia)
     2. [The Translation](#the-translation)
  3. [Install the Game](#install-the-game)
  4. [Update Workspace](#update-workspace)
  5. [Game Patching](#game-patching)
     1. [Distribute](#distribute)
     2. [Send](#send)

## Prerequisites
You need:
  * a 3DS with CFW (see [3DS Hacks Guide](https://3ds.hacks.guide/))
  * the 3DS emulator [Citra](https://citra-emu.org/)
  * [Translation Toolkit Lite](https://github.com/Ich73/TranslationToolkitLite/releases/latest)

## Setup Workspace
First you need to setup a workspace.
  * Create an empty folder (e.g. `NikksQuiz-Translation`)
  * Copy `TranslationToolkitLite.exe` from the previously downloaded `Translation Toolkit Lite` to this folder (e.g. `NikksQuiz-Translation/TranslationToolkitLite.exe`)

### The CIA
#### Dumping
Then you need to obtain a `.cia` file of the game from your 3DS: [Dumping the Game](https://github.com/Ich73/NikkisQuiz-FanTranslation/wiki/Dumping#game-cia).

#### Extracting
The next step is to extract the `.cia`.
  * Copy the `.cia` file from the SD card to the workspace on your computer (e.g. `NikksQuiz-Translation/NikksQuiz.cia`)
  * Run `TranslationToolkitLite.exe`
    * Enter `EG` to extract the game file
    * Enter the name of your `.cia` file (e.g. `NikksQuiz.cia`)
    * Enter a name for the CIA folder (e.g. `cia-game`)
    * Enter `y` to start the script
    * Wait until the process is finished
  * You can now delete the `.cia` file

### The Translation
To copy the required files from the CIA folder and download and apply all patches do the following.
  * Run `TranslationToolkitLite.exe`
    * Enter `SW` to setup the workspace
    * Enter the download URL for this repository (`https://github.com/Ich73/NikkisQuiz-FanTranslation/archive/master.zip`)
    * Enter the name of your CIA folder (e.g. `cia-game`)
    * Enter `n`
    * Enter `y` to start the script
    * Wait until the process is finished

## Install the Game
To install the game on Citra you need to do the following.
  * Copy the `.cia` file(s) from the SD card to your computer
  * Run `Citra`
  * Choose `File > Install CIA...` and select the `.cia` file of the game

## Update Workspace
> [!NOTE]
> This step is only required if you want to update your workspace with the latest changes. You can skip this step if you're currently setting up your workspace for the first time.  

To download and apply all patches do the following.
  * Run `TranslationToolkitLite.exe`
    * Enter `UW` to update the workspace
    * Enter the download url for this repository (`https://github.com/Ich73/NikkisQuiz-FanTranslation/archive/master.zip`)
    * Enter `y` to start the script
    * Wait until the process is finished

## Game Patching
This is done by using two scripts from the `Translation Toolkit Lite`.  

### Distribute
First you need to distribute the correct files.
  * Run `TranslationToolkitLite.exe`
    * Enter `D` to distribute
    * Enter the language you want to patch (e.g. `EN` _or_ `DE,EN`)
    * Enter `v1.0` as the version
    * Enter the destination folder (e.g. `_dist_EN` _or_ `_dist_DE_EN`)
    * Enter `y` to start the script
    * Wait until the process is finished

### Send
Then you need to send those files to Citra.
  * Run `TranslationToolkitLite.exe`
    * Enter `SC` to send to Citra
      * If you want to force overriding all files enter `SC -f` instead
    * Enter the folder from the `D` script (e.g. `_dist_EN`)
    * Enter `0004000000162100` (the title ID)
    * Enter `y` to start the script
    * Wait until the process is finished

You can now start the game with the patched files.
