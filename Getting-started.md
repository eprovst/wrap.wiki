## Navigating to your file
Wrap is a commandline tool so you'll first have to open a terminal prompt and navigate to where your file is.

1. Open Terminal on macOS, Command prompt on Windows or your favourite terminal emulator on Linux.
2. You can change directory on all platforms using `cd [path to directory]`. To go to the parent directory you use `cd ..`.

## Exporting `.fountain` or `.wrap` files
> **Hint:**  
> For general help use `wrap help`, for specific help for a subcommand use `wrap help [subcommand]`

Exporting a file to a specific format is as easy as:  
`wrap html path/to/script.fountain` or `wrap pdf path/to/other/script.wrap`

Wrap will automatically write the result to a file in the same directory, with the same name and the appropriate extension.

If you want to change the output directory you can use I/O redirection, *eg.* `wrap pdf script.wrap > ../myScript.pdf`
will write the resulting PDF-file as myScript.pdf in the parent directory.

> **Note to Windows users:**  
> It's currently impossible to pipe binary data in the PowerShell, for redirection to work, you have to use the Command prompt.