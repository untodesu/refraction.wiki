# Default `%gamedir%/resource/MenuLayout.res` content
```c++
//-----------------------------------------------------------------------------
// Menu buttons
//-----------------------------------------------------------------------------
"MenuLayout"
{
	"#GameUI_GameMenu_ResumeGame"
	{
		"command"			"ResumeGame"
		"text_font"			"MenuButton"
		
		"text_color"		"MenuText"
		"alt_text_color"	"MenuAltText"
		"background_color"	"MenuBackground"
		
		"text_ynorm"		"0.375"
		
		"in_game"			"1"
		"in_menu"			"0"
	}

	"#GameUI_GameMenu_Disconnect"
	{
		"command"			"Disconnect"
		"text_font"			"MenuButton"
		
		"text_color"		"MenuText"
		"alt_text_color"	"MenuAltText"
		"background_color"	"MenuBackground"
		
		"text_ynorm"		"0.375"
		
		"in_game"			"1"
		"in_menu"			"0"
	}
	
	"blank"
	{
		"blank"				"1"
		"in_game"			"1"
		"in_menu"			"0"
	}
	
	"#GameUI_GameMenu_NewGame"
	{
		"command"			"OpenNewGameDialog"
		"text_font"			"MenuButton"
		
		"text_color"		"MenuText"
		"alt_text_color"	"MenuAltText"
		"background_color"	"MenuBackground"
		
		"text_ynorm"		"0.375"
	}

	"#GameUI_GameMenu_LoadGame"
	{
		"command"			"OpenLoadGameDialog"
		"text_font"			"MenuButton"
		
		"text_color"		"MenuText"
		"alt_text_color"	"MenuAltText"
		"background_color"	"MenuBackground"
		
		"text_ynorm"		"0.375"
	}
	
	"#GameUI_GameMenu_SaveGame"
	{
		"command"			"OpenSaveGameDialog"
		"text_font"			"MenuButton"
		
		"text_color"		"MenuText"
		"alt_text_color"	"MenuAltText"
		"background_color"	"MenuBackground"
		
		"text_ynorm"		"0.375"
	}
	
	"blank"
	{
		"blank"			"1"
	}
	
	"#GameUI_GameMenu_Options"
	{
		"command"			"OpenOptionsDialog"
		"text_font"			"MenuButton"
		
		"text_color"		"MenuText"
		"alt_text_color"	"MenuAltText"
		"background_color"	"MenuBackground"
		
		"text_ynorm"		"0.375"
	}
	
	"#GameUI_GameMenu_Quit"
	{
		"command"			"Quit"
		"text_font"			"MenuButton"
		
		"text_color"		"MenuText"
		"alt_text_color"	"MenuAltText"
		"background_color"	"MenuBackground"
		
		"text_ynorm"		"0.375"
	}
}
```