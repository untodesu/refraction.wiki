# Basic info
* Purpose: Global static UI manager class
* Declared in: `src/game/client/gameui/gameui_manager.h`
* Defined in: `src/game/client/gameui/gameui_manager.cpp`

# Special type aliases
**`UIElementInstanceFn`**
* _Purpose:_ Create function (`new` wrapper thing)
* _Turns into:_ `UIElement *(*)(void)`

# Methods
**`<public static> void gameui::UIManager::AddPanel(UIElementInstanceFn pfnInstance)`**
* _Purpose:_ Add new panel instance function to the list.
* _Input - `UIElementInstanceFn pfnInstance`:_ Instance function.

**`<public static> void gameui::UIManager::InitPanels(void)`**
* _Purpose:_ Initialize (create) all panels.

# Fields
**`<private static> std::vector<UIElementInstanceFn> m_vInstances`**
* _Purpose:_ List of all defined UI element instance functions.