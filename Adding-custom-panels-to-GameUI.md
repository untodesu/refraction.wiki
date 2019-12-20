1. Create new .cpp file somewhere (Recommended: `Source Files->GameUI->Elements` (`root/src/game/client/gameui/elements/`) and name it whatever you want.
2. Now add must-have includes and usings to it:
```cpp
#include "cbase.h"
#include "filesystem.h"
#include "../gameui_manager.h"

#include "vgui_controls/AnimationController.h"
#include <vgui/ISurface.h>
#include <vgui/ILocalize.h>

// memdbgon must be the last include file in a .cpp file!!!
#include "tier0/memdbgon.h"

using namespace std;	//Yes.
using namespace vgui;
using namespace gameui;	//For all stuff from GameUI, you can wrap all code in the namespace gameui {...} instead.
```
3. Create new class, name it whatever you want. This class should inherit `UIElement`
```cpp
//-----------------------------------------------------------------------------
// Purpose:  Hey! the dummy element!
//-----------------------------------------------------------------------------
class MyCoolElement : public UIElement {
	DECLARE_CLASS(MyCoolElement, UIElement);

public:
	MyCoolElement(Panel *parent);
	void Paint(void);
	void Init(void);
};
```
4. Now lets "tell" GameUI that this class is the new UI element. Create new function (i prefer name it className_Instance), which should return pointer to `UIElement`. After that, create static `UIElementHelper` instance, which is finally makes our class visible to API.
```cpp
//-----------------------------------------------------------------------------
// Purpose: Create function & API helper for GameUI API
//-----------------------------------------------------------------------------
static UIElement * MyCoolElement_Instance(void)
{
	//Yes, just like that!
	return new UIElement(NULL);
}
static UIElementHelper s_MyCoolElement_Helper(MyCoolElement_Instance);
```

5. Finally, implement all class' methods (you can override `UIElement`'s `void Init(void)` and do some preparing to draw. NOTE: Constructor MUST define BaseClass()
```cpp
//-----------------------------------------------------------------------------
// Purpose: Constructor
//-----------------------------------------------------------------------------
MyCoolElement::MyCoolElement(Panel *parent) : BaseClass(parent, "GameUI_MyCoolPanel")
{
	//TODO: Add stuff here...
}

//-----------------------------------------------------------------------------
// Purpose: Paint stuff
//-----------------------------------------------------------------------------
void MyCoolElement::Paint(void)
{
	//TODO: Draw stuff through vgui::surface()
}

//-----------------------------------------------------------------------------
// Purpose: Initialize
//-----------------------------------------------------------------------------
void MyCoolElement::Init(void)
{
	//TODO: Initialize something!
    //NOTE: Now you have to load all related with .res files data here, in future i want to implement this inside UIElement, so you can use LoadSettingsFromResource(const char *) or just from BaseClass::Init(void), i dunno.
}
```