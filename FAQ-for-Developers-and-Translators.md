## Tools

### Git

We pretty much require you know how to use git, unless you're doing some simple one-off changes, or or just providing edited assets to us.

### Text Editors
Some text editors don't like Umineko's huge script and lag badly while editing it. Currently I use and recommend [Visual Studio Code](https://code.visualstudio.com/download) (Win/Linux/Mac).

I've also written a syntax highlighter plugin for Visual Studio Code for ponscripter, which works well most of the time (don't rely on it to check your syntax is correct, though). Instructions to install this are located here: https://github.com/07th-mod/vscode-language-extensions

### Diff tools

Besides git, WinMerge or another diff tool is useful for comparing what's changed between two folders or two files (or three folders/files!).

### Backups

Please make backups of your work! At the very least, use git to push the work you've done periodically to Github.

## How to get debug/error output from the game

If you start the game with `Umineko1to4 --debug`, it will open the following folder in windows explorer:

`C:\Users\[CURRENT_USER]\AppData\Roaming\Ponscripter`

There will be two files - stderr.txt and stdout.txt with stuff like this:

```
*****  executeLabel b_sakuru_logo:23/59:0:1 [;右クリックのメニュー靠*****
*****  executeLabel b_sakuru_logo:23/59:0:1 [] *****
*****  executeLabel b_sakuru_logo:24/59:0:1 [textoff] *****
effect No. 50 is not implemented. Crossfade is substituted for that.
*****  executeLabel b_sakuru_logo:24/59:0:0 [textoff] *****
*****  executeLabel b_sakuru_logo:24/59:0:0 [] *****
```

This may be useful for debugging, especially if the game crashes (as it will not give you any error message).


Linux will automatically output to stdout, when launched from the console (windows doesn't - it requires the above flag).

## Regarding accented characters / Unicode Issues

There's two ways to represent e.g. an é
Either a U+00E9 E with accent, or an e followed by an U+0301 combining accent
Since ponscripter contains freetype but no font layout library, it may not support the second method, so try opening your script in a hex editor, the first will show up as C3 A9 while the second will be 65 CC 81.  Try both and see if either works
If this is indeed the issue, we can try doing an NFC conversion in ponscripter, which will convert the second method into the first for all characters that have a precomposed version (you still couldn't display ź, or thai script, but at least most European languages should work)

(Another game library that has this issue: https://github.com/pygame/pygame/issues/1436)