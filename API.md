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