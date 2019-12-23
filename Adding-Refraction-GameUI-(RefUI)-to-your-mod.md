# This page is still obsolete
For correct implementation, use `.../src/game/client/client_refraction.vpc`, `.../src/game/client/vgui_int.cpp` (Find this: `<< GameUI >>`)

# Preparing
1. Clone git repository or download zip
```bash
git clone https://github.com/undbsd/refraction-mod.git
```

# Copying files
1. Now you need to create a new directory inside your mod's code (e.g. `sp/src/game/client/gameui/`, i will use this path as `<your_client/gameui/>`).
2. Copy all content from `repo_root/src/game/client/gameui/` directory to `<your_client/gameui/>`.
3. Now it's time to edit client VPC script. Add following lines to your `client_????.vpc` somewhere between `$Folder "Source Files"` and `$Folder "HL2 DLL"`:
```
//Add these somewhere after $Folder "Source Files", before $Folder "HL2 DLL"
$Folder "GameUI"
{
	$File	"$SRCDIR\game\client\gameui\gameui_rootpanel.h"
	$File	"$SRCDIR\game\client\gameui\gameui_rootpanel.cpp"
	$File	"$SRCDIR\game\client\gameui\gameui_override.h"
	$File	"$SRCDIR\game\client\gameui\gameui_override.cpp"
	$File	"$SRCDIR\game\client\gameui\gameui_element.h"
	$File	"$SRCDIR\game\client\gameui\gameui_element.cpp"
	$File	"$SRCDIR\game\client\gameui\gameui.h"
	$File	"$SRCDIR\game\client\gameui\gameui.cpp"
	
	$Folder "Elements"
	{
		$File	"$SRCDIR\game\client\gameui\elements\gameui_menupanel.cpp"
		$File	"$SRCDIR\game\client\gameui\elements\gameui_logo.cpp"
	}
}
```

4. Re-create and compile your project using `createallprojects` or `creategameprojects` scripts to check that you did all stuff right.

# Editing
1. Once its done, open the `vgui_int.cpp` file (`<your_client/vgui_int.cpp>`) and add following includes under `#include "matsys_controls/matsyscontrols.h"`:
```cpp
#include "gameui/gameui_override.h"
#include "gameui/gameui_rootpanel.h"
```

2. Now, after the `void MP3Player_Destroy();` (After previous step it should be placed around line 41), add the following code:
```cpp
// GameUI
namespace gameui
{
	void InitializeGameUI(void);
	void ShutdownGameUI(void);
}
```

3. After this, go to the `void VGui_CreateGlobalPanels(void)` (After previous step it should be placed around line 204) and add following code at the very end of VPANEL declarations:
```cpp
VPANEL gameuiDLL = enginevgui->GetPanel(PANEL_GAMEUIDLL);	//Added
```

4. Then add this after `#endif`
```cpp
// GameUI
gameui::OverrideUI::Initialize(gameuiDLL);
gameui::InitializeGameUI();
```

5. Now go to the `void VGui_Shutdown(void)` (After previous step it should be placed around line 233) and add the following code at the very top of function body:
```cpp
// GameUI
gameui::ShutdownGameUI();
gameui::OverrideUI::Shutdown();
```

9. **OPTIONAL:** Copy the [[UIScheme.res|UIScheme.res]] and [[MenuLayout.res|MenuLayout.res]] from `repo_root/game/refraction/resource/` to your mod `resource/` directory.
10. Compile the mod.

# Notes
* You can check [vgui_int.cpp](https://github.com/undbsd/refraction-mod/blob/master/src/game/client/vgui_int.cpp), all related code have `// GameUI` comments