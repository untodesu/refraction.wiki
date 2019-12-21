# Basic info
* Purpose: The GameUI override interface.
* Declared in: `src/game/client/gameui/gameui_override.h`
* Defined in: `src/game/client/gameui/gameui_override.cpp`

# Related functions
#### `void InitializeGameUI(void)`
* _Purpose:_ Overrides GameUI with root panel.
* Defined in: `src/game/client/gameui/gameui_rootpanel.cpp`

#### `void ShutdownGameUI(void)`
* _Purpose:_ De-Overrides GameUI ( `(VPANEL)0` )
* Defined in: `src/game/client/gameui/gameui_rootpanel.cpp`

# Methods
#### `<public static> void Initialize(vgui::VPANEL parent)`
* _Purpose:_ Creates new root panel and initializes UI elements...
* _Input - `vgui::VPANEL parent`:_ The GameUI VGUI panel handle.

#### `<public static> void Shutdown(void)`
* _Purpose:_ Deletes root panel

#### `<public static> vgui::VPANEL GetVPanel(void)`
* _Purpose:_ Data accessor
* _Returns - `vgui::VPANEL`:_ The GameUI VGUI root panel handle.

#### `<public static> IGameUI * GetGameUI(void)`
* _Purpose:_ [[RootPanel::GetGameUI|gameui::RootPanel#public-igameui--getgameuivoid]] wrapper.
* _Returns - `IGameUI *`:_ Pointer to `IGameUI` interface.

# Fields
#### `<private static> gameui::RootPanel * m_pRootPanel`
* _Purpose:_ [[RootPanel|gameui::RootPanel]] instance.