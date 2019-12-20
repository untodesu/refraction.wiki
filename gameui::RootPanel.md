# Basic info
* _Purpose:_ The GameUI root panel, this panel used as parent for all UI elements.
* _Declared in:_ `src/game/client/gameui/gameui_rootpanel.h`
* _Defined in:_ `src/game/client/gameui/gameui_rootpanel.cpp`

# Methods
**`<public> gameui::RootPanel::RootPanel(vgui::VPANEL parent)`**
* _Purpose:_ Constructor.
* _Input - `vgui::VPANEL parent`:_ The GameUI VGUI panel handle.

**`<public virtual> gameui::RootPanel::~RootPanel(void)`**
* _Purpose:_ Destructor.

**`<public> IGameUI * gameui::RootPanel::GetGameUI(void)`**
* _Purpose:_ Data accessor to VGUI IGameUI interface.
* _Returns - `IGameUI *`:_ Pointer to `IGameUI` interface.

**`<protected virtual> void RootPanel::ApplySchemeSettings(vgui::IScheme *scheme)`**
* _Purpose:_ Applies scheme settings and resizes panel to full screen space
* _Input - `vgui::IScheme *scheme`:_ The new scheme.

**`<private> bool RootPanel::LoadGameUI(void)`**
* _Purpose:_ Creates new IGameUI instance.
* _Returns - `bool`:_ True on success.

# Fields
**`<private> int m_iFrameCount`**
* _Purpose:_ Unused.

**`<private> bool m_bCopyFrameBuffer`**
* _Purpose:_ Unused.

**`<private> IGameUI * m_pGameui`**
* _Purpose:_ IGameUI instance.
* _Getter:_ `<public> IGameUI * gameui::RootPanel::GetGameUI(void)`