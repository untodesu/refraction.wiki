## Info
* **Purpose:** The UI element
* **Inherited from:** `vgui::Panel`
* **Declared in:** `.../src/game/client/gameui/gameui_element.h`
* **Implemented in:** `.../src/game/client/gameui/gameui_element.cpp`

## Methods
### Public
#### `UIElement(Panel *parent, const char *name)`
* **Purpose:** Default constructor
* **Input - `Panel *parent`:** The parent panel
* **Input - `const char *name`:** The panel's name

#### `void Init(void)`
* **Purpose:** Being called inside [[GameUI::CreatePanels|GameUI-class#void-createpanelsvoid]]
* **Virtual**

#### `void Shutdown(void)`
* **Purpose:** Being called inside [[GameUI::DeletePanels|GameUI-class#void-deletepanelsvoid]]
* **Virtual**

#### `void SetSizeNormal(float w, float h)`
* **Purpose:** Set panel's size, but relative from screen size (1.0 will be full screen size)
* **Input - `float w`:** Normalized width (wide) (0.0 to 1.0)
* **Input - `float h`:** Normalized height (tall) (0.0 to 1.0)

#### `void SetPosNormal(float x, float y)`
* **Purpose:** Set panel's pos, but relative from screen size (1.0 will be full screen size)
* **Input - `float x`:** Normalized x (0.0 to 1.0)
* **Input - `float y`:** Normalized y (0.0 to 1.0)