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