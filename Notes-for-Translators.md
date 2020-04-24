## Regarding accented characters / Unicode Issues

There's two ways to represent e.g. an é
Either a U+00E9 E with accent, or an e followed by an U+0301 combining accent
Since ponscripter contains freetype but no font layout library, it may not support the second method, so try opening your script in a hex editor, the first will show up as C3 A9 while the second will be 65 CC 81.  Try both and see if either works
If this is indeed the issue, we can try doing an NFC conversion in ponscripter, which will convert the second method into the first for all characters that have a precomposed version (you still couldn't display ź, or thai script, but at least most European languages should work)

(Another game library that has this issue: https://github.com/pygame/pygame/issues/1436)