# Basic info
* Purpose: Global static UI manager class
* Declared in: `src/game/client/gameui/gameui_manager.h`
* Defined in: `src/game/client/gameui/gameui_manager.cpp`

# Special type aliases
#### `UIElementInstanceFn`
* _Purpose:_ Create function (`new` wrapper thing)
* _Turns into:_ `UIElement *(*)(void)`

# Methods
#### `<public static> void gameui::UIManager::AddPanel(UIElementInstanceFn pfnInstance)`
* _Purpose:_ Add new panel instance function to the list.
* _Input - `UIElementInstanceFn pfnInstance`:_ Instance function.

#### `<public static> UIElement * gameui::UIManager::GetElement(const char *elementName)`
* _Purpose:_ Find named UI element
* _Input - `const char *elementName`:_ Element's name
* _Returns - `UIElement *`:_ Found element or `NULL`

#### `<public static> void gameui::UIManager::Initialize(void)`
* _Purpose:_ Initialize (create) all panels.

#### `<public static> void gameui::UIManager::Shutdown(void)`
* _Purpose:_ Shutdown all panels

# Fields
#### `<private static> std::vector<UIElementInstanceFn> m_vInstances`
* _Purpose:_ List of all defined UI element instance functions.

#### `<private static> std::vector<UIElement *> m_vpElements`
* _Purpose:_ List of all allocated UI panels (Used for finding and deallocation.)