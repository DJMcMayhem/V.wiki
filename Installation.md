# Linux

First, you must install the dependencies. Unfortunately, V has more dependencies than I would like. First, make sure you have the following installed.

 - pip
 - python-dev
 - [neovim](https://github.com/neovim/neovim/wiki/Installing-Neovim#ubuntu)

Then, install the following python libraries from pip:

 - docopts
 - neovim

Installing the neovim library will fail if you have not installed python-dev. 

Now, just add these lines to your `.bashrc` and you're good to go!

    V=/path/to/V/folder
    export V
    alias v="python $V/main.py"
    export NVIM_LISTEN_ADDRESS=/tmp/nvim

The first makes running V more convenient, and the second allows you to run V with an external neovim window for debugging purposes with `-d`.

# Windows, OS X

Windows and OS X are not *yet* officially supported, although the dependencies are the same. This will be updated. Since it can be a pain to get neovim running on windows, it is recommended that you use [build 658](https://ci.appveyor.com/project/equalsraf/neovim/build/658/job/notqv6akq02x45hw/artifacts) and [nvim-qt.exe](https://github.com/equalsraf/neovim-qt/releases).
