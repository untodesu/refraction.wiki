# Basic info
* Purpose: Global static UI functions.
* Declared in: `src/game/client/gameui/gameui.h`
* Defined in: `src/game/client/gameui/gameui.cpp`

# Methods
#### `void AddPanel(UIElementInstanceFn pfnInstance)`
* _Purpose:_ Add new panel instance function to the list.
* _Input - `UIElementInstanceFn pfnInstance`:_ Instance function.

#### `void Initialize(void)`
* _Purpose:_ Initialize (create) all panels.
* **NOTE:** This function have the foolproof. To use this function, define a macro named `GAMEUI_ALLOW_INIT` before `#include "gameui.h"`

#### `void Shutdown(void)`
* _Purpose:_ Shutdown all panels
* **NOTE:** This function have the foolproof. To use this function, define a macro named `GAMEUI_ALLOW_INIT` before `#include "gameui.h"`

#### `UIElement * GetElement(const char *elementName)`
* _Purpose:_ Find named UI element
* _Input - `const char *elementName`:_ Element's name
* _Returns - `UIElement *`:_ Found element or `NULL`

#### `void GetLocalizedString(const char *src, wchar_t *dst, size_t dst_len)`
* _Purpose:_ Gets VGUI localized string.
* _Input - `const char *src`:_ Source string
* _Input - `wchar_t *dst`:_ Pointer to output string buffer
* _Input - `size_t dst_len`:_ Length of output buffer

# Members
#### `std::vector<UIElementInstanceFn> m_vInstances`
* _Purpose:_ List of all defined UI element instance functions.

#### `std::vector<UIElement *> m_vpElements`
* _Purpose:_ List of all allocated UI panels (Used for finding and deallocation.)