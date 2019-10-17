# VRCMenuUtils API Docs
#### Table of Contents
* [VRCMenuUtilsAPI](#VRCMenuUtilsAPI)

# VRCMenuUtilsAPI
**Requires** The VRCMenuUtils namespace

## Functions

#### void RunBeforeFlowManager(IEnumerator func)
Executes a coroutine after the VRChat flow manager is disabled and before it is enabled again.
> **Parameters**
> * func - The coroutine function to execute when the flow manager is disabled.
```csharp
IEnumerator testFunc() {
	yield break;
}

VRCMenuUtilsAPI.RunBeforeFlowManager(testFunc());
```

#### void ShowUIPage(VRCUiPage page, bool removeHeader, bool setupBody)
Shows a specific VRCUiPage on the menu.
> **Parameters**
> * page - The page to show on the menu
> * removeHeader _(default=true)_ - Should the header buttons be removed (Worlds, Social, ...)
> * setupBody _(default=true)_ - Should it create a new menu instance or just switch the menu
```csharp
VRCUiPage page = VRCMenuUtilsAPI.GetPage("SocialMenu");

VRCMenuUtilsAPI.ShowUIPage(page, false, false);
```

#### VRCUiPage GetPage(string pageId)
Gets the VRCUiPage page of the specified pageId or null if he page is not found.
> **Parameters**
> * pageId - The ID of the page you are trying to get the instance of
>
> **Returns** The VRCUiPage that matches the specified ID
```csharp
VRCUiPage page = VRCMenuUtilsAPI.GetPage("SocialMenu");
```

#### void Alert(string title, string body, Action<VRCUiPopup> additionalSetup)
Creates an alert popup in VRChat.
> **Parameters**
> * title - The title of the alert box
> * body - The body/text of the alert box
> * additionalSetup _(default=null)_ - The function to execute before showing the alert box
```csharp
VRCMenuUtilsAPI.Alert("Test title", "Test body");
```

#### void Alert(string title, string body, string middleButtonText, Action middleButtonAction, Action<VRCUiPopup> additionalSetup)
Creates an alert popup in VRChat with one button.
> **Parameters**
> * title - The title of the alert box
> * body - The body/text of the alert box
> * middleButtonText - The text inside the middle button of the alert
> * middleButtonAction - The function to execute when the middle button is pressed
> * additionalSetup _(default=null)_ - The function to execute before showing the alert box
```csharp
VRCMenuUtilsAPI.Alert("Test title", "Test body", "Button", () => {
	// Code
});
```

#### void Alert(string title, string body, string leftButtonText, Action leftButtonAction, string rightButtonText, Action rightButtonAction, Action<VRCUiPopup> additionalSetup)
Creates an alert popup in VRChat with 2 buttons.
> **Parameters**
> * title - The title of the alert box
> * body - The body/text of the alert box
> * leftButtonText - The text inside of the left button of the alert
> * leftButtonAction - The function to execute when the left button is pressed
> * rightButtonText - The text inside of the right button of the alert
> * rightButtonActionThe text inside of the right button of the alert
> * additionalSetup _(default=null)_ - The function to execute before showing the alert box
```csharp
VRCMenuUtilsAPI.Alert("Test title", "Test body",
"Button 1", () => {
	// Code
},
"Button 2", () => {
	// Code
});
```

#### void HideCurrentPopup()
Hides the current open popup/alert.
```csharp
VRCMenuUtilsAPI.HideCurrentPopup()
```