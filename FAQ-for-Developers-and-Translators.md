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

## Determining BGM filenames/song names from the script

### File Name from game text

Type some text from Umineko no Naku Koro ni to figure out the song that plays at this moment. 

https://umineko-song-searcher.herokuapp.com/

### Eng/Japanese Song name from File Name
If you want to find a file based on its file name
- search for
`*BGM_List                      ;ミュージックデータパス一覧` to get to the BGM Code table
    - Look up the filename in the table to get the number (code) of the song. 
- Then search for `;それぞれの曲のルーチンに飛ぶ` in the script to get to the bgm mode table
    - look up your code in this table, and determine which `*bgm_mode_[SONG NAME]` label the song goes to.
- If you then search the label, it will show the english/japanese name of the song as it appears in the music box.

### File Name from Eng/Japanese Song Name

If you want to find a filename from the english/japanese name
- search the english/japanese name until you find a Title: (the names of the song), then copy the japanese name from there. 
- Search the script for the japanese name to get something like `mov ?bgmm[%3801][bm_n],%3802 : mov $%3802,"胡散の香り" ;曲名`. Then just above it, just after it says something like `mov ?bgmm[%3802][bm_t]`, it will list a number - that is the bgm code as it appears in the `*BGM_List` table. 
- Navigate to the `*BGM_List` table and lookup the code to get the filename.

### BGM Mode Play Length

( see https://steamcommunity.com/app/639490/discussions/0/2440335959623297733/ )

If you look in the game script (the "0.utf" file) for "黄泉津比良坂" (Yomitsu Hirasaka Corruption), you'll find the following lines:

```	
        mov ?bgmm[%3801][bm_c],184		;曲の割り当て番号（チャンネル）
	mov ?bgmm[%3801][bm_t],172000		;曲の長さ
	add %3802,204 ;3746+204=3950番(3999まで使用可能？？)
	mov ?bgmm[%3801][bm_n],%3802 : mov $%3802,"黄泉津比良坂_C" ;曲名
```

The second line above with the `bm_t` '172000' is corresponds to the track length ("曲の長さ" means "length of song"). However the value is wrong here - the track is 291 seconds long, but it the script says it's 172 seconds (172000 milliseconds).

If you change the value to 291000 (291 seconds), it might fix the problem, but I haven't tested it.

