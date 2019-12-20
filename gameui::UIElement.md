# Basic info
* Purpose: The UI element
* Inherited from: `vgui::Panel`
* Declared in: `src/game/client/gameui/gameui_manager.h`
* Defined in: `src/game/client/gameui/gameui_manager.cpp`

# Methods
**`<public> gameui::UIElement::UIElement(vgui::Panel *parent, const char *name)`**
* _Purpose:_ Constructor.
* _Input - `vgui::Panel *parent`:_ Parent panel, can be `NULL`.
* _Input - `const char *name`:_ Element name.

**`<public virtual> void gameui::UIElement::Init(void)`**
* _Purpose:_ Load stuff from [[UIScheme|UIScheme.res]].