1. Create new .cpp file somewhere (Recommended is `Source Files->GameUI->Elements` (`root/src/game/client/gameui/elements/`)) and name it whatever you want.
2. Now add must-have includes and usings to it:
```cpp
#include "cbase.h"
#include "filesystem.h"
#include "../gameui.h"	//src/gameui/elements/

#include "vgui_controls/AnimationController.h"
#include <vgui/ISurface.h>
#include <vgui/ILocalize.h>

// memdbgon must be the last include file in a .cpp file!!!
#include "tier0/memdbgon.h"

using namespace std;	//Yes.
using namespace vgui;
using namespace gameui;	//For all stuff from GameUI, you can wrap all code in the namespace gameui {...} instead.
```
3. Create new class, name it whatever you want. This class should inherit [[UIElement|gameui::UIElement]]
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
	void Shutdown(void);
};
```
4. Now lets "tell" GameUI that this class is the new UI element. You can use [[DECLARE_UIELEMENT|gameui::UIElementHelper#declare_uielementclassname]], `DECLARE_UIELEMENT_VA_PARENT` or `DECLARE_UIELEMENT_VA` for this.
```cpp
DECLARE_UIELEMENT(MyCoolElement);
//DECLARE_UIELEMENT_VA_PARENT(MyCoolElement);	//This makes parent NULL and passes custom args after it
//DECLARE_UIELEMENT_VA(MyCoolElement, NULL);	//This have completely custom constructor args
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
}

//-----------------------------------------------------------------------------
// Purpose: Shutdown
//-----------------------------------------------------------------------------
void MyCoolElement::Shutdown(void)
{
	//TODO: Shutdown something!
}

```
