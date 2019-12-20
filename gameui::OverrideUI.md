# Basic info
* Purpose: The GameUI override interface.
* Declared in: `src/game/client/gameui/gameui_override.h`
* Defined in: `src/game/client/gameui/gameui_override.cpp`

# Methods
**`<public static> void gameui::OverrideUI::Create(vgui::VPANEL parent)`**
* _Purpose:_ Creates new root panel and initializes UI elements..
* _Input - `vgui::VPANEL parent`:_ The GameUI VGUI panel handle.

**`<public static> vgui::VPANEL gameui::OverrideUI::GetVPanel(void)`**
* _Purpose:_ Data accessor
* _Returns - `vgui::VPANEL`:_ The GameUI VGUI root panel handle.

**`<public static> IGameUI * gameui::OverrideUI::GetGameUI(void)`**
* _Purpose:_ `<public> IGameUI * gameui::RootPanel::GetGameUI(void)` wrapper.
* _Returns - `IGameUI *`:_ Pointer to `IGameUI` interface.

# Fields
**`<public static> gameui::RootPanel * m_pRootPanel`**
* _Purpose:_ `gameui::RootPanel` instance.