Why? It's much easier to create a panel than go to the `vgui int.cpp` and define it knee-deep in c++ every time.

1. First of all, you will need a cloned refraction-mod repository, so yes, you can clone it using git, or just download zip archive from main page
```
git clone https://github.com/undbsd/refraction-mod.git
```
2. Now you need to create a new directory inside your mod's code (e.g. `sp/src/game/client/gameui/`, i will use this path as `<your_client/gameui/>`).
3. Copy all content from `repo_root/src/game/client/gameui/` directory to `<your_client/gameui/>`.
4. Now it's time to edit client VPC script. Add following lines to your `client_????.vpc` somewhere between `$Folder "Source Files"` and `$Folder "HL2 DLL"`:
```
//Add these somewhere after $Folder "Source Files", before $Folder "HL2 DLL"
$Folder "GameUI"
{
	$File	"$SRCDIR\game\client\gameui\gameui_rootpanel.h"
	$File	"$SRCDIR\game\client\gameui\gameui_rootpanel.cpp"
	$File	"$SRCDIR\game\client\gameui\gameui_override.h"
	$File	"$SRCDIR\game\client\gameui\gameui_override.cpp"
	$File	"$SRCDIR\game\client\gameui\gameui_manager.h"
	$File	"$SRCDIR\game\client\gameui\gameui_manager.cpp"
	
	$Folder "Elements"
	{
		$File	"$SRCDIR\game\client\gameui\elements\gameui_menubutton.h"
		$File	"$SRCDIR\game\client\gameui\elements\gameui_menubutton.cpp"
		$File	"$SRCDIR\game\client\gameui\elements\gameui_menupanel.cpp"
		$File	"$SRCDIR\game\client\gameui\elements\gameui_logo.cpp"
	}
}
```
5. Re-create and compile your project using `createallprojects` or `creategameprojects` scripts to check that you did all stuff right.
6. Once its done, open the `vgui_int.cpp` file (`<your_client/vgui_int.cpp>`) and add following includes under `#include "matsys_controls/matsyscontrols.h"`:
```cpp
#include "gameui/gameui_override.h"
#include "gameui/gameui_rootpanel.h"
```
7. Now, after the `void MP3Player_Destroy();` (After includes, it should be around line 41), add the following code:
```cpp
namespace gameui
{
	void OverrideGameUI(void);
}
```
8. After this, go to the `void VGui_CreateGlobalPanels(void)` (After previous step it should be placed around line 204), then add the following:
```cpp
VPANEL toolParent = enginevgui->GetPanel(PANEL_TOOLS);
VPANEL gameuiDLL = enginevgui->GetPanel(PANEL_GAMEUIDLL);	//Added
```
Then add this before the first `????->Create(...)` call:
```cpp
gameui::OverrideUI::Create(gameuiDLL);
gameui::OverrideGameUI();
```
9. **OPTIONAL:** Copy the [[UIScheme.res|UIScheme.res]] and [[MenuLayout.res|MenuLayout.res]] from `repo_root/game/refraction/resource/` to your mod `resource/` directory.
10. Compile the mod.