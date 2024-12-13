# Installation
1. Download the package from the [GitHub repository](https://github.com/Nenniana/Unity-Inspector-Enhancements/tree/b1471982fc0892fe6c3d76a6cfc8e75952a9f5ea/Packages) packages folder or the [Unity Asset Store](https://assetstore.unity.com/packages/tools/utilities/inspector-enhancements-302522).
> _**Note:** This will be updated to use a Unity Asset Store link in the future._
2. Open Unity, and import the package (`Assets` > `Import Package` > `Custom Package`).
3. Select the downloaded package file to add it to your project.

# Basic Usage
After importing, add InspectorEnhancements to your script:
```csharp
using InspectorEnhancements;
```

And you can start applying attributes to your fields or methods:
```csharp
[MethodButton]
public void MyMethod() { /* ... */ }

[Required]
public GameObject MyObject;
```