# What is it?
**RefUI** aka **GameUI** (In the code) -- A set of classes and functions that overrides most of the main menu items and makes it easy to create new ones.

# Okay, but why?
Valve code is ~~the rare piece of hungarian notation, assigning float variables with the double literals~~ bad, you know, so i decided to make managing menu elements much easier than in the retail SDK.

# And how to work with this API?
As simple as registering panels for the HUD:
```cpp
#include "cbase.h"
#include "filesystem.h"
#include "../gameui.h"

#include "vgui_controls/AnimationController.h"
#include <vgui/ISurface.h>
#include <vgui/ILocalize.h>

// memdbgon must be the last include file in a .cpp file!!!
#include "tier0/memdbgon.h"

using namespace vgui;
using namespace gameui;

class DummyElement : public UIElement {
	DECLARE_CLASS(DummyElement, UIElement);
public:
	DummyElement(Panel *parent);
	void Paint(void);
	void Init(void);
};
DECLARE_UIELEMENT(GameLogo);	//Ah yes, enslaved preprocessor

DummyElement::DummyElement(Panel *parent) : BaseClass(parent, "GameUI_DummyElement")
{
	//Some code...
}

void DummyElement::Paint(void)
{
	//Some surface()-> code...
}

void DummyElement::Init(void)
{
	//Some initialization code...
}
```

# Okay, where I can read some docs about this?
Right here! Check out the tutorials:
* [[Add it to your mod!|Adding-Refraction-GameUI-(RefUI)-to-your-mod]]
* [[Create custom panel!|Adding-custom-panels-to-GameUI]]

And the classes' descriptions:
* [[Overrided UI common methods|gameui::OverrideUI]]
* [[UI Root panel|gameui::RootPanel]]
* [[UI Element|gameui::UIElement]]
* [[The API helper|gameui::UIElementHelper]]
* [[Common GameUI methods|gameui::GameUI]]

Also the predefined panels instructions and file listings:
* [[Custom Game menu|Managing-new-GameMenu]]
* [[Menu layout resource|MenuLayout.res]]
* [[UI scheme resource|UIScheme.res]]

# TODO List
- [x] Refactor code to valve's naming system
- [x] Get rid STL strings.
- [x] Move MenuButton inside MenuPanel
- [x] Add shutdown and get element functions
- [x] Add initialization foolproof
- [ ] Implement API for loading dialogs
- [ ] Add swarm-like `CBaseModFrame`
- [ ] Implement API for opening windows and parsing some XAML windows (Yeah! WPF-Like!)