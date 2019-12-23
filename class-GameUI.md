## Info
* **Purpose:** Global UI manager class
* **Fully static?:** Yes.
* **Declared in:** `.../src/game/client/gameui/gameui.h`
* **Implemented in:** `.../src/game/client/gameui/gameui.cpp`

## Members
### Private
#### `CUtlVector<UIElementInstanceFn> m_vInstances`
* **Purpose:** UI Element instance functions array.

#### `CUtlVector<UIElement *> m_vpElements`
* **Purpose:** Already created UI elements array.

#### `GameUI::RootPanel * m_pRootPanel`
* **Purpose:** The root panel instance.

#### `IGameUI * m_pGameUI`
* **Purpose:** The `IGameUI` interface instance.
* **Access:** `bool LoadGameUI(void)`, `IGameUI * GetGameUI(void)`

## Methods
### Public
#### `void InitializeGameUI(VPANEL parent)`
* **Purpose:** Create new root panel and override IGameUI to it
* **Input - `VPANEL parent`:** The parent panel handle.
* **NOTE:** This method have idiot-proof. To use this method, define macro `GAMEUI_ALLOW_INIT` before `#include <gameui.h>`

#### `void ShutdownGameUI(void)`
* **Purpose:** De-Override IGameUI menu panel, delete root panel
* **NOTE:** This method have idiot-proof. To use this method, define macro `GAMEUI_ALLOW_INIT` before `#include <gameui.h>`

#### `bool LoadGameUI(void)`
* **Purpose:** Load IGameUI interface instance from gameui.dll if needed
* **Returns:** True, if interface is exists or successfully loaded.
* **NOTE:** This method have idiot-proof. To use this method, define macro `GAMEUI_ALLOW_INIT` before `#include <gameui.h>`

#### `void RegisterPanel(UIElementInstanceFn pfnInstance)`
* **Purpose:** Add new panel instance function to list
* **Input - `UIElementInstanceFn pfnInstance`:** Instance function.
* **NOTE:** This method have idiot-proof. To use this method, define macro `GAMEUI_ALLOW_INIT` before `#include <gameui.h>`

#### `void CreatePanels(void)`
* **Purpose:** Create and initialize all registered panels
* **NOTE:** This method have idiot-proof. To use this method, define macro `GAMEUI_ALLOW_INIT` before `#include <gameui.h>`

#### `void DeletePanels(void)`
* **Purpose:** Shutdown and delete all created panels
* **NOTE:** This method have idiot-proof. To use this method, define macro `GAMEUI_ALLOW_INIT` before `#include <gameui.h>`

#### `IGameUI * GetGameUI(void)`
* **Purpose:** Data accessor.
* **Returns:** IGameUI instance or NULL

#### `VPANEL GetVPanel(bool viewport = true)`
* **Purpose:** Data accessor.
* **Input - `bool viewport`:** If true, will return VPANEL of `g_pClientMode->GetViewport()`
* **Returns:** UI root panel or viewport panel handle.

#### `UIElement * GetElement(const char *elementName)`
* **Purpose:** Get named UI element
* **Input - `const char *elementName`:** Name of the panel.
* **Returns:** Found UI element or NULL.

#### `void GetLocalizedString(const char *src, wchar_t *dst, size_t dst_len)`
* **Purpose:** Get VGUI localized string.
* **Input - `const char *src`:** Source string.
* **Input/Output - `wchar_t *dst`:** Output string buffer
* **Input - `size_t dst_len`:** Output string buffer length.
