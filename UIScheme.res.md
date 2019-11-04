# Deafult `%gamedir%/resource/UIScheme.res` content

```c++
///////////////////////////////////////////////////////////
// sections:
//		Colors			- all the colors used by the scheme
//		BaseSettings	- contains settings for app to use to draw controls
//		Fonts			- list of all the fonts used by app
//
///////////////////////////////////////////////////////////
Scheme
{
	//////////////////////// COLORS ///////////////////////////
	// color details
	// this is a list of all the colors used by the scheme
	Colors
	{
		"MenuText"			"255 255 255 255"	//Standard text color
		"MenuAltText"		"0 0 0 255"			//Selected text color
		"MenuBackground"	"255 165 0 255"		//Selected bg color
		
		"LogoColor"			"255 255 255 150"	//Logo text color
	}
	
	///////////////////// BASE SETTINGS ////////////////////////
	//
	// default settings for all panels
	// controls use these to determine their settings
	BaseSettings
	{
		//Main menu (buttons)
		"Menu.XPos"			"53"
		"Menu.YPos"			"240"
		"Menu.ButtonWide"	"128"
		"Menu.ButtonTall"	"32"
		
		//Game logo
		"Logo.XPos"			"48"
		"Logo.YPos"			"168"
		"Logo.Wide"			"640"
		"Logo.Tall"			"72"
		"Logo.Font"			"GameTitle"
		"Logo.Color"		"LogoColor"
	}
	
	//
	//////////////////////// FONTS /////////////////////////////
	//
	// describes all the fonts
	Fonts
	{
		"Default"
		{
			"1"
			{
				"name"		"Tahoma"
				"tall"		"16"
				"weight"	"500"
			}
		}

		"MenuButton"
		{
			"1"
			{
				"name"		"K12HL2"
				"tall"		"15"
				"weight"	"400"
				"antialias" "1"
			}
		}

		"GameTitle"
		{
			"1"
			{
				"name"		"K12HL2"
				"tall"		"72"
				"weight"	"400"
				"antialias"	"1"
				"custom"	"1"
			}
		}
	}

	//////////////////////// CUSTOM FONT FILES /////////////////////////////
	//
	// specifies all the custom (non-system) font files that need to be loaded to service the above described fonts
	CustomFontFiles
	{
		"1"		"resource/hl2hud.ttf"		//Actually SV Basic Manual but renamed. Download it here: https://www.dafont.com/sv-basic-manual.font
		"2"		"resource/K12HL2.ttf"
		"3"		"resource/HALFLIFE2.ttf"
	}
}
```