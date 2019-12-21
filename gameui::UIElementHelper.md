# Basic info
* Purpose: Helper to allow programmer like UI elements and classes
* Declared in: `src/game/client/gameui/gameui_element.h`
* Defined in: `src/game/client/gameui/gameui_element.cpp`

# Related Macros
#### `DECLARE_UIELEMENT(className)`
* _Purpose:_ Makes class visible to GameUI API
* _Turns into:_
```cpp
static UIElement * className_Instance(void)
{
	return (UIElement *)(new className(NULL));
}
static UIElementHelper s_className_Helper(className_Instance)
```

#### `DECLARE_UIELEMENT_VA_PARENT(className, ...)`
* _Purpose:_ Makes class visible to GameUI API, but with different constructor & default parent (`NULL`)
* _Turns into:_
```cpp
static UIElement * className_Instance(void)
{
	return (UIElement *)(new className(NULL, ...));
}
static UIElementHelper s_className##_Helper(className_Instance)
```

#### `DECLARE_UIELEMENT_VA(className, ...)`
* _Purpose:_ Makes class visible to GameUI API, but with different constructor
* _Turns into:_
```cpp
static UIElement * className##_Instance(void)
{
	return (UIElement *)(new className(...));
}
static UIElementHelper s_className_Helper(className_Instance)
```

# Methods
#### `void UIElementHelper(UIElementInstanceFn pfnInstance)`
* _Purpose:_ Constructor.
* _Input - `UIElementInstanceFn pfnInstance`:_ [[Instance function|gameui::UIElement#uielementinstancefn]].