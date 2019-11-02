New game menu uses `%gamedir%/resource/menulayout.res` file to draw menu

# Elements layout
The arrangement of elements in the resource file coincides with the arrangement of elements in the actual menu

# Standard menu values
Usually placed in the start of file:
```c++
"MenuLayout"
{
	//-----------------------------------------------------------------------------
	// Standard menu settings
	//-----------------------------------------------------------------------------
	"xpos"			"53"
	"ypos"			"240"
	"button_wide"		"256"
	"button_tall"		"32"
	"text_color"		"255 255 255 255"
	"high_color"		"255 165 0 255"
```
Where:
* `xpos` -- Menu position X (proportional, 0..640)
* `ypos` -- Menu position Y (proportional, 0..480)
* `button_wide` -- Width of every button in the menu
* `button_tall` -- Height of every button/blank in the menu
* `text_color` -- RGBA8 Color of text for every menu button
* `high_color` -- RGBA8 Color of gradient overlay(?) which is being drawn every time cursor enters button's space

# Menu buttons
Placed under standard menu values and should look like that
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