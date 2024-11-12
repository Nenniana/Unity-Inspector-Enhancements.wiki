# Installation
1. Download the package from the [GitHub repository](https://github.com/Nenniana/Unity-Inspector-Enhancements/Packages/InspectorEnhancements) packages folder.
> _**Note:** This will be updated to use a Unity Asset Store link in the future._
2. Open Unity, and import the package (`Assets` > `Import Package` > `Custom Package`).
3. Select the downloaded package file to add it to your project.

# Basic Usage
After importing, you can start applying attributes to your fields or methods in your scripts:
```csharp
[MethodButton]
public void MyMethod() { /* ... */ }

[Required]
public GameObject MyObject;
```