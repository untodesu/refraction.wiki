New game menu uses `%gamedir%/resource/menulayout.res` file to draw menu

# Elements layout
The arrangement of elements in the resource file coincides with the arrangement of elements in the actual menu

# Menu buttons
Should look like that
```c++
"#GameUI_GameMenu_Disconnect"
{
	"command"	"Disconnect"
	"text_font"	"MenuLarge"
	
	"text_ynorm"	"0.375"
	
	"in_game"	"1"
	"in_menu"	"0"
}
```
Where:
* key -- Label of the button. Can be localized.
* `command` -- Standard source [GameMenu](https://developer.valvesoftware.com/wiki/GameMenu) command
* `text_font` -- Text font defined in `%gamedir%/resource/uischeme.res`
* `text_ynorm` -- Normalized text position Y
* `text_xnorm` -- Normalized text position X
* `in_game` -- Show this element in-game
* `in_menu` -- Show this element in the menu
* `blank` -- If non-zero, will ignore all previous parameters (except `in_game` and `in_menu`) and skip `button_height` pixels.

## Blank example
```c++
//Will skip space only in-game
"blank"
{
	"blank"			"1"
	"in_game"		"1"
	"in_menu"		"0"
}
```