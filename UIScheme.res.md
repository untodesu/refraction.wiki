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
		"MenuLabel"			"255 255 255 255"
		"MenuHighlight"		"255 165 0 255"
		"LogoColor"			"255 255 255 150"
	}
	
	///////////////////// BASE SETTINGS ////////////////////////
	//
	// default settings for all panels
	// controls use these to determine their settings
	BaseSettings
	{
		//Main menu (buttons)
		"Menu.XPos"			"53"
		"Menu.YPos"			"360"
		"Menu.ButtonWide"	"256"
		"Menu.ButtonTall"	"32"
		
		//Game logo
		"Logo.XPos"			"48"
		"Logo.YPos"			"280"
		"Logo.Wide"			"640"
		"Logo.Tall"			"72"
		"Logo.Font"			"GameTitle"
		"Logo.Color"		"LogoColor"
		"Logo.Text"			"LEAKBASE"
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

		"MenuLabel"
		{
			"1"
			{
				"name"		"K12HL2"
				"tall"		"14"
				"weight"	"400"
				"antialias" "1"
			}
		}

		"GameTitle"
		{
			"1"
			{
				"name"		"K12HL2"
				"tall"		"80"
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
		"1"		"resource/hl2hud.ttf"
		"2"		"resource/K12HL2.ttf"
		"3"		"resource/HALFLIFE2.ttf"
	}
}
```