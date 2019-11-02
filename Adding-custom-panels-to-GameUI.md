1. Open `/src/game/client/gameui/gameui_init.cpp` file. Then you will see something like that:
```c++
#include "cbase.h"
#include "gameui_init.h"
#include "gameui_manager.h"
#include "filesystem.h"

//Add custom includes HERE

// memdbgon must be the last include file in a .cpp file!!!
#include "tier0/memdbgon.h"

using namespace vgui;

namespace gameui
{
	//TODO:	Create panel instances here as pointers!!!
	//		Panel *panel = NULL;

	//TODO:	Add main menu panels here
	//		Through UIManager->CreatePanel(...)
	void InitPanels(void)
	{
		
	}

	//TODO:	Add main menu panels here too
	//		Through UIManager->DeletePanel(...)
	void ShutdownPanels(void)
	{
		
	}
}

```

2. Include needed files, then create variable (eg. `Panel *panel = NULL;`)
3. Initialize it in the `InitPanels(void)` function (eg. `panel = new Panel(NULL, "");`)
4. Add it to the list of panels (eg. `UIManager->CreatePanel(panel);`)
5. In the `ShutdownPanels(void)` function, deregister the panel (eg. `UIManager->DeletePanel(panel);`)
6. Delete panel (eg. `delete panel;`)

**Result example code should look like this:**
```c++
#include "cbase.h"
#include "gameui_init.h"
#include "gameui_manager.h"
#include "filesystem.h"

//Add custom includes HERE
#include "vgui_controls/Panel.h"	//Included custom file

// memdbgon must be the last include file in a .cpp file!!!
#include "tier0/memdbgon.h"

using namespace vgui;

namespace gameui
{
	//TODO:	Create panel instances here as pointers!!!
	//		Panel *panel = NULL;
	Panel *panel = NULL;	//Created panel

	//TODO:	Add main menu panels here
	//		Through UIManager->CreatePanel(...)
	void InitPanels(void)
	{
		panel = new Panel(NULL, "SomeCoolPanelName");	//Initialized panel
		UIManager->CreatePanel(panel);	//Registered it
	}

	//TODO:	Add main menu panels here too
	//		Through UIManager->DeletePanel(...)
	void ShutdownPanels(void)
	{
		UIManager->DeletePanel(panel);	//Unregistered panel
		delete panel;	//Deleted it
	}
}

```