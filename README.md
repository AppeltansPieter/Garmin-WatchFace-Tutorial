# Creating your first Garmin WatchFace
Creating your own watch face for a Garmin watch is a fun coding project. In this short tutorial, you will build a watch face using Monkey C. Familiarity functions, loops, and conditionals, as well as a little trigonometry (mostly sines and cosines) comes in handy but is certainly not required to follow this tutorial as I will explain them when needed. To make this tutorial accessible to both novice and experienced programmers, I will frequently use collapsible sections to provide more background information. Feel free to skip these.

Table of contents
 1. [Getting started](#getting-started)
 2. [Monkey C](#monkey-c)
 3. [Useful links](#useful-links)

## Getting started

Before you can begin creating your own watch face, you need to install the following programs:

 - <details>
    <summary>Java Runtime (version 11+)</summary>
    The Garmin Connect IQ tooling requires Java 11 or newer. Download a compatible distribution from <a href="https://www.oracle.com/java/technologies/downloads/">Oracle Java Download</a> or <a href="https://jdk.java.net/">Open JDK</a> if you prefer an open source variant.
    </details>
 - <details>
    <summary>The Connect IQ SDK &amp; SDK manager</summary>
    The Connect IQ SDK is a set of tools that are useful for building and testing watch faces and apps for Garmin products. Follow the steps described on <a href="https://developer.garmin.com/connect-iq/connect-iq-basics/getting-started">the Garmin website</a> to obtain the SKD Manager. In the SDK manager download the latest SDK and the device for which you want to create your watch face. Note that a free Garmin Connect IQ account is required.
   </details>
 - <details> 
    <summary>Visual Studio Code</summary>
    To write code you need a code editor. I recommend using Visual Studio Code. Follow the steps described in the <a href="https://code.visualstudio.com/docs/setup/setup-overview">VS Code setup guide</a>.
    <br/>
    <i>Note</i>: See the advanced section below if you prefer to use another editor.
   </details>
 - <details>
    <summary>Monkey C-plugin for Visual Studio Code</summary>
    Once you have installed Visual Studio Code, you will need to install the Monkey C extension. This extension provides useful functionality for building and testing your watch face in Visual Studio Code.
    <br/>
    <br/>
    Open the extension tab (either by clicking the Extension tab in the Activity Bar at the left of your screen or using `Ctrl + Shift + X`)
    <br/>
    <img src="img/vscode_extensions.png" alt="Screenshot showing how to open the Extension tab in Visual Studio Code"/>
    <br/>
    Search for "Monkey C" and install the extension from Garmin. You might need to restart Visual Studio Code to load the plugin.
    <br/>
    <img src="img/vscode_monkey_c.png" alt="Screenshot showing the Monkey C plugin in the Extension Tab"/>
    <br/>
    Once the "Monkey C" extension is loaded, open the Command Pallette in Visual Studio Code (`Ctrl+Shift+P`) and run "Monkey C: Verify Installation".
    <br/>
    <img src="img/verify_monkey_c.png" alt="Screenshot showing how to run the Monkey C: Verify Installation command in the Command Pallette"/>
    <br/>
    Finally, generate a Developer Key by running "Monkey C: Generate a Developer Key" from the Command Pallette (`Ctrl+Shift+P`).
   </details>

### Optional Tooling (Advanced)
More experienced programmers might also want to look into:
 - <details>
    <summary><b>Advanced</b>: setting up a Monkey C-formatter and linters</summary>
    Besides the official Garmin plugin, I also suggest to install one of the following plugins which provide linting and formatting support for Monkey C:
    <br/>
    - <a href="https://marketplace.visualstudio.com/items?itemName=ssawert.rafiki">rafiki</a>
    - <a href="https://marketplace.visualstudio.com/items?itemName=markw65.prettier-extension-monkeyc">Prettier Monkey C</a>
    </details>
 - <details>
    <summary><b>Advanced</b>: using other editors</summary>
    It is also possible to use another editor besides Visual Studio Code. Below I give an overview of extensions that help developing Monkey C with other editors:
    <br/>
    - <a href="https://github.com/bombsimon/garmin-monkeyc.nvim">neovim</a>
    - <a href="https://github.com/klimeryk/vim-monkey-c">vim</a>
    - <a href="https://github.com/dtretyakov/idea-monkeyc">IntelliJ IDEA</a>
   </details>

### Backing up and sharing your code online 
I would also recommend setting up a git repository to backup your project online and share it with others.

TODO: this section needs expanding.

If you want to learn more about git, I recommend you follow the interactive <a href="https://learngitbranching.js.org/">Learn Git Branching</a> tutorial.

## Monkey C
This section needs expanding.

Outline: short background of Monkey C. 

If you want more background on the design of the Monkey C language, I advice to take a look at <a href="https://www.youtube.com/watch?v=bxjmiD-Qfv4&t">this talk</a> given by Marianne Jantz, project engineer of the Monkey C compiler.


## Useful links
 - [Getting started with building Connect IQ watch faces and apps]()
 - [Awesome Garmin](https://github.com/bombsimon/awesome-garmin#watch-faces): An overview of open source watch faces, apps, and support libraries written in Monkey C, as well as tools that are helpful for developing your watch face.
 - [Overview supported devices](https://developer.garmin.com/connect-iq/compatible-devices/)