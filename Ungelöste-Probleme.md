# zulösenden Probleme/Bugs:

**1 - Player movement Error Possible cause : Animation**

Debug report:

OnDeserialize failed for: object=MaleFreeSimpleMovement1(Clone) component=Mirror.PlayerMovement sceneId=0 length=18. Possible Reasons:

Do Mirror.PlayerMovement's OnSerialize and OnDeserialize calls write the same amount of data(18 bytes)?
Was there an exception in Mirror.PlayerMovement's OnSerialize/OnDeserialize code?
Are the server and client the exact same project?
Maybe this OnDeserialize call was meant for another GameObject? The sceneIds can easily get out of sync if the Hierarchy was modified only in the client OR the server. Try rebuilding both.

**2- Error by the 'BelognungSystem' cause : unkown**

Debug report:

KeyNotFoundException: The given key was not present in the dictionary.
System.Collections.Generic.Dictionary`2[TKey,TValue].get_Item (TKey key) (at <567df3e0919241ba98db88bec4c6696f>:0)
BelohnungSystem.Update () (at Assets/Framework/Scripts/BelohnungSystem.cs:92)

**3- TextInputfield in the GamestartCanvas cause :**

when the Canvas is changed the Focus is automaticly lost. because there is no Focused/Selected GUI after a Canvas change we get an Error.
Another cause is when the host/leave party buttons are clicked, the InputField is then automaticly Focused.
Attempted to solve by removing Focus from the InputField using .partyTextField.DeactivateInputField(); but it did not work.

Debug report:

NullReferenceException: Object reference not set to an instance of an object
UnityEngine.UI.InputField.GenerateCaret (UnityEngine.UI.VertexHelper vbo, UnityEngine.Vector2 roundingOffset) (at C:/Program Files/Unity/Hub/Editor/2019.2.12f1/Editor/Data/Resources/PackageManager/BuiltInPackages/com.unity.ugui/Runtime/UI/Core/InputField.cs:2631)
UnityEngine.UI.InputField.OnFillVBO (UnityEngine.Mesh vbo) (at C:/Program Files/Unity/Hub/Editor/2019.2.12f1/Editor/Data/Resources/PackageManager/BuiltInPackages/com.unity.ugui/Runtime/UI/Core/InputField.cs:2561)
UnityEngine.UI.InputField.UpdateGeometry () (at C:/Program Files/Unity/Hub/Editor/2019.2.12f1/Editor/Data/Resources/PackageManager/BuiltInPackages/com.unity.ugui/Runtime/UI/Core/InputField.cs:2522)
UnityEngine.UI.InputField.Rebuild (UnityEngine.UI.CanvasUpdate update) (at C:/Program Files/Unity/Hub/Editor/2019.2.12f1/Editor/Data/Resources/PackageManager/BuiltInPackages/com.unity.ugui/Runtime/UI/Core/InputField.cs:2474)
UnityEngine.UI.CanvasUpdateRegistry.PerformUpdate () (at C:/Program Files/Unity/Hub/Editor/2019.2.12f1/Editor/Data/Resources/PackageManager/BuiltInPackages/com.unity.ugui/Runtime/UI/Core/CanvasUpdateRegistry.cs:198)
UnityEngine.Canvas:SendWillRenderCanvases() (at C:/buildslave/unity/build/Modules/UI/ScriptBindings/UICanvas.bindings.cs:72)

Similar Problem to the InputField Error

https://issuetracker.unity3d.com/issues/nullreferenceexception-after-undoing-creation-of-inputfield-in-play-mode-while-it-is-focused

https://forum.unity.com/threads/5-2-caret-missing-in-inputfield-even-in-the-default-one.353817/?_ga=2.200346855.898001552.1582627491-1606517459.1581162081#post-2287840

The problem is from Unity and it has no Solution yet

> RESOLUTION NOTE (FIX VERSION ):
> low priority defect, unlikely to be resolved in the near future. Closing for now.