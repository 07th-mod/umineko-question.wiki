**disclaimer from drojf: the script may have changed slightly from when this was written, but most of the information should be correct.**

The Umineko Question ADV mode "text wrapping" works by calling the built in `textclear` function at the appropriate time. `textclear` clears any text currently on the screen. It's not really proper text wrapping - it just prevents the text overflowing the ADV box.

Nscripter has the ability to call a callback function just before text is displayed (afaik, before each text chunk split by a newline, clickwait (@), or pagewait (\\)). This callback is where the "text wrapping" check and clearing occurs.

You set the callback function with the "pretextgosub" function - in the game script, the code appears as `pretextgosub *pretext`. This binds the `*pretext` function to be called just before a text chunk is displayed.

The `*pretext` function calls the `*check_new_page_required` function, which does all the work. You can ignore all other code in the `*pretext` function.

## Description of the *check_new_page_required function

In `*check_new_page_required`, various checks are done before the actually clearing the text.

### 1. %adv_call_state check (are we in a ADV mode region?)

The %adv_call_state variable is 1 when ADV mode should be shown, and 0 when ADV mode should not be shown.

Note that this variable is different from the "%advMode" variable. The %advMode directly corresponds to whether the user has enabled the adv mode via the button in the mod menu.

The reason for these two variables is that, even when ADV mode is enabled, sometimes NVL mode is forced. In that case, the variables are set like:

- %advMode = 1 (User has enabled the ADV mode option in the mod menu)
- %adv_call_state = 0 (ADV mode is not shown)

When NVL mode is not forced (eg you're in an ADV region, and ADV is enabled), both variables are set to 1.

```
;if last call was adv_mode_off, then don't check if new page required
if %adv_call_state == 0 : return
```

The `%adv_call_state` is set via the `*adv_mode_on` and `*adv_mode_off` functions, and this can be seen in the script before the start of episodes, and surrounding regions where NVL mode is forced.

The `%advMode` variable is set directly in the mod menu.

### 2. %disable_adv_clear (is ADV mode disabled from inside a voicewait/voiceclear call?)

This variable only exists so that the voicewait/voiceclear functions work correctly. In these functions, a dummy `^!d0^/` is inserted to force the display of text. The text clearing can interfere with this, so while inside the voicewait/voiceclear functions, clearing is disabled.

This variable/check is not required if the voicewait/voiceclear functions are not used (these functions were added by me, and are only used with voiced lines).

```
; if text wrapping disabled, take no action
if %disable_adv_clear == 1 return
```

### 3. Language Check (Is the text being displayed the same language as the current language?)

When Ponscripter executes the *pretextgosub callback, it will actually run on both the japanese and english lines, effectively running it twice. I added a check (copied from existing code) which immediately exits the *check_new_page_required function if the 'wrong' language text is being displayed.

I only added this check to fix the backlog, and maybe some other graphical bugs.

```
; if in English mode and see Japanese or vice versa, take no action
getreadlang %cur_read_lang
if %cur_read_lang != %cur_language return
```

### 4. Text wrapping check (Are more than 2 lines on the screen?)

The text wrapping logic is quite dumb - it just checks whether more than 2 lines are currently on the screen.

This is done by getting the current cursor y position (%y) in pixels, then dividing it by number of pixels per line to get the number of lines.

NOTE: the variable %x is currently NOT used

```
; get pixel coords of NEXT character printed
getcursorpos %x, %y

; 73 and 368 are x and y offset of text window, 29 is text height (all in pixels)
mov %x, 100*(%x-73)/(960-73)
mov %y, (%y-368)/29

; x contains percentage of way across the screen
; y contains the line number (starting from 0!)

; for now, just clear if more than 2 lines on screen
if %y > 1 gosub *clear_text_and_save_backlog
```

## Relation to the *advchar function

The advchar function forces a page clear without doing the above checks. This forces a new page (text clear) each time a different character starts talking.
