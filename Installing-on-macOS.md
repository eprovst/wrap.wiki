### Installation
Installing on macOS requires two steps:

1. Download the `Feltix_macOS.zip` file from the [release page](https://github.com/Feltix/feltix/releases/latest),
   open it and drag `Feltix.app` into you Applications folder.

2. To make the command available from the terminal you open Terminal and execute:  
   ```
   sudo mkdir -p /usr/local/bin
   sudo ln -s /Applications/feltix.app/Contents/MacOS/feltix /usr/local/bin/feltix
   ```
   This way when you type `feltix`, the shell is able to find the executable.

And you're ready to go!

For the best experience we do however recommend you install Courier Prime on your system, which is freely available
on [Quote-Unquote Apps's website](https://quoteunquoteapps.com/courierprime/).

### Updating
Simply drag the Feltix app from the Applications folder into the trashcan and drag the new one from the ZIP into the Applications folder.

Then run: `sudo ln -s /Applications/feltix.app/Contents/MacOS/feltix /usr/local/bin/feltix` and Feltix has been successfully updated.