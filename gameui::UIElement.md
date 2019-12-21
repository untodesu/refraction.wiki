# Basic info
* Purpose: The UI element
* Inherited from: `vgui::Panel`
* Declared in: `src/game/client/gameui/gameui_element.h`
* Defined in: `src/game/client/gameui/gameui_element.cpp`

# Methods
#### `UIElement(vgui::Panel *parent, const char *name)`
* _Purpose:_ Constructor.
* _Input - `vgui::Panel *parent`:_ Parent panel, can be `NULL`.
* _Input - `const char *name`:_ Element name.

#### `void Init(void)`
* _Purpose:_ Being called inside [[GameUI::Initialize|gameui::GameUI#public-static-void-initializevoid]]

#### `void Shutdown(void)`
* _Purpose:_ Being called inside [[GameUI::Shutdown|gameui::GameUI#public-static-void-shutdownvoid]]