Installing on macOS requires two steps:

1. Download the `Feltix_macOS.zip` file from the [release page](https://github.com/Feltix/feltix/releases/latest),
   open it and drag `Feltix.app` into you Applications folder.

2. To make the command available from the terminal you open Terminal and execute:  
   `ln -s /Applications/feltix.app/Contents/MacOS/feltix /usr/local/bin/feltix`  
    This way when you type `feltix`, the shell is able to find the executable.